# NS Configurator releases

Download site for the AFS IOT controller: **https://afsiot.neosynctechnologies.com** (GitHub Pages of this repository).

| Path | What |
|---|---|
| `NS-Configurator.apk` | Newest Android app (the download page links here) |
| `apk/NS-Configurator-<version>.apk` | Every published app version |
| `app/manifest.json` | Newest app: version, versionCode, file, SHA-256, size. **The app reads this for in-app update.** |
| `firmware/<version>/firmware.bin` | Controller firmware for update over Bluetooth (app → Firmware Update) |
| `firmware/<version>/manual_flash/` | The four files for a USB flash (addresses on the download page) |
| `firmware/manifest.json` | Newest firmware shown on the download page |

Release steps and the source are in the private repository `RobologAutomation/AFS_IoT` (README, section "Release the app").
