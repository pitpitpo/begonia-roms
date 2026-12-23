<h1 align="center">📱 Redmi Note 8 Pro (begonia) ROM builds</h1>

<p align="center">
Maintainer <b>TXO R</b> · Build type <b>POX PROJECT BUILD</b> · Device trees and kernel by <b>WuXing90</b>
</p>

---

## ⚠️ Not flashed yet

**None of these ZIPs has been flashed or booted by me.** A ROM is listed only after its ZIP passed `unzip -t` and its SHA-256 was recorded. The one ROM that booted earlier did so only after a kernel swap, so flash with a full backup and expect to need the bundled kernel and recovery.

## What "dynamic" means

| Term | Meaning |
|---|---|
| **Dynamic** | Uses dynamic partitions |
| **Non-dynamic** | Plain system/vendor partitions |
| **Vanilla** | No Google apps |
| **GMS** | With Google apps |

Every ROM gets a vanilla and a GMS build (except /e/OS, which ships microG).

## 📥 Downloads

### Lunaris AOSP 16.2 (Android 16)

| Build | Partitions | Size | Status | SHA-256 | Link |
|---|---|---|---|---|---|
| Vanilla | non-dynamic | 1.94 GB | ✅ ZIP verified · ❓ not flashed | `f47ce52dbc672746a03a978d8352fce27ea36e924cce70f2906313068eaf910a` | https://gofile.io/d/0bYJdBMT |
| GMS | non-dynamic | 2.80 GB | ✅ ZIP verified · ❓ not flashed | `16700b067524004eedf2e6f4ad40c236a4f5999aa3b29b418e19cd7ed6f0760e` | https://gofile.io/d/Lrfn6CHD |
| Vanilla | dynamic | 1.94 GB | ✅ ZIP verified · ❓ not flashed | `37966c2a9f114b0b9d9b10b93ccec91ff2e164a26322c0512aa3be39eed05d31` | https://gofile.io/d/erWnyZDa |
| GMS | dynamic | 2.79 GB | ✅ ZIP verified · ❓ not flashed | `ba3abdb1a012d6c3bc56432284fd23fff18a1e614c39eab26da658ca8c2fdfd0` | https://gofile.io/d/9AzAj7Xs (no Aperture; a rebuild with Aperture is in progress) |

**Recovery and kernel:** OrangeFox and the POX kernel are bundled per ROM once its builds finish.
Kernel source: https://github.com/pitpitpo/pox-kernel-begonia

## ✅ Verify

```bash
sha256sum <file>.zip   # must match the table above
```

Build recipes: the `cba` build kit (not published here).

## 🗂️ Queue (newest Android 16 branch of each ROM)

| ROM | Branch | Builds | Android 17 branch | Status |
|---|---|---|---|---|
| Lunaris | 16.2 | dynamic GMS (rebuild) | none found | 🔨 in progress |
| BlissRoms | waterlily-qpr2 | vanilla non-dynamic, GMS dynamic | yes (xylobium) | ⏳ queued |
| VoltageOS | 16.2 | vanilla non-dynamic, GMS dynamic | yes | ⏳ queued |
| StatiXOS | bp4a | vanilla non-dynamic, GMS dynamic | none seen | ⏳ queued |
| DerpFest | 16.2 | vanilla non-dynamic, GMS dynamic | yes | ⏳ queued |
| YAAP | sixteen | vanilla non-dynamic, GMS dynamic | yes | ⏳ queued |
| RisingOS | sixteen-qpr2 | vanilla non-dynamic, GMS dynamic | yes | ⏳ queued |
| Clover | 16-qpr2 | vanilla non-dynamic, GMS dynamic | yes | ⏳ queued |
| Infinity X | 16 | vanilla non-dynamic, GMS dynamic | yes | ⏳ queued |
| /e/OS | v4.6-a16 | dynamic (microG) | not checked | ⏳ queued |
| LightningOS | no public manifest found | blocked | unknown | 🚫 blocked |
| **POX OS** | own ROM, Android 17 QPR2 (`pox-17.0`) | not buildable for begonia yet | n/a | 📝 planned |

Android 17 builds are a later pass.

## 🦊 POX OS (planned)

POX OS is my own ROM, developed in the `pox-os` GitHub organisation. It is based on Android 17 QPR2 (AOSP `android-17.0.0_r2`, branch `pox-17.0`). Maintainer **TXO R**, build type **POX PROJECT BUILD**.

**Status: planned.** There is no begonia device tree for it yet, and Android 17 on this phone is unproven. Nothing is built, flashed or booted. Releases will bundle the ROM ZIP, OrangeFox recovery and the [POX kernel](https://github.com/pitpitpo/pox-kernel-begonia).
