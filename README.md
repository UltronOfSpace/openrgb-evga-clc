# OpenRGB EVGA CLC Controller

OpenRGB controller driver for **EVGA CLC liquid coolers** (CLC 120, 240, 280, 360) based on the Asetek 690LC platform.

No existing RGB software — not OpenRGB, SignalRGB, or Aura Sync — supports the EVGA CLC cooler's pump LED. This driver fixes that.

## Features

- **Fixed color** — set any RGB color on the pump LED
- **Fading** — smooth transition between two colors
- **Blinking** — flash with configurable speed
- **Rainbow** — EVGA-specific rainbow mode (6 speed levels)
- **Color calibration** — per-device R/G/B scaling saved in `OpenRGB.json` to match other devices

## Device Info

| Property | Value |
|----------|-------|
| USB VID | `0x2433` (Asetek) |
| USB PID | `0xB200` |
| Protocol | Asetek 690LC (USBXpress bulk transfers) |
| Endpoints | Write: `0x02`, Read: `0x82` |

## Installation

### Pre-built (recommended)

1. Download the latest release from [Releases](https://github.com/UltronOfSpace/openrgb-evga-clc/releases)
2. Replace `OpenRGB.exe` in your OpenRGB installation directory
3. Install the WinUSB driver for your cooler (see below)
4. Run OpenRGB as Administrator

### Build from source

1. Clone the [OpenRGB source](https://gitlab.com/CalcProgrammer1/OpenRGB)
2. Copy the `src/` folder contents into `Controllers/EVGACLCController/`
3. Build OpenRGB normally — the build system auto-discovers new controllers

#### MSYS2/MinGW build (Windows)

```bash
pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-qt5-base mingw-w64-x86_64-qt5-tools mingw-w64-x86_64-libusb mingw-w64-x86_64-hidapi mingw-w64-x86_64-mbedtls
cd OpenRGB
qmake-qt5 OpenRGB.pro
make -j$(nproc)
```

## Windows Driver Setup

The EVGA CLC uses a proprietary Asetek CCVI driver by default. OpenRGB needs WinUSB to communicate with the device.

1. Download [Zadig](https://zadig.akeo.ie/)
2. Run Zadig as Administrator
3. Go to **Options > List All Devices**
4. Select **690LC** from the dropdown
5. Set the target driver to **WinUSB**
6. Click **Replace Driver**

> **Note:** This replaces the EVGA Flow Control driver. To revert, uninstall the device in Device Manager and let Windows reinstall the original driver.

## Color Calibration

The EVGA CLC pump LED has a warm phosphor bias — white appears yellowish compared to most GPU and motherboard LEDs. The driver includes configurable color calibration to compensate.

### Default calibration

| Channel | Scale | Effect |
|---------|-------|--------|
| R | 20% | Reduces red output |
| G | 20% | Reduces green output |
| B | 100% | Full blue (no change) |

This produces a neutral white that matches typical GPU LEDs (e.g., ASUS TUF series).

### Custom calibration

Edit `OpenRGB.json` (found in `%APPDATA%\OpenRGB\`):

```json
"EVGA CLC": {
    "Calibration": {
        "R_Scale": 20,
        "G_Scale": 20,
        "B_Scale": 100
    }
}
```

Set all values to `100` to disable calibration and send raw colors.

## Protocol Reference

Based on [liquidctl's Asetek 690LC documentation](https://github.com/liquidctl/liquidctl/blob/main/docs/asetek-690lc-guide.md).

| Command | Byte | Purpose |
|---------|------|---------|
| `0x10` | Config | Set color, mode, intervals, alert |
| `0x14` | Status | Read firmware version, temps, fan/pump RPM |
| `0x23` | Rainbow | Set rainbow speed (0=off, 1-6) |

### Initialization (USBXpress)

```
control_transfer(0x40, 0x00, 0xFFFF, 0x0000)  // Open
control_transfer(0x40, 0x02, 0x0002, 0x0000)  // Clear-to-send
control_transfer(0x40, 0x02, 0x0001, 0x0000)  // Flush (before each command)
```

### Fixed color packet (command 0x10)

```
[0x10, R, G, B, 0, 0, 0, 0xFF, 0, 0, 0x2D, 0, 0, 0x01, 0, 0, 0, 0, 0x01]
```

## Upstream Status

Submitted as [OpenRGB PR #81](https://github.com/CalcProgrammer1/OpenRGB/pull/81). Pending review by the OpenRGB maintainer.

## License

GPL-2.0-or-later (same as OpenRGB)
