# Redmi Note 8 Pro (begonia) ROM builds

Maintainer: TXO R. Build type: POX PROJECT BUILD. Device trees and kernel: WuXing90.

**Status: none of these ZIPs has been flashed or booted by me.** Each one is listed only after its ZIP passed `unzip -t` and its SHA-256 was recorded. The one ROM that booted earlier did so only after a kernel swap, so flash with a backup and expect to need the bundled kernel and recovery.

"Dynamic" builds use dynamic partitions; "non-dynamic" ones use plain system/vendor partitions. Every ROM gets a vanilla and a GMS build (except /e/OS, which ships microG).

## Downloads

### Lunaris AOSP 16.2 (Android 16)

| Build | Partitions | Size | SHA-256 | Link |
|---|---|---|---|---|
| Vanilla | non-dynamic | 1.94 GB | `f47ce52dbc672746a03a978d8352fce27ea36e924cce70f2906313068eaf910a` | https://gofile.io/d/0bYJdBMT |
| GMS | non-dynamic | 2.80 GB | `16700b067524004eedf2e6f4ad40c236a4f5999aa3b29b418e19cd7ed6f0760e` | https://gofile.io/d/Lrfn6CHD |
| Vanilla | dynamic | 1.94 GB | `37966c2a9f114b0b9d9b10b93ccec91ff2e164a26322c0512aa3be39eed05d31` | https://gofile.io/d/erWnyZDa |
| GMS | dynamic | 2.79 GB | `ba3abdb1a012d6c3bc56432284fd23fff18a1e614c39eab26da658ca8c2fdfd0` | https://gofile.io/d/9AzAj7Xs (no Aperture; a rebuild with Aperture is in progress) |

Recovery (OrangeFox) and the POX kernel are bundled per ROM once its builds finish. Kernel source: https://github.com/pitpitpo/pox-kernel-begonia

## Queue (newest Android 16 branch of each ROM)

| ROM | Branch | Builds | Android 17 branch |
|---|---|---|---|
| Lunaris | 16.2 | dynamic GMS (rebuild) | none found |
| BlissRoms | waterlily-qpr2 | vanilla non-dynamic, GMS dynamic | yes (xylobium) |
| VoltageOS | 16.2 | vanilla non-dynamic, GMS dynamic | yes |
| StatiXOS | bp4a | vanilla non-dynamic, GMS dynamic | none seen |
| DerpFest | 16.2 | vanilla non-dynamic, GMS dynamic | yes |
| YAAP | sixteen | vanilla non-dynamic, GMS dynamic | yes |
| RisingOS | sixteen-qpr2 | vanilla non-dynamic, GMS dynamic | yes |
| Clover | 16-qpr2 | vanilla non-dynamic, GMS dynamic | yes |
| Infinity X | 16 | vanilla non-dynamic, GMS dynamic | yes |
| /e/OS | v4.6-a16 | dynamic (microG) | not checked |
| LightningOS | no public manifest found | blocked | unknown |

Android 17 builds are a later pass.

## Verify

`sha256sum <file>.zip` must match the table. Build recipes: the `cba` build kit (not published here).
