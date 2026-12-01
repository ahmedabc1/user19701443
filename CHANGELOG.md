## ArPatch v1.0 (build 2)

- Signature bypass now also spoofs the **signing-certificate history**: `getSigningCertificateHistory()` and `hasPastSigningCertificates()` return the original key, not the ArPatch one. This closes a common cause of a patched app exiting silently with no crash — a modern integrity library that walks the key-rotation history instead of reading `signatures[]`.

## ArPatch v1.0 (based on LSPatch v1.2)

- Fix: native libraries in patched apps are 16 KiB aligned, so they load on 16 KiB page devices (upstream #140).
- Fix: `--version-code` override is applied to every split apk, not only the base (upstream #138).
- New: Installer setting — choose the installer of record for Shizuku silent installs (upstream #119).
- Rebrand to ArPatch (`io.github.arpatch.manager`); update checks point to this project's releases.
- Arabic translation for the new strings.
