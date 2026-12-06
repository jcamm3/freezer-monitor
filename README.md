# Freezer Monitor

Keeps a freezer in an unheated space working through cold weather. The freezer runs all the time; a heater warms the space around it so the freezer's own thermostat keeps working, with a failsafe that turns the heater off if anything looks wrong. ESP32 relay board running ESPHome, with an OLED status display.

**Version 1.1.0** · [Changelog](CHANGELOG.md) · Requires ESPHome 2026.9 or newer

## Features

- Three DS18B20 probes: ambient (controls the heater), freezer, compressor
- Heater on at or below the setpoint (35–45 °F, adjustable), off above setpoint + 5 °F
- **Failsafe:** heater forced off when the controller is switched off, when the ambient probe has had no valid reading for 90 s, or at 60 °F ambient
- **Ambient Sensor Fault** problem sensor for a Home Assistant alert
- SSD1306 OLED with six rotating pages (clock, status, setpoint, three temperatures)
- Web interface (ESPHome web server v3) and encrypted Home Assistant API and OTA

## Hardware

| Component | Details |
|---|---|
| Controller | ESP32 relay board (`esp32dev`), 4 relays |
| Temperature | 3× DS18B20 on one 1-Wire bus (addresses in `freezer.yaml`) |
| Display | SSD1306 128×64 OLED (I²C `0x3C`) |

## Wiring

| Signal | GPIO | Notes |
|---|---|---|
| 1-Wire bus (DS18B20 ×3) | GPIO2 | |
| I²C SDA | GPIO15 | OLED |
| I²C SCL | GPIO14 | OLED |
| Freezer power relay | GPIO21 | Always on |
| Heater relay | GPIO19 | Inverted |
| Relay 3 / Relay 4 | GPIO18 / GPIO5 | Spare (internal) |
| Status LED | GPIO25 | Inverted |

## Getting Started

1. Copy `freezer.yaml` into your ESPHome config folder (`/config/esphome/` on Home Assistant). Fonts are downloaded from Google Fonts when it compiles, so nothing else is needed.
2. Add the keys from [`secrets.example.yaml`](secrets.example.yaml) to your `secrets.yaml`.
3. Install from the ESPHome dashboard (USB the first time, then over the air).
4. Open `http://<device-ip>` (digest login with `web_user` / `web_pass`) or adopt the device in Home Assistant. If Wi-Fi fails, the device starts a fallback hotspot named **freezer-monitor Fallback Hotspot**.
5. Update the DS18B20 addresses in `freezer.yaml` to match your probes.

**Moving an existing device to OTA encryption.** Updates are encrypted with the API key. A device still running older firmware needs one install as shipped (`allow_plaintext_upload: true`). After it succeeds, delete `allow_plaintext_upload` from the `ota:` block and install again. Home Assistant asks for the new API key after the first install.

## Heater Control

Every 15 s the controller compares the ambient temperature with **Heater Setpoint Temp**:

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
