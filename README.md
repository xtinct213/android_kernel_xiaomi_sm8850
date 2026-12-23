# XtinctionKernel — Xiaomi 17 Pro Max (SM8850)

Custom Linux **6.12.69** (Android 16 GKI) kernel fork for the **Xiaomi 17 Pro Max (`popsicle` / `sm8850`)**, built automatically via GitHub Actions with kernel-level root integration, mountless VFS redirection, and anti-detection hardening.

## Build Specifications

| Parameter | Value |
| :--- | :--- |
| **Kernel Branding** | `XtinctionKernel-BakaSU` |
| **Build Identity** | `build-user@build-host` (Stock AOSP GKI) |
| **Base Kernel** | Linux `6.12.69` (Android 16 GKI) |
| **Target Device** | Xiaomi 17 Pro Max (`popsicle` / `sm8850`) |
| **CI Workflow** | `.github/workflows/build-nomount-brene.yml` |

## Integrated Patches & Features

- **BakaSU Root Integration (`main`):** Tracks the latest upstream [BakaSU](https://github.com/Baka-SU/BakaSU) using its native `selinux_hide_auto.c` implementation, bundled with a version-matched **SysHelper** Manager APK.
- **SuSFS v2.4.0 (`gki-android16-6.12`):** Integrates the latest [susfs4ksu](https://gitlab.com/simonpunk/susfs4ksu) patches (`SUS_PATH`, `SUS_MOUNT`, `SUS_KSTAT`, `SPOOF_UNAME`, `HIDE_KSU_SUSFS_SYMBOLS`, `SPOOF_CMDLINE_OR_BOOTCONFIG`, `OPEN_REDIRECT`, `SUS_MAP`, and `PRIORITY_UID_FILTER`), with runtime logging defaulted off at boot (`DEFINE_STATIC_KEY_FALSE`) to keep early `dmesg` clean.
- **Built-In NoMount (`CONFIG_NOMOUNT=y`):** Compiles [NoMount](https://github.com/maxsteeel/nomount) directly into the kernel to eliminate mount-table exposure, paired with its matching companion module `.zip` in the release bundle.
- **Hardening & Stealth:**
  - **SELinux App-UID Masking:** Conceals ROM-baked `adbroot` contexts and masks `shell -> su` transitions for app UIDs (`>= 10000`).
  - **Symbol & Config Scrubbing:** Filters `susfs`, `ksu_`, and `nomount` symbols at both compile time and runtime, and scrubs `CONFIG_KSU*` / `CONFIG_NOMOUNT*` entries from `/proc/config.gz` while keeping it VINTF-valid.
  - **Clean Release Versioning:** Strips `-dirty` localversion suffixes during CI builds for clean kernel version reporting.
- ~~**Baseband-Guard (BBG):** Enforces write protection on critical modem and baseband partitions.~~ *(Disabled to keep `efisp` writable for the `gbl-canoe` exploit)*

## About `SysHelper` & Manager Notice

- **Why BakaSU appears as `SysHelper`:** The Manager APK is packaged under a generic system-utility name (`SysHelper` / `io.xtinct.syshelper`) so it blends in with standard system components and avoids basic package-name detection.
- **"Unofficial" / Official Build Notice:** Any unofficial-build warning displayed inside the Manager UI is purely aesthetic—it appears because the APK uses a custom package name matched to this kernel, and does not affect root or module functionality.

## Bundle Contents & Installation

Each workflow run uploads **`XtinctionKernel-BakaSU-Bundle`** containing:
- `XtinctionKernel-BakaSU-*-NoMount-*.zip` — Flashable **AnyKernel3** kernel archive
- `BakaSU-Private-*-arm64-v8a.apk` — Matching **SysHelper** Manager APK
- `NoMount-.zip` — Matching **NoMount** companion module archive

---

## Bundle Contents & Installation

Each workflow run uploads **`XtinctionKernel-BakaSU-Bundle`** containing:
* `XtinctionKernel-BakaSU-*-NoMount-*.zip` — AnyKernel3 flashable kernel ZIP
* `BakaSU-Private-*-arm64-v8a.apk` — Matching **SysHelper** Manager APK
* `NoMount-*.zip` — Matching NoMount metamodule ZIP

## FinaSU Stealth Build

In addition to the BakaSU build in this repository, an automated GitHub Actions workflow is included to compile a stealth-hardened **SM8850 (6.12 GKI)** kernel with **FinaSU**, **SuSFS Inline**, **Folk-Mount (Magic Mount)**, and a matching **Private Manager APK**


> **Disclaimer:** Flashing custom kernels carries inherent risk. Always keep a full backup of your stock partitions before flashing.

## Credits & License
- Upstream SM8850 / GKI source: YuzakiKokuban/android_kernel_xiaomi_sm8850 & cctv18/android_gki_kernel_common
- CI Orchestration & Root / Stealth Components: Kokuban_Kernel_CI_Center, Baka-SU/BakaSU (formerly ReSukiSU), LyraVoid/FinaSU, simonpunk/susfs4ksu (SuSFS & SUSFS Inline hooks), and maxsteeel/nomount (NoMount)
- Magic Mount & Folk-Mount: LyraVoid/FinaSU (built-in Folk-Mount engine), 5ec1cff/KernelSU (original KernelSU Magic Mount implementation), and topjohnwu/Magisk (original Magic Mount, magiskpolicy, and module concept)
- FinaSU Core & Upstream Credits:
  - tiann/KernelSU (upstream kernel-based root solution)
  - PerformanC/ReZygisk (FolkZygisk is adapted from ReZygisk)
  - RikkaApps/Sui & RikkaApps/Shizuku-API (built-in Shizuku API backend and client library)
  - Rouyashiki/YukiSU (dynamic manager reference; formerly Anatdx/YukiSU)
  - LyraVoid/FolkPatch (theme format and design reference)
  - MMRLApp/MMRL (module repository format reference)
- License:
  - Kernel source (and FinaSU/NoMount `kernel/` directories) is distributed under the GNU General Public License v2.0 (see COPYING); FinaSU `uapi/` headers carry the Linux-syscall-note
  - FinaSU userspace/manager (`ksud`, Manager APK) and NoMount userspace are licensed under GPL-3.0; upstream ReZygisk (FolkZygisk base) is licensed under AGPL-3.0

---

# Kokuban 内核 for 小米 17 系列

<p align="center">
<img src="https://raw.githubusercontent.com/YuzakiKokuban/Kokuban_Kernel_CI_Center/main/docs/kokuban_logo.png" alt="Logo" width="150">
</p>

<p align="center">
<a href="https://github.com/YuzakiKokuban/android_kernel_xiaomi_sm8850/releases"><img src="https://img.shields.io/github/v/release/YuzakiKokuban/android_kernel_xiaomi_sm8850?style=for-the-badge&logo=github&color=blue" alt="GitHub release"></a>
<a href="https://t.me/kokubanchat"><img src="https://img.shields.io/badge/Telegram-交流群-blue.svg?style=for-the-badge&logo=telegram" alt="Telegram"></a>
</p>

这是一个面向 **小米 17 系列** 的自定义内核项目，重点围绕稳定性、性能调优与日常可用性进行构建。项目当前维护 `LKM` 与 `BakaSU` 两种发行模式，以满足不同用户对纯净环境和高级功能的需求。

## 项目概览

* **性能优化**：提供面向日常使用与游戏场景的调度与性能调优。
* **精简发行模式**：围绕 `LKM` 与 `BakaSU` 两种模式持续维护，减少历史分支带来的维护复杂度。
* **扩展特性支持**：可按 workflow 构建配置集成 `Hybrid Mount` 与 `BBG`；自动构建默认集成适用于所有内核的 `Hybrid Mount`。
* **版本标识**：`-android16-Kokuban-SilverWolf`

## 发行版本说明

* **LKM (Loadable Kernel Module)**
  * 不内置 Root 方案，适合希望保持内核环境尽可能精简的使用方式。
  * 如需 Root，需要通过 KernelSU Manager App 手动修补并刷入设备的 `init_boot` 镜像。

* **BakaSU**
  * 集成 BakaSU，使用完整的手动 hooks 并在构建前校验。
  * 适合有模块扩展、隐藏能力或进阶调试需求的用户。

> 当前项目不再维护旧的内置 `KSU/MKSU` 分支模式。

## 安装指南

1. **解锁 Bootloader**：请确保设备已完成 Bootloader 解锁。
2. **准备 Recovery**：建议使用较新的 `TWRP` 或 `OrangeFox Recovery`。
3. **刷入内核**：从本项目 [Releases 页面](https://github.com/YuzakiKokuban/android_kernel_xiaomi_sm8850/releases) 下载对应版本，并在 Recovery 中刷入内核 `zip` 包。
4. **仅 LKM 版本需要：修补 `init_boot`**
   使用前请先备份当前设备的 `init_boot.img`，再通过 KernelSU Manager App 选择并修补该镜像，随后使用 Fastboot 或 Recovery 将修补后的镜像刷入 `init_boot` 分区。
5. **重启设备**：完成刷入后重启系统并确认功能状态。

## 下载

所有最新构建版本均发布于 [**Releases 页面**](https://github.com/YuzakiKokuban/android_kernel_xiaomi_sm8850/releases)。

## 反馈与支持

如需获取使用交流、问题反馈或发布通知，可加入 [Telegram 交流群](https://t.me/kokubanchat)。

## 免责声明

刷机有风险，操作需谨慎。在进行任何操作前，请务必完整备份您的个人数据。因刷入此内核而导致的任何设备损坏或数据丢失，本人概不负责。



# Kokuban Kernel for Xiaomi 17 Series

<p align="center">
<img src="https://raw.githubusercontent.com/YuzakiKokuban/Kokuban_Kernel_CI_Center/main/docs/kokuban_logo.png" alt="Logo" width="150">
</p>

<p align="center">
<a href="https://github.com/YuzakiKokuban/android_kernel_xiaomi_sm8850/releases"><img src="https://img.shields.io/github/v/release/YuzakiKokuban/android_kernel_xiaomi_sm8850?style=for-the-badge&logo=github&color=blue" alt="GitHub release"></a>
<a href="https://t.me/kokubanchat"><img src="https://img.shields.io/badge/Telegram-Chat-blue.svg?style=for-the-badge&logo=telegram" alt="Telegram"></a>
</p>

This is a custom kernel project for the **Xiaomi 17 Series**, built with a focus on stability, performance tuning, and day-to-day usability. The project currently maintains two release tracks, `LKM` and `BakaSU`, to serve both clean setups and advanced power-user workflows.

## Overview

* **Performance Tuned**: Includes targeted scheduling and performance optimizations for smoother daily use and gaming.
* **Streamlined Release Model**: Focuses on the actively maintained `LKM` and `BakaSU` variants to keep maintenance predictable and transparent.
* **Optional Feature Integration**: Automated builds integrate `Hybrid Mount` by default and expose a workflow option to disable it. Matching builds may also include `BBG`.
* **Version Identifier**: `-android16-Kokuban-SilverWolf`

## Release Variants

* **LKM (Loadable Kernel Module)**
  * Does not include a built-in root solution and is intended for users who prefer a cleaner kernel environment.
  * If root access is required, patch and flash the device `init_boot` image manually through the KernelSU Manager App.

* **BakaSU**
  * Integrates BakaSU with complete manual hooks verified before compilation.
  * Recommended for users who need module extensibility, root hiding, or other advanced workflows.

> This project no longer maintains the legacy built-in `KSU/MKSU` branch model.

## Installation

1. **Unlock the Bootloader**: Make sure the device bootloader is already unlocked.
2. **Prepare a Recovery Environment**: A recent version of `TWRP` or `OrangeFox Recovery` is recommended.
3. **Flash the Kernel**: Download the appropriate package from the [Releases page](https://github.com/YuzakiKokuban/android_kernel_xiaomi_sm8850/releases) and flash the kernel `zip` through Recovery.
4. **LKM Builds Only: Patch `init_boot`**
   Back up your current `init_boot.img`, patch it with the KernelSU Manager App, and flash the patched image back to the `init_boot` partition using Fastboot or Recovery.
5. **Reboot the Device**: Restart the system and verify the kernel is running as expected.

## Downloads

All current builds are published on the [**Releases Page**](https://github.com/YuzakiKokuban/android_kernel_xiaomi_sm8850/releases).

## Support

For release notifications, discussion, or general support, join the [Telegram group](https://t.me/kokubanchat).

## Disclaimer

Flashing custom software carries inherent risks. Please make a full backup of your personal data before proceeding. I am not responsible for any damage to your device or data loss that may occur as a result of flashing this kernel.


<p align="center">
<a href="https://www.paypal.me/LangQin280">☕ Support Me</a>
</p>
