# Rangeform

On-device 3D scanner for the Galaxy S23 Ultra. It uses ARCore raw depth, fuses samples while you move, then seals a surface without allocating a dense reconstruction volume.

**Install:** [Rangeform 2026.12.15 APK](https://github.com/hieromorphe/rangeform/releases/download/v2026.12.15/rangeform-2026.12.15-arm64.apk) (arm64, debug-signed sideload)

[All releases](https://github.com/hieromorphe/rangeform/releases)

## This build

| | |
|---|---|
| Version | 2026.12.15 (`versionCode` 20261215) |
| Package | `com.rangeform.scan` |
| ABI | arm64-v8a (S23 Ultra) |
| Min / target SDK | 28 / 35 |
| Signing | debug keystore, not a Play Store build |
| SHA-256 | `e82ae0147272ba27b74424d0001fea8fc2ad9f18391e2e096f8ec3d82a6030cd` |

## What it does

- Realtime, manual photo, object, and face scans
- Resolution presets from 0.25 cm (big objects) through 8 cm (fast scan)
- On-device depth fusion with a bounded surface seal, so finishing a scan does not blow up memory
- Scan library on the phone
- OBJ export

## Install on the S23 Ultra

1. Download the APK from the release above.
2. Allow installs from your browser or file manager.
3. Open the file and install. ARCore and the camera are required.
4. A later Play build would need a different signature, so uninstall this one before replacing it with a store build.

This repository is the release page. Source stays in the build workspace.
