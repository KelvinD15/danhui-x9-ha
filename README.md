# Danhui X9 Local Control (SSH, Voice Pack ID, & Home Assistant)

Dokumentasi kontrol 100% lokal untuk **Danhui X9** (`Rockchip RK3308 robotbona V10`, `Linux 4.4.143`, `ROS Indigo`) tanpa cloud pabrikan, lengkap dengan suara **Bahasa Indonesia** dan integrasi **Home Assistant**.

- **Firmware**: `1.19.123(21070617)` / MCU `5.5.1810(51i)`
- **Voice Pack ID**: `edge-tts` (`id-ID-GadisNeural`) + `ffmpeg` `+12 dB` (`16 kHz` mono WAV), bind-mount `/userdata/Sound_id` -> `/oem/Sound/ko` (`amixer set Master 53`)
- **No-Cloud**: comment `ota`, `logserver.rk`, dan `communicate_with_app_node` di `aplaunch.sh` & `demon.sh`
- **Home Assistant**: `bona_ros.py` (retry + error map `103-125`), watchdog `bona_errtips.py`, `Find Me`, slider volume, dan UI 1-tab modern

## Merek OEM Kembaran (`app.ini`)
Board **Rockchip RK3308 (`robotbona V10`)** ini dipakai oleh banyak merek white-label, antara lain: `DANHUI_X9_LIFERO_RX9`, `LaubenRobot`, `Proscenic`, `Blaupunkt`, `Conga`, `Sencor`, `iClebo`, dan `Kitfort`.
