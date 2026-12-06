# Changelog

All notable changes to the Freezer Monitor. The version matches `project: version` in the YAML.

## v1.1.0 — 2026-12-06

### Removed
- Leftover "Pumphouse" and test-circle display pages; the startup test card is off.
- Unused globals and fonts.

### Changed (shared layout for all jcamm3 ESPHome projects)
- `freezer.yaml` moved from `.esphome/` to the repository root.
- Fonts come from Google Fonts at compile time (Arimo replaces Arial), so no font files are needed.
- Diagnostics are one identical **📊 System** block: Status, Restart, Uptime, Uptime (formatted), WiFi Signal, Internal Temperature, IP Address, Connected SSID, ESPHome Version.
- File header, section names and web UI groups follow the shared layout; `secrets.example.yaml` lists the secrets.

### Home Assistant entity changes
- **Restart** is now a button. The old restart switch shows as unavailable and can be deleted.
- **WiFi Signal** is new. **Status** replaces "ESP Status".

## v1.0.0 — 2026-12-06
First published version.

### Added
- Heater failsafe: the heater is forced off when the controller is switched
  off, when the ambient probe has had no valid reading for 90 s, or when
  ambient reaches 60 °F. It also stays off after a reboot until the first
  reading arrives.
- `Ambient Sensor Fault` binary sensor (device class `problem`) for a Home
  Assistant alert.
- Web UI login (digest auth).

### Changed
- API key, fallback-AP password and web login come from `secrets.yaml`.
- OTA uses encryption with the API key (ESPHome 2026.9+).
- "Currently Running" reports Heat / None / Off from the heater relay.

### Fixed
- Removed heater-logic code that assigned a sensor object to a float (did not compile).
