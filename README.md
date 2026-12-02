<p align="center">
  <img src="logo.png" alt="Longbow2x64 Logo" width="180" />
</p>

# Longbow2x64 Release

[![Release](https://img.shields.io/badge/Release-v0.1%20BETA-brightgreen.svg?style=for-the-badge)](https://github.com/amalahama/Longbow2x64-Release/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2011%20Native-blue.svg?style=for-the-badge)](https://github.com/amalahama/Longbow2x64-Release)
[![Renderer](https://img.shields.io/badge/Renderer-DirectX%2011%20%2B%20SDL3-green.svg?style=for-the-badge)](https://github.com/amalahama/Longbow2x64-Release)
[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/amalahama)

Welcome to the official public release repository for **Longbow2x64**, a modern Windows 11 compatibility runtime and binary patcher for **Jane's Longbow 2** (v2.09F).

**Longbow2x64** runs *Jane's Longbow 2* directly on modern 64-bit Windows via a built-in **DirectX 11 + SDL3** backend—no legacy 3Dfx/DirectDraw wrappers required—featuring **Hor+ Widescreen 3D** and Virtual Cockpit views, centered **4:3 2D cockpit** panels with seam-free MFD rendering, smooth jitter-free cockpit head tracking, high-FPS rocket ballistics fixes, SDL3 audio & input/HOTAS support, and full compatibility across **Instant Action**, **Single Mission**, **Campaign**, and **Training** modes in both **NTC** and **AZR** theaters.

---

## Screenshots

<p align="center">
  <img src="SCREENSHOTS/Screenshot1.jpg" alt="Longbow2x64 Virtual Cockpit Widescreen" width="49%" />
  <img src="SCREENSHOTS/Screenshot2.jpg" alt="Longbow2x64 Exterior Widescreen" width="49%" />
</p>
<p align="center">
  <img src="SCREENSHOTS/Screenshot3.jpg" alt="Longbow2x64 2D Cockpit and MFDs" width="98%" />
</p>

---

## Key Features

* **Built-In DirectX 11 Graphics Backend (No External Wrappers Required)**:
  Replaces both legacy DirectDraw 2D menus/briefings and 3Dfx `glide2x.dll` rendering natively on DirectX 11 with MSAA-clean geometry and proper palette switching across NTC and AZR theaters.
* **Widescreen 3D & Jitter-Free Virtual Cockpit**:
  Expands 3D external and Virtual Cockpit views seamlessly to native widescreen aspect ratios (`Hor+`) with widened sky/horizon geometry, `92°` Virtual Cockpit FOV so MFDs and HUD stay visible together, and 32-bit smooth trigonometry/head tracking free of 16-bit jitter.
* **Crisp Centered 4:3 2D Cockpits & Clean MFD Cursors**:
  Preserves sharp 4:3 framing for 2D cockpit views and menus while fixing legacy chroma-key transparency seams and Glide LFB MFD cursor trails across all helicopters and flight modes.
* **CPU-Speed Rocket Ballistics & Smooth Keyboard Controls**:
  Fixes modern-CPU rocket impact drift and adds framerate-independent `~50 Hz` held-key cyclic, collective, and rudder response when flying with Keyboard mode enabled.
* **SDL3 Audio, Input & Clean Windows Exit**:
  Replaces Miles Sound System (`mss32.dll`) with SDL3 44.1 kHz stereo audio, bridges DirectInput (`dinput.dll`) keyboard/mouse/joystick/HOTAS axes via SDL3, and exits cleanly back to Windows without hanging.

---

## Installation Instructions

> **Prerequisite**: You must own an original copy of **Jane's Longbow 2** (v2.09F) already installed on your PC (folder containing `LB2.EXE` and `.DLE` modules).

1. Download **`Longbow2x64-v0.1-BETA.zip`** from the [Releases](https://github.com/amalahama/Longbow2x64-Release/releases) page (or via the **Releases** panel on the right).
2. Extract **`Longbow2x64.exe`** and **`Longbow2x64.dll`** directly into the root folder of your *Jane's Longbow 2* installation (alongside `LB2.EXE`). No original game files are overwritten, and all runtime dependencies (`SDL3`, C/C++ runtime) are statically linked inside `Longbow2x64.dll`.
3. Launch **`Longbow2x64.exe`**.

### Command-Line Options & Shortcuts

* `--windowed` — Start in windowed mode instead of borderless fullscreen.
* `--width <W> --height <H>` — Set initial window dimensions (e.g., `--width 1280 --height 720`).
* `--no-vsync` — Disable VSync.
* `--no-rocket-fix` — Disable the modern-CPU rocket trajectory fix.
* `Alt+Enter` or `F11` — Toggle borderless fullscreen / windowed mode at runtime.

---

## Support & Donations

If you enjoy **Longbow2x64** and would like to support ongoing development, bug fixes, and future releases, donations are greatly appreciated:

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/amalahama)
