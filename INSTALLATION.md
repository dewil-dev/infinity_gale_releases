# Project Infinity X 4.2 — Installation Guide

## Supported Devices

- Redmi 13C / POCO C65 (gale/gust)

## Requirements

- Unlocked bootloader
- Latest Android Platform Tools
- USB cable and PC
- At least 50% battery
- Backup of personal data

## Downloads

Download the ROM, boot.img and dtbo.img from:
https://github.com/dewil-dev/infinity_gale_releases/releases/tag/v4.2

## Clean Installation

WARNING: Formatting data erases all personal data.

1. Reboot into fastboot mode.
2. Flash the provided images:

    fastboot flash boot boot.img
    fastboot flash dtbo dtbo.img
    fastboot reboot recovery

3. Select Factory Reset and format data.
4. Select Apply Update > Apply from ADB.
5. Sideload the ROM:

    adb sideload Project_Infinity-X-4.2-gale-01.12.2026-VANILLA-UNOFFICIAL.zip

6. Reboot into system.

## Notes

- Vanilla build without GApps or root.
- Initial Setup Wizard is skipped automatically.
- Use images from the same ROM release.
- Do not relock the bootloader.
- Clean installation is recommended.

## Support

- Maintainer: https://t.me/identify_lab
- Telegram: https://t.me/whytezz_roms
- Website: https://dewil-dev.github.io

## Special Thanks

- @Tai_n08
