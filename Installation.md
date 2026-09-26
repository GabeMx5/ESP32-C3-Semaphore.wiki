# Installation

## Halloween Edition

A seasonal variant of the firmware with a Halloween-themed interface and orange colour scheme.

![Halloween Edition](Semaphore_halloween.gif)

| | |
|---|---|
| **Web Installer** | [gabemx5.github.io/ESP32-C3-Semaphore/halloween/](https://gabemx5.github.io/ESP32-C3-Semaphore/halloween/) |
| **Source branch** | `halloween-edition` |
| **Firmware version** | `1.2.9-halloween.1` |

> The Halloween Edition shares the same firmware base and installation process as the standard version. Wi-Fi setup, OTA updates and all features work identically.

---

## Web Installer (recommended)

Flash the firmware directly from the browser — no tools required.

**Requirements:**
- Chrome or Edge on desktop (Web Serial API)
- USB cable (data, not charge-only)

1. Open **[https://gabemx5.github.io/ESP32-C3-Semaphore/](https://gabemx5.github.io/ESP32-C3-Semaphore/)**
2. Connect the device via USB
3. Click **Install** and select the serial port
4. Wait for the flash to complete

### Wi-Fi Setup (Improv Serial)

After flashing, the device enters the **Improv Wi-Fi wizard** automatically:

1. The installer shows a Wi-Fi configuration dialog
2. Enter your SSID and password within **1 minute**
3. The device connects, saves the credentials and reboots
4. Open `http://semaphore.local` in your browser

> The Improv wizard only runs on first boot when no Wi-Fi credentials are saved. On subsequent reboots the device connects automatically.

#### Improv timeout — Access Point fallback

If no credentials are entered within **60 seconds**, the wizard times out and the device automatically reboots into **Access Point mode**:

| Parameter | Value |
|---|---|
| SSID | `Semaphore` |
| IP | `192.168.4.1` |
| Timeout | 3 minutes, then auto-restart |

Connect to the `Semaphore` network and open `http://192.168.4.1` to configure Wi-Fi from the **SETTINGS tab** of the web interface. Once credentials are saved the device reboots and connects normally.

---

## USB Flash via PlatformIO

For development builds (no Improv wizard):

```bash
# Install dependencies and build
pio run -e esp32c3

# Flash firmware
pio run -e esp32c3 --target upload

# Upload filesystem (web UI)
pio run -e esp32c3 --target uploadfs

# Monitor serial output
pio device monitor
```

### OTA (after first flash)

Uncomment these lines in `platformio.ini` and run the same upload commands:

```ini
upload_protocol = espota
upload_port = 192.168.x.x   ; device IP
```

---

## Resetting Wi-Fi credentials

Delete `/wifi.json` from the device filesystem or use the **Restore** function in the INFO tab with a backup that has no Wi-Fi config.
