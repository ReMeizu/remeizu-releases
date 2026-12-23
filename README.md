![ReMeizu · Firmware releases](https://raw.githubusercontent.com/ReMeizu/.github/main/profile/assets/releases.svg)

[Browse published releases](https://github.com/ReMeizu/remeizu-releases/releases)
 · [Device trees and kernel sources](https://github.com/ReMeizu)

These are experimental community builds for older Meizu phones. Check
the exact model, board revision and known issues in the release notes.
Similar product names can refer to different boards.

## Choose a build

| Model | Board | Release notes |
| --- | --- | --- |
| PRO 7 Standard | `pro7s` · M1792L | [LineageOS 20](https://github.com/ReMeizu/remeizu-releases/releases/tag/pro7s-lineage-20.0-20261219) · [LineageOS 22.2, never booted](https://github.com/ReMeizu/remeizu-releases/releases/tag/a15-pro7s-r1) |
| M5c | `m5c` · M710H | [LineageOS 20](https://github.com/ReMeizu/remeizu-releases/releases/tag/m5c-lineage-20.0-20261220) |
| M6 | `meizu_m6` | [LineageOS 15.1](https://github.com/ReMeizu/remeizu-releases/releases/tag/meizu_m6-lineage-15.1-20260622) |
| M2 Note | `m2note` | [LineageOS 16](https://github.com/ReMeizu/remeizu-releases/releases/tag/m2note-lineage-16.0-20261002) |
| U10 | `u10` | [LineageOS 16](https://github.com/ReMeizu/remeizu-releases/releases/tag/u10-lineage-16.0-20261005) |
| U20 | `u20` | [LineageOS 16](https://github.com/ReMeizu/remeizu-releases/releases/tag/u20-lineage-16.0-20261005) |

Check the tag and release notes before choosing a file. U10 and U20 have
different chipsets. PRO 7 Standard images are specific to M1792L.

The LineageOS 22.2 build for PRO 7 has not been started on a phone yet.
Use it only if you can restore the phone from recovery or a full backup.

## Verify the download

Before using a download, compare its SHA-256 digest with the one in
the release notes or checksum file. For example, on Linux:

```sh
sha256sum path/to/download.zip
```

Keep a backup and a recovery path for your exact board. A matching
digest verifies the downloaded file. It says nothing about which
hardware features work.

The Android builds may include proprietary firmware and vendor libraries.
ReMeizu is independent of Meizu and LineageOS.
