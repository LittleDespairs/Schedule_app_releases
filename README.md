# ShiftEqua for Windows

ShiftEqua is the new name for ShiftCare. Current published release: **ShiftEqua 0.22.0** (`v0.22.0`), 2026-12-10, a manual preview build.

- [Download the Windows installer](https://github.com/LittleDespairs/ShiftEqua-Releases/releases/download/v0.22.0/ShiftEqua_Setup_0.22.0.exe)
- [Release notes and SHA-256](https://github.com/LittleDespairs/ShiftEqua-Releases/releases/tag/v0.22.0)
- [Demo release](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/tag/v0.22.0)
- [Normal and Demo downloads](https://download.shiftcare.co.il/)
- [Employee portal](https://portal.shiftcare.co.il/login)

These existing addresses remain in use while the new domain's DNS delegation and certificates are prepared. The planned final addresses are `https://download.shiftequa.co.il/` and `https://portal.shiftequa.co.il/login`; they are not activated by this page change.

The download page detects published installers from GitHub Releases. It accepts both `ShiftEqua_Setup_*` / `ShiftEqua_Demo_Setup_*` and the historical `ShiftCare_*` filenames, preferring the ShiftEqua filename when both represent the same version. The standard API uses `LittleDespairs/ShiftEqua-Releases`, with `LittleDespairs/Schedule_app_releases` as a transition fallback. The Demo API uses `LittleDespairs/ShiftEqua-Demo-Beta`, with `LittleDespairs/ShiftCare-Demo-Beta` as a fallback. The repositories have been renamed; switching the Pages custom domain remains a separate deployment step.

This repository distributes Windows installers and release metadata. Current application source code is maintained in a private repository and is not included in this release snapshot. Historical commits and releases are preserved.

The 0.22.0 installers are **not Authenticode-signed** and are installed manually. Back up your local database and close the application before updating. The `ShiftCare_*` files attached to the 0.22.0 releases are byte-identical compatibility aliases for older update clients.

**Automatic update installation and activation of new commercial offline licenses are unavailable.** The builds do not yet contain an approved updater certificate pin or the license issuer's public key. Signature and trust checks remain enabled. Existing cloud legacy entitlements and trials remain supported; offline license checking does not confirm payment, renewal or current online revocation status.

Version 0.22.0 updates branding, installer filenames, icons and public repository names while preserving installation identities, data locations and license formats. Publishing Windows installers and deploying the cloud backend are separate operations; the Windows version alone does not establish the running portal's version.

The historical [0.21.5 release notes](RELEASE_0.21.5.md) and existing release assets retain their original ShiftCare names and recorded checksums.

Android development is deferred and no Android package is included in this release.
