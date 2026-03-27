# OTA Update

The device supports two OTA methods.

---

## Update from Web UI (recommended)

The **INFO tab** shows the current firmware version and a button to check for updates.

### Flow

1. Click the **update** button — the device checks the latest release on GitHub
2. If a newer version is available, a confirmation dialog appears
3. After confirming, the update runs automatically:

| Step | Description |
|---|---|
| **Backup config** | Saves `config.json`, `wifi.json`, `mqtt.json`, `timers.json` to NVS |
| **Update filesystem** | Downloads and flashes `filesystem.bin` (new web UI) |
| **Restore config** | Writes the backed-up files back to LittleFS |
| **Update firmware** | Downloads and flashes `firmware.bin`, device reboots |

4. Progress percentage is shown in real time for filesystem and firmware steps
5. The page reloads automatically once the device is back online

> Wi-Fi credentials and all configuration are preserved across updates.

---

## OTA via PlatformIO (ArduinoOTA)

For development, enable OTA upload in `platformio.ini`:

```ini
upload_protocol = espota
upload_port = 192.168.x.x   ; device IP or semaphore.local
```

Then flash normally:

```bash
pio run -e esp32c3 --target upload
```

---

## Firmware Sources

OTA updates download from the latest GitHub Release:

| File | Description |
|---|---|
| `firmware.bin` | Application firmware |
| `filesystem.bin` | LittleFS image (web UI + assets) |
