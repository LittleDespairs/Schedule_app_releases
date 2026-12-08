# ShiftCare 0.21.5

This Windows release combines the local 0.21.4 rc1/rc2 changes since the published 0.21.3 beta.

## Changes

- Generated and swapped shifts respect actual time intervals across midnight and week boundaries. Saved manual overlaps appear in the report; the existing manual override policy is retained.
- Saved shifts remain visible and exportable after an employee's current position assignment is removed. Historical rosters apply to the selected period and do not authorize new generated assignments.
- Excel/Word exports include vacation labels and summaries in Russian, English and Hebrew, exclude vacation from worked hours, and store user-provided spreadsheet labels as literal text.
- Windows password/profile changes use the verified cloud account. An incorrect current password no longer discards a valid session. Member administration maps stable employee and department identifiers across local and cloud databases.
- Employee account links are restored only from confirmed invitations rather than editable display names. Explicit administrator unlinking remains effective.
- Password-reset, email-verification and invitation tokens are consumed atomically. Concurrent or repeated use cannot repeat the one-time action.
- Older signed license revisions cannot replace newer accepted entitlements. Conflicting certificates at the same revision are rejected; repeating the current certificate does not increase its limit. Revocation remains terminal for its license ID, and complete issuer-generated activation codes fit the shared bounded request size.
- Calendar dates are normalized before writes. Impossible dates and unsupported week windows return validation errors; invalid historical data is not silently rewritten.
- Windows packaging uses reusable specifications, correct stable/prerelease ordering, public-only trust configuration, release preflight and a mandatory self-test of the packaged native executable.

## Manual installation and licensing limitations

The installers are **not Authenticode-signed** and must be installed manually from the release Assets. Windows may display an unknown publisher warning. Close ShiftCare and back up the local database before updating.

- Standard installer: `ShiftCare_Setup_0.21.5.exe`.
- Demo installer: `ShiftCare_Demo_Setup_0.21.5.exe` in the separate Demo release.

The builds do not yet contain the approved updater certificate pin or license issuer public key. **Automatic update installation and activation of new commercial offline licenses are unavailable.** Authenticode and pinned-trust checks remain enabled. Supporting new commercial certificates requires a separate rebuild with the real public trust material configured.

Existing cloud legacy entitlements and trial behavior remain supported in the standard product. Offline license checking does not confirm payment, renew a subscription or establish current online revocation status. The 0.21.5 version has no beta/RC suffix; the signing and licensing limitations above still apply.

Demo contains sample data and limits for feature walkthroughs. Its cloud synchronization, backup, update installation and commercial activation paths are disabled.

## Release scope and verification

Windows publication and cloud deployment are separate operations. This Windows release alone does not confirm the version currently running in the employee portal. Android is deferred and is not included. Payment checkout, an AI assistant and user-photo uploads are not implemented in this release.

Application source code and operator private keys are not included in this public repository. Native compilation makes reverse engineering harder, but does not make it impossible; HTML and JavaScript remain inspectable.

The final local 0.21.5 suite passed **441/441 tests with a real isolated PostgreSQL database**, with no failures or skips. An additional focused run passed **24/24**. Both standard and Demo executables passed their isolated native self-tests, each loading **82 native modules**.

Frontend verification passed **44/44 checks across five JavaScript test files**.

| Installer | Size, bytes | SHA-256 |
| --- | ---: | --- |
| `ShiftCare_Setup_0.21.5.exe` | 29,867,704 | `fbe4e1cc945b63fb8d1213e10b30582d9aed9734dd170357d47df38e59d0cbe9` |

The same checksum is included in `SHA256SUMS.txt`. These results apply to the exact 0.21.5 build, rather than earlier RC files. Publication and cloud rollout are separate operations and are not established by this local validation record.

Clean-Windows installation, upgrade, native WebView and uninstall acceptance have not been performed. A complete SMTP and desktop/cloud end-to-end run on a dedicated test organization has not been performed.
