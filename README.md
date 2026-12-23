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

### SHA-256

Compare with `sha256sum <file>`. The files on GoFile have longer names; only the hash matters.

```text
f47ce52dbc672746a03a978d8352fce27ea36e924cce70f2906313068eaf910a  vanilla, non-dynamic
16700b067524004eedf2e6f4ad40c236a4f5999aa3b29b418e19cd7ed6f0760e  GMS, non-dynamic
37966c2a9f114b0b9d9b10b93ccec91ff2e164a26322c0512aa3be39eed05d31  vanilla, dynamic
ba3abdb1a012d6c3bc56432284fd23fff18a1e614c39eab26da658ca8c2fdfd0  GMS, dynamic
77e5f9f49767726e8119cd392476b1018a28df06ceb8d061ce40946d4948da3a  GMS + Aperture, dynamic
e745049e7e81179a05b9a83bfc14f19b2c090dca803353a6a8d9f0e228110ee8  vanilla, ext4, non-dynamic
```

Recovery ([OrangeFox](https://orangefox.download)) and the [POX kernel](https://github.com/pitpitpo/pox-kernel-begonia) will be bundled with each ROM once its builds finish.

## What is coming

Newest Android 16 branch of each ROM. Every ROM gets a vanilla and a GMS build.

| ROM | Branch | Builds | Android 17 |
|---|---|---|---|
| BlissRoms | `waterlily-qpr2` | vanilla non-dynamic, GMS dynamic | yes |
| VoltageOS | `16.2` | vanilla non-dynamic, GMS dynamic | yes |
| StatiXOS | `bp4a` | vanilla non-dynamic, GMS dynamic | none seen |
| DerpFest | `16.2` | vanilla non-dynamic, GMS dynamic | yes |
| YAAP | `sixteen` | vanilla non-dynamic, GMS dynamic | yes |
| RisingOS | `sixteen-qpr2` | vanilla non-dynamic, GMS dynamic | yes |
| Clover | `16-qpr2` | vanilla non-dynamic, GMS dynamic | yes |
| Infinity X | `16` | vanilla non-dynamic, GMS dynamic | yes |
| /e/OS | `v4.6-a16` | dynamic (microG) | not checked |
| LightningOS | none found | blocked: no public manifest | unknown |

Android 17 builds are a later pass. They are built one after another, so this list is the order.

## POX OS

POX OS is my own universal Android ROM, developed in the `pox-os` organisation (Android 17 QPR2). One GSI boots on Treble devices, and compatibility layers written next to each device tree add support for a phone family. This phone will be one such layer, written later.

**Status: planned.** Nothing is built, flashed or booted.
