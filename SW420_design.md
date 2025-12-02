# SW-420 Vibration Sensor Build

This page describes an alternate design that swaps the LIS3DH accelerometer for an SW-420 vibration switch while keeping the same Home Assistant experience. The SW-420’s onboard comparator translates vibration into an analog voltage that we read on the ESP32 and convert to a washer/dryer `Running` status with the same delayed on/off filters used in the accelerometer build.

## Bill of materials
- ESP32 development board (default `esp32dev` pinout)
- SW-420 vibration sensor module with onboard comparator (3.3V-friendly)
- Dupont jumper wires
- Optional status LED on GPIO 2 with 220–330 Ω resistor

## Wiring
| ESP32 Pin | Signal | SW-420 Pin | Notes |
| --- | --- | --- | --- |
| 3V3 | 3.3V | VCC | Power the module from 3.3V so the analog output stays within ADC range. |
| GND | Ground | GND | Common ground between the ESP32 and module. |
| GPIO34 | Analog input | AO | Reads vibration voltage from the SW-420 comparator. |
| GPIO2 | Status LED | LED anode (through resistor) | Optional heartbeat/status LED. |

> **Tip:** The SW-420 board’s potentiometer sets sensitivity in hardware. The ESPHome threshold below lets you fine-tune the voltage trip point without re-opening the enclosure.

## ESPHome configuration
Use `esphome/sw420_vibration.yaml` as a standalone node definition:

```bash
esphome run esphome/sw420_vibration.yaml
```

Key points in the configuration:
- `adc` sensor on GPIO34 captures the analog vibration voltage with an 8-sample moving average to smooth spikes.
- A template binary sensor compares the voltage against a software-adjustable threshold and applies `delayed_on`/`delayed_off` filters (10s / 120s) to avoid false starts and premature stops between fill/spin cycles.
- A template number (`SW-420 Vibration Threshold`) updates the threshold stored in flash so tuning persists across reboots.
- A text sensor mirrors the binary sensor as `On/Off` for dashboards and automations.

## Deployment notes
1. Adjust the SW-420 module’s potentiometer until the voltage hovers near 0V when the appliance is idle and rises when it vibrates.
2. Flash the ESP32 with the YAML above, then fine-tune the `SW-420 Vibration Threshold` entity in Home Assistant until the `Running` state aligns with your washer/dryer behavior.
3. If you see chatter on the analog line, shorten the AO wire and consider adding a small capacitor (e.g., 0.1 µF) from AO to GND to dampen high-frequency noise.
