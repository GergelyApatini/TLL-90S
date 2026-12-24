# TLL90S Level – web app for the JINGYAN TLL-90S digital protractor

A single-page web app that reads the **TLL-90S dual-axis digital angle protractor** over Bluetooth Low Energy and turns it into a machine-leveling toolkit: live values, bubble level, 3D plate, leveling-foot guide, flatness/straightness mapping, logging and reports.

No installation or build step – it is plain HTML/JavaScript. It runs in any browser with **Web Bluetooth**: **Bluefy** on iPhone/iPad, **Chrome** on Android and desktop.

> Unofficial project, not affiliated with JINGYAN. Check important measurements against the level's own display.

## Contents
- [Hardware you need](#hardware-you-need)
- [Level and adapter settings](#level-and-adapter-settings)
- [Install / host it](#install--host-it)
- [Using the app](#using-the-app)
- [How the measurements work](#how-the-measurements-work)
- [Troubleshooting](#troubleshooting)
- [Files, data and privacy](#files-data-and-privacy)
- [Roadmap](#roadmap)

## Hardware you need
- A TLL-90S level.
- A **Bluetooth Low Energy serial adapter** plugged into the level's serial port (mini-USB-style serial socket or the 6P6C RS-485 socket). Tested with an **SVBT1256** adapter (services FFE0/FFE1 and FF10). Other transparent BLE UART modules (HM-10, JDY-08, Nordic UART) should work too.
- Bluetooth *Classic* (SPP) adapters do **not** work with web browsers or iPhone.
- The adapter does not show up in the phone's own Bluetooth settings – that is normal for BLE devices. Pick it in the app.

## Level and adapter settings
On the level hold **Angle/Set** for 3 s → **COMMUNICATION**, then set:

| Setting | Value |
|---|---|
| PORT | the socket the adapter is plugged into (USB-style serial socket → *USB*, 6-pin telephone-style socket → *RS-485*) |
| TX MODE | *REPLY* (Modbus RTU, used during development) or *AUTO* (the level streams text; also supported) |
| ADDRESS | 001 (must match the app's Setup → Modbus address) |
| BAUD RATE | must equal the adapter's fixed speed – **19200** for the SVBT1256 |

Power-cycle the level after changing the baud rate. A wrong baud rate shows up as random bytes or no data at all (see Troubleshooting).

## Install / host it
Web Bluetooth only works on **HTTPS** pages, so the files must be hosted.

**GitHub Pages (free)**
1. Create a public repository and upload `tll90s.html` (rename it to `index.html` for a shorter link), `manifest.webmanifest`, `sw.js`, `icon.svg` and this `README.md`.
2. On the GitHub *website* (not the app): *Settings → Pages → Deploy from a branch → main / (root) → Save*.
3. After a minute or two open `https://<user>.github.io/<repo>/` (or `.../tll90s.html`) in Bluefy / Chrome.
4. To update: upload the new file with the same name; reload with `?v=2` (any new number) at the end of the address if the old version is still cached. The version number is shown next to the title.

Only `tll90s.html` is required. The other files add the app icon and offline use.

## Using the app
The bottom bar has the main tabs; **More** holds Log, Bluetooth and Setup. The coloured dot next to the status shows the connection: red = not connected, orange = connected but no data, green = receiving data. **Demo** (top right) simulates a level so you can try everything without hardware.

### Values
Live X/Y angle in degrees, mm/m, arcseconds or % slope (Setup → Units; "Same as the level" follows the level's own display unit). A green **LEVEL** badge appears when all active axes are within the tolerance. A 60-second trace shows the stability, with min/avg/max of the last 30 s. **Tap the number to show it full screen** (the background turns green when level). **Hold** freezes the number, **Zero** sets a relative zero, **Save reading** stores the value in the Log with a Before/After/Check tag and a note. "Steady" appears when the reading has settled.

### Bubble
A graduated circular vial with labelled rings, tick marks and a dashed tolerance ring. Rings and ticks use the unit you choose (degrees, mm/m, arcseconds or % slope – quick selector on the tab). The tolerance can be set from **0.01 mm/m** (logarithmic slider or typed value) in any unit. **Tap the bubble for full screen.**

### 3D
A 3D plate that tilts with the level (exaggeration slider), with X (red), Y (green) and Z (blue) axes and the leveling feet. Drag to rotate/tilt, pinch to zoom, two fingers to move, *Reset view*.

### Feet
Set the number of feet (3–8), the machine length and width, and place the feet by dragging or by typing the spacing in mm from foot 1. The app shows how much to **raise or lower** each foot. Tap a foot (or use the dropdown) to choose the **reference foot**; "auto" uses the highest foot. **Guided leveling** names the foot to adjust, shows the amount in mm and in turns (enter your thread pitch) and can speak the instruction. Machines (layout, size, tolerance, pitch, reference) can be saved by name.

### Map – flatness and straightness
Measures how flat a table is. Choose columns, rows and the step distance, start at the front-left corner and follow the on-screen guide to each point; keep the level in the same orientation. **Record** each point or tick **Auto-capture** (records once the level is steady). Tap a point to see its name, slopes and height; **Re-measure selected point** repeats one. When all points are recorded the app computes the surface, removes the best-fit plane and shows a colour map, a rotatable 3D surface (relief slider), peak-to-valley and RMS flatness in µm, and the highest and lowest point. Export to CSV. **Set Rows to 1** to measure the straightness of a single line (for example a guideway) – the result is a profile chart.

### Log
Saved readings with tags and notes; export as CSV, or **Copy report** (readings, before→after change and the latest flatness result) as text to paste into an e-mail or document.

### Bluetooth
Scan and choose the adapter, see the data channels (the app listens on all of them; choose the channel that carries the level's data), live raw data, a timestamped capture to copy for support, the connection log, the **Level output mode** (auto-detect / text / Modbus) and a **baud rate helper** that remembers which speeds you tried.

### Setup
Units, **refresh rate** (2–20 readings/s in Modbus mode; smoothing 1 = no averaging = fastest display; in AUTO text mode the level sets the rate), smoothing, beep and voice when level, theme (light/dark), **axis calibration** with pictures (lift the right end, then the far edge by about 2° – the app sets the invert switches), axis invert, single/dual mode handling (*Axis display*, or **Learn single/dual detection**: tap the two buttons while the level is in each mode and the app follows the level's mode register), gyro/tilt mode, Modbus address, **backup/restore** of all settings and data.

## How the measurements work
**Reading the level.** In *REPLY* mode the app polls Modbus registers 0x0064–0x006D (mode, format, X, Y, gyro, temperature) every 250 ms. Angles are 32-bit signed values in 0.001°; when the level shows mm/m or %, the app converts using the format register. In *AUTO* mode it parses the text lines the level streams (`DUAL X:… DUAL Y:…`, `SING:…`, `GYRO:…`).

**Leveling feet.** For a foot at position (x, y) from the machine centre the height difference is `x·tan(θx) + y·tan(θy)`. The reference foot stays; every other foot is raised or lowered by the difference.

**Flatness map.** At every grid point the level gives slopes along X and Y. Height steps between neighbours are `step × average tan(slope)`; all steps are combined in a least-squares fit, then the best-fit plane (also removing the level's zero offset) is subtracted. Peak-to-valley is max − min of the residuals. Uncertainty grows with step size and grid size – roughly ±0.005° of accuracy per 100 mm step is a few µm per step.

## Troubleshooting
| Symptom | Cause / fix |
|---|---|
| Page shows the repository README | Pages serves `index.html`; rename the file or add `/tll90s.html` to the address |
| *Error: undefined / Request payload could not be parsed* | An old version sent numeric service IDs; use v6 or newer |
| Adapter not listed | It is Bluetooth Classic, or already connected to another app (close it) |
| Connected, random bytes like `ff 98 …` or "unreadable data" | Level and adapter baud rates differ (19200 for the SVBT1256); power-cycle the level after changing it |
| Connected, no data at all | Wrong baud rate in REPLY mode, wrong address, or wrong Data-in channel (Bluetooth tab) |
| Values off by a factor of 10 | Fixed in v12 – the app converts from the level's mm/m or % format |
| Single/dual axis shown wrongly in Auto | Setup → *Learn single/dual detection* (shows the live mode register); or force *Axis display* to single or dual |
| Bubble/plate moves the wrong way | Run Setup → axis calibration, or toggle Invert X / Invert Y |
| Old version after upload | Add `?v=<new number>` to the address; the version shows next to the title |

## Files, data and privacy
| File | Purpose |
|---|---|
| `tll90s.html` (or `index.html`) | The whole app |
| `manifest.webmanifest`, `icon.svg` | Home-screen name and icon (optional) |
| `sw.js` | Offline copy of the page (optional) |

All settings, machine profiles, log entries and map data are stored **only in your browser** (localStorage) for that web address. Nothing is sent anywhere. Changing the address or browser starts empty – use **Setup → Export settings & data** first and **Import** afterwards.

## Roadmap
- Several levels on one RS-485 bus
- Photos and PDF export in the report
- Imperial units for feet and map distances
- Flat/vertical (plumb) mode
- Write the buzzer/alarm settings from the app (needs the vendor's register map)

## Credits
Register map and menu options from the TLL90S user manual. Built with plain HTML, JavaScript, Canvas and the Web Bluetooth API.
