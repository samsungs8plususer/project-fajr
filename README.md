# PROJECT FAJR (فجر)

> Every new beginning starts somewhere.

Independent AArch64 UEFI development project for the **Xiaomi Redmi Note 10 Pro**
(codename **sweet**, Qualcomm **SM7150** / Snapdragon 732G).

Long-term goal: a reliable UEFI environment that can boot alternative operating
systems, including experiments with Windows on ARM64.

## Current status

- **Phase: research and planning (Phase 0).** No firmware implementation, no build
  scripts and no flashable image exist in this repository yet.
- First assignment delivered: [`docs/FEASIBILITY_REPORT.md`](docs/FEASIBILITY_REPORT.md)
  (desk research only, dated 2026-12-30).
- Repository: <https://github.com/samsungs8plususer/project-fajr> (branch `main`).
- **Nothing here has been flashed or tested on Project Fajr hardware.** Statements about
  other projects are attributed to their respective authors and are not independently
  verified.

## Project Fajr unit baseline (confirmed 2026-12-30)

| Item | Value |
|---|---|
| Active target | `sweet` only for now; `sweetin` is a future target, not supported yet. |
| Bootloader | Unlocked. |
| Current OS state | No Android installed on the device at the moment. Previous Android version was 15/16. |
| Stock `boot` backup | Cannot be dumped from the device (not required for now). Instead, the reference restore image is the latest LineageOS build for `sweet` (LineageOS 23.2, Android 16, nightly 2026-12-24), `boot.img` 128 MiB, SHA-256 `168576c44b63b60adef3626ff9991f283b8b68aa3400aab1e545f5369d95e993`, stored outside this repository. See the feasibility report for the caveat that this is a LineageOS image, not a dump of the device's original stock boot partition. |

## Target hardware

| Item | Value |
|---|---|
| Device | Xiaomi Redmi Note 10 Pro / Pro Max (`sweet`). India variant `sweetin` is planned for later; current target is `sweet` only. |
| SoC | Qualcomm SM7150, Snapdragon 732G |
| CPU | 2x Kryo 470 Gold (Cortex-A76) @ 2.3 GHz + 6x Kryo 470 Silver (Cortex-A55) @ 1.8 GHz, AArch64 |
| GPU | Qualcomm Adreno 618 |
| Display | 1080 x 2400 AMOLED, 6.67 in, 120 Hz; multiple panel variants exist |
| RAM / storage | 6 or 8 GB RAM; 64 or 128 GB UFS 2.2 |
| Battery | 5020 mAh, non-removable |
| Launched with | Android 11 |

Hardware details are taken from public LineageOS device configuration and third-party
reports; see the feasibility report for sources and for what is still unverified on our
own unit.

## Safety rules (from the project brief)

- **Only `boot` and `userdata` partitions may be flashed.** Never flash anything on the
  bootloader (`xbl`, `xbl_config`, `abl`, `bootloader`, etc.).
- **Ask before touching any other partition** (for example `vbmeta`, `dtbo`,
  `recovery`). Potentially destructive operations must be explained first.
- Keep a verified restore image for `boot` and preserve existing recovery functionality
  before any device-side test. The device's own previous `boot` partition was not dumped;
  the reference restore image is LineageOS 23.2 (Android 16) `boot.img` for `sweet`
  (see unit baseline above). Note: booting this image restores LineageOS boot, not the
  original factory firmware.
- Only test on the unlocked Project Fajr unit, and prefer reversible tests.
- Clearly separate **tested** functionality from **theoretical** support.

## Repository layout

| Path | Purpose |
|---|---|
| `docs/FEASIBILITY_REPORT.md` | Technical feasibility report (first assignment). |
| `Githubrepoavatar.png` | Official PROJECT FAJR golden Moon logo, 1024x1024. Not integrated into firmware yet. |
| `.gitignore` | Keeps internal-only test assets out of version control. |

Kept **out of version control** and never published:

- `Project_Fajr.txt.txt` — internal project brief (local only; listed in `.gitignore`).
- `C:\Users\Admin\tech projectz\project-fajr-backups\lineage-23.2-20261224-sweet\boot.img`
  — reference LineageOS 23.2 restore image for `sweet`, plus its metadata JSON.
