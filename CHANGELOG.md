# Changelog

All notable changes to the Freezer Monitor. The version matches `project: version` in the YAML.

## v1.8.4 — 2026-12-15

### Changed
- The SNTP clock comes from esphome-common v2.12.0 (`time.yaml`) instead of the device's own copy. Same servers, time zone and id (`sntp_time`), so nothing changes on the device.

## v1.8.3 — 2026-12-15

### Changed
- `wifi: reboot_timeout: 0s` now comes from esphome-common v2.11.0 (`system.yaml`); the device's own line is removed. No change in behaviour.

## v1.8.2 — 2026-12-14

### Changed
- Logging starts at INFO after a restart, like the other devices (it started at WARN). Log Level in Diagnostics still changes it while the device runs.

## v1.8.1 — 2026-12-14

### Changed
- Logging comes from esphome-common v2.9.0: compiled at DEBUG and changeable while the device runs with the new **Log Level** select in Diagnostics (back to the start level at every restart). This device still starts at WARN (`initial_level`), and can be raised to INFO or DEBUG.

## v1.8.0 — 2026-12-12

### Changed
- Shorter entity names, so they fit on one line on the web page and in Home Assistant. Units move out of the names into the unit shown beside the value. Ambient Temperature → **Ambient Temp**; Freezer Temperature → **Freezer Temp**; Compressor Temperature → **Compressor Temp**; Freezer Warm Alert (°F) → **Freezer Warm Limit**; Heater Setpoint Temp → **Heater Setpoint**; OLED Timeout (min) → **OLED Timeout**.

### Upgrading
- Each renamed entity appears in Home Assistant as a new entity. Give it the old entity's ID (delete the old one first) to keep its history and every automation and dashboard that uses it.

## v1.7.1 — 2026-12-12

### Changed
- Web page: Freezer Warm Alert (°F) moved from Alerts to **Settings**. The Alerts group now holds only the alerts themselves (on/off).

## v1.7.0 — 2026-12-12

### Added
- **Freezer Warm** (problem) in Alerts: on when the freezer has been above **Freezer Warm Alert (°F)** (default 2 °F; it normally runs about -26 to -4 °F) for 10 minutes, for a door left open, Freezer Power off or a failing freezer. Clears 2 °F below the setting; stays clear while the Freezer probe has no fresh reading or the Power Switch is off.

## v1.6.0 — 2026-12-12

### Changed
- **Power Switch** comes from esphome-common (`power.yaml`). Off: the heater stays off, and the Status LED and OLED go off. On: they come back as they were. It now remembers its setting across a reboot (it used to come back on every time), so a freezer left off stays off. Needs esphome-common v2.6.0 (`power.yaml`).

### Upgrading
- The Power Switch is a new entity in Home Assistant (the old name started with a space). Delete the old one, and point any automation that used it at the new Power Switch.

## v1.5.0 — 2026-12-12

### Changed
- **Sensor Fault** replaces Ambient Sensor Fault and covers all three probes, as on the Cooler Monitor: on when Ambient, Freezer or Compressor has given no reading for 90 s. The log says which. The heater failsafe still turns the heater off when the Ambient probe stops reading.

### Upgrading
- Ambient Sensor Fault stays in Home Assistant as unavailable; delete it, and point any automation that used it at Sensor Fault.

## v1.4.1 — 2026-12-12

### Changed
- Web page: **Power Switch** moved from the Device group to the top of the Controls group. It turns the heater control on and off, so it belongs with the controls.

## v1.4.0 — 2026-12-11

### Changed
- Removed Heater Status, Freezer Power Status and Power State (they mirrored the Heater, Freezer Power and Power Switch switches), Currently Running and System Status (same as the switches), and Lower Threshold (equal to Heater Setpoint Temp).
- Needs esphome-common v2.1.0.

### Upgrading
- Removed entities stay in Home Assistant as unavailable; delete them from the device page.

## v1.3.0 — 2026-12-11

### Changed
- Web page uses the esphome-common v2.0.0 core groups: Measurements, Controls, Settings, Device, Board I/O, Diagnostics (empty ones are not shown). Device groups: Alerts. The old device-specific groups and the System group are gone; Restart and Safe Mode are under Device.
- The top card shows the main readings first.
- Requires esphome-common v2.0.0: copy its `system.yaml` into `common/` together with this file.

## v1.2.8 — 2026-12-11

### Changed
- Web page groups follow the esphome-common layout (v1.5.0): device groups, then Settings, Device, System. Power Switch, OLED Display, OLED Timeout and Status LED are in the shared **Device** group (OLED Display and Status LED had no group, so they showed in a second Settings card). Settings moved to the standard place, just before Device and System.

## v1.2.7 — 2026-12-11

### Changed
- Shorter device comment (the web page subtitle): `Freezer monitor`.

## v1.2.6 — 2026-12-11

### Fixed
- The device comment (web page subtitle and Home Assistant device info) reads `Freezer Monitor`; it was wrongly labeled as pumphouse freeze protection. Same fix in a Wi-Fi comment.

## v1.2.5 — 2026-12-11

### Changed
- Web page section headers have no emoji icons (for example `Settings` instead of `⚙️ Settings`), matching every jcamm3 ESPHome device.

## v1.2.4 — 2026-12-11

### Changed
- Web page: uses the shared esphome-common page (`ui/`, esphome-common v1.3.0). `esphome: comment:` starts with `ui:cold`, which picks the device drawing.

## v1.2.3 — 2026-12-08

### Changed
- OTA migration finished: updates are encrypted with the device's API key; the temporary `password` / `allow_plaintext_upload` lines and their secret are removed.
- Browser upload enabled (`ota: platform: web_server`), protected by the web login.

## v1.2.2 — 2026-12-08

### Changed
- Secrets use the names the ESPHome dashboard writes: `freezer_monitor__encryption_key` and `freezer_monitor__ota_password`.

## v1.2.1 — 2026-12-08

### Changed
- The API key comes from this device's own secret, `freezer_monitor_api_key`, instead of the shared `api_encryption_key`. OTA updates are encrypted with the same key.
- The OTA password secret is renamed `freezer_monitor_ota_password` (was `freezer_ota_password`), so every secret starts with the device name.

## v1.2.0 — 2026-12-08

Rebuilt from v1.0.1, the config running on its Home Assistant. The v1.1.0 published on 2026-12-06 was built from an older file and is superseded.

### Added
- Heater failsafe: the heater is forced off when the ambient probe has had no valid reading for 90 s (or since boot) and at 60 °F ambient. The 1.0.1 guard only skipped the loop, which left the heater in whatever state it was in.
- **Ambient Sensor Fault** problem sensor.

### Changed (shared layout for all jcamm3 ESPHome projects)
- Web UI settings come from `common/web_ui.yaml` and the diagnostics from `common/system.yaml` ([esphome-common](https://github.com/jcamm3/esphome-common)); the device keeps only its own sorting groups.
- API key, OTA, fallback-hotspot and web-login values come from `secrets.yaml` (see `secrets.example.yaml`); nothing secret is in the file.
- OTA updates are encrypted with the API key (ESPHome 2026.9+); see README for the two-step switch.
- Standard file header, section names, emoji web UI groups and fallback-hotspot name; the in-file change history moved to this file.

### Home Assistant entity changes
- **Status** replaces "Device Status"; **Restart** is now a button (replaces the "Device Restart" switch).

