# Chessboard firmware

Compiled firmware for a home-built electronic chessboard (ESP32-S3). The boards look here for new
versions and install them by themselves, so there is nothing to download by hand and no source code here.

Each [release](https://github.com/daftscience/chessboard-firmware/releases) has two files:

- `chessboard-esp32.bin`: the firmware
- `manifest.json`: its version, build time, size and SHA-256, which a board reads first

It only works on that board. It is built with, among others, the Arduino core for ESP32 (LGPL-2.1),
ESP-IDF (Apache-2.0), ESPAsyncWebServer and AsyncTCP (LGPL-3.0), ArduinoJson (MIT) and U8g2 (BSD-2-Clause).
