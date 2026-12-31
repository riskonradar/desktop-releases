# RoR Studio: downloads

Installers of RoR Studio, the desktop app of [Risk on Radar](https://riskonradar.com). Up to 0.10.1
the app itself was called Risk on Radar. It opens machine FMEA files and saves the engineer's edits
into them. Files stay on the computer.

**Download the latest version from [Releases](https://github.com/riskonradar/desktop-releases/releases/latest).**

| Computer | File |
|---|---|
| Mac with Apple chip (M1 and later) | `RoR-Studio_<version>_aarch64.dmg` |
| Mac with Intel chip | `RoR-Studio_<version>_x64.dmg` |
| Windows | `RoR-Studio_<version>_x64-setup.exe` |

Once installed, the app finds new versions by itself (Library tab, "Check for updates") and
installs one only after asking. Every update is signed, and the app installs only updates signed
with the Risk on Radar release key.

**First open.** The app is not code-signed yet, so the first open needs one extra step:
- Mac: open the app once, then System Settings, Privacy & Security, "Open Anyway".
- Windows: on the SmartScreen warning click "More info", then "Run anyway".

This repository holds only the installers, published automatically for each version. The app's
source code is not public.
