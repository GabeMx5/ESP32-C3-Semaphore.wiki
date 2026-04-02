# Web Interface

Accessible at `http://<ip>` or `http://semaphore.local`. Works as a Progressive Web App (PWA) installable on iOS and Android.

---

## LED Tab

Direct control of the three LEDs:

- **Color picker** — set any RGB color per LED
- **ON / OFF** toggle
- **BLINK** toggle — 500 ms blink interval
- Real-time SVG representation of the traffic light

Changes are saved automatically to flash after 10 seconds of inactivity (configurable via the *Make changes persistent* toggle in the INFO tab).

---

## FX Tab

Enable effects with configurable parameters. Effects are mutually exclusive — enabling one disables all others.

See [[Effects]] for a full description of each effect.

---

## TIMER Tab

Schedule automatic actions with a weekly repeating schedule:

- Up to **50 timers**
- Day selection (Monday–Sunday, multiple days)
- Time (HH:MM:SS)
- Action: `all_off`, `led0/1/2` (with color), `cycle`, `party`, `rainbow`, `random_yes_no`, `morse` (with text), `guess` (with target LED), `weather_color`, `bambu_mode_on`, `bambu_mode_off`
- **Duration** in seconds — when elapsed the effect stops automatically (0 = no limit)

Timers are executed based on NTP time. Configure timezone in the WIFI tab.

---

## WIFI Tab

Network configuration:

- Device name (mDNS hostname, default `semaphore`)
- NTP server and timezone
- Wi-Fi SSID and password
- Static IP / subnet / gateway / DNS (leave empty for DHCP)

Saving restarts the device to apply changes.

---

## MQTT Tab

Configure the MQTT broker connection:

- Broker address and port
- Username and password
- Client ID
- Topic prefix (default `semaphore`)
- Enable / disable toggle

Real-time connection status indicator. See [[MQTT and Home Assistant]] for details.

### BambuLab section

The bottom of the MQTT tab also contains the BambuLab printer configuration (IP, serial number, access code, enable toggle) and a real-time status indicator. See [[BambuLab]] for full details.

---

## INFO Tab

System diagnostics: IP, SSID, RSSI, free heap, uptime, MQTT status, MAC address, CPU frequency, chip model, Wi-Fi channel.

When BambuLab is configured, two additional rows appear:

- **BambuLab** — `Connected` (green) or `Disconnected` (red), always visible
- **Bambu idle** — time spent in Idle or Finished state (same format as Uptime); visible whenever the printer is connected, regardless of whether Printer mode is enabled

### Weather

When a location is configured, weather data is displayed with colored indicators:

- **Condition** — label and WMO code
- **Temperature** — value in °C, color from blue (cold) to red (hot)
- **Humidity** — value in %, color from yellow (dry) to blue (humid)

Tap the map icon to open an interactive map and set the device location. Weather data is fetched every 30 minutes from [Open-Meteo](https://open-meteo.com/).

### Air Quality

When a location is configured, air quality data is displayed with AQI-colored dots (green / yellow / orange / red / purple):

- **PM2.5** — value in µg/m³
- **PM10** — value in µg/m³
- **NO₂** — value in µg/m³

Data is fetched every 30 minutes from the [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api).

### Backup & Restore

- **Backup** — downloads `semaphore-backup.json` containing `config.json`, `wifi.json`, `mqtt.json`, `timers.json` and `bambu.json`
- **Restore** — uploads a backup file and reboots the device

### Firmware Update

The **Update** button checks GitHub for a newer release. If available, it flashes firmware and filesystem OTA with automatic config backup/restore. See [[OTA Update]].

### Make changes persistent

When disabled, LED and effect changes are not written to flash — useful for temporary configurations that should not survive a reboot.

---

## CON Tab

A browser-based serial console, similar to Tasmota's web console.

- **Output area** — mirrors the full USB serial output in real time (WiFi events, WebSocket connections, OTA progress, MQTT, command responses — everything), streamed via WebSocket
- **Input field** — type any command supported by the [[Serial Console]] and press **Send** or **Enter**
- **Command history** — use the Up/Down arrow keys to navigate previously sent commands; history is persisted in IndexedDB and survives page reloads
- Commands you send are shown in blue; device output is shown in green

All commands available over USB serial are equally available here. The web console is especially useful when the device is mounted and USB access is inconvenient.
