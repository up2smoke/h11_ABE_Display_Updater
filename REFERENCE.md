# h11_ABE_Display_Updater — Technical Reference

[← Back to Overview (`README.md`)](README.md)

---

## 1. Hardware Compatibility & Verified Setup

| Component | Compatibility / Details |
|---|---|
| **Updater Package** (`h11_display_iap_updater.vescpkg`) | Works with similarly built UART-bootloader displays — e.g. **Hitway H11 / H10**, **Ausom DT2 / DT2 Pro**, and certain **VSETT (9/10)**, **Kaabo (Mantis 10)**, **IO Hawk (Legend / Legacy)**, and **Zero** displays *(always flash firmware matching your exact display hardware)*. |
| **`firmware/h11Display_fullDump_clean.bin`** | **Hitway H11 only** — Clean Stock ABE 64 KB full image with factory NVRAM (ODO `0`, PIN `0000`, no lock/BLE binding). |
| **`firmware/h11Display_unlocked.bin`** | **Unlocked Stock** 64 KB full image — live speed (`0–199+ km/h`), 16 unlocked P-settings (`P02`–`P23`), `TRIP` startup view, and **NFC Re-Lock** (for stock controllers or standard setups). |
| **`firmware/h11Display_vesc.bin`** | **VESC Display Edition** 64 KB full image — 15 VESC P-settings, `ODO` startup, Matrix boot animation, Clean BLE, **NFC Re-Lock**, and VESC status icons; verified on **Hitway H11 / H10** and **Ausom DT2 / DT2 Pro** (other similar displays may work, untested). |

> [!NOTE]
> **Verified Test Hardware:** Full 56-page flash + finalize & reboot verified on a real **Hitway H11** display with VESC (`UBOX85150`) via TCP (`Port 65102`) and Android BLE.

---

## 2. P-Settings Reference (`h11Display_vesc.bin`)

Unused entries (`P05`, `P08`, `P10`, `P13`, `P14`, `P20–P22`) are skipped automatically for faster navigation.

| P-Setting | Values | Display Function | Integration with `h11_VsettLisp_M0D` |
|---|---|---|---|
| `P01` | `0` / `1` | CustomBit | Optional CAN `0x0A0002` AmbiLight toggle (`ABE_Control`) |
| `P02` | `km/h` / `mph` | Speed unit | Display-side unit conversion |
| `P03` | `24–72 V` | System battery voltage | Display battery bar scaling |
| `P04` | `0–60 min` | Auto-sleep timer | Display auto power-off |
| `P06` | `8.0–15.0"` | Wheel diameter | Dynamically updates Lisp `p06` for speed calculation |
| `P07` | `10–50` | Motor magnets / pole count | Dynamically updates Lisp `p07` for speed calculation |
| `P09` | `0` / `1` | Zero-Start (`0`) / Kickstart (`1`) | Controls Kickstart shoe icon on display (`ON` = Kickstart, `OFF` = Zero-Start) |
| `P11` | `0–5` | E-Brake / Regen setting | Live **Front Motor** current scaling (`0` = 100 %, `1` = 0 %, `2–5` = 25–100 %) |
| `P12` | `1–5` | Soft start setting | Live **Rear Motor** current scaling (`1` = 0 %, `2–5` = 25–100 %) |
| `P15` | `30.0–65.0 V` | Low-voltage cutoff | Display battery gauge reference |
| `P16` | Hold to reset | ODO reset | Resets display odometer |
| `P17` | `0` / `1` | Traction control / Cruise | Live `adc-tc` toggle (`OFF` / `ON`); lights warning triangle solid when `0` |
| `P18` | Add / Clear | NFC tag management | Display NFC unlock + **NFC Re-Lock** (tap paired tag again at `0 km/h` after `2.5 s` cooldown to re-lock) |
| `P19` | `1–3` | Display brightness | Backlight brightness level |
| `P23` | `0000–9999` | PIN / Lock | Display boot PIN lock (Lock icon shown exclusively during PIN / NFC unlock) |

---

## 3. Repository Contents

| File | Description | Target Hardware |
|---|---|---|
| `h11_display_iap_updater.vescpkg` | Ready-to-install VESC Tool package (LispBM + QML UI) | Compatible UART-bootloader displays |
| `firmware/h11Display_fullDump_clean.bin` | Clean Stock ABE firmware (64 KB full image, factory NVRAM) | **Hitway H11 only** |
| `firmware/h11Display_unlocked.bin` | Unlocked Stock firmware (`0–199+ km/h`, 16 P-settings, NFC Re-Lock) | **Hitway H11 / H10** & **Ausom DT2 / DT2 Pro** |
| `firmware/h11Display_vesc.bin` | VESC Display Edition firmware (`0–199+ km/h`, 15 VESC P-settings, Boot-Anim, Clean BLE, NFC Re-Lock) | **Hitway H11 / H10** & **Ausom DT2 / DT2 Pro** |

---

## 4. Flashing Notes & Recovery

- **Power Button Hold:** Keep the display power button pressed continuously from clicking **3. Trigger & Flash** until 100 % and reboot (approx. 60–70 s over TCP; slightly longer over BLE).
- **Resume on Page Error:** Each page is automatically retried up to 3 times. If flashing still stops on a page, briefly release the power button, press and hold it again, and click **3. Resume** to continue directly from the failed page.
- **Post-Flash Cleanup:** Always uninstall `h11_display_iap_updater.vescpkg` (or re-upload your regular riding LispBM script) before riding.