- `C:\Users\Admin\tech projectz\Project Fajr-internal\` — internal-only bring-up assets,
  including temporary splash test images.

## Branding and boot screen policy

- The official logo (`Githubrepoavatar.png`) **is not to be implemented in firmware yet**.
- No boot animation will be created.
- The first on-device output will be a **temporary text screen or simple test pattern**.
  Any test splash image is kept outside the repository and is not distributed.
- Splash-screen code will stay **separate from core UEFI functionality**, and the final
  splash is only designed after the UEFI foundation works.

## Building

Not applicable yet: there is no implementation code. The recommended build host and
toolchain are described in the feasibility report (section 9). In short, the prior-art
EDK2 / Project Mu builds require an **x86_64 Linux environment** (Ubuntu 24.04, WSL2 or
Docker) with an AArch64 cross toolchain, `iasl`, `nasm`, Python 3, `abootimg` and
fastboot tools. The build does not run natively on Windows.

## License

No license has been added to this repository. The project brief forbids adding a license
without explicit authorization. Third-party components retain their own licenses (see
Credits).

## Credits

Project Fajr builds on public research and open-source work. The following sources were
used for the feasibility report and are credited here as required. None of these
projects or companies sponsor or endorse Project Fajr.

| Source | License / status | Used for |
|---|---|---|
| [TianoCore EDK II](https://github.com/tianocore/edk2) | BSD-2-Clause-Patent | Core UEFI framework and build tools. |
| [Microsoft Project Mu (`mu_basecore`)](https://github.com/microsoft/mu_basecore) | Open source, see repository | EDK2 distribution used by Project Aloha / Project Mu builds. |
| [Project Aloha `mu_aloha_platforms`](https://github.com/Project-Aloha/mu_aloha_platforms) | BSD-2-Clause (repository `LICENSE`); contains prebuilt binaries of separate origin | SM7150 UEFI platform (`MooreaPkg`, `build_cfg/sm7150.json`, targets `qcom-qrd7150`, `xiaomi-surya`, `eebbk-h130`), build instructions, boot image layout. |
| [WOA-Project `mu_andromeda_platforms`](https://github.com/WOA-Project/mu_andromeda_platforms) | BSD-2-Clause | Upstream Project Mu device platform base used by Aloha. |
| [Renegade Project / `edk2-porting/edk2-msm`](https://github.com/edk2-porting/edk2-msm) | BSD-2-Clause except `GPLDrivers` (GPLv2) | Qualcomm EDK2 UEFI framework, build approach, documentation links. |
| [`edk2-porting/edk2-msm-binary`](https://github.com/edk2-porting/edk2-msm-binary) and [`dopaemon/edk2-msm-binary`](https://github.com/dopaemon/edk2-msm-binary) | No license file detected | Prebuilt Qualcomm-derived drivers used by prior art; provenance and redistribution terms must be audited before reuse. |
| [`edk2-porting/edk2-sm7150`](https://github.com/edk2-porting/edk2-sm7150) (archived) and [`qaz6750/edk2-sm7150`](https://github.com/qaz6750/edk2-sm7150) | No license file detected | Early SM7150 EDK2 port and boot image packaging reference only. |
| [`hiratazx-playground/edk2-msm-sm7150-davinci`](https://github.com/hiratazx-playground/edk2-msm-sm7150-davinci) | BSD-2-Clause | SM7150 `edk2-msm` port with `Silicon/Qualcomm/sm7150` and Xiaomi `davinci`/`surya` platform definitions. |
| [`Cristiano1103/sm7150-sweet`](https://github.com/Cristiano1103/sm7150-sweet) and [`zeroninevibedslop/sm7150-sweet-uefi`](https://github.com/zeroninevibedslop/sm7150-sweet-uefi) | No license file detected | Prior-art sweet UEFI trees and hardware notes (Goodix GT9896 touch wiring, framebuffer driver, watchdog notes, DSDT). Referenced for facts and claims only; no code copied. |
| [Gustave Monce / WOA-Project (SurfaceDuoPkg lineage)](https://github.com/WOA-Project) | See upstream repositories | Driver and platform work that the Renegade/Aloha ecosystem builds upon. |
| [sm7150-mainline](https://github.com/sm7150-mainline) (Linux fork, nightly builds) and [`parsaj-dev/sweet-mainline`](https://github.com/parsaj-dev/sweet-mainline) | See repositories | Out-of-tree mainline Linux support and hardware notes for SM7150 / sweet. |
| [LineageOS `android_device_xiaomi_sweet`](https://github.com/LineageOS/android_device_xiaomi_sweet) and `android_device_xiaomi_sm6150-common` | Apache-2.0 | Device specifications, partition sizes, dynamic partitions, AVB / non-A/B configuration, panel profiles. |
| [LineageOS downloads for `sweet`](https://download.lineageos.org/devices/sweet) | Build artifacts; not redistributed here | Reference restore `boot.img` from LineageOS 23.2 (Android 16), nightly 2026-12-24; kept outside the repository. |
| [BigfootACA `simple-init`](https://github.com/BigfootACA/simple-init) | LGPL-3.0 | UEFI init/boot environment used by some prior-art builds. Not bundled in Project Fajr; LGPL obligations must be respected if ever included. |
| [Renegade Project Wiki](https://wiki.renegade-project.cn/) and [Project Aloha documentation](https://aloha.firmware.icu/) | See sites | Background documentation on Qualcomm UEFI ports. |
| Qualcomm, Xiaomi, Microsoft, Arm and other names | Trademarks of their owners | Project Fajr is independent and not affiliated with or endorsed by any of them. |

Test images used for internal bring-up testing are not part of this repository and are
not distributed.
