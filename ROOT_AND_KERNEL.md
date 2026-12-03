# Project Infinity X 4.2 — Root & Custom Kernel Guide

Supported devices: Redmi 13C / POCO C65 (gale/gust).

## Downloads

- [Priestess Kernel](https://sfl.gl/25iEx)
- [BakaSU Manager](https://t.me/BakaSU_Grp/5/310633)
- [Official Magisk](https://github.com/topjohnwu/Magisk/releases)
- [Original ROM and boot.img](https://github.com/dewil-dev/infinity_gale_releases/releases/tag/v4.2)
- [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools)

## English

### Requirements

- Unlocked bootloader.
- Installed and working Infinity X 4.2.
- PC with ADB and Fastboot.
- Backup of personal data and original boot.img.

### Method 1 — Priestess Kernel + BakaSU (Recommended)

1. Download the compatible Priestess kernel.
2. Extract boot.img if provided inside an archive.
3. Reboot into Fastboot:

       adb reboot bootloader

4. Flash the Priestess boot image:

       fastboot flash boot boot.img
       fastboot reboot

5. Install BakaSU Manager.
6. Open the manager and check root status.
7. Grant root access to trusted applications only.

### Method 2 — Magisk

This method has not been confirmed by the maintainer.

1. Download the original boot.img from Infinity X 4.2.
2. Install the official Magisk APK.
3. Copy boot.img to your phone.
4. Open Magisk > Install > Select and Patch a File.
5. Select the original boot.img.
6. Copy the generated magisk_patched image to your PC.
7. Rename it to magisk_patched.img.
8. Run:

       adb reboot bootloader
       fastboot flash boot magisk_patched.img
       fastboot reboot

9. Open Magisk and check installation status.

### Restore the original kernel

If you encounter a bootloop or other issues, enter Fastboot
and flash the original boot.img from Infinity X 4.2:

    fastboot flash boot boot.img
    fastboot reboot

Do not use the Priestess or Magisk-patched image for recovery.

---

## Русский

### Требования

- Разблокированный загрузчик.
- Установленная и рабочая Infinity X 4.2.
- ПК с ADB и Fastboot.
- Резервная копия данных и оригинального boot.img.

### Способ 1 — Priestess + BakaSU (рекомендуемый)

1. Скачайте совместимое ядро Priestess по ссылке выше.
2. Извлеките boot.img, если он находится в архиве.
3. Перезагрузите телефон в Fastboot:

       adb reboot bootloader

4. Прошейте boot.img от Priestess:

       fastboot flash boot boot.img
       fastboot reboot

5. Установите BakaSU Manager.
6. Откройте менеджер и проверьте наличие ROOT.
7. Выдавайте ROOT только доверенным приложениям.

### Способ 2 — Magisk

Данный способ не подтверждён тестированием разработчика.

1. Скачайте оригинальный boot.img из релиза Infinity X 4.2.
2. Установите официальный APK Magisk.
3. Перенесите boot.img на телефон.
4. Откройте Magisk > Установка > Выбрать и пропатчить файл.
5. Выберите оригинальный boot.img.
6. Перенесите полученный пропатченный образ на ПК.
7. Переименуйте его в magisk_patched.img.
8. Выполните:

       adb reboot bootloader
       fastboot flash boot magisk_patched.img
       fastboot reboot

9. Откройте Magisk и проверьте наличие ROOT.

### Восстановление оригинального ядра

При бутлупе или других проблемах войдите в Fastboot
и прошейте оригинальный boot.img из релиза Infinity X 4.2:

    fastboot flash boot boot.img
    fastboot reboot

Не используйте образ Priestess или пропатченный Magisk
образ для восстановления.

## Important / Важно

- Do not combine Magisk and BakaSU.
- Never relock the bootloader.
- Use compatible kernel images only.
- Root may affect banking apps, Play Integrity and device security.
- After a ROM update, root may need to be installed again.

- Не совмещайте Magisk и BakaSU.
- Не блокируйте загрузчик.
- Используйте только совместимые ядра.
- ROOT может повлиять на банковские приложения,
  Play Integrity и безопасность устройства.
- После обновления ROM может потребоваться повторная установка ROOT.

## Support

- Maintainer: dewil-dev
- Telegram: https://t.me/whytezz_roms
- Website: https://dewil-dev.github.io
