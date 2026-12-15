# Rangeform

On-device 3D scanner for the Galaxy S23 Ultra. The scan types, resolutions, and settings follow [3D Live Scanner 2021-Q4-04](https://github.com/lvonasek/3DLiveScanner). Hole filling stays bounded so finishing a scan does not allocate the Poisson volume that used to crash.

**Install:** [Rangeform 2026.12.15.2 APK](https://github.com/hieromorphe/rangeform/releases/download/v2026.12.15.2/rangeform-2026.12.15.2-arm64.apk)

[All releases](https://github.com/hieromorphe/rangeform/releases)

## This build

| | |
|---|---|
| Version | 2026.12.15.2 |
| Package | `com.rangeform.scan` |
| ABI | arm64-v8a |
| Signing | debug keystore, sideload |
| SHA-256 | `07635f30a7be27444f6554ec46b06770550856941111ff8fd402727b89618fc3` |

## From the 2021-Q4-04 reference

- Indoor/outdoor, photo, face, and dataset capture
- Resolutions from 0.25 cm (big objects) through 8 cm (fast scan)
- Distance limit, noise filter, geometry offset, pose alignment, space clearing
- Optional hole seal (the Poisson toggle) without a dense volume
- Decimation: maximal detail, VR, or low polygon
- Floor grid, anchors, camera preview toggle
- Two-finger measure, rewind, OBJ and point-cloud export

## Added on top

- GLB export
- Floor-plan PNG
- Color editor (contrast, gamma, saturation, tone) and a normals view
- ARCore 1.58 raw depth and scene semantics on the current Play Services models
