# PROJECT FAJR - Technical Feasibility Report

**Target:** Xiaomi Redmi Note 10 Pro (`sweet`, Qualcomm SM7150 / Snapdragon 732G)
**Document date:** 2026-12-30
**Status:** Draft for review - first assignment of the project brief
**Scope:** Desk research only. No firmware code has been written, no image has been built,
and nothing has been flashed or tested on Project Fajr hardware.

This report answers the questions required by section 8 of `Project_Fajr.txt.txt`:
boot architecture, SM7150 UEFI compatibility, reusable open-source projects, available
documentation, obstacles, a realistic incremental roadmap, and the required build
environment. Where a statement comes from a third-party project and has not been verified
by us, it is marked as **reported** or **unverified**.

---

## 0. Executive summary

1. **The project is technically feasible.** UEFI environments already exist for SM7150
   devices, including a Project Aloha/Project Mu target for `xiaomi-surya` (POCO X3, same
   SoC family) and an archived `edk2-sm7150` port [S3][S7]. A sweet-specific tree also
   exists in public repositories and its README claims it boots Windows 11 ARM64 on
   `sweet` (storage, framebuffer, buttons and ACPI working; touch disabled) [S9]. These
   claims are **reported by their authors and not independently verified by Project Fajr**.
2. **The integration point is the `boot` partition, not the bootloader.** Qualcomm's
   stock boot chain (PBL -> XBL -> ABL) stays untouched. The UEFI firmware is packaged as
   an Android boot image (gzip-compressed UEFI firmware volume with an appended DTB as the
   "kernel", empty ramdisk) and flashed to `boot`, exactly as the prior-art SM7150 ports
   do [S3][S7][S9]. This fits the brief's rule that only `boot` and `userdata` may be
   flashed.
3. **Recommended base architecture:** Project Aloha `mu_aloha_platforms` (BSD-2-Clause)
   with its SM7150 package and build configuration, adding a new `sweet` device target
   modelled on `xiaomi-surya` [S3]. This gives a maintained Project Mu UEFI environment
   with UFS, buttons, USB, PMIC/RPM and a simple framebuffer already integrated, while
   keeping all of Project Fajr's own work (device package, docs, tooling, logo/splash)
   separate and clearly attributed.
4. **Do not copy from the sweet-specific prior art.** The public `sm7150-sweet` trees
   have **no license file** [S9][S16]. They are valuable as hardware notes and as
   evidence of what has been attempted, but code should not be copied without the
   authors' permission.
5. **The main risks are not the CPU or UEFI core** (AArch64 EDK2 is mature). They are:
   (a) verified boot / `vbmeta` handling under the brief's flashing restrictions,
   (b) device-specific undocumented hardware (display, memory map, PMIC rails),
   (c) dependence on prebuilt Qualcomm-derived drivers with unclear licensing,
   (d) touchscreen and power management, and (e) the long path to usable Windows on ARM
   (no GPU acceleration, incomplete drivers).
6. **Project baseline (confirmed by the project owner, 2026-12-30).** The repository is
   `https://github.com/samsungs8plususer/project-fajr` (branch `main`, public, only an
   initial `README.md`). The active target is `sweet`; `sweetin` is a future target. The
   unit's bootloader is **unlocked**, no Android is currently installed (last running
   Android was 15/16), and the device's own `boot` partition cannot be dumped. A reference
   restore image was therefore downloaded from LineageOS (23.2 / Android 16 nightly
   2026-12-24) and verified; it is kept outside the repository (section 2.4) [S17].
7. **Immediate next step is not code.** It is for the project owner to review this report
   and approve the base architecture (Option A, section 7), then set up the Linux build
   environment and the first `sweet` device package.

---

## 1. Target hardware

| Item | Detail | Status / source |
|---|---|---|
| Device | Xiaomi Redmi Note 10 Pro / Pro Max; codenames `sweet` (active target) and `sweetin` (India variant, future target) | Reported by LineageOS device tree [S1]; target scope confirmed by owner |
| SoC | Qualcomm SM7150, Snapdragon 732G | Project brief; LineageOS README [S1] |
| CPU | 2x Kryo 470 Gold @ 2.3 GHz + 6x Kryo 470 Silver @ 1.8 GHz (publicly documented as Cortex-A76 + Cortex-A55), AArch64 | Frequencies from LineageOS README [S1]; core names from public SoC specifications |
| GPU | Qualcomm Adreno 618 | Brief; LineageOS README [S1] |
| RAM / storage | 6 or 8 GB RAM; 64 or 128 GB UFS 2.2 | LineageOS README [S1] |
| Display | 1080 x 2400 AMOLED, 6.67 in, 120 Hz | Resolution from LineageOS README [S1]; 120 Hz is public product specification, verify on unit |
| Display panels | At least two FHD DSC video-mode DSI panel calibration profiles (`xiaomi_k6_38_0c_0a_...` and `xiaomi_k6_38_0e_0b_...`) | LineageOS `device.mk` [S1] |
| Battery | 5020 mAh, non-removable | LineageOS README [S1] |
| Shipped OS | Android 11 (API 30) | LineageOS `device.mk` [S1] |
| Touch controller | Goodix GT9896 / GDGT9889 at I2C address 0x5D on I2C7 (GENI SE1 @ 0xA84000); SDA/SCL GPIO6/7, INT GPIO9, RESET GPIO8, VDDIO GPIO90, AVDD = PMIC LDO11_C 3.3 V | **Reported** by sweet prior art [S9]; not verified by Project Fajr |

**Project Fajr unit baseline (confirmed by the project owner, 2026-12-30):**

| Item | Value |
|---|---|
| Target scope | `sweet` only for now; `sweetin` support is planned for the future |
| Bootloader | Unlocked |
| Installed OS | None at the moment; the last installed Android version was 15/16 |
| Dumping the unit's `boot` partition | Not possible / not done. The owner instructed us to use the LineageOS release instead (see section 2.4) |
| Exact RAM/storage SKU and panel/touch revision | Still unconfirmed; must be determined from the unit before display/touch work |

**Variant warning:** `sweet` covers several regional SKUs and at least two display panel
profiles. Touch and panel binding must be checked on the actual Project Fajr unit before
display or touch work. Do not assume a single hardware configuration for all units.

---

## 2. Redmi Note 10 Pro boot architecture

### 2.1 Stock boot chain (Qualcomm)

```
Power on
  |
  v
PBL (Boot ROM, immutable)
  |
  v
XBL (eXtensible Boot Loader; signed; uses xbl / xbl_config partitions)
  |
  v
ABL (Application Boot Loader; Qualcomm's UEFI-derived bootloader; fastboot, AVB, boot image loading)
  |
  v
boot partition (stock: Linux kernel + DTB/ramdisk; custom: our UEFI firmware image)
  |
  v
Linux kernel (Android)  OR  UEFI firmware (Project Fajr)
```

