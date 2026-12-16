# Risk on Radar desktop app: downloads

Installers of the Risk on Radar desktop app. The app opens machine FMEA files built by
[Risk on Radar](https://riskonradar.com) and saves the engineer's edits into them. Files stay on
the computer.

**Download the latest version from [Releases](https://github.com/riskonradar/desktop-releases/releases/latest).**

| Computer | File |
|---|---|
| Mac with Apple chip (M1 and later) | `Risk-on-Radar_<version>_aarch64.dmg` |
| Mac with Intel chip | `Risk-on-Radar_<version>_x64.dmg` |
| Windows | `Risk-on-Radar_<version>_x64-setup.exe` |
| Linux | `.AppImage`, `.deb` or `.rpm` |

Once installed, the app finds new versions by itself (Library tab, "Check for updates") and
installs one only after asking. Every update is signed, and the app installs only updates signed
with the Risk on Radar release key.

**First open.** The app is not code-signed yet, so the first open needs one extra step:
- Mac: open the app once, then System Settings, Privacy & Security, "Open Anyway".
- Windows: on the SmartScreen warning click "More info", then "Run anyway".

This repository holds only the installers, published automatically for each version. The app's
source code is not public.
