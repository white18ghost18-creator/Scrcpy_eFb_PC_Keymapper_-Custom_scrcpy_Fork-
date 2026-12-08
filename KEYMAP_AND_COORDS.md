# Install the required build dependencies:

```bash
pacman -S --needed \
  mingw-w64-ucrt-x86_64-gcc \
  mingw-w64-ucrt-x86_64-meson \
  mingw-w64-ucrt-x86_64-ninja \
  mingw-w64-ucrt-x86_64-pkgconf \
  mingw-w64-ucrt-x86_64-sdl2 \
  mingw-w64-ucrt-x86_64-ffmpeg \
  mingw-w64-ucrt-x86_64-libusb
```
# Place scrcpy-server (v5.0.1) in the repository root and compile:

```bash
meson setup build --buildtype=release -Dcompile_server=false -Dprebuilt_server=scrcpy-server
ninja -C build
(Optional) Bundle runtime DLLs for standalone Windows launch (run scrcpy.exe from Command Prompt or a Desktop shortcut without opening MSYS2):
````

```bash
cp scrcpy-server build/app/
ldd build/app/scrcpy.exe | grep '/ucrt64/bin/' | awk '{print $3}' | xargs -I {} cp -u "{}" build/app/
````
## 🚀 Usage
### 🔌 Wired (USB)
```bash
SCRCPY_SERVER_PATH="$PWD/scrcpy-server" ./build/app/scrcpy.exe --turn-screen-off --stay-awake
```
## 📶 Wireless (Wi-Fi TCP/IP)
### Connect once via USB on the same Wi-Fi network, then unplug after the mirror window opens:

```bash
SCRCPY_SERVER_PATH="$PWD/scrcpy-server" ./build/app/scrcpy.exe --tcpip --turn-screen-off --stay-awake
```
## ⚡ One-Click Windows .bat Launcher
### Save this as launch-efootball.bat for instant launching without typing terminal commands:

## DOS
```bash
@echo off
adb devices
set "SCRCPY_SERVER_PATH=C:\path\to\Scrcpy_eFb_PC_Keymapper_-Custom_scrcpy_Fork-\scrcpy-server"
cd /d "C:\path\to\Scrcpy_eFb_PC_Keymapper_-Custom_scrcpy_Fork-\build\app"
scrcpy.exe --turn-screen-off --stay-awake
```
pause

## 🎯 Coordinate Calibration
Default touch coordinates in app/src/input_manager.c are calibrated for a 2340×1080 landscape display:

Joystick Center: (405, 952)

Joystick Radius: 122px (with normalized diagonal movement)

Independent Pointer IDs: Separate virtual finger IDs (0x1000000000000001 – 0x1000000000000006) prevent action buttons from cancelling joystick movement.

If your device uses a different screen resolution or custom in-game button layout, update the coordinate constants in app/src/input_manager.c and recompile with:

```bash
ninja -C build
```
## ✨ Upstream scrcpy Features
All standard scrcpy capabilities remain intact:

Low-latency screen mirroring (30~120fps) with --turn-screen-off

Audio forwarding (Android 11+)

Screen recording (--record=file.mp4)

Bi-directional clipboard sync and physical HID / OTG / gamepad modes

For full upstream documentation, see the official Genymobile/scrcpy repository.
- [eFootball Keymap & Coordinate Calibration](KEYMAP_AND_COORDS.md)