- `xbl`, `xbl_config` and `abl` are part of the signed bootloader chain. Project Fajr
  never writes to them. The brief forbids flashing anything on the bootloader.
- ABL is derived from UEFI/EDK2, but it is Qualcomm's proprietary, signed component and is
  not replaced or modified by this project. We treat it as a fixed loader that hands
  execution to whatever valid Android boot image sits in `boot`.

### 2.2 Partition layout (from LineageOS device configuration)

LineageOS tree configurations are a public reference for the device layout (they are
not a stock firmware dump; exact stock values should still be confirmed on the unit) [S1][S2]:

| Partition / property | Value in LineageOS config |
|---|---|
| A/B slots | **Disabled** (`AB_OTA_UPDATER := false`). Single `boot`, `recovery`, `dtbo` partitions. |
| Dynamic partitions | Yes: `super` holds `odm`, `product`, `system`, `system_ext`, `vendor`; group `qti_dynamic_partitions`; metadata partition used. |
| `boot` size | 128 MiB (134,217,728 bytes) |
| `recovery` size | 128 MiB (134,217,728 bytes) |
| `dtbo` size | 32 MiB (33,554,432 bytes) |
| `cache` size | 384 MiB (402,653,184 bytes) |
| `super` size | 8.5 GiB (9,126,805,504 bytes); dynamic partition allocation 9,122,611,200 bytes |
| `userdata` | Remaining UFS capacity; filesystem for experiments (planned FAT32 ESP at first) |
| Kernel base / page size | `0x00000000` / 4096 bytes; LineageOS uses `Image.gz` and Android boot header v2. The inspected LineageOS `boot.img` (2026-12-24) has a 18,348,451-byte kernel, 1,570,565-byte ramdisk, 346,902-byte `recovery_dtbo` and no main DTB in the boot header (`dtb_size = 0`) [S17] |
| Verified boot | AVB enabled in LineageOS config (`BOARD_AVB_ENABLE := true`) |

The device is **non-A/B**, so there is exactly one `boot` partition. Flashing Project
Fajr to `boot` replaces the Android boot image until a known-good boot image (the
LineageOS 23.2 restore image, section 2.4) is flashed back.

### 2.3 How a custom UEFI firmware is loaded

The proven approach in the SM7150 / Qualcomm UEFI community (Renegade, Project Aloha,
sweet prior art) is:

1. Build the UEFI firmware volume (`*_UEFI.fd`, AArch64).
2. Package it as an Android boot image:
   - "kernel" = gzip-compressed UEFI firmware volume with the device DTB (or a boot DTB)
     appended,
   - "ramdisk" = empty (some builds include `simple-init` as a UEFI userland; not required
     for a minimal Project Fajr bring-up),
   - header as configured by the platform build (`bootimg.cfg` / `build_cfg/sm7150.json`).
3. Flash that image to the `boot` partition (`fastboot flash boot <image>`).
4. On boot, PBL -> XBL -> ABL runs unchanged; ABL loads the `boot` image and transfers
   control to the UEFI firmware instead of the Linux kernel. The UEFI firmware then
   offers its own Boot Manager, Shell, ACPI/DTB handoff and OS loaders.

Evidence:

- Project Aloha `build_cfg/sm7150.json` declares SM7150 bootshim values `UEFI_BASE =
  0x9FC00000`, `UEFI_SIZE = 0x00300000`, and Android boot image defaults (header version 0,
  compressed kernel, empty ramdisk, page size 4096) [S3].
- `qaz6750/edk2-sm7150` builds `SM7150_UEFI.fd`, gzips it, appends the device DTB, and
  creates an Android boot image with `abootimg` [S7].
- sweet prior art `sweetbuild.sh` does the same on the F11 sweet platform: rebuild DSDT,
  build `F11_UEFI.fd`, gzip it, append `sweet.dtb`, create `sweet_uefi.img` with
  `abootimg` [S9].

**What is not yet verified by Project Fajr:** whether the exact ABL version on our unit
accepts the same boot image format, whether unsigned/modified boot images need any
verified-boot change, and what memory-map/DTB conventions our chosen base expects. These
are Phase 1 verification items.

### 2.4 Safety and reversibility consequences

- **Prerequisite:** unlocked bootloader. Unlocking wipes user data and may have warranty
  consequences; it is the device owner's decision.
- **Restore image before anything:** the Project Fajr unit cannot dump its own `boot`
  partition, so on the owner's instruction a reference restore image was obtained from
  the LineageOS download portal: LineageOS **23.2** (Android 16, SDK 36), nightly
  **2026-12-24**, `sweet`, `boot.img` [S17].
  - Download URL: `https://mirrorbits.lineageos.org/full/sweet/20261224/boot.img`
  - Size: 134,217,728 bytes (128 MiB, matching the `boot` partition size)
  - SHA-256: `168576c44b63b60adef3626ff9991f283b8b68aa3400aab1e545f5369d95e993`
    (verified after download and equal to the LineageOS API value)
  - Stored outside the repository at
    `C:\Users\Admin\tech projectz\project-fajr-backups\lineage-23.2-20261224-sweet\boot.img`,
    together with the LineageOS API metadata JSON.
  - **Caveat:** this is a LineageOS boot image, **not** a dump of the unit's previous
    boot partition or of Xiaomi's factory firmware. Flashing it restores a known-good
    boot path for LineageOS 23.2 on `sweet`; it does not restore any earlier ROM or
    stock MIUI/HyperOS. Android boot header v2, page size 4096, `kernel_addr = 0x8000`,
    `ramdisk_addr = 0x1000000`, `tags_addr = 0x100`.
  - Restore command (only when a restore is actually needed):
    `fastboot flash boot "<path>\boot.img"`.
- **Recovery stays untouched.** With UEFI in `boot`, the existing recovery partition
  remains present, but booting Android normally requires restoring a boot image (the
  LineageOS 23.2 `boot.img` or another suitable image).
- **AVB / `vbmeta` caveat:** LineageOS enables AVB. If the unit refuses to boot an
  unsigned Project Fajr image, the usual community workaround is flashing a `vbmeta` with
  verification disabled. `vbmeta` is **not** on the brief's allowed list, so this would
  require explicit prior approval from the project owner. We will not touch it silently.
- **Prefer reversible testing:** if `fastboot boot <image>` (temporary boot without
  flashing) turns out to work on `sweet`, use it for early tests. This is not assumed to
  work on Xiaomi devices and must be verified first.
