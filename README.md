# H11 Display Updater

VESC Package (**LispBM + QML UI**) for flashing compatible scooter display firmware directly through a VESC controller (USART1 `PA9/PA10` @ `115200 baud, 8N1`) — no external ST-Link or USB-UART adapter required.

## Compatibility
* **Updater itself:** Works with similarly built UART-bootloader scooter displays — e.g. **Hitway H11 / H10**, **Ausom DT2 / DT2 Pro**, as well as certain **VSETT (9/10)**, **Kaabo (Mantis 10)**, **IO Hawk (Legend / Legacy)**, and **Zero** displays *(always use firmware matching your exact display hardware!)*.
* **Included firmwares (`firmware/`):**
  * `firmware/h11Display_fullDump_clean.bin` — **Clean Stock ABE** firmware (**Hitway H11 only**, clean factory NVRAM: ODO `0`, PIN `0000`, no lock/BLE binding).
  * `firmware/h11Display_vesc.bin` — **VESC Display Edition** firmware (verified on **Hitway H11 / H10** and **Ausom DT2 / DT2 Pro**; may work on other similar displays, untested).

![H11 Display Hardware](media/h11_display_104pct_all_symbols_active.jpg)

## VESC Display Edition Features (`h11Display_vesc.bin`)
* **Unlock Speed Limit & P-Settings:** Real live speed (`0–99+ km/h`), starts in `ODO` view, skips unused entries (`P05`, `P08`, `P10`, `P13`, `P14`, `P20–P22`). Active P-settings:
  * `P01:` CustomBit
  * `P02:` Speed unit (`km/h` / `mph`)
  * `P03:` Battery voltage (`24–72V`)
  * `P04:` Auto-sleep timer (`0–60 min`)
  * `P06:` Wheel size (`8.0–15.0"`)
  * `P07:` Motor magnets (`10–50`)
  * `P09:` Zero-Start / Kickstart (`0` / `1`)
  * `P11:` E-Brake / Regen (`0–5`)
  * `P12:` Soft start (`1–5`)
  * `P15:` Low-voltage cutoff (`30.0–65.0V`)
  * `P16:` ODO reset
  * `P17:` Traction control / Cruise (`0` / `1`)
  * `P18:` NFC tag add / clear
  * `P19:` Display brightness (`1–3`)
  * `P23:` PIN / lock
* **Custom Boot Animation:** Progressive battery bar, blue rings, and Matrix ODO decode on startup.
* **Park Mode:** Enabled (`PARK` mode / 30 s inactivity auto-park).
* **Smart VESC Status Icons:**
  * **Bluetooth icon:** Off when disconnected, solid ON when connected (no 24/7 idle blinking).
  * **Kickstart shoe icon:** Mirrors `P09` (`ON` = Kickstart active, `OFF` = Zero-Start active).
  * **Warning triangle:** Solid ON when Traction Control (`P17`) is OFF (`0`), blinks on real controller/system faults.
  * **Lock icon:** Shown exclusively during PIN / NFC unlock.

## Repository Contents
* `h11_display_iap_updater.vescpkg` — Ready-to-install VESC Tool package.
* `firmware/h11Display_fullDump_clean.bin` — Clean Stock ABE firmware (**Hitway H11 only**, 64 KB full image).
* `firmware/h11Display_vesc.bin` — VESC Display Edition firmware (**Hitway H11 / H10** & **Ausom DT2 / DT2 Pro**, 64 KB full image).

## Status / Tested Hardware
> **Verified on real H11 display & VESC (`UBOX_SINGLE_80` via TCP `Port 65102` & Android BLE):** Full 56-page flash (`0x08002000 .. 0x08008FFF`) + finalize & reboot tested and verified via QML / `.vescpkg`.

## How to Flash (inside VESC Tool)
1. **Power on the VESC controller first** (**keep the display powered off!**).
2. In VESC Tool go to **VESC Packages → Load Custom → Install** and select `h11_display_iap_updater.vescpkg`.
3. Open **VESC App**:
   * **Mobile:** Reconnect and open the **`AppUi`** tab.
   * **Desktop:** Reconnect and open **Tools → Open Qmlui App** → **Run** / **Window**.
4. Click **1. VESC Ping** (`✓ VESC LispBM reachable`), choose a 64 KB `.bin` from `firmware/` via **2. Select .bin**, and click **3. Trigger & Flash**.
5. Immediately press and **hold the display power button continuously until 100% is reached** and the display reboots (approx. 60–70 s over TCP). If a page fails after 3 retries, briefly release the power button, hold it again, and click **3. Resume**.
6. Afterwards, uninstall the updater package (or re-enable your riding LispBM script, e.g. **[h11_VsettLisp_M0D](https://github.com/up2smoke/h11_VsettLisp_M0D)**).

> **WARNING:** All userdata stored on the display (**PIN, NFC tags, P-settings, App-Lock & odometer**) will be erased during the update!

## Flash Demo (shortened)
![H11 Display Updater Flash Demo](media/flash_demo.gif)

## Recommended VESC Lisp Script
To use all features of `h11Display_vesc.bin` (`0–99+ km/h` speed readout, `P11`/`P12` live dual-motor power split, `P17` traction control, and Park mode) on VESC Firmware v7, check out **[h11_VsettLisp_M0D](https://github.com/up2smoke/h11_VsettLisp_M0D)**.