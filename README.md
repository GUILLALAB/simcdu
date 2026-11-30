# SimCDU – 737 MAX FMC (CDU) and MCP on your phone (MSFS 2024)

![SimCDU: your flight sim's FMC screen and autopilot panel, right on your phone](docs/images/banner.png)

Android phone  ⇄  Wi-Fi  ⇄  SimCDU Bridge on your PC  ⇄  Microsoft Flight Simulator 2024

- **Android app**: [Google Play](https://play.google.com/store/apps/details?id=com.lab.simcdu)
- **PC companion (SimCDU Bridge)**: [latest release](https://github.com/GUILLALAB/simcdu/releases/latest)

| Live FMC screen | Autopilot (MCP) | Overhead panel | Live map | In your hand |
| :---: | :---: | :---: | :---: | :---: |
| ![Live FMC screen](docs/images/fmc.png) | ![Autopilot (MCP) panel](docs/images/autopilot.png) | ![Overhead panel](docs/images/overhead.png) | ![Live map](docs/images/map.png) | ![Sim Controller in your hand](docs/images/hand_en.png) |

## For users: install the PC companion

1. Download and run **SimCDU-Bridge-Setup.exe**, then follow the wizard.
   No Python or terminal needed; the Windows firewall is configured automatically.
2. Install the **MSFS 2024 SDK** (free), required for the FMC and MCP: in MSFS, Options > General >
   Developers > Developer Mode, then in the top bar **Help > SDK Installer**.
   SimCDU Bridge finds the SDK wherever it is installed (or asks you once where it is).
3. To launch it, open the **Windows Start menu** (press the **Windows key**, or click the Windows logo
   in the taskbar), type **SimCDU**, and choose:
   - **SimCDU Bridge**: the PC companion (you can also tick the desktop shortcut option during installation);
   - **Set FMC screen area**: manual FMC screen area (rarely needed, see below).

## Usage

1. Start MSFS and load a flight in the 737 MAX cockpit.
2. Launch **SimCDU Bridge** from the Windows Start menu (Windows key, type **SimCDU**) or the desktop shortcut.
   A **QR code** is displayed.
3. In the app: **Connection > Scan the QR code**.
   The app remembers the address and reconnects automatically next time.

### FMC screen on the phone

In MSFS, pop out the FMC screen: **Right Alt + click** on the CDU screen (window "…CDU_1",
or "…CDU_2" for the right FMC). SimCDU Bridge finds the window and follows it automatically, even if
you move or resize it, and even if another window covers it or it is on another monitor
(OBS-style window capture, Windows 10 version 1903 or later).

Fallback (other aircraft, different window name): **Set FMC screen area** (Start menu) lets you pick a fixed screen area.

## For developers: build the installer

- On Windows: double-click `bridge\build.bat` (installs PyInstaller, builds the executable,
  then the installer if Inno Setup 6 is installed: `winget install JRSoftware.InnoSetup`).
  Output: `bridge\installer\Output\SimCDU-Bridge-Setup.exe`.
- Or on GitHub: **Actions > Build SimCDU Bridge installer > Run workflow**
  (or push a `v1.0.0` tag); the installer is in the build artifacts.

## Run from source (development)

1. **Python 3.10+**: `winget install Python.Python.3.12` (or python.org, tick "Add to PATH").
2. **MSFS 2024 SDK** (see above). Without the SDK, only the heading and flight data work.
3. Double-click **`bridge\start.bat`**: it creates a Python environment, installs the modules
   (including SimConnect) and starts the companion. The first run takes about a minute.
   If Windows asks for network access for Python: tick **Private networks**, then Allow.

## The app (Expo / React Native)

The Expo project is at the root of this repository (`App.tsx`, `app.json`, `eas.json`).

```
npm install
npx expo install expo-localization
npx expo start
```

The app is in English, or in French when the phone language is French.

Open it with Expo Go (same Wi-Fi as the PC).

Builds with EAS:
- Installable APK for testers: `npx eas build -p android --profile preview`
- Google Play bundle (AAB): `npx eas build -p android --profile production`

## Files

| File | Purpose |
| --- | --- |
| `App.tsx` | The React Native app (FMC, MCP, QR code connection) |
| `i18n.ts` | App texts: English, or French if the phone is in French |
| `app.json`, `eas.json` | Expo and EAS build configuration |
| `bridge/main.py` | Entry point of SimCDU Bridge (`--set-screen` for the manual screen area) |
| `bridge/bridge.py` | The companion (SimConnect, FMC/MCP keys, FMC screen capture) |
| `bridge/simconnect_ie.py` | Aircraft-specific commands (Input Events) via the SDK DLL |
| `bridge/wgc_capture.py` | OBS-style capture of the FMC window |
| `bridge/sdk_locator.py` | Finds the MSFS 2024 SDK wherever it is installed |
| `bridge/pick_region.py` | Manual FMC screen area (fallback) |
| `bridge/paths.py` | Settings folder (`%APPDATA%\SimCDU`) |
| `bridge/requirements.txt` | Python modules |
| `bridge/start.bat` | Runs the companion from source |
| `bridge/set_fmc_screen.bat` | Manual FMC screen area, from source |
| `bridge/build.bat` | Builds the executable and the installer |
| `bridge/installer/SimCDU-Bridge.iss` | Installer script (Inno Setup) |
| `bridge/tools/discover.py` | (dev) lists an aircraft's Input Events |
| `bridge/tools/test_alt.py` | (dev) ALTITUDE window test |
| `docs/` | Website and privacy policy (GitHub Pages) |

## Troubleshooting

- **"MSFS not found"**: normal until a flight is loaded in the cockpit; the companion retries automatically.
- **"MSFS 2024 SDK not found"**: install the SDK (see above). If it is installed in an unusual place,
  SimCDU Bridge asks you once to select `SimConnect.dll` (in `SimConnect SDK\lib`).
- **"Port 8765 is already in use"**: SimCDU Bridge is already running; close the other window.
- **The app does not connect**: same Wi-Fi network? Firewall: allow SimCDU Bridge on private networks (port 8765).
- **Engines do not start below ~6 °C**: known issue with the default 737 MAX; use warmer weather.

## Disclaimer

SimCDU is an independent project, not affiliated with Microsoft, Asobo Studio or Boeing.
Names are trademarks of their respective owners and are used only to indicate compatibility.
