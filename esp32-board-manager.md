# ESP32 Board Manager – Arduino IDE

## 1. Overview

Espressif Systems provides an official Arduino Core for ESP32 microcontrollers.

To add ESP32 board support to Arduino IDE, we need to configure the ESP32 Board Manager URL.

**Board Manager URL (Stable Release):**

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

## 2. Arduino IDE Configuration

1. Open Arduino IDE.
2. Navigate to **File → Preferences**.
3. Locate **Additional Boards Manager URLs**.
4. Add the following URL:

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

5. Click **OK** to save the configuration.

## 3. Install ESP32 Board Package

1. Navigate to **Tools → Board → Boards Manager**.
2. Search for `esp32`.
3. Find **esp32 by Espressif Systems**.
4. Select the required version.
5. Click **Install**.
6. Wait for the installation to complete.

## 4. Select ESP32 Board

After installation:

1. Navigate to **Tools → Board**.
2. Select the appropriate ESP32 development board.
3. Configure the required board settings.

## 5. Additional Resources

- Official ESP32 Arduino documentation: https://docs.espressif.com/projects/arduino-esp32/en/latest/
- ESP32 Arduino Core GitHub repository: https://github.com/espressif/arduino-esp32
- Stable Board Manager JSON: https://espressif.github.io/arduino-esp32/package_esp32_index.json
- Development Board Manager JSON: https://espressif.github.io/arduino-esp32/package_esp32_dev_index.json
