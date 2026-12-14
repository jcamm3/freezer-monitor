# Freezer Monitor: how to use it

Keeps a freezer in an unheated space working through cold weather. It warms the space around the freezer with a heater, and watches the freezer and compressor temperatures.

This guide covers everyday use and fixing problems. For the parts list, wiring and first install, see the [README](../README.md).

![Web page](web-ui.png)

## Open the web page

1. Find the device's address: in Home Assistant open the device's page (**Settings → Devices & services → ESPHome**) and look at **IP Address** under Diagnostics.
2. Open `http://<IP address>` in a browser on the same network.
3. Log in with the web user name and password (`web_user` / `web_pass` in Home Assistant's `secrets.yaml`).

The top card shows the device's main readings in large tiles with short live charts. Below it, one card per group (Measurements, Alerts, Controls, Settings, Device, Diagnostics and any of the device's own groups), then **Firmware update** and **Log**, which open when you click their titles.

- The dot next to the name in the header is **green** while the page is receiving live updates and **red** when the connection drops. It reconnects by itself; reload the page if it stays red.
- Everything on the page is also on the device's page in Home Assistant, with history, so you can use either.
- If the device can't join Wi-Fi it starts its own hotspot, **Freezer Fallback Hotspot**. Connect to it with a phone, and a page opens (or browse to `http://192.168.4.1`) where you can pick the Wi-Fi network and enter its password.

## What's on the page

| Card | What it shows |
|---|---|
| Top card | Ambient, Freezer and Compressor temperatures |
| **Alerts** | Sensor Fault, Low Temp Alarm, Freezer Warm |
| **Controls** | Power Switch, **Freezer Power** (the relay that powers the freezer), **Heater** |
| **Settings** | Heater Setpoint, Freezer Warm Limit |
| **Device** | Status LED, OLED Display, OLED Timeout, Restart, Safe Mode |
| **Diagnostics** | **Upper Threshold** (where the heater turns off), plus the usual Status, Uptime and so on |

## How the heater works

Every 15 s the device compares the **Ambient** temperature with **Heater Setpoint**:

| Condition | Heater |
|---|---|
| Ambient at or below the setpoint | On |
| Ambient above the setpoint + 5 °F (**Upper Threshold**) | Off |
| In between | Stays as it is |
| Power Switch off, no Ambient reading for 90 s, or Ambient 60 °F or more | Off (failsafe) |

It keeps heating if Wi-Fi drops. **Freezer Power** is on at every start-up; turn it off only to cut the freezer's power on purpose.

**OLED:** cycles through its pages. It turns itself off after **OLED Timeout** minutes (0 = always on); turn **OLED Display** on to wake it.

## Power Switch

The **Power Switch** is the first row of **Controls**. It pauses the device without unplugging it, and it remembers its setting through restarts and power cuts. Readings keep updating while it is off, so Home Assistant's history has no gaps.

Off: the heater is held off, and the Status LED and OLED go off. On: they come back as they were. Freezer Power is not changed.

## Alerts

| Alert | Turns on when | What to do |
|---|---|---|
| **Freezer Warm** | The freezer is above **Freezer Warm Limit** (default 2 °F) for 10 minutes. Clears 2 °F below the limit. | Door left open, Freezer Power off, or the freezer has failed. |
| **Low Temp Alarm** | Ambient is at or below 33 °F | The heater isn't keeping up: check it has power and works. |
| **Sensor Fault** | Any of the three probes has no reading for 90 s | See Troubleshooting. If it's the Ambient probe, the heater is held off. |

## Settings

| Setting | Default | Range |
|---|---|---|
| Heater Setpoint | 45 °F | 35–45 °F |
| Freezer Warm Limit | 2 °F | −10–30 °F |
| OLED Timeout | 5 min | 0–30 min (0 = always on) |

## Device and Diagnostics

- **Restart** reboots the device. Settings are kept.
- **Safe Mode** reboots into a minimal mode that only keeps Wi-Fi and updates running. Use it when the device keeps restarting or is too busy to take an update, then install the firmware again from Home Assistant.
- **Diagnostics** shows **Status** (connected to Home Assistant), **Uptime** since the last restart, **WiFi Signal**, the board's **Internal Temperature**, **IP Address** and the firmware **Version**.
- **Log Level** in Diagnostics sets how much the **Log** card (and the ESPHome dashboard's Logs) shows: INFO after every restart. Raise it to DEBUG while you chase a problem; it goes back to INFO at the next restart. It shows only the levels built into the firmware, so to see every sensor reading, that version needs logging set to VERBOSE in its YAML.

## Updating the firmware

Install new versions from the ESPHome dashboard in Home Assistant (**Install → Wirelessly**). The **Firmware update** card on the web page can also take a `.bin` file built for this device.

If a new version doesn't start properly, the board goes back to the version it was running before (rollback), and **Version** in Diagnostics still shows the old number. Check the Version after every install.

## Troubleshooting

| Problem | What to do |
|---|---|
| **Sensor Fault** is on | A probe stopped reading. The Log says which. Check its plug and wire. With the Ambient probe out, the heater stays off until it reads again. |
| A temperature shows a dash | That probe's address in the YAML doesn't match. The Log lists every probe found at start-up. |
| The heater never comes on | Check the Power Switch is on, Ambient is reading, and Ambient is below the setpoint. Above 60 °F ambient it stays off by design. |
| The OLED is blank | It timed out. Turn **OLED Display** on, or set OLED Timeout to 0. |
| The web page won't open | Check the device has power and that you're on the same network. In Home Assistant, **Status** off means it's offline. If it can't reach Wi-Fi it starts its fallback hotspot (see [Open the web page](#open-the-web-page)). |
| The page loads but values don't change, or the dot is red | The device takes only a few page connections at a time. Close other tabs showing it and reload. |
| **WiFi Signal** is below about −75 dBm, or the device drops off now and then | Move the device or its antenna, or bring the access point closer. |
| The device keeps restarting | Open the **Log** card (or **Logs** in the ESPHome dashboard) and look for the last lines before the restart. Press **Safe Mode**, then install the firmware again. |
| After an install, **Version** still shows the old number | The new firmware didn't start and the board rolled back. Look at the install log in the ESPHome dashboard, and tell whoever maintains the YAML. |
| A reading shows a dash (–) | The device has no value for it yet (just restarted, or the sensor isn't answering). Wait a minute; if it stays, see the sensor rows above. |
