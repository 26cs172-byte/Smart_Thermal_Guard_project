# Smart Thermal Guard

Low-cost ESP32-S IoT temperature and humidity monitoring system.

## Features
- DHT22 temperature and humidity sensing
- 0.96-inch SSD1306 I2C OLED local display
- ESP32-hosted live web dashboard
- Telegram alerts when temperature exceeds 37.0 °C
- 2-second sensor polling and 60-second alert cooldown

## Hardware
- NodeMCU ESP32-S
- DHT22 sensor
- 0.96-inch SSD1306 I2C OLED
- Breadboard, jumper wires and USB power

## Wiring

| Component | Pin | ESP32-S |
|---|---|---|
| DHT22 | VCC | 3V3 |
| DHT22 | GND | GND |
| DHT22 | DATA | GPIO 4 |
| OLED | VCC | 3V3 |
| OLED | GND | GND |
| OLED | SDA | GPIO 21 |
| OLED | SCL | GPIO 22 |

## Arduino libraries
Install these using Arduino IDE Library Manager:
- UniversalTelegramBot
- Adafruit GFX Library
- Adafruit SSD1306
- DHT sensor library (Adafruit)

The ESP32 board package supplies `WiFi.h`, `WebServer.h`, `WiFiClientSecure.h`, and `Wire.h`.
Install ArduinoJson if requested as a dependency by the Telegram library.

## Setup
1. Open `SmartThermalGuard.ino` in Arduino IDE.
2. Copy `secrets.example.h` to a new file named `secrets.h` in the same folder.
3. Add your own Wi-Fi name/password, Telegram chat ID, and bot token in `secrets.h`.
4. Select **ESP32 Dev Module** (or the board matching your ESP32-S).
5. Connect the board to a 2.4 GHz Wi-Fi network and upload.
6. Open Serial Monitor at 115200 baud and use the printed local IP address to open the dashboard.

## Security
- `secrets.h` is ignored by Git and must never be committed.
- If a real Telegram bot token was previously shared publicly or included in a report, revoke it with BotFather and generate a new token.
- Do not publish Wi-Fi passwords, chat IDs, or API tokens.

## Project structure
```text
Smart-Thermal-Guard/
├── SmartThermalGuard.ino
├── secrets.example.h
├── libraries.txt
├── .gitignore
├── README.md
└── GoogleAppsScript/
    └── Code.gs
```

## Note
The optional Google Sheets logger is provided separately in `GoogleAppsScript/Code.gs`.# Smart_Thermal_Guard_project