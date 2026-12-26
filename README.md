# Redmi Note 8 Pro (begonia) ROM builds

Maintainer **TXO R** · Build type **POX PROJECT BUILD** · Device trees and kernel by WuXing90

> **None of these ZIPs has been flashed or booted by me.** Each one is listed only after the ZIP passed `unzip -t` and its SHA-256 was recorded. The one ROM that booted earlier did so only after a kernel swap, so back up first and expect to need the matching kernel and recovery.

## Downloads

### Lunaris AOSP 16.2 (Android 16)

| Build | Partitions | Size | Download |
|---|---|---|---|
| Vanilla | non-dynamic | 1.94 GB | [GoFile](https://gofile.io/d/0bYJdBMT) |
| GMS | non-dynamic | 2.80 GB | [GoFile](https://gofile.io/d/Lrfn6CHD) |
| Vanilla | dynamic | 1.94 GB | [GoFile](https://gofile.io/d/erWnyZDa) |
| GMS | dynamic | 2.79 GB | [GoFile](https://gofile.io/d/9AzAj7Xs) |
| GMS + Aperture | dynamic | 2.80 GB | [GoFile](https://gofile.io/d/GVCQYs34) |
| Vanilla, **ext4** | non-dynamic | 1.83 GB | [GoFile](https://gofile.io/d/VwFeZ10P) |

The first dynamic GMS build has no Aperture camera app. The "GMS + Aperture" build adds it (the build config adds the app; I did not open the image to check). Every row except the ext4 one uses the **erofs** filesystem; the ext4 build has `system` and `vendor` as ext4.

**Vanilla** has no Google apps, **GMS** includes them. **Dynamic** uses dynamic partitions, **non-dynamic** uses plain system and vendor partitions.

### VoltageOS 5.11 (Android 16, `16.2` branch)

| Build | Partitions | Size | Download |
|---|---|---|---|
| GMS (built-in GmsCompat) | dynamic | 1.72 GB | [GoFile](https://gofile.io/d/DvV3itSO) |
| Vanilla build flags | non-dynamic | 1.72 GB | [GoFile](https://gofile.io/d/nni2q48E) |

VoltageOS ships no Google apps source. The "GMS" build has only the built-in GmsCompat app, not Google Play services. The non-dynamic build turns the GMS flag off, but the image still contains GmsCompat, so it is not a pure vanilla. Both use the **erofs** filesystem.

### StatiXOS 9.2 (Android 16, `bp4a` branch)

| Build | Partitions | Size | Download |
|---|---|---|---|
| GMS (real Google apps) | dynamic | 2.74 GB | [GoFile](https://gofile.io/d/hUkXpHMH) |
| Vanilla | non-dynamic | 1.43 GB | [GoFile](https://gofile.io/d/A50IV3sY) |

The first upload of the GMS build was missing `install/bin/flash_super_dummy.sh`; this link is the corrected zip (old sha256 `09a4a0bc...cf02f`, do not use it). Both are signed with the public AOSP test keys (StatiX release keys are not public), both include the Aperture camera app, and both use **erofs**. The GMS build was packaged by hand because the disk was full; its checks are the same: `unzip -t` passed and the SHA-256 below is recorded.

### DerpFest 16.2 (Android 16, `16.2` branch)

| Build | Partitions | Size | Download |
|---|---|---|---|
| GMS (real Google apps) | dynamic | 3.04 GB | [GoFile](https://gofile.io/d/WnHbxT7y) |
| Vanilla (no Google apps) | non-dynamic (system + vendor) | 2.07 GB | [GoFile](https://gofile.io/d/FYmcHJwz) |

Both zips are signed with the public AOSP test keys, includes the Aperture camera app, and was checked with `unzip -t` and its partition layout. The vanilla build has only system and vendor images (no dynamic partitions) and no Google apps. The vanilla zip was also packaged by hand because the disk filled up, and both builds had unzip -t pass and the SHA-256 recorded. Neither has been flashed or booted by me. DerpFest's own repos are newer than parts of its framework, so two Lineage modules (`CellBroadcastService`, `ContactsProvider`) were pinned to versions that compile against it.

### YAAP sixteen (Android 16, `sixteen` branch)

| Build | Partitions | Size | Download |
|---|---|---|---|
| GMS (real Google apps) | dynamic | 2.32 GB | [GoFile](https://gofile.io/d/63YSst8n) |
| Vanilla (microG, no Google apps) | non-dynamic (system + vendor) | 1.84 GB | [GoFile](https://gofile.io/d/4nBHJxpR) |

YAAP's own default build ships microG instead of Google's apps, so this is its vanilla build, not a build with nothing in place of Google services. The zip is signed with the public AOSP test keys, includes the Aperture camera app, and was checked with `unzip -t` and its partition layout (system and vendor only). It has not been flashed or booted by me. YAAP does not ship Lineage's battery health service, so the Lineage health HAL and its policy were added from LineageOS 23.0, along with the touch interface the Xiaomi hardware code needs.

### RisingOS (Android 16, `sixteen-qpr2` branch)

| Build | Partitions | Size | Download |
|---|---|---|---|
| GMS (real Google apps) | dynamic | 3.25 GB | [GoFile](https://gofile.io/d/bwlowjYo) |
| Vanilla (no Google apps) | non-dynamic (system + vendor) | 1.91 GB | [GoFile](https://gofile.io/d/OM2EuuYJ) |

Both zips were checked with `unzip -t`, and the build properties inside them were read back: `ro.rising.maintainer=TXO R`, `ro.rising.build.display_type=POX PROJECT BUILD`, and the package type is `GAPPS` for the GMS build and `VANILLA` for the other. The GMS zip has the Play Store and Google Play services in the product partition and a dynamic-partition layout; the vanilla zip has no Play Store. Both include the Aperture camera app and are signed with the public AOSP test keys. Neither has been flashed or booted by me.

RisingOS turns Google apps on by default, so the vanilla build sets `WITH_GMS=false`. Its build-property script also writes an empty maintainer, so a small patch sets it. Both zips were packaged by hand because the disk filled during the last step. RisingOS also has Android 17 branches (`seventeen`, `seventeen-qpr2`); these builds use the Android 16 branch.

### SHA-256

Compare with `sha256sum <file>`. The files on GoFile have longer names; only the hash matters.

```text
f47ce52dbc672746a03a978d8352fce27ea36e924cce70f2906313068eaf910a  vanilla, non-dynamic
16700b067524004eedf2e6f4ad40c236a4f5999aa3b29b418e19cd7ed6f0760e  GMS, non-dynamic
37966c2a9f114b0b9d9b10b93ccec91ff2e164a26322c0512aa3be39eed05d31  vanilla, dynamic
ba3abdb1a012d6c3bc56432284fd23fff18a1e614c39eab26da658ca8c2fdfd0  GMS, dynamic
77e5f9f49767726e8119cd392476b1018a28df06ceb8d061ce40946d4948da3a  GMS + Aperture, dynamic
e745049e7e81179a05b9a83bfc14f19b2c090dca803353a6a8d9f0e228110ee8  vanilla, ext4, non-dynamic
83ddb578a86c869987a6c1b571fec91b488d8a0bfbb3695c15a8159d46f48640  VoltageOS GMS, dynamic
c7770ba1b4d2e0823215c5e60f41f15eede140350ed593b39543e1a0640f36b6  VoltageOS vanilla flags, non-dynamic
6be99530495dd2e652d811a8e16adaa7d807daadc7b6ee736fa3aa740ac96615  StatiXOS GMS, dynamic
688b133e441f2bc2b778e26e21f3cf5efaa00e61236a23e2403577d3956323b5  StatiXOS vanilla, non-dynamic
102d2474c28f6e9a59a0043531f2997e3a54a3b0fd8d7c2260d5b14ffbcbf215  DerpFest GMS, dynamic
1d79f06168020532334f71769f2caf46228d50e51ab749edd2b9b5b7a87b4f82  DerpFest vanilla, non-dynamic
6e4485da7adb3464968e5128629befc0fc480f2a8002038a3a11e74980ae23b2  YAAP vanilla (microG), non-dynamic
b3dba8344df9c84bd5e7f85aeb0c24f6bbd4753236bacf98661a05aa0bbac405  YAAP GMS, dynamic
c62c2770eb3d519ae67291b706f6ce7e6515f97da65ca63cff6f3a5339adbdcd  RisingOS vanilla, non-dynamic
3d521117846b18d5908c9f0060d1e14e14e1acc27bba9088a1555a30379540da  RisingOS GMS, dynamic
```

Recovery ([OrangeFox](https://orangefox.download)) and the [POX kernel](https://github.com/pitpitpo/pox-kernel-begonia) will be bundled with each ROM once its builds finish.

## What is coming

Newest Android 16 branch of each ROM. Every ROM gets a vanilla and a GMS build.

| ROM | Branch | Builds | Android 17 |
|---|---|---|---|
| BlissRoms | `waterlily-qpr2` | vanilla non-dynamic, GMS dynamic | yes |
| DerpFest | `16.2` | done (vanilla non-dynamic and GMS dynamic are out) | yes |
| YAAP | `sixteen` | both builds out | yes |
| RisingOS | `sixteen-qpr2` | both builds out | yes |
| Clover | `16-qpr2` | vanilla non-dynamic, GMS dynamic | yes |
| Infinity X | `16` | vanilla non-dynamic, GMS dynamic | yes |
| /e/OS | `v4.6-a16` | dynamic (microG) | not checked |
| LightningOS | none found | blocked: no public manifest | unknown |

Android 17 builds are a later pass. They are built one after another, so this list is the order.

## POX OS

POX OS is my own universal Android ROM, developed in the `pox-os` organisation (Android 17 QPR2). One GSI boots on Treble devices, and compatibility layers written next to each device tree add support for a phone family. This phone will be one such layer, written later.

**Status: planned.** Nothing is built, flashed or booted.
