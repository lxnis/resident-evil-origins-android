# Resident Evil Origins Collection on Android

Resident Evil Origins Collection (PS4, CUSA02882, v01.00) running natively on Android phones: **Resident Evil HD** and **Resident Evil 0 HD** in one APK. The original x86-64 game code runs through FEXCore, graphics through Vulkan (Turnip or the phone's driver), audio through the runtime's NGS2 mixer.

This repository hosts the releases (Android APK) and notes for the port. **No game files are included or distributed.** You need your own dump of the game from your own console.

## Status

| | |
|---|---|
| Boot, menus, story, gameplay (RE HD and RE0 HD) | ✅ |
| Game choice at start (Resident Evil / Resident Evil 0) | ✅ |
| Sound (NGS2) | ✅ |
| Save data (both games side by side) | ✅ |
| Touch controls and gamepad | ✅ |
| 60 FPS (GoldHEN 60 FPS Unlock by illusion) | ✅ on by default |
| Resolution patch 1280×720 / 960×540 | ✅ |

## Requirements

- Android phone with a Vulkan 1.3 driver (Qualcomm Adreno with Turnip recommended)
- 8 GB RAM or more recommended (the texture budget is picked from the phone's RAM automatically)
- Your own dump of Resident Evil Origins Collection (CUSA02882)

## Install

1. Download the APK from [Releases](../../releases).
2. Install it and open the launcher.
3. Point the launcher to your own CUSA02882 game folder.
4. Optional: pick a resolution patch on the Patch page (1280×720 recommended on mid-range phones).
5. Start and choose Resident Evil or Resident Evil 0.

## Credits and license

- Based on gow3_android by zFitness — https://github.com/zFitness/gow3_android — licensed GPL-2.0-or-later. This port's changes are under the same license.
- 60 FPS patches by illusion (GoldHEN Patch Repository).
- Mesa / Freedreno (Turnip), FEX-Emu, shadPS4 and their contributors.

Resident Evil © CAPCOM CO., LTD. This project is not affiliated with or endorsed by Capcom or Sony Interactive Entertainment.
