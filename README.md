# h11_ABE_Display_Updater

VESC Tool package (`h11_display_iap_updater.vescpkg`) and custom display firmware (`h11Display_vesc.bin`) for flashing compatible e-scooter displays directly through a **VESC controller** — no external ST-Link or USB-UART adapter required.

Replaces the restricted Stock ABE firmware on **Hitway H11 / H10** and **Ausom DT2 / DT2 Pro** displays with the **VESC Display Edition** (`h11Display_vesc.bin`) or **Unlocked Stock** (`h11Display_unlocked.bin`), unlocking full live speed readout (`0–199+ km/h`), unlocked P-settings, **NFC Re-Lock**, Park mode, custom boot animation, and VESC-aware status icons.

![H11 Display Hardware](media/h11_display_104pct_all_symbols_active.jpg)

---

## Differences Compared to Stock ABE Firmware

| Area | Stock ABE (`h11Display_fullDump_clean.bin`) | VESC Display Edition (`h11Display_vesc.bin`) |
|---|---|---|
| **Speed Readout** | Capped at `22 km/h` | Real live speed readout (`0–199+ km/h`) |
| **P-Settings Menu** | Heavily restricted (basic entries only) | 15 unlocked P-settings (`P01`–`P23`); skips unused entries |
| **Startup View** | Starts in `TRIP` view | Starts in `ODO` view |
| **Boot Animation** | Standard plain startup | Progressive battery bar, blue rings & Matrix ODO decode |
| **Park Mode (`P`)** | Disabled / not active | Enabled (`PARK` mode with 30 s inactivity auto-park) |
| **NFC Re-Lock** | Unlock only (must power off to lock) | Tap a paired `P18` NFC tag again while stationary (`0 km/h`, `2.5 s` cooldown) to re-lock & Park |
| **Bluetooth Icon** | Blinks continuously when idle | OFF when disconnected, solid ON when connected |
| **Kickstart & Lock Icons** | Standard stock behavior | Kickstart shoe mirrors `P09`; Lock icon only during PIN / NFC |
| **Warning Triangle** | Standard fault indicator only | Solid ON when Traction Control (`P17`) is OFF; blinks on faults |

---

## Quick Start

> [!IMPORTANT]
> **Hardware Check:** The updater works with compatible UART-bootloader displays (**Hitway H11 / H10**, **Ausom DT2 / DT2 Pro**, and similar models). Always flash firmware matching your exact display — see [REFERENCE.md](REFERENCE.md) for compatibility details.

1. **Power on the VESC** (**keep the display powered off!**).
2. Install **`h11_display_iap_updater.vescpkg`** via **VESC Packages → Load Custom → Install**.
3. Reconnect and open the package UI (**Mobile:** `AppUi` tab · **Desktop:** `Tools → Open Qmlui App → Run / Window`).
4. Click **1. VESC Ping**, select a `.bin` from `firmware/` via **2. Select .bin**, and click **3. Trigger & Flash**.
5. Immediately **press and hold the display power button continuously until 100 %** and reboot (approx. 60–70 s).
6. Uninstall the updater package and re-enable your riding LispBM script (e.g. **[h11_VsettLisp_M0D](https://github.com/up2smoke/h11_VsettLisp_M0D)**).

> [!WARNING]
> **Userdata Reset:** All display userdata (**PIN, NFC tags, P-settings, App-Lock & odometer**) is erased during the update.

### Flash Demo (shortened)

![H11 Display Updater Flash Demo](media/flash_demo.gif)

---

## Technical Reference

For the full **P-Settings table (`P01`–`P23`)**, VESC Lisp integration mapping, hardware compatibility matrix, repository contents, and recovery/resume tips, see:

- **[Technical Reference (`REFERENCE.md`)](REFERENCE.md)** — P-Settings, Compatibility, Firmware Images & Troubleshooting

---

## Companion Projects

- **[up2smoke/h11_VsettLisp_M0D](https://github.com/up2smoke/h11_VsettLisp_M0D)** — Extended VESC LispBM riding script (VESC Firmware v7) to use all features of `h11Display_vesc.bin` (`0–199+ km/h`, `P11`/`P12` live dual-motor power split, `P17` traction control, and Park mode).
- **[up2smoke/ABE_Control](https://github.com/up2smoke/ABE_Control)** — Optional ESP32-S3 companion controller for lighting, turn signals, brake light, WLED ambient LEDs, and BLE-to-CAN Smart-BMS bridge.

---

## Safety Disclaimer

Flashing custom display firmware carries inherent risks (including bricking unsupported display hardware or erasing stored userdata). Unlocking speed readouts and P-settings may affect compliance with local road regulations (e.g. eKFV / ABE). Always verify display compatibility before flashing and comply with local laws. Use at your own risk.