- **Worst-case recovery:** Qualcomm EDL (9008) mode may help, but it is not guaranteed to
  be available without authorized tools/accounts. It is a last resort, not a plan.

---

## 3. Snapdragon 732G / SM7150 UEFI compatibility considerations

### 3.1 Architecture and toolchain

- AArch64 EDK2/Project Mu is mature; CPU, GIC and timer support come from standard
  `ArmPkg`/`MdeModulePkg` components [S3][S5].
- Prior art uses either the `GCC5` toolchain with `aarch64-linux-gnu-` (Renegade-style
  trees, Ubuntu 18.04/20.04 in older ports) or `CLANGPDB` with LLVM and
  `aarch64-linux-gnu-` (Project Aloha build instructions) [S3][S7][S9].
- Firmware is an AArch64 firmware volume (FD) built for the SM7150 platform, packaged as
  described in section 2.3. The Aloha SM7150 configuration reserves 3 MiB at
  `0x9FC00000` for the UEFI image; these addresses and sizes are platform settings that
  must be confirmed for `sweet` [S3].

### 3.2 What already exists for SM7150

Project Aloha `mu_aloha_platforms` has an `sm7150` build configuration
(`build_cfg/sm7150.json`, platform `Sm7150`, package `MooreaPkg`) with these device targets
in its README [S3]:

| Target | Device | Notes |
|---|---|---|
| `qcom-qrd7150` | Qualcomm QRD 7150 reference design | Closest to a generic SM7150 board |
| `xiaomi-surya` | Xiaomi POCO X3 (SM7150 family) | Closest Xiaomi device; useful template for `sweet` device package |
| `eebbk-h130` | EEBBK S6 | Another SM7150 device in the same package |

The `xiaomi-surya` device directory contains the kind of files a new `sweet` target needs:
ACPI DSDT, APRIORI/DXE include files, `Defines.dsc.inc`, `PcdsFixedAtBuild.dsc.inc`,
Android and Linux DTBs, `PlatformConfigurationMapLib`, `PlatformMemoryMapLib`, and
patched driver binaries (for example a patched `ClockDxe`, `DALSYSDxe`, `DisplayDxe`) [S3].
The presence of patched device binaries shows that generic SM7150 drivers sometimes need
device-specific patching, so a `sweet` target cannot simply reuse `surya` files unchanged.

The Renegade-lineage fork `hiratazx-playground/edk2-msm-sm7150-davinci` also contains a
`Silicon/Qualcomm/sm7150` tree and Xiaomi `davinci` and `surya` platform definitions with
SM7150 ACPI tables and DTB blobs [S8]. It is a useful second reference for SM7150
register/memory data.

### 3.3 Hardware blocks and status

The table below summarizes what the brief asks us to investigate. "Prior art" means
reported by other projects, not tested by Project Fajr.

| Block | What is known | Impact / approach |
|---|---|---|
| CPU, GIC, timers | Standard Arm components | Low risk; reused from EDK2/Project Mu |
| Memory map | Device-specific; Aloha's SM7150 build config uses `0x9FC00000` + 3 MiB for the UEFI image; `PlatformMemoryMapLib` / configuration map are per-device | Verify against sweet DTB/stock firmware; wrong map means crash or corruption |
| Watchdog | sweet prior art states the APSS watchdog (around `0x17C10000`, enable at `+0x08`) is armed by XBL and resets the device in about 3 seconds unless disabled early; their build adds an early `WdtKillerDxe` and notes sweet has no `QcomWDogDxe` servicing it | **Must be handled in the earliest DXE/APRIORI stage**; one of the first things to verify on hardware |
| Display / framebuffer | Prior art uses `SimpleFbDxe` (from Lumia950XLPkg lineage): a single mode built from fixed PCDs (`PcdMipiFrameBufferAddress`, width, height), 32-bpp `PixelBlueGreenRedReserved8BitPerColor`, with debug output sent to the framebuffer. No GPU acceleration; software rendering only [S7][S9] | Measure actual framebuffer base, width, height, stride and orientation on sweet before relying on it. The driver does not document full DSI/panel re-initialization. Panel variants (`k6_38_0c_0a`, `k6_38_0e_0b`) and DSC may matter for anything beyond the bootloader-provided framebuffer |
| Storage | Prior art reports UFS works on sweet in Windows; Aloha lists UFS support for SM7150 targets | Needed for ESP, boot files and logs; reuse UFS DXE driver, verify GPT and `userdata` access |
| Side buttons | Aloha lists side-band buttons via TLMM GPIO and PMIC GPIO; sweet prior art uses `ButtonsDxe` binaries | Primary interactive input for UEFI menu/shell; verify key mapping on sweet |
| Touchscreen | Goodix GT9896 / GDGT9889, I2C7 (GENI SE1 @ `0xA84000`), address 0x5D, GPIO6/7 SDA/SCL, INT GPIO9, RESET GPIO8, VDDIO GPIO90, AVDD PMIC LDO11_C 3.3 V via RPMh [S9] | Prior art reports the touch bus and touch power as unresolved (I2C transaction/IRQ problems, AVDD not successfully enabled). Touch is **not** on the critical path for a basic UEFI environment. Expect substantial effort |
| USB | Prior art reports USB device mode (fastboot) works while host mode lacks VBUS because PMIC SMB5 charger logic is not driven [S9] | Device mode may be useful for maintenance; host mode is not needed for initial bring-up |
| Power / PMIC / battery | Prior art reports partial PMIC support, intermittent Windows power errors, and several failed approaches to enable a single PMIC LDO from UEFI (raw SPMI, RpmhDxe, ACPI qcpep votes) [S9] | Basic boot may work without full battery management, but reliability and charging need dedicated work |
| Wi-Fi / Bluetooth / modem / camera / GPS / sensors / audio | Prior art lists these as not brought up on sweet [S9] | Out of scope for the UEFI foundation; document as unsupported |
| ACPI / DSDT | Needed for Windows; prior art includes a sweet DSDT and warns that enabling touch caused `CLOCK_WATCHDOG_TIMEOUT` on Windows [S9] | Linux can boot from DTB/EFI stub without a full Windows DSDT; Windows support later needs a validated DSDT and drivers |
| Secure Boot / firmware update | Not addressed by prior art in scope; Project Mu supports secure boot features | Not in the initial scope; requires an explicit decision and key management |

### 3.4 Driver provenance and independence

Most Qualcomm EDK2 work depends on drivers that are not written from scratch in the
community: `edk2-msm` and Aloha ship prebuilt EFI binaries (DAL, clock, PMIC, UFS, USB,
buttons, touch-related I2C, and so on) extracted from vendor firmware or built from
vendor-derived sources [S3][S5][S6][S8]. The `edk2-msm-binary` and
`dopaemon/edk2-msm-binary` repositories have **no license file** [S6][S16]. The sweet
prior art explicitly disables all Qualcomm binaries in one experiment and notes that
some binary drivers (for example `DALSys`) crash in their setup [S9].

