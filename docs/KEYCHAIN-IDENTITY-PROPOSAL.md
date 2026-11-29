# Proposal: a Touch ID Keychain item that survives a signing-identity change

Status: **proposal only, not implemented**. This is item 3 of #502. Items 1–2
(release.yml leaf check + docs) landed in #506; item 4 (unlock-screen recovery
message) is #508. Nothing in this document changes code, workflows, secrets,
or the vault. Do not implement it without the owner's decisions in
[Owner decisions needed](#owner-decisions-needed).

## Problem

Today the Touch ID secret lives in the login keychain under the service
`app.gitpass.desktop.biometric` (`apps/desktop/src-tauri/src/biometric.rs`).
macOS ties that item's ACL to the app's designated requirement:

```text
identifier "dev.gitpass.desktop" and certificate leaf = H"4F62E0AD…"
```

The leaf is pinned in `apps/desktop/src-tauri/macos-leaf-sha1.txt` and checked
after each macOS build by `scripts/check-macos-designated-requirement.sh`
(see `docs/RELEASE.md`, "Stable self-signed identity (Touch ID)"). The
certificate (`CN=gitpass Local Signing`) is valid until
23 October 2036 11:38:03 GMT. A new leaf — rotation, loss of the certificate,
or an ad-hoc build installed over the signed app — changes the designated
requirement, the keychain item stops trusting the app, and Touch ID has to be
re-enabled once after a master-password + Secret Key unlock.

There is a second, quieter weakness, documented in the "Honest tradeoff"
section of `biometric.rs`: the Touch ID check is enforced by gitpass's own
code (a LocalAuthentication prompt plus a recorded biometry domain state),
not by the Secure Enclave / keychain. Any process running as the user that is
signed with the same `gitpass Local Signing` identity — i.e. anyone holding
that private key — or a modified gitpass binary re-signed with it, could read
the item without Touch ID.

## Proposal: data-protection keychain item in a keychain access group

Store the Touch ID item in the **data-protection keychain** with a
`SecAccessControl` of `.biometryCurrentSet`, inside a **keychain access
group** owned by the app's Team ID, instead of in the login keychain under
the leaf-pinned ACL.

Why this survives an identity change: the item's ACL then follows the access
group (Team ID + group id), not the certificate leaf hash. A build re-signed
under the same Team ID, with the same `keychain-access-groups` entitlement,
can still read the item after the certificate is rotated. The leaf check in
`release.yml` stops being load-bearing for Touch ID (it would still be a
useful tripwire for unexpected identity changes, but a rotation would no
longer orphan every user's Touch ID enrolment).

Why it is also a security improvement: `.biometryCurrentSet` is enforced by
the Secure Enclave, not by gitpass code. The item is released only while the
current fingerprint set matches the enrolment set; adding or removing a
fingerprint invalidates it at the OS level. That removes the "honest
tradeoff" gap and makes the recorded biometry domain state in the current
`gp-bio-v2` blob redundant (see the migration note below).

### What it does not survive

- A **Team ID change** (new Apple Developer account / team). The group id
  carries the Team ID prefix, so a new team is a new group. Users re-enrol.
- A **bundle-id change** or a move to a different access group. Same result.
- Loss of the **Developer ID private key** is the same class of event as
  losing the self-signed key today: the app cannot be re-signed under the
  same identity at all, and no keychain design fixes that.

### Hard blocker: it cannot be used while gitpass is self-signed

A `SecAccessControl` with `.biometryCurrentSet` lives in the data-protection
keychain, which requires a `keychain-access-groups` / `application-identifier`
entitlement backed by an Apple provisioning profile. gitpass is signed with
the free self-signed identity, so `SecItemAdd` with that access control fails
today with `errSecMissingEntitlement` (-34018). This proposal therefore waits
on Developer ID (or another Apple-issued identity) — exactly the
prerequisite already listed in `docs/RELEASE.md`. No code in this proposal
works around that; there is no fallback that keeps the security property.

## Implementation sketch (for the follow-up issue, not this PR)

1. **Owner prerequisites** (same checklist as `docs/RELEASE.md`): Apple
   Developer Program membership and Team ID; a Developer ID Application
   certificate as `release`-environment secrets; a decision to keep the
   bundle id `dev.gitpass.desktop` and the hardened runtime. Notarization
   is a separate decision and is not required for this change.
2. **Entitlements.** Add a macOS entitlements plist for the desktop app
   (the repo currently has entitlements only for iOS, e.g.
   `ios/Sources/GitpassApp/GitpassApp.entitlements`, which uses
   `com.apple.security.application-groups`, a different mechanism) and wire
   it through the Tauri bundle config (`bundle.macOS.entitlements` in
   `apps/desktop/src-tauri/tauri.conf.json` — verify the exact key against
   the Tauri 2 docs at implementation time). Contents:
   - `keychain-access-groups`: one group, e.g.
     `<TeamID>.dev.gitpass.desktop` (in Xcode plists this is written
     `$(AppIdentifierPrefix)dev.gitpass.desktop`; verify which form
     `codesign` expects for a Tauri-built app).
   - `application-identifier`: `<TeamID>.dev.gitpass.desktop`.
3. **`biometric.rs`.** The `security-framework` generic-password helpers
   take no access group or access control, so the implementation needs a
   small `SecItemAdd` / `SecItemCopyMatching` wrapper over
   `security-framework-sys` (already a transitive dependency). No new
   dependency is needed for the access control itself: the pinned
   `security-framework 3` already exposes `SecAccessControl::create_with_flags`
   wrapping `SecAccessControlCreateWithFlags`. Suggested item parameters:
   - `kSecAttrAccessGroup`: the group from step 2.
   - `kSecAttrAccessControl`: `SecAccessControlCreateWithFlags` with
     `.biometryCurrentSet` and
     `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`.
   - `kSecUseDataProtectionKeychain`: `true` (macOS 10.15+), so the item
     lands in the data-protection keychain.
   - Keep the service `app.gitpass.desktop.biometric` and the `gp-bio-v2`
     blob format if the domain-state line is kept as defence-in-depth;
     otherwise drop the recorded state, since `.biometryCurrentSet` already
     invalidates on fingerprint-set changes. Either way this is a storage
     change, so it needs the explicit note in the PR and owner review
     required by AGENTS.md rule 9.
4. **Migration.** On first launch of a group build, after a successful Touch
   ID check, read the legacy login-keychain item with the existing flow,
   write it into the new group item, verify the new item reads back, and
   only then delete the legacy item. Write-then-verify-then-delete: a
   migration bug must never delete the only copy first. If the legacy read
   fails, fall back to the existing path — unlock with the master password
   and Secret Key, then re-enable Touch ID. Never write the secret without
   biometry.
5. **Release checks.** The leaf check in
   `scripts/check-macos-designated-requirement.sh` assumes a self-signed
   leaf. Under Developer ID the designated requirement uses an Apple
   anchor, not this leaf, so the script and
   `apps/desktop/src-tauri/macos-leaf-sha1.txt` must be updated (retire the
   leaf file or repurpose the script to assert the requirement contains the
   expected Team ID / anchor). Describe that workflow change in the PR;
   agents must not edit `.github/workflows/*` themselves.
6. **Tests.** The `biometric.rs` blob unit tests are unchanged. The new
   code path is macOS-only (`#[cfg(target_os = "macos")]`), so Linux CI
   cannot exercise it: verify on the owner's Mac and on the CI macOS
   runner, plus a dry-run release check that the signed app's designated
   requirement contains the group entitlement. Do not claim macOS coverage
   from a Linux run.

## Security analysis

- **Gains:** SEP-enforced biometry (no app-code bypass); Touch ID survives
  certificate rotation under the same Team ID; the leaf-pinning fragility
  goes away for the keychain item.
- **Unchanged:** vault crypto and format, KDF parameters, and the blob
  contents. The secret is still recoverable by anyone holding the signing
  private key for the Team ID (the same trust root as code signing) — this
  proposal narrows the attacker from "anyone with the self-signed key" to
  "anyone with the Developer ID key *and* a build carrying the entitlement",
  and it removes the no-biometry read path, but it does not change the
  fact that the signing identity is the trust root.
- **Risks:** an entitlement misconfiguration fails closed at enrolment
  (`errSecMissingEntitlement`, user falls back to password unlock); a group
  id typo makes the item invisible to the app (same fallback, plus a
  confusing "Touch ID won't stay on" symptom — log the OS error code, never
  the secret); a migration ordering bug could destroy the only copy (see
  step 4 — write, verify, then delete).
- **Out of scope:** Windows Hello, Linux, and iOS, which have their own
  keychain / credential-store models.

## Alternatives considered

- **Stay on leaf pinning (status quo).** Zero work; Touch ID re-enrolment
  on rotation. Acceptable until the certificate expires in 2036, but
  fragile to certificate loss and keeps the app-enforced biometry gap.
- **Access group without `.biometryCurrentSet`.** Survives rotation but
  keeps biometry enforced by gitpass code — the migration cost without the
  security gain. Not recommended.
- **Data-protection keychain without an access group.** The item stays
  bound to the creating signing identity, so a rotation still orphans it.
  The group is what decouples the item from the leaf; without it this
  proposal solves nothing.
- **App Groups / shared container.** Wrong tool: that shares files between
  an app and its extensions, it does not change keychain ACLs.

## Owner decisions needed

1. Join the Apple Developer Program and provide the Team ID (also needed
   for notarization — see `docs/RELEASE.md`).
2. Keep the bundle id `dev.gitpass.desktop`?
3. Accept one re-enrolment for users whose legacy item cannot be migrated
   (the migration covers the normal case; anyone whose legacy read fails
   re-enables Touch ID after a password + Secret Key unlock)?
4. Approve the release-check update (leaf file retirement / Team ID
   assertion) as part of the follow-up?

## Done when

This proposal is reviewed, and the implementation is tracked as a separate
follow-up issue gated on the decisions above. No code ships from this
document.
