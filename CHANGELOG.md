## 0.3.0 — 100% Pure-Rust Pipeline, SM86 Shader Compiler & Native Launcher

- **100% Pure-Rust Toolchain & SM86 Shader Compiler (`st-recomp` + `st-sm86-spirv`):** Replaced the embedded Python toolchain and legacy C#/.NET shader translator with native Rust binaries (`bin/st-recomp.exe` and `bin/ns2_xlate.exe`), removing all Python and `.NET` runtime dependencies while cutting shader compilation time.
- **Native Rust `OrbitalsLauncher.exe` with 1-Click Auto-Updates:** Replaced the Python launcher with a fast, animated native Rust GUI launcher featuring Orbitals Station twin-ring artwork, Vulkan GPU enumeration, F1 Menu Theme selection (**Orbitals Cyan & Indigo**, **Light (White)**, **Dark (Black)**), watchdog-protected shader pre-warming, and built-in GitHub Releases auto-updating.
- **Seamless `0.1.x` Upgrade Path:** Existing `0.1.6` installations update smoothly via `SteelTemple-Orbitals-0.3.0-Update.zip` or `Full-Setup-Wizard.exe`, automatically syncing the Pure-Rust `ns2_xlate` shader compiler, cleaning legacy `python/` directories and stale pipeline caches, preserving saves/`orbitals.ini`/dumps, and offering 1-click **Update & Relink v0.3.0**.

## 0.1.1

- Fixed `ModuleNotFoundError: No module named 'hostmem'` (and `check_content`) when running `recomp/gen.py` or `tools/build_game.py` from the packaged release (#1).
- Fixed isolated Python `sys.path` resolution in `tools/romfs_index.py`.
- Added an automated isolated staged-Python smoke gate in `tools/build_orbitals_release.py` verifying all build scripts before packing.

# Changelog

All notable changes to **SteelTemple Orbitals** are documented here.

## [0.1.0] - 2026-11-23 (Early Release)

### Added
- **Initial Windows PC Static Recompilation (`Orbitals 1.0.5`):** Statically lifts and compiles `main`, `subsdk0`, and `sdk` into a native x86-64 `orbitals.exe` with Vulkan 1.3 rendering and Horizon OS runtime.
- **Native UE5 Resolution Scaling (720p–4K):** Full support for Original, 720p, 900p, 1080p, 1440p, and native 4K (`2160p`) internal rendering with per-monitor DPI scaling and AMD FSR 1.0 upscaling.
- **Clean Borderless Fullscreen (`F11` / `F1` Menu):** Fixed fullscreen swapchain sizing and black-screen transitions across 1080p, 1440p, and 4K displays.
- **2-Player Local Co-Op Multi-Controller Support:** Simultaneous P1 + P2 controller support for DualSense, Xbox, Switch / Switch 2 Pro, and SDL-compatible controllers.
- **Built-In Shader Pre-Warmer (`--warm-shaders`):** Pre-compiles recorded shader variants and Vulkan pipelines before launch to eliminate gameplay stutters.
- **High-Throughput Vulkan Renderer Optimisations:** Asynchronous Vulkan command replay, UBO and descriptor pointer caching, integer texture memoisation, incremental dynamic pipeline state diffing, and batched draw recording for significantly higher base FPS in 1080p, 1440p, and 4K.
- **Custom Orbitals Station `F1` Menu & Original Artwork:** Deep-space indigo, sky-cyan, and solar-coral `F1` menu motif, original twin-orbit starburst icon, `OrbitalsLauncher.exe`, and native SDL3/ImGui Setup Wizard + uninstaller.
- **Clean Zero-Config Defaults:** Fresh installs always launch at `1920x1080` windowed with safe hardware-agnostic settings; no copyrighted game files, saves, or developer `.ini` files are ever bundled.