Consequences for Project Fajr:

- Reusing Aloha's SM7150 port means depending on those binaries for UFS, PMIC, clock,
  buttons and display, unless we write replacements. Their redistribution terms must be
  checked before Project Fajr publishes any image containing them.
- A fully clean-room UEFI (only EDK2 BSD code plus Project Fajr-written drivers) is
  possible in principle but would be a multi-month effort, starting with display, storage,
  GPIO/buttons and power.
- Practical stance for the feasibility phase: use the open-source platform code and
  documented binary components for bring-up, keep them clearly isolated and credited,
  never claim they are original Project Fajr work, and record their origin in the README.

---

## 4. Existing open-source projects and reusable components

Metadata (licenses, stars, last push) was checked through the GitHub API on 2026-12-30
[S16]. "No license detected" means GitHub found no recognized license file; it does not
automatically mean the code is unlicensed, but Project Fajr must treat it as
"all rights reserved" until the author states otherwise.

| Project | License (as detected) | What it provides | Relevance to Project Fajr |
|---|---|---|---|
| [TianoCore EDK II](https://github.com/tianocore/edk2) | BSD-2-Clause-Patent [S12] | UEFI/PI core, BaseTools, ArmPkg, MdeModulePkg, network, shell | Foundation of any build |
| [Microsoft Project Mu `mu_basecore`](https://github.com/microsoft/mu_basecore) | Open source; repository license terms apply [S12] | EDK2 distribution with Project Mu additions used for Qualcomm device ports | Underlying core for the Aloha-based option |
| [Project Aloha `mu_aloha_platforms`](https://github.com/Project-Aloha/mu_aloha_platforms) | BSD-2-Clause (repository) [S16]; contains binaries of separate origin | Project Mu UEFI for Qualcomm devices; SM7150 package with `qcom-qrd7150`, `xiaomi-surya`, `eebbk-h130`; documented build flow and boot image generation; framebuffer, UFS, buttons, USB, PMIC/RPM support in its target set | **Primary candidate base.** Add a `sweet` device target modelled on `xiaomi-surya` |
| [WOA-Project `mu_andromeda_platforms`](https://github.com/WOA-Project/mu_andromeda_platforms) | BSD-2-Clause [S16] | Upstream Project Mu platform that Aloha derives from (Surface Duo and related) | Reference for architecture and drivers |
| [Renegade Project `edk2-msm`](https://github.com/edk2-porting/edk2-msm) | BSD-2-Clause except `GPLDrivers` (GPLv2) [S5][S16] | EDK2 UEFI for Qualcomm platforms; boot image packaging; ACPI/DSDT tooling | Alternative base; established community and documentation; SM7150 support exists in forks |
| [`hiratazx-playground/edk2-msm-sm7150-davinci`](https://github.com/hiratazx-playground/edk2-msm-sm7150-davinci) | BSD-2-Clause [S16] | SM7150 port of `edk2-msm`: `Silicon/Qualcomm/sm7150`, `Platform/Xiaomi/sm7150` (davinci, surya), ACPI/DTB blobs | Best reference for SM7150 memory map, ACPI tables, platform DSC/FDF in the Renegade style |
| [`edk2-porting/edk2-sm7150`](https://github.com/edk2-porting/edk2-sm7150) (archived) and [`qaz6750/edk2-sm7150`](https://github.com/qaz6750/edk2-sm7150) | No license detected [S16] | Early SM7150 EDK2 port (simple framebuffer, `SimpleFbDxe`, `abootimg` build) | Reference only; shows the minimal build/packaging path |
| [`Cristiano1103/sm7150-sweet`](https://github.com/Cristiano1103/sm7150-sweet) and [`zeroninevibedslop/sm7150-sweet-uefi`](https://github.com/zeroninevibedslop/sm7150-sweet-uefi) | No license detected [S16] | sweet-specific UEFI (`F11` platform): custom DSDT, `SimpleFbDxe`, `WdtKillerDxe`, keypad, `I2cClockDxe`, base-boot stripping notes, touch saga notes, build workflow. README reports Windows 11 ARM64 boots on sweet | **Prior art / hardware notes only.** Not a code base without permission; claims unverified |
| [`edk2-porting/edk2-msm-binary`](https://github.com/edk2-porting/edk2-msm-binary), [`dopaemon/edk2-msm-binary`](https://github.com/dopaemon/edk2-msm-binary) | No license detected [S16] | Prebuilt Qualcomm-derived UEFI drivers (referenced by `F11/inc/sweet.inc`, Aloha `Binaries`, etc.) | Needed by Aloha/prior-art builds; licensing audit required before redistribution |
| [`BigfootACA/simple-init`](https://github.com/BigfootACA/simple-init) | LGPL-3.0 [S16] | UEFI init/boot menu and userland used by some Qualcomm UEFI builds | Optional. LGPL obligations apply if bundled; a minimal Project Fajr bring-up does not need it |
| [sm7150-mainline](https://github.com/sm7150-mainline) (`linux`, `nightly-builds`) and [`parsaj-dev/sweet-mainline`](https://github.com/parsaj-dev/sweet-mainline) | See repositories [S11] | Out-of-tree mainline Linux for SM7150 / sweet: display link-clock fixes, charging, fuel gauge, audio, cameras, sensors, touch power notes, known gaps | Hardware knowledge for later phases and for Linux EFI-stub boot tests; not UEFI code |
| [LineageOS `android_device_xiaomi_sweet`](https://github.com/LineageOS/android_device_xiaomi_sweet) and [`android_device_xiaomi_sm6150-common`](https://github.com/LineageOS/android_device_xiaomi_sm6150-common) | Apache-2.0 (headers) | Device specs, partition sizes, non-A/B and dynamic partition layout, AVB settings, panel/DSC profiles, kernel build config | Authoritative public device configuration reference |
| [Renegade Wiki](https://wiki.renegade-project.cn/) and [Project Aloha docs](https://aloha.firmware.icu/) | See sites | Installation guides, UEFI concepts, device lists | Background documentation |

**Notes on independence and licensing**

- Project Fajr is independent: it is not a fork of the sweet prior-art repositories and
  will not copy their unlicensed code. Facts (register addresses, GPIO numbers, panel
  names, failure reports) can be used as research findings with attribution.
- If Project Fajr builds on Aloha code, the BSD-2-Clause notice must be preserved in the
  reused files and Project Aloha must be credited. The same applies to BSD-2-Clause
  `edk2-msm` and EDK2 files.
- No license file will be added to the Project Fajr repository without explicit
  authorization from the project owner. This report does not change that.

---

## 5. Available documentation and hardware information

### 5.1 What is available

- **LineageOS device trees** (`android_device_xiaomi_sweet` and `sm6150-common`):
  device specs, partition sizes, dynamic partition layout, `AB_OTA_UPDATER := false`,
  AVB enabled, kernel base/page size, display panel calibration profile names, and the
  kernel source path `kernel/xiaomi/sm6150` [S1][S2].
- **DTB blobs**: the sweet prior art repository contains `7150.dtb` (~2.5 MB) and
  `sweet.dtb` (~0.6 MB) files; Aloha's `xiaomi-surya` device directory includes Android
  and Linux DTBs [S3][S9]. These should be decompiled with `dtc` and compared against the
  LineageOS `dtbo.img` (and any DTB obtained from the unit's `dtbo` or `recovery_dtbo` in
  the LineageOS boot image).
- **SM7150 mainline Linux work** (out-of-tree): `sm7150-mainline/linux` (base described
  by `parsaj-dev/sweet-mainline` as `v7.1_rc3` at the time of its README) and the
  `sweet-mainline` bring-up notes document display link clocks, touch power, charging,
  audio, cameras and known gaps [S11]. Useful for understanding hardware blocks even
  though it is Linux, not UEFI.
- **Prior-art UEFI notes**: `Cristiano1103/sm7150-sweet` `docs/TOUCH-SAGA.md` (touch
  wiring, PMIC LDO11_C, failed RPMh/SPMI/qcpep approaches), `F11/inc/APRIORI.inc` and
  `F11/inc/sweet.inc` (which drivers were included, disabled or commented out, watchdog
  handling), `SimpleFbDxe.c` (fixed-PCD framebuffer model) [S9].
- **Vendor/open kernel sources**: LineageOS and mainline trees provide display, touch,
  PMIC and UFS drivers/board files, which is where register-level details for any
  Project Fajr drivers would come from.

### 5.2 What is missing

- **No public register-level SM7150 technical reference manual** for the blocks we need
  (display, PMIC, RPMh, QUP/I2C, UFS). All low-level knowledge comes from downstream
  kernel sources and prior community reverse engineering.
- **No upstream support**: mainline Linux (torvalds/linux `master`, checked 2026-12-30)
  has no `sm7150` device tree files in `arch/arm64/boot/dts/qcom`; SM7150 mainline
  support lives in community forks [S11]. Upstream EDK2/Project Mu has no SM7150
  platform; all UEFI support is in community projects.
- **The postmarketOS wiki page** for `Xiaomi Redmi Note 10 Pro (xiaomi-sweet)` is known to
  exist but could not be read during this research because of the wiki's bot protection
  [S15]. Its content is unverified here.
- **Stock firmware/tools**: the unit's own `boot` partition could not be dumped and no
  stock MIUI/HyperOS firmware files have been inspected. The LineageOS 23.2 `boot.img`
  (header v2, kernel + ramdisk + `recovery_dtbo`, no main DTB in the boot header) has been
  downloaded and its header inspected, but its kernel/ramdisk/DTB contents have not yet
  been unpacked or compared with the raw partitions on the unit (the unit currently has no
  Android installed). `dtbo.img` and the unit's partition table have not been inspected.
  The bootloader/ABL version on the unit has not been read yet.
- **Our own measurements**: actual framebuffer base/resolution/stride/orientation,
  memory map, key GPIOs, UFS enumeration, and ABL behavior are all still unmeasured.

---

## 6. Potential obstacles and risks

| # | Obstacle | Likelihood / impact | Mitigation |
|---|---|---|---|
| 1 | Verified boot blocks an unsigned UEFI `boot` image, or requires `vbmeta` changes | Medium / High | First test with the least invasive route (`fastboot boot` if supported, or flash `boot` to the verified restore baseline). If `vbmeta` would be needed, stop and ask the project owner; never touch bootloader partitions |
| 2 | Brick or data loss while flashing/testing | Low-Medium / High | Keep the verified LineageOS 23.2 `boot.img` restore image and existing recovery; document restore steps; prefer temporary boot; treat EDL as last resort only. Note the unit's own previous boot partition was never dumped, so only the LineageOS restore baseline is guaranteed |
| 3 | Prebuilt Qualcomm-derived drivers with no clear license | High / Medium | Audit provenance before publishing images; isolate binary blobs in clearly marked directories; rely on open-source platform code where possible; document everything in README credits |
| 4 | Device-specific platform data wrong for sweet (memory map, UEFI load address, DTB, clocks) | Medium / High | Start from the closest `surya` / QRD7150 target, compare with sweet DTB and stock firmware; change one variable at a time; keep debug output on framebuffer |
| 5 | APSS watchdog resets the device before UEFI finishes booting | Medium / Medium | Early watchdog disable/kick as done in prior art; verify register addresses on sweet; test immediately in first on-device run |
| 6 | Display/framebuffer parameters unknown; panel variants and DSC | Medium / Medium | Measure framebuffer address, stride, format and orientation on the real unit; use only a simple test pattern/text first; keep splash isolated |
| 7 | Touchscreen (Goodix GT9896) power/I2C/IRQ issues | High / Medium | Defer; rely on buttons first. Use prior-art wiring notes and mainline Linux touch power fixes as leads |
| 8 | Power/PMIC/battery incomplete (charging, fuel gauge, intermittent power failures) | Medium / High | Basic firmware boot first; later use PMIC/RPMh work from Aloha and mainline knowledge; expect long effort for battery/charging |
| 9 | Windows on ARM64 requires DSDT and Windows drivers; GPU acceleration absent; Wi-Fi/BT/audio/camera not working | High / High (long-term) | Treat Windows as a later milestone. First prove UEFI + Linux EFI stub; document unsupported hardware honestly |
| 10 | Build environment constraints (x86_64 Linux required; large toolchain) | Low / Medium | Use Ubuntu 24.04 via WSL2 or Docker; pin tool versions; document commands |
| 11 | Variants: `sweet` vs `sweetin`, panel profiles, possibly different touch modules | Medium / Medium | Identify the unit early (model number, panel/touch probe from stock, DTB); parameterize the device package rather than hard-coding assumptions |
| 12 | Scope creep toward "complete firmware/OS" | Medium / Medium | Milestone gates with explicit exit criteria; no placeholder drivers that pretend hardware works; stop at each phase for review |
| 13 | Unlicensed prior art copied by accident | Low / High (legal) | Use it only as cited reference; record sources; no copying without permission/license |

---

## 7. Recommended approach and architecture decision

### 7.1 Options considered

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A. Project Aloha / Project Mu SM7150 base, new `sweet` target** (recommended) | Use `mu_aloha_platforms` (BSD-2-Clause) SM7150 package and add a `sweet` device package modelled on `xiaomi-surya` | Maintained Project Mu code; UFS, buttons, USB, PMIC/RPM, framebuffer logic already present for SM7150; documented build and boot-image generation; active upstream (commits in Dec 2026) | Depends on prebuilt binary drivers for some blocks; larger code base; must verify Aloha's `surya` patches and binaries work on sweet; license audit needed for blobs |
| **B. Renegade-lineage `edk2-msm` SM7150 base** | Fork/adapt `edk2-msm` or the davinci SM7150 tree (`Silicon/Qualcomm/sm7150`, `Platform/Xiaomi/sm7150`) | BSD-2-Clause platform code; simpler, familiar Renegade structure; direct SM7150 silicon package exists in the davinci fork | Aloha appears more actively maintained for SM7150; davinci fork is small (low stars, last push Sep 2025); still needs binary drivers; sweet device target must be written |
| **C. Clean-room UEFI with own drivers** | Start from EDK2 + Project Fajr-written SM7150 drivers, no vendor binaries | Maximum independence and licensing clarity | Months of work before even framebuffer/buttons/storage; high risk of stalling; SM7150 undocumented |

### 7.2 Recommendation

**Adopt Option A**: build Project Fajr on Project Aloha's BSD-2-Clause SM7150 platform,
with a **new, clearly separated `sweet` device package** and Project Fajr's own build
wrapper, documentation and test records. Keep the prior-art sweet repo strictly as
reference.

Proposed structure (conceptual, not yet implemented):

```
Project Fajr repository
  docs/                     feasibility report, test log, known issues, hardware notes
  internal/                 (git-ignored) private test assets, never published
  fajr/ or device/xiaomi/sweet/   Project Fajr sweet device package (ACPI, DTBs, maps, PCDs)
  scripts/                  build/flash helper scripts with safety checks and backups
  README.md                 project overview, safety rules, build instructions, credits
  (upstream EDK2 / Project Mu / Aloha base as submodule or vendored tree, credited)
```

Boot flow after integration:

```
ABL -> boot partition: [Project Fajr UEFI FD + sweet DTB] -> UEFI DXE/BDS
                                                              |-> temporary test screen
                                                              |-> UEFI Shell / menu
                                                              |-> EFI System Partition on userdata (FAT32)
                                                                    |-> Linux EFI stub (later test)
                                                                    |-> Windows bootmgfw (long-term)
```

### 7.3 Design rules derived from the brief

- The splash/logo feature is a **separate optional module**, disabled in the first
  builds. The official golden Moon logo (`Githubrepoavatar.png`) is **not** integrated
  until the UEFI foundation works. Temporary test images are kept **outside** the public
  repository and are never published.
- First on-device output: temporary text screen / simple test pattern only. No boot
  animation.
- No placeholder drivers and no success claims without an on-device test record.
- Only `boot` and `userdata` are flashable; everything else requires prior approval;
  bootloader partitions are never touched.
- Every reused component is credited in `README.md`; no Project Fajr license file without
  explicit authorization.

---

## 8. Realistic incremental roadmap

Each phase ends with a review point. No phase starts until the previous exit criteria are
met and documented (for example in `docs/TESTING.md`). Device-flashing phases require
explicit confirmations and backups first.

| Phase | Goal | Key work | Exit criteria (evidence) |
|---|---|---|---|
| **0. Planning and setup** (current) | Agree on approach, get repo and unit readiness | Review this report; confirm base choice (Option A); publish local files to `project-fajr` on `main`; choose Linux build host; confirm restore image (LineageOS 23.2 `boot.img`, done) and write restore procedure; identify unit SKU | Signed-off report; repo on `main` matches the local docs; restore procedure documented; unit SKU noted |
| **1. Build baseline and first boot (text only)** | Produce the first Project Fajr build for sweet that shows output on screen | Add minimal `sweet` device package to the Aloha SM7150 base (or equivalent); set UEFI base/size, memory map, DTB, PCDs; handle APSS watchdog; build with framebuffer debug output; create boot image; verify restore image and re-check restore steps; flash `boot` with approval; test | Photo/log of a temporary text screen (resolution/orientation recorded); no unexpected watchdog reset; restore path proven |
| **2. Framebuffer measurement and console** | Know the real display geometry and get an interactive console | Read back framebuffer base, width, height, stride, pixel format and orientation; test pattern and text; verify UEFI console output and input | Documented framebuffer facts; readable text on device; reset/shutdown commands work |
| **3. Input and UEFI shell/menu** | Make the device controllable without a PC | Verify side buttons (power / volume up / down) in UEFI; add UEFI Shell and/or simple boot menu; serial or on-screen debug log | Buttons produce expected input events; UEFI Shell or menu reachable; logs captured |
| **4. Storage and boot environment** | A reliable UEFI boot environment with persistent storage | UFS enumeration, GPT view, FAT32 ESP on `userdata` (or approved test area), read test files, UEFI variables persistence check, EFI boot manager | ESP readable from UEFI; a test `.efi` application loads from it; known-issues list updated |
| **5. OS loader experiments** | Boot an alternative OS kernel/loader | Try a Linux EFI stub (for example an `sm7150-mainline` kernel/initramfs built for a test) and/or a small EFI test payload; document what loads and where it stops | Documented boot attempt with screenshot/log; clearly separated "works / partial / not working" list |
| **6. Platform completeness** | Improve hardware coverage as needed | ACPI/DSDT for sweet validated, USB device mode, battery/charger awareness, thermal; touch (I2C7 + Goodix + LDO11_C) as a dedicated sub-project; optionally secure boot | Features individually tested and documented; unsupported list maintained |
| **7. Windows on ARM64 preparation** | Lay groundwork for Windows experiments | Refine DSDT, identify required Windows drivers (storage, buttons, display as software framebuffer; touch/GPU/Wi-Fi/audio as available), create install/test docs | Windows boot attempt documented honestly, or a justified decision to defer |
| **8. Branding and final splash** | Add official look, only after foundation is stable | Integrate the official logo and splash as a separate optional module; keep it isolated from core firmware; no boot animation | Splash tested on the measured framebuffer; core firmware unaffected when splash disabled; owner approval |

Subtasks that can run in parallel from Phase 1 onward: decompiling and comparing DTBs
(`sweet.dtb`, LineageOS `dtbo.img` / `boot.img`), mapping drivers for `sweet`, studying
`surya` configuration differences, and recording hardware notes in `docs/`.

---

## 9. Required build environment and tools

### 9.1 Host

- **x86_64 Linux** is required by the Project Aloha / Project Mu build scripts; they
  state that other architectures and Android are unsupported [S3]. Recommended:
  **Ubuntu 24.04** (native, WSL2, or Docker). Older Renegade-style builds were done on
  Ubuntu 18.04/20.04 with GCC 7/`GCC5` profile [S7].
- Practical hardware: x86_64 CPU with at least 2 cores at 2 GHz or higher (Aloha's stated
  minimum), SSD, and enough RAM for parallel builds (8-16 GB recommended; not a stated
  requirement).
- The build **does not run natively on Windows**; prior-art sweet builds were done in
  WSL/Linux [S9].

### 9.2 Packages and toolchain (Aloha/Project Mu path)

From the Aloha README and Dockerfile [S3]:

- `git`, `build-essential`, `uuid-dev`, `iasl` (ACPICA), `nasm`
- `clang`, `llvm`, `lld`, `gcc-aarch64-linux-gnu`
- `python3` (3.12+ per README), `python3-venv`, `python3-pip` (plus any packages in
  `pip-requirements.txt`)
- `mono-devel`, `nuget`, `gettext`, `locales`, `ca-certificates`, `curl`
- `abootimg` for creating the Android boot image
- Environment: `CLANGPDB_BIN` pointing to the LLVM bin directory,
  `CLANGPDB_AARCH64_PREFIX=aarch64-linux-gnu-`
- Alternative: use the repository's Dockerfile.

Build flow described upstream (to be adapted, not yet run by Project Fajr):

```bash
./build_setup.sh
pip install --upgrade -r pip-requirements.txt
./build_uefi.py --init
./build_uefi.py -d <target-device>            # e.g. a new "sweet" target once added
# output: Build/<PlatformPkg>/<target>.img
```

### 9.3 Packages and toolchain (Renegade/EDK2 path, for reference)

From `qaz6750/edk2-sm7150` and sweet prior art [S7][S9]:

- EDK2 and edk2-platforms trees (submodules), BaseTools built with the host compiler
- `gcc-aarch64-linux-gnu` (older `GCC5` profile), `uuid-dev`, `iasl`, `nasm`, Python
  (older trees used Python 3 `distutils` or Python 2.7), `abootimg`
- Typical command: `GCC5_AARCH64_PREFIX=aarch64-linux-gnu- build -a AARCH64 -t GCC5 -p <platform>.dsc -b RELEASE`, then gzip the FD, append the DTB, and run `abootimg` to produce the boot image

### 9.4 Device and analysis tools

- Android platform-tools (`adb`, `fastboot`) for backup/flashing and device state checks.
- The verified LineageOS 23.2 `boot.img` restore image (already downloaded outside the
  repo). The unit's own `boot` cannot be dumped, so no device-side dump tool is required
  for now.
- `dtc` (device-tree compiler) to decompile/compare `sweet.dtb`, LineageOS `dtbo.img`
  and `recovery_dtbo` from the boot image.
- `iasl` to compile/decompile DSDT when ACPI work starts.
- `unpack_bootimg` / `mkbootimg` / `avbtool` (optional) to inspect stock images and
  verified-boot metadata.
- Serial/framebuffer debug: prior art uses `FrameBufferSerialPortLib` so UEFI debug
  messages appear on the screen; check whether a hardware UART is accessible on sweet.
- EDL/9008 tooling only as an emergency recovery consideration, not assumed available.

### 9.5 Repository and process tooling

- The brief says work in the existing `project-fajr` GitHub repository, `main` branch.
  Confirmed repository: `https://github.com/samsungs8plususer/project-fajr` (public,
  default branch `main`, initial commit `39796ae` contains only an 80-byte `README.md`;
  no license file).
- The workspace folder `C:\Users\Admin\tech projectz\Project Fajr` is **not a git
  checkout**, and no `git` client is installed on this Windows machine. The repository is
  opened in the OpenCode browser, logged in as `samsungs8plususer`. Publishing the local
  files therefore needs either a Git client + credentials or the GitHub web interface.
- The local working tree contains `README.md`, `docs/FEASIBILITY_REPORT.md`, `.gitignore`,
  `Project_Fajr.txt.txt` and `Githubrepoavatar.png`.
- Keep `docs/` current: feasibility report, test log, known issues, hardware notes.
- `.gitignore` excludes internal test assets (`internal/`, `UEFISPLASHTEST*`).
- Reference `boot.img` backup lives outside the repo; never commit large images.

---

## 10. Verified vs unverified, and open questions

### Verified by desk research (2026-12-30)

- LineageOS `sweet` configuration: non-A/B, dynamic partitions in `super`, `boot` 128 MiB,
  `dtbo` 32 MiB, `recovery` 128 MiB, AVB enabled, UFS 2.2, Android 11 launch, panel
  profiles, display/SoC/resolution specifications [S1][S2].
- Project Aloha supports SM7150 (`qcom-qrd7150`, `xiaomi-surya`, `eebbk-h130`) with build
  config `UEFI_BASE=0x9FC00000`, `UEFI_SIZE=0x00300000` [S3].
- Existence of SM7150 UEFI forks: `edk2-sm7150` (archived), `edk2-msm-sm7150-davinci`,
  and sweet-specific trees [S7][S8][S9].
- Prior-art sweet repositories contain no license file; their README claims Windows 11
  ARM64 operation on sweet and documents known failures [S9][S16].
- Prior-art packaging: gzip UEFI FD + append DTB + `abootimg` boot image [S7][S9].
- Mainline torvalds/linux `master` has no `sm7150` DTS files in
  `arch/arm64/boot/dts/qcom` (directory listing checked 2026-12-30) [S11].
- Project Fajr repository `https://github.com/samsungs8plususer/project-fajr` exists,
  is public, default branch `main`, with only an initial `README.md`; the browser session
  is logged in as the repository owner (checked 2026-12-30).
- Owner-confirmed unit baseline: bootloader unlocked; `sweet` target only for now with
  `sweetin` planned later; no Android currently installed (previous version 15/16); the
  unit's own `boot` partition cannot be dumped.
- LineageOS download API lists `sweet` version `23.2` (Android 16, SDK 36) with latest
  nightly 2026-12-24; its `boot.img` (128 MiB) was downloaded and its SHA-256 verified
  against the API. Parsed boot header: `ANDROID!`, header version 2, page size 4096,
  kernel size 18,348,451 bytes, ramdisk size 1,570,565 bytes, `recovery_dtbo` 346,902
  bytes at offset 32,505,856, `dtb_size = 0` [S17].

### Not verified by Project Fajr

- Any actual boot of any image on a Redmi Note 10 Pro (no hardware test done).
- Real framebuffer base, width, height, stride, pixel format, and orientation on sweet.
- Whether the unit's ABL accepts the Project Fajr boot image without `vbmeta` changes;
  whether `fastboot boot` works.
- Correct UEFI load address, memory map, DTB, and clock/power setup for sweet.
- Whether the prior-art claims (Windows 11 desktop, UFS, buttons, touch failure details)
  reproduce, and whether the hardware notes (Goodix GT9896 pins, panel names, watchdog
  address) match our unit.
- License/provenance status of the prebuilt drivers; postmarketOS wiki content.
- The unit's original/previous boot partition contents (never dumped) and its current
  partition table, `dtbo`, and bootloader/ABL version.
- Whether the LineageOS 23.2 `boot.img` boots on the unit (not flashed or tested).

### Resolved by the project owner (2026-12-30)

1. Repository: `https://github.com/samsungs8plususer/project-fajr`, branch `main`.
2. Target scope: `sweet` now, `sweetin` later.
3. Bootloader is unlocked; the device currently has no Android (last was Android 15/16).
4. The unit's own `boot` partition cannot be dumped; use the LineageOS download for `sweet`
   instead (done: LineageOS 23.2 nightly 2026-12-24, verified).

### Questions for the project owner before Phase 1

1. Does the owner approve **Option A** (Project Aloha / Project Mu base + new `sweet`
   device package; see section 7)?
2. If testing shows that `vbmeta` must be modified to boot unsigned `boot` images, should
   the project stop and reconsider, or is there a procedure the owner wants to approve?
3. What build environment is available/preferred (native Linux, WSL2 or Docker on this
   Windows machine), and how should the local files be published to the repo (install a
   Git client or use the web interface)?
4. Which exact `sweet` SKU is the unit (RAM/storage, panel/touch revision), and how should
   we identify it without a running Android system (for example via fastboot variables or
   recovery)?

---

## 11. Sources

All URLs accessed 2026-12-30. Repository metadata and license fields were read through
the GitHub API on the same date.

- **[S1]** LineageOS `android_device_xiaomi_sweet` (branch `lineage-24.0`), files
  `BoardConfig.mk`, `device.mk`, `README.md`:
  https://github.com/LineageOS/android_device_xiaomi_sweet
- **[S2]** LineageOS `android_device_xiaomi_sm6150-common` (branch `lineage-24.0`),
  `BoardConfigCommon.mk`:
  https://github.com/LineageOS/android_device_xiaomi_sm6150-common
- **[S3]** Project Aloha `mu_aloha_platforms` (branch `main`), `README.md`,
  `Dockerfile`, `build_cfg/sm7150.json`, `Platforms/MooreaPkg/Device/xiaomi-surya/...`,
  `Platforms/MooreaPkg/Device/qcom-qrd7150/...`:
  https://github.com/Project-Aloha/mu_aloha_platforms
- **[S4]** WOA-Project `mu_andromeda_platforms`:
  https://github.com/WOA-Project/mu_andromeda_platforms
- **[S5]** Renegade Project `edk2-msm`, `README.md`:
  https://github.com/edk2-porting/edk2-msm
- **[S6]** `edk2-porting/edk2-msm-binary` and `dopaemon/edk2-msm-binary` (prebuilt driver
  repositories): https://github.com/edk2-porting/edk2-msm-binary ,
  https://github.com/dopaemon/edk2-msm-binary
- **[S7]** `edk2-porting/edk2-sm7150` (archived) and `qaz6750/edk2-sm7150`, `README.md`,
  `build.sh`, `firstrun.sh`: https://github.com/edk2-porting/edk2-sm7150 ,
  https://github.com/qaz6750/edk2-sm7150
- **[S8]** `hiratazx-playground/edk2-msm-sm7150-davinci` (branch `sm7150-davinci`),
  repository tree (`Silicon/Qualcomm/sm7150`, `Platform/Xiaomi/sm7150`):
  https://github.com/hiratazx-playground/edk2-msm-sm7150-davinci
- **[S9]** `Cristiano1103/sm7150-sweet` (branch `main`), `README.md`, `sweetbuild.sh`,
  `build_common.sh`, `bootimg.cfg`, `.gitmodules`, `F11/inc/APRIORI.inc`,
  `F11/inc/sweet.inc`, `F11/sweet.dsc`, `F11/SimpleFbDxe/SimpleFbDxe.c`,
  `F11/F11Dxe/F11Dxe.c`, `docs/TOUCH-SAGA.md`:
  https://github.com/Cristiano1103/sm7150-sweet
- **[S10]** `zeroninevibedslop/sm7150-sweet-uefi` (tree overlaps with S9):
  https://github.com/zeroninevibedslop/sm7150-sweet-uefi
- **[S11]** `sm7150-mainline` organization (`linux`, `nightly-builds`) and
  `parsaj-dev/sweet-mainline` README; `torvalds/linux` `master` DTS directory listing:
  https://github.com/sm7150-mainline , https://github.com/parsaj-dev/sweet-mainline ,
  https://github.com/torvalds/linux/tree/master/arch/arm64/boot/dts/qcom
- **[S12]** TianoCore EDK II (`License.txt`) and Microsoft `mu_basecore`:
  https://github.com/tianocore/edk2 , https://github.com/microsoft/mu_basecore
- **[S13]** BigfootACA `simple-init`:
  https://github.com/BigfootACA/simple-init
- **[S14]** Renegade Project Wiki and Project Aloha documentation:
  https://wiki.renegade-project.cn/ , https://aloha.firmware.icu/ ,
  https://github.com/Project-Aloha/DocumentWebsite
- **[S15]** postmarketOS wiki, `Xiaomi Redmi Note 10 Pro (xiaomi-sweet)` (page not
  readable during research due to bot protection; listed for completeness):
  https://wiki.postmarketos.org/wiki/Xiaomi_Redmi_Note_10_Pro_(xiaomi-sweet)
- **[S16]** GitHub REST API metadata for the repositories above (license, last push,
  default branch), queried 2026-12-30.
- **[S17]** LineageOS downloads for `sweet`: device page
  https://download.lineageos.org/devices/sweet , builds API
  https://download.lineageos.org/api/v2/devices/sweet/builds , nightly 2026-12-24
  `boot.img` https://mirrorbits.lineageos.org/full/sweet/20261224/boot.img (SHA-256
  `168576c44b63b60adef3626ff9991f283b8b68aa3400aab1e545f5369d95e993`, downloaded and
  inspected 2026-12-30).
- **[S18]** Project Fajr GitHub repository:
  https://github.com/samsungs8plususer/project-fajr (checked 2026-12-30).

---

*PROJECT FAJR: Every new beginning starts somewhere.*
