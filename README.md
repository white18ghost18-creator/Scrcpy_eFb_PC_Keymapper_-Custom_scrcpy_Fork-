> [!NOTE]
> **This repository is a custom fork of [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) (`v5.0.1`) modified with a native C multi-touch keyboard mapper for playing eFootball on PC.**

# Scrcpy eFootball PC Keymapper (`scrcpy` v5.0.1 Fork)

<img src="app/data/scrcpy.svg" width="128" height="128" alt="scrcpy" align="right" />

A custom build of **scrcpy** modified at the input-manager level (`app/src/input_manager.c` and `app/src/input_manager.h`) to bypass single-pointer limitations during screen mirroring and map PC keyboard inputs to simultaneous multi-touch Android events for **eFootball**.

[![Windows](https://img.shields.io/badge/Windows-MSYS2_UCRT64-blue?style=for-the-badge&logo=windows)](#build-instructions-windows-msys2-ucrt64)&nbsp;
[![Android](https://img.shields.io/badge/Android-5.0%2B_(API_21%2B)-brightgreen?style=for-the-badge&logo=android)](#prerequisites)&nbsp;
[![License](https://img.shields.io/badge/License-Apache_2.0-orange?style=for-the-badge)](#license)

---

## Why This Fork Exists

Stock `scrcpy` only injects one virtual finger/mouse pointer at a time, making fast-paced mobile football controls impractical on a laptop keyboard—especially when playing on a device with a damaged display. This fork injects independent `pointer_id` touch streams so directional movement (`WASD`), holding sprint (`Shift`), and triggering passes/shots (`J`, `Space`, `I`, `P`) work simultaneously without dropping joystick input.

---

## eFootball Controls & Keymap

Click inside the `scrcpy` mirror window to focus it, then press **`F8`** to toggle the custom keymapper ON or OFF.

| Key | eFootball Action | Input Behavior |
| :--- | :--- | :--- |
| **`W`** | Move Up | Multi-touch virtual joystick (8-way diagonal vector math, `122px` radius) |
| **`A`** | Move Left | Multi-touch virtual joystick |
| **`S`** | Move Down | Multi-touch virtual joystick |
| **`D`** | Move Right | Multi-touch virtual joystick |
| **`Shift` (Hold)** | Dash / Sprint | Sustained touch press while held |
| **`J`** | Pass | Independent multi-touch tap/hold |
| **`Space`** | Shoot | Independent multi-touch tap/hold |
| **`I`** | Through Ball | Independent multi-touch tap/hold |
| **`P`** | Pause | Independent multi-touch tap |
| **`F8`** | **Controller ON / OFF** | Toggles custom keymap injection (switches between gaming mode and normal typing) |
| **`Esc`** | **Emergency Exit** | Immediately releases all active touch pointers and exits |

> **Screen Resolution Note:** Default touch coordinates are calibrated for a `2340×1080` landscape layout (joystick center at `(405, 952)` with a `122px` radius). If your device uses a different resolution or custom button layout, adjust the coordinate constants in `app/src/input_manager.c` and recompile.

---

## Prerequisites

- **Android Device:** Android 5.0+ (API 21+) with **USB debugging** enabled in Developer Options.
  - *Xiaomi / MIUI / HyperOS users:* Also enable **USB debugging (Security Settings)** and reboot the device so `INJECT_EVENTS` permission is granted.
- **Windows PC:** [MSYS2](https://www.msys2.org/) (`UCRT64` environment) for compiling the custom C client.
- **Matching Server Binary:** `scrcpy-server` (`v5.0.1`).

---

## Build Instructions (Windows MSYS2 UCRT64)

1. **Clone this repository** inside your **MSYS2 UCRT64** terminal:
   ```bash
   git clone [https://github.com/white18ghost18-creator/Scrcpy_eFb_PC_Keymapper_-Custom_scrcpy_Fork-.git](https://github.com/white18ghost18-creator/Scrcpy_eFb_PC_Keymapper_-Custom_scrcpy_Fork-.git)
   cd Scrcpy_eFb_PC_Keymapper_-Custom_scrcpy_Fork-
```
### 📖 **Full Keymap & Calibration Guide:** [KEYMAP_AND_COORDS.md](KEYMAP_AND_COORDS.md)
