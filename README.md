# Freezer Monitor

ESPHome controller for a freezer kept in an unheated space. The freezer runs
all the time; a heater keeps the space around it warm enough for the
freezer's own thermostat to keep working, with a failsafe that turns the
heater off if anything looks wrong.

## Features

- Three DS18B20 probes: ambient (controls the heater), freezer, compressor
- Heater on at or below the setpoint (35–45 °F, adjustable from the web UI
  or Home Assistant), off above setpoint + 5 °F
- **Failsafe:** heater forced off when the controller is switched off, when
  the ambient probe has had no valid reading for 90 s, or at 60 °F ambient
- `Ambient Sensor Fault` problem sensor for a Home Assistant alert
- SSD1306 OLED with rotating pages (time, status, setpoint, temperatures)
- Web UI with login, encrypted Home Assistant API and OTA

## Hardware

| Function | GPIO | Notes |
|---|---|---|
| 1-Wire bus (DS18B20 ×3) | 2 | addresses in `freezer.yaml` |
| I²C SDA / SCL | 15 / 14 | SSD1306 OLED at 0x3C |
| Freezer power relay | 21 | always on |
| Heater relay | 19 | inverted |
| Relay 3 / Relay 4 | 18 / 5 | unused (internal) |
| Status LED | 25 | inverted |

Board: ESP32 (`esp32dev`).

## Secrets

Add these to your ESPHome `secrets.yaml` (nothing sensitive lives in this repo):

```yaml
wifi_ssid2: "YourSSID"
wifi_password2: "YourWiFiPassword"
api_encryption_key: "base64 key from https://esphome.io/components/api/"   # also used for OTA
wifi_ap_password: "fallback-hotspot-password"
web_user: "admin"
web_pass: "web-ui-password"
```

**OTA encryption (ESPHome 2026.9+):** the first install as shipped can still
upload to older firmware (`allow_plaintext_upload: true`). After it succeeds,
delete that line from the `ota:` block and install once more.

## Fonts

Put these in a `fonts/` folder next to `freezer.yaml`: `arial.ttf`,
`OpenSans-Regular.ttf`, `BebasNeue-Regular.ttf`, `Silkscreen-Regular.ttf`.
Roboto is fetched with `gfonts://`.

## License

MIT
