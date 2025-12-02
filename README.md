# ESP32 Washer/Dryer Vibration Monitor

## STATUS: This is an ongoing project and not yet tested.

This repository provides an ESPHome configuration for an ESP32 paired with an LIS3DH accelerometer to detect washer/dryer activity. The node reports an `On/Off` status to Home Assistant, debounces bumps while loading, and waits through fill pauses so the cycle only turns `Off` when vibration has stopped for an extended period.

## Features
- ESPHome-based configuration targeting ESP32 boards (`esp32dev` by default).
- Uses the LIS3DH accelerometer over I2C to measure vibration on all three axes.
- Calculates vibration magnitude (gravity removed) and exposes it as a sensor for tuning.
- Template binary sensor with `delayed_on` and `delayed_off` filters to avoid false starts and prevent premature stops during fill/spin pauses.
- Adjustable vibration threshold (via Home Assistant) stored in flash so you can tune per appliance.
- Text sensor that mirrors the binary sensor as `On/Off` for automations or dashboards.

## Hardware
- ESP32 development board (default pinout uses GPIO 21 for SDA and GPIO 22 for SCL).
- LIS3DH breakout module at I2C address `0x18` (adjust `address` if yours differs).
- Optional status LED on GPIO 2.

### Suggested pinout (ESP32-WROOM-32 dev board)
Use the ESPHome defaults in `esphome/washer_vibration.yaml` and wire the LIS3DH to the ESP32 headers as follows:

| ESP32 Pin | Signal | LIS3DH Pin | Notes |
| --- | --- | --- | --- |
| 3V3 | 3.3V | VCC | Power for the sensor (avoid 5V). |
| GND | Ground | GND | Common ground between board and sensor. |
| GPIO21 (labeled "SDA") | I2C SDA | SDA | Default SDA in ESPHome config. |
| GPIO22 (labeled "SCL") | I2C SCL | SCL | Default SCL in ESPHome config. |
| GPIO2 | Status LED | LED anode (through 220–330 Ω to 3.3V) | Optional heartbeat/status LED. |

Notes:
- Many LIS3DH breakout boards include onboard pull-ups on SDA/SCL; if yours does not, add 4.7 kΩ resistors from SDA and SCL to 3.3V.
- Keep I2C wires short to reduce noise, and mount the LIS3DH firmly to the appliance so vibration transfers cleanly to the sensor.

## Setup
1. Place your Wi-Fi credentials in `secrets.yaml` as `wifi_ssid` and `wifi_password`.
2. Flash the ESPHome node using the provided YAML:
   ```bash
   esphome run esphome/washer_vibration.yaml
   ```
3. After the initial USB flash, future updates can be done over-the-air via ESPHome.
4. In Home Assistant, add the node through the ESPHome integration to see the `Washer/Dryer Running` binary sensor, `Washer Vibration Magnitude` sensor, and `Washer/Dryer Status` text sensor.

## Tuning
- Start with the default vibration threshold (`0.08g`). If the sensor reports `On` while loading or when the appliance is idle, increase the threshold in Home Assistant.
- If cycles take too long to register as `On`, decrease the threshold slightly.
- The `delayed_on` filter is set to 10 seconds to avoid false starts from bumps; `delayed_off` is set to 120 seconds to bridge fill/pause periods common in washers. Adjust these values in `esphome/washer_vibration.yaml` if your appliance needs different timing.

## How it works
- LIS3DH readings on X/Y/Z axes are averaged to reduce noise.
- A template sensor computes the magnitude of acceleration and subtracts 1g to remove gravity, leaving the vibration amplitude.
- A template binary sensor compares the vibration amplitude to the configurable threshold; delayed filters smooth start/stop detection.
- The binary sensor state is surfaced directly to Home Assistant and also mirrored to a text sensor for easy display.

## Alternate design: SW-420 vibration sensor
If you prefer a simpler vibration switch, see [SW-420 Vibration Sensor Build](SW420_design.md) for wiring and the dedicated ESPHome configuration in `esphome/sw420_vibration.yaml`.
