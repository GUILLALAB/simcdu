# Sim Controller for MSFS – 737 MAX and 747-8 cockpit on your phone (MSFS 2024)

![Sim Controller for MSFS: 737 MAX 8 and 747-8 cockpit on your phone](docs/images/banner.png)

| Live FMC screen | Autopilot (MCP) | Overhead panel |
| :---: | :---: | :---: |
| ![Live FMC screen](docs/images/fmc.png) | ![Autopilot (MCP) panel](docs/images/autopilot.png) | ![Overhead panel](docs/images/overhead.png) |

| Live map | In your hand |
| :---: | :---: |
| ![Live map](docs/images/map.png) | ![Sim Controller in your hand](docs/images/hand_en.png) |

## Supported aircraft

The default MSFS 2024 airliners, detected automatically:

- **Boeing 737 MAX 8**
- **Boeing 747-8** (new in 1.5.0)

## Features

- **FMC**: the live FMC screen with the full keypad
- **MCP**: autopilot buttons with their lights, speed / heading / altitude / vertical speed windows, flight directors, autothrottle, and the FMA
- **Overhead**: electrical, APU, hydraulics, fuel, air conditioning and bleed, anti-ice, IRS, cabin signs, lights
- **Pedestal**: COM radio, transponder, flaps, gear, parking brake, speedbrake, autobrake, EFIS (minimums, baro, ND mode and range)
- **Map**: your aircraft's live position and track

Pro version (separate app, coming soon): FMC check (reads your FMC setup and tells you what is missing or wrong), FMC route on the map, SimBrief flight plan.

## Download

- **Android app**: [Google Play](https://play.google.com/store/apps/details?id=com.lab.simcdu)
- **IOS app**: [Apple Store](https://apps.apple.com/be/app/sim-controller-for-msfs-demo/id6841053475?l=fr-FR&platform=vision#information)
- **PC companion (Sim Controller Bridge)**: [download the latest installer](https://github.com/GUILLALAB/simcdu/releases/latest)
  (file `SimController-Bridge-Setup.exe`)

## Installation

1. Run **SimController-Bridge-Setup.exe** and follow the wizard. The Windows firewall is configured automatically.
   If an older version of the bridge is installed, it is updated in place: your settings are kept.
2. Install the free **MSFS 2024 SDK**, required for the FMC, MCP, pedestal and overhead panel:
   in MSFS, Options > General > Developers > Developer Mode, then in the top bar **Help > SDK Installer**.
   Sim Controller Bridge finds the SDK wherever it is installed (or asks you once where it is).

## Usage

1. Start MSFS and load a flight in the default Boeing 737 MAX 8 or 747-8 cockpit.
2. Open the **Windows Start menu** (Windows key), type **Sim Controller**, and launch **Sim Controller Bridge**. A QR code is displayed.
3. In the app: **Connection > Scan the QR code**. The app remembers the address and reconnects automatically.
4. For the live FMC screen, pop out the CDU in MSFS: **Right Alt + click** on the CDU screen.

## Troubleshooting

- **"MSFS not found"**: normal until a flight is loaded in the cockpit; Sim Controller Bridge retries automatically.
- **"MSFS 2024 SDK not found"**: install the SDK (see above).
- **"Port 8765 is already in use"**: Sim Controller Bridge is already running; close the other window.
- **The app does not connect**: phone and PC must be on the same Wi-Fi network.
- **No aircraft on the map**: update Sim Controller Bridge to 1.4.0 or later.
- **Windows SmartScreen warning**: click "More info", then "Run anyway" (the installer is not code-signed).

### 747-8 limitations

- The CLR key of the 747 FMC does not respond to external commands (aircraft issue): clear the scratchpad with the mouse.
- Some overhead push buttons (packs, isolation valves, window heat…) work, but their on/off state cannot be read: the app shows "?".
- NAV radios are tuned in the FMC (NAV RAD page), as on the real aircraft.

## Privacy

Sim Controller collects no personal data. See the [privacy policy](https://guillalab.github.io/simcdu/privacy-en.html).

## Disclaimer

Sim Controller is an independent project, not affiliated with Microsoft, Asobo Studio, Working Title or Boeing.
Names are trademarks of their respective owners and are used only to indicate compatibility.
