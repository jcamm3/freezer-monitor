# Changelog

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
