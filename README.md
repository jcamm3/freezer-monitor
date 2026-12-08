# Freezer Monitor

Keeps a freezer in an unheated space working through cold weather on a LilyGO T-Relay. The freezer runs all the time; a heater warms the space around it so the freezer's own thermostat keeps working, with a failsafe that turns the heater off if anything looks wrong.

**Version 1.2.2** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer

## Features

- Three DS18B20 probes: ambient (controls the heater), freezer, compressor
- Heater on at or below the setpoint, off above setpoint + 5 °F
- **Failsafe:** heater forced off when the controller is switched off, when the ambient probe has had no valid reading for 90 s, or at 60 °F ambient
- **Ambient Sensor Fault** and low-temperature (freeze) alarm for Home Assistant
- SSD1306 OLED with rotating pages and a display timeout
- Keeps heating if Wi-Fi drops (`reboot_timeout: 0s`)

## Hardware

- DS18B20 sensors (Ambient, Freezer, Compressor)
- Heater relay control with setpoint & 5 F hysteresis
- SSD1306 128x64 OLED with cycling pages
- Display timeout / power saving (0 min = always on)
- Status LEDs and low-temp alarm
- Web interface + Home Assistant API

## Wiring

```
-------------------------------------------------------------------
  GPIO    |   Function / Peripheral
----------|--------------------------------------------------------
  GPIO 2  |   1-Wire DS18B20 Data
  GPIO 5  |   Relay 4
  GPIO 14 |   I2C SCL
  GPIO 15 |   I2C SDA
  GPIO 18 |   Relay 3
  GPIO 19 |   Heater Relay
  GPIO 21 |   Freezer Relay
  GPIO 25 |   Onboard LED
-------------------------------------------------------------------

CHANGELOG: see CHANGELOG.md
```

## Getting Started

1. Copy `freezer-monitor.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant), and the shared files from [esphome-common](https://github.com/jcamm3/esphome-common) into its `common/` folder (once per Home Assistant).
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to that Home Assistant's `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).
4. Open `http://<device-ip>` (login `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **Freezer Fallback Hotspot**.
5. Update the DS18B20 addresses in `freezer-monitor.yaml` to match your probes.

**Moving an existing device to OTA encryption.** Updates are encrypted with the device's API key. A device still running older firmware needs one install as shipped (`allow_plaintext_upload: true`, plus its current OTA password). After it succeeds, delete `allow_plaintext_upload` and `password` from the `ota:` block and install again. If `freezer_monitor__encryption_key` holds a new key (not the one the device runs now), Home Assistant asks for it after the first install.

## Heater Control

Every 15 s the controller compares the ambient temperature with the setpoint:

| Condition | Heater |
|---|---|
| Power Switch off | Off |
| No valid ambient reading for 90 s (or since boot) | Off, **Ambient Sensor Fault** on |
| Ambient ≥ 60 °F | Off |
| Ambient ≤ setpoint | On |
| Ambient > setpoint + 5 °F | Off |

Between the setpoint and setpoint + 5 °F the heater keeps its current state.

## License

MIT — see [LICENSE](LICENSE). © 2025–2026 John Camm
