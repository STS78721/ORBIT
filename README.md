<div align="center">

<img src="runtime/orbitals.png" width="128" alt="SteelTemple Orbitals icon">

# 🪐 SteelTemple Orbitals

### Orbitals, running natively on Windows PC

*A 100% Pure-Rust static recompilation of the Nintendo Switch 2 game, not an emulator.*

[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-requirements)
[![Toolchain](https://img.shields.io/badge/toolchain-Pure%20Rust%200.3.0-CE422B?style=for-the-badge&logo=rust&logoColor=white)](#-under-the-hood)
[![Vulkan](https://img.shields.io/badge/Vulkan-1.3-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)](#-under-the-hood)
[![Game version](https://img.shields.io/badge/game-1.0.5-4CC9FF?style=for-the-badge&labelColor=0A1124)](#-quick-start)
[![Release](https://img.shields.io/badge/release-0.3.0-FF7B47?style=for-the-badge&labelColor=0A1124)](https://github.com/STS78721/ORBIT/releases/tag/0.3.0)
[![License](https://img.shields.io/badge/license-GPL--3.0%2B-blue?style=for-the-badge)](#-credits--licence)

**[Quick start](#-quick-start)** · **[Upgrading](#-upgrading-from-01x)** · **[Features](#-highlights)** · **[Status](#-status-030)** · **[How it works](#-under-the-hood)** · **[Changelog](CHANGELOG.md)** · **[Credits](#-credits--licence)**

</div>

---

> [!IMPORTANT]
> **No game files are included.** You need your own legally dumped copy of **Orbitals (1.0.5)** (either a `.nup` container or `ExeFS` and `RomFS` dump folders). This repository contains only the recompiler, runtime, launcher, and setup tools.

> [!NOTE]
> **Clean Zero-Config Defaults:** SteelTemple Orbitals launches on a safe, hardware-agnostic baseline (`1920x1080` windowed, Original internal resolution, Orbitals Station `F1` menu, `16x` anisotropic filtering, AMD FSR, Frame Generation Off, `60 FPS` limit, Auto system language & GPU) with no personal `.ini` settings bundled. Adjust resolution up to native `4K (2160p)`, fullscreen, upscaling, themes, and controls anytime in **OrbitalsLauncher** or in-game (`F1`).

## ✨ Highlights

<table>
<tr>
<td width="50%" valign="top">

### 🦀 100% Pure-Rust Toolchain & SM86 Shader Compiler
Zero Python runtime, zero `.NET` / C# shader translator. All 3 ARM64 modules (`main`, `subsdk0`, `sdk`) lift natively with **`st-recomp`**, and Ampere (`SM86`) shaders compile directly to Vulkan 1.3 SPIR-V via **`st-sm86-spirv`** with faster shader compile times and full visual fidelity.

### 🖼️ Native 720p–4K UE5 Resolution & Clean Fullscreen
Switch cleanly between **Original**, **720p**, **900p**, **1080p**, **1440p**, and **native 4K (2160p)** internal resolutions with per-monitor DPI awareness, borderless fullscreen (`F11` or `F1` menu), AMD FSR 1.0, and colour presets.

### ⚡ Vulkan 1.3 Renderer, Async Replay & Shader Pre-Warmer
Translates Switch 2 NVN 2 commands onto **Vulkan 1.3** with asynchronous Vulkan command replay, UBO/descriptor/pipeline state memoisation, Graphics Pipeline Libraries, and 1-click batched shader pre-warming.

</td>
<td width="50%" valign="top">

### 🪐 Orbitals Station F1 Menu & Themes
Press **F1** or **Esc** (or **Back + Y** on a controller) for the native settings overlay in the **Orbitals Station** theme, with instant switching to **Light (White)** and **Dark (Black)** themes, a live FPS / frametime pill (`F10`), and automatic saving to `orbitals.ini`.

### 🖥️ Native Setup Wizard, OrbitalsLauncher & 1-Click Updates
Install cleanly with **`SteelTemple-Orbitals-0.3.0-Full-Setup-Wizard.exe`** or the portable archive. The native Rust **OrbitalsLauncher** verifies all 5 `1.0.5` ExeFS hashes from your `.nup` or dump folders, builds `orbitals.exe` locally with bundled LLVM & Ninja, pre-warms shaders, and checks GitHub Releases for 1-click updates.

### 🎮 2-Player Local Co-Op Controllers & Locales
Built for **2-player local co-op** out of the box: connect any pair of **DualSense**, **Xbox**, **Switch / Switch 2 Pro**, or SDL-compatible controllers (USB or Bluetooth) for instant P1 + P2 split-screen play, with all 11 official game languages (`Auto` + `en-US`, `ja`, `fr`, `de`, `it`, `es`, `nl`, `ru`, `ko`, `zh-Hans`, `zh-Hant`).

</td>
</tr>
</table>

## 📊 Status (`0.3.0`)

| Area | State |
|---|---|
| Boot, intro movies, title & menus | ✅ Working |
| 2-player local split-screen co-op gameplay | ✅ Playable (up to 60 fps target) |
| Pure-Rust `st-sm86-spirv` SM86 shader pipeline | ✅ Working (zero validation errors) |
| Native internal resolution (`original` – `2160p` 4K) & borderless fullscreen | ✅ Working |
| Multi-controller input (DualSense + Xbox + Switch Pro / SDL) | ✅ Working |
| Shader pre-warming & async Vulkan replay | ✅ Working |
| Online play / GameShare | ❌ Not supported, by design |

## 🚀 Quick start

**1. Install SteelTemple Orbitals `0.3.0`**

Download **`0.3.0`** from the **[Releases page](https://github.com/STS78721/ORBIT/releases/tag/0.3.0)**:
- Run **`SteelTemple-Orbitals-0.3.0-Full-Setup-Wizard.exe`** (no administrator rights required), or extract **`SteelTemple-Orbitals-0.3.0-Portable-StandAlone.zip`**.

**2. Build `orbitals.exe` from your Orbitals 1.0.5 dump**

Open **OrbitalsLauncher** → **Setup & Build**, select your **`.nup`** container or dump folder containing **`exefs/`** and **`romfs/`**, and click **RUN SETUP & BUILD GAME**.
OrbitalsLauncher verifies all 5 `1.0.5` ExeFS SHA-256 hashes, packs RomFS, lifts all 3 ARM64 modules via `st-recomp`, compiles `orbitals.exe` natively, and supports 1-click shader pre-warming.

**3. Play:** connect **two controllers** (Orbitals is a 2-player co-op game) and click **PLAY ORBITALS** (or run `orbitals.exe`).

## 🔄 Upgrading from `0.1.x`

- **Automatic or In-Place Upgrade:** Use the built-in updater in `OrbitalsLauncher 0.1.6` (which downloads `SteelTemple-Orbitals-0.3.0-Update.zip` and restarts directly into the new Pure-Rust `OrbitalsLauncher.exe`), or run **`SteelTemple-Orbitals-0.3.0-Full-Setup-Wizard.exe`** over your existing folder.
- Your saves (`profile/`), custom `orbitals.ini`, `exefs/`, `romfs_packed/`, and `mods/` are **preserved untouched**. Legacy `python/` files and stale pipeline caches are cleaned automatically, and **OrbitalsLauncher** syncs the Pure-Rust `ns2_xlate` shader compiler and offers **Update & Relink v0.3.0** in one click.
- **From `0.3.0+`:** Click **Check Updates** right inside **OrbitalsLauncher** for 1-click in-app updates.

## 🖥️ Requirements

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
| CPU | x86-64 with AVX2 | 8 cores or more |
| GPU | Vulkan 1.3, 6 GB VRAM | NVIDIA RTX 30/40/50, AMD RX 6000/7000/9000, or Intel Arc (8+ GB VRAM) |
| RAM | 16 GB | 32 GB |
| Disk | ~20 GB free during setup | NVMe SSD |
| Controllers | 2 controllers (local co-op) | Any pair of DualSense, Xbox, Switch Pro, or SDL pads |

## ⚙️ Settings

Press **F1** / **Esc** in game or configure before launch inside **OrbitalsLauncher**. Settings save cleanly to `orbitals.ini` next to `orbitals.exe`, and any option can also be overridden with `ORBITALS_` / `NS2_` environment variables.

- **Fullscreen toggle:** press **F11** anytime or toggle **Fullscreen** in the `F1` menu.
- **Performance pill:** press **F10** anytime to cycle Off / FPS / Full telemetry.

## 🔧 Under the hood

```mermaid
flowchart LR
    A["Your 1.0.5 dump<br/>.nup or ExeFS + RomFS"] --> B["st-recomp (Pure Rust)<br/>SHA-256 verify + ARM64 → C lifter"]
    B --> C["Generated C<br/>3 modules (main, subsdk0, sdk)"]
    C --> D["Bundled LLVM Clang + Ninja<br/>links locally on your PC"]
    E["runtime/<br/>NVN 2 on Vulkan 1.3,<br/>Horizon OS, Orbitals F1 menu"] --> F["orbitals.exe 🪐"]
    D --> F
    A --> G["st-recomp pack-romfs<br/>16-byte aligned RomFS"] --> F
    H["st-sm86-spirv (Pure Rust)<br/>Ampere SM86 → Vulkan 1.3 SPIR-V"] --> F
```

- **CPU:** *Orbitals*' three ARM64 modules (`main`, `subsdk0`, `sdk`) are statically lifted to portable C by **`st-recomp`**; [`runtime/`](runtime/) supplies the Horizon OS kernel, load-order symbol resolution, H.264 decoding, memory management, audio, multi-controller HID input, and the Orbitals Station settings UI.
- **GPU:** Switch 2 NVN 2 commands execute on **Vulkan 1.3** with Graphics Pipeline Libraries, **`st-sm86-spirv`** native Ampere SM86 → SPIR-V shader compilation, asynchronous Vulkan replay, incremental dynamic pipeline state diffing, UBO/descriptor memoisation, AMD FSR 1.0, and frame pacing.
- **Launcher & Packaging:** **`OrbitalsLauncher.exe`** (native Rust / egui) and the native MSVC SDL3/ImGui Setup Wizard ship with zero Python and zero `.NET` dependencies.

## 🙏 Credits & licence

Part of the SteelTemple recomp family alongside **[SkywardTears](https://github.com/STS78721/SkywardTears)**, **[WildWinds](https://github.com/STS78721/WildWinds)**, **[MKW-THWOMP](https://github.com/STS78721/MKW-THWOMP)**, **[YATMB](https://github.com/STS78721/YATMB)**, **[MTF-ShadowRacket](https://github.com/STS78721/MTF-ShadowRacket)**, **[SlowSeparation](https://github.com/STS78721/SlowSeparation)**, **[OOT-MASTERSWORD](https://github.com/STS78721/OOT-MASTERSWORD)**, **[dkb-BANANAS](https://github.com/STS78721/dkb-BANANAS)**, **[SUNHOUND](https://github.com/STS78721/SUNHOUND)**, **[SMBWONDERBLOOM](https://github.com/STS78721/SMBWONDERBLOOM)**, **[BYEGUIDE](https://github.com/STS78721/BYEGUIDE)**, **[SteelTempleSanctum](https://github.com/STS78721/SteelTempleSanctum)**, and **[totk-pc-recomp-SteelTempleBuild](https://github.com/STS78721/totk-pc-recomp-SteelTempleBuild)**. Built on **SteelTemple-RS** (`st-recomp`, `st-sm86-spirv`, `st-launcher`), **SDL3**, **Dear ImGui**, **Vulkan Memory Allocator (VMA)**, **libopus**, **libvpx**, **dav1d**, **zstd**, and **FidelityFX FSR**.

Licensed under the **GNU GPL v3 or later** (see [`LICENSE`](LICENSE)); permissive and third-party notices are preserved in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

<div align="center">

<sub>Orbitals is developed by Shapefarm and published by Kepler Interactive. This is an unofficial non-commercial fan research project, not affiliated with or endorsed by Shapefarm, Kepler Interactive, or Nintendo. Please support the official release.</sub>

</div>
