# ShiftCare for Windows

Current release: **0.21.5** (`v0.21.5`), 2026-12-08.

- [Download the Windows installer](https://github.com/LittleDespairs/Schedule_app_releases/releases/download/v0.21.5/ShiftCare_Setup_0.21.5.exe)
- [Release notes and SHA-256](https://github.com/LittleDespairs/Schedule_app_releases/releases/tag/v0.21.5)
- [What changed in 0.21.5](RELEASE_0.21.5.md)
- [Normal and Demo downloads](https://download.shiftcare.co.il/)
- [Employee portal](https://portal.shiftcare.co.il/login)

This repository distributes Windows installers and release metadata. Current application source code is maintained in a private repository and is not included in this release snapshot. Historical commits and releases are preserved.

The 0.21.5 installer is **not Authenticode-signed** and is installed manually. Windows may show an unknown publisher warning. Back up your local database and close ShiftCare before updating.

**Automatic update installation and activation of new commercial offline licenses are unavailable.** The builds do not yet contain an approved updater certificate pin or the license issuer's public key. Signature and trust checks remain enabled. Existing cloud legacy entitlements and trials remain supported; offline license checking does not confirm payment, renewal or current online revocation status.

This release includes the scheduling, export, desktop/cloud account and security fixes developed in the local 0.21.4 rc1/rc2 candidates. Publishing Windows installers and deploying the cloud backend are separate operations; the Windows version alone does not establish the running portal's version.

Android development is deferred and no Android package is included in this release.
