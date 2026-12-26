# VODKA (RIP Archive — Up to v0.8.1)

![Status](https://img.shields.io/badge/status-archived_%2F_RIP-red)
![Last Version](https://img.shields.io/badge/version-v0.8.1-blue)
![Platform](https://img.shields.io/badge/platform-Windows_x64_%7C_Linux_(Experimental)-lightgrey)
![Direct3D 12](https://img.shields.io/badge/API-Direct3D_12-0078D4)
![No Game Files](https://img.shields.io/badge/game_files-NOT_INCLUDED-brightgreen)

> **⚠️ Important Notice & Disclaimer**
> - **This repository does NOT host, distribute, or link to any leaked Xbox or PlayStation GTA 6 (cyberleak) files**, game assets, binaries, saves, caches, or proprietary SDKs.
> - **RIP / Archive:** The original VODKA repository by **skuza** was taken down and discontinued. This repository is preserved as an archive/rip of the original project, covering updates up to **v0.8.1**.
> - This project is completely independent and is not affiliated with or endorsed by the game's developer or publisher. You must supply your own legally obtained copy of the Xbox Series title.

---

## About

**VODKA** is a standalone Windows x64 fork of `larp`—an Xbox Series compatibility layer built to optimize frame rates, VRAM usage, and PC setup. Rather than shipping original game code or assets, it relies on hand-written replacement HLSL shaders and translation output (`shaders/replace/README.md`).

### Archive Scope (Up to v0.8.1)
This rip preserves VODKA up through **Update v0.8.1**, which focused on:
- **Launcher DLL fixes:** Skipping local proxy DLLs (like `winmm.dll`) inside the Windows launcher while still allowing mods in-game.
- **Ultrawide improvements:** Better native resolution handling for `3840×1600`, `5120×2160`, and `5120×1440` displays via built-in VI-Ultrawide.
- **Existing shader cache compatibility:** Preserving compatibility with the v0.8.0 runtime and shader cache.

---

## System Requirements

| Component | Requirement |
| --- | --- |
| **OS** | Windows 10/11 x64 (Linux support is experimental via GTK 3 + WebKitGTK 4.1) |
| **CPU** | x86-64-v3 with AVX2 |
| **GPU** | NVIDIA RTX (tested) or AMD Radeon RX 6000+ / RDNA 2+ (experimental) |
| **VRAM** | 8 GB minimum |
| **Graphics API** | Direct3D 12 (Enhanced Barriers, SM 6.6, Resource Binding Tier 3, 32-lane waves; DXR for ray tracing) |
| **Runtimes** | D3D12 Agility SDK `1.620.2`, Edge WebView2 (GUI launcher), optional DLSS / FSR / XeSS / Streamline / SDL3 |

> **AMD Note:** Radeon support is experimental. Start with FSR and frame generation turned off. On RX 6000/9000 or unrecognized cards, the car glass prepass is skipped by default; you can force-disable it with `LARP_AMD_GLASS_PREPASS=0`.

---

## Quick Start

1. **Get the files:** Use either the installer (`VODKA-Setup.exe`) or the portable archive (`vodka-win64.zip`), and always verify against `SHA256SUMS.txt` using PowerShell:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\vodka-win64.zip
   ```
2. **Portable mode (optional):** Place an empty `vodka-portable.txt` next to `vodka-launcher.exe` before first launch to keep settings local.
3. **Launch & configure:**
   - Open `vodka-launcher.exe` and point **Settings → Launcher → Folders** to your own Xbox Series game dump.
   - Let the launcher fetch required runtimes (or manage them under **System → Runtimes**).
   - Pick a **Console quality** profile (`Series S` or `Series X`) and a **Quality preset**, adjust resolution/HDR under **Settings → Display**, and click **Play**.

### CLI Example
```powershell
.\scripts\get-runtimes.ps1 -Components D3D12,DLSS,Streamline,MFG,FSR,SDL3
$env:LARP_DLSS_PATH = Join-Path $PWD.Path 'dlss'
$env:LARP_STREAMLINE_DIR = Join-Path $PWD.Path 'streamline'
$env:LARP_MFG_UNLOCKER = Join-Path $PWD.Path 'mfg\MFGUnlocker.dll'
$env:LARP_FSR_PATH = Join-Path $PWD.Path 'fsr'
$env:LARP_RESOLUTION = '1920x1080'
$env:LARP_FRAME_RATE = '60'
.\vodka.exe run 'F:\Games\Xbox Series Title\game_scarlett_master.exe' --execute --console series-s
```

---

## Mods & Workarounds (Field Notes)

Getting mods to stick in VODKA—especially across `larp` / `Kerosene` setups and launcher updates—often takes extra cleanup beyond dropping files in a folder.

- **Use `v0.8.1` where possible:** It addresses core launcher and mod-loading regressions while keeping the Windows launcher from tripping over local proxy DLLs (such as `winmm.dll`) that are meant for the game process.
- **Re-link VISE in the root directory:** Make sure VISE is actually linked/present in the root folder by re-running `Install-VISE.cmd` if loaders stop attaching.
- **Keep native mods and VISE separate:** Disabling native mods does not automatically disable VISE. Luau scripts require `vise-luau.asi`, and conflicting files left behind by manual copies are not always cleaned up by the launcher.
- **Check folder nesting:** Extract `.dll`, `.asi`, plugins, and scripts directly into `mods` (next to `vodka.exe`) or their expected subfolders—double-nested archives are a common silent failure.
- **Check AV / Defender quarantine:** Injectors and proxy DLLs (such as `xinput1_4.dll`) get quarantined frequently; restore or exclude your dedicated VODKA folder if mods vanish after a reboot.
- **Save Luau scripts without UTF-8 BOM:** BOM headers can trigger script parsing errors even when the syntax looks fine.
- **Extra search paths & overrides:** Use `LARP_MODS_DIR` to add a mod search directory on CLI/custom setups, `LARP_NO_MODS=1` to isolate crashes from native mods, and check **System → Logs** for load errors. Remember that ViceHook manages nearby ASI files and duplicate names can be skipped.

---

## Key Features

- **Upscaling & Frame Generation:** Built-in support for DLSS (with **MFG-Unlocker v1.7.3** for 2×–4× frame generation on RTX 20/30/40/50 + Reflex), Intel XeSS FG, and AMD FSR.
- **In-Game Overlays & Hotkeys:**
  - `F9`: Cycle performance overlay (compact / full / off)
  - `F10`: Open Graphics, Display, Controls, Key Bindings, and Advanced menus
  - `F11`: Dismiss/toggle performance alerts
  - `F7`: Toggle first-person view (on supported game versions)
  - `F6`: Lock/unlock cursor · `F5`: Temporary on-foot controls · `Alt+Enter`: Borderless fullscreen
- **HDR & Ultrawide:** Full HDR slider overrides (peak brightness, black level, overall brightness, HUD paper white) and integrated **VI-Ultrawide** support for 21:9, 32:9, and 16:10 monitors.
- **Offline Shader Prewarming:** Pre-translate shaders ahead of time with:
  ```powershell
  .\vodka.exe prepare-shaders 'F:\Games\Xbox Series Title' --prepare-mode full
  ```
- **Controller & KBM Support:** Native/SDL3 PlayStation controller handling, remappable keyboard/mouse bindings, vehicle/aircraft controls, and partial trigger pressure holds (`U`/`O` + `7`/`8`/`9`/`0`).

---

## Troubleshooting & Useful Env Vars

| Variable | Purpose |
| --- | --- |
| `LARP_HITCH_MS=100` | Change the hitch-logging threshold in ms (`0` to disable) |
| `LARP_D3D12_DRED=hw` | Enable hardware breadcrumbs for diagnosing GPU crashes |
| `LARP_HIDE_PAD_CURSOR=1` | Hide mouse cursor when playing with a controller |
| `LARP_AMD_GLASS_PREPASS=0` | Disable car glass prepass on AMD Radeon cards |
| `LARP_HOST_RAM_FLOOR_MB=768` | Skip optional GPU copies when free RAM drops below 768 MiB |
| `LARP_LAZY_PIPELINES=1` | Skip full startup pipeline replay |
| `LARP_REFLEX_CPU_SLEEP=auto` | Control NVIDIA Reflex CPU delay (`auto`, `always`, `never`) |
| `LARP_MODS_DIR=<path>` | Add an extra mod search folder |
| `LARP_NO_MODS=1` | Disable native mod loading |

---

## Building from Source

Requires **Rust** (pinned via `rust-toolchain.toml`), **Visual Studio Build Tools** (C++ x64 + Windows SDK), **x64 DXC**, **Node.js 24**, **pnpm 11**, **WebView2**, and **NSIS** (for the installer).

```powershell
.\scripts\check.ps1                   # Runtime + launcher checks
.\scripts\check.ps1 -Scope Runtime    # Runtime only
.\scripts\check.ps1 -Scope Launcher   # Launcher only
```

---

## Credits & Upstream Projects

- Original VODKA project by **skuza**
- Forked from `larp` / `larpcity` (GPL-3.0-or-later)
- Integrates [Universal MFG-Unlocker](https://github.com/dashdogy/MFG-Unlocker), [VI-Ultrawide](https://github.com/outcome/VI-Ultrawide), and scheduling/diagnostic improvements from `recompdev/Tequila`

---

## Tags / Topics

`#vodka` `#vodka-v081` `#larp-fork` `#xbox-series` `#compatibility-layer` `#direct3d12` `#dlss` `#frame-generation` `#fsr` `#xess` `#ultrawide` `#windows-x64` `#pc-gaming` `#archive` `#no-game-files` `#mods` `#vise`
