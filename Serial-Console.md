# Serial Console

The firmware exposes an interactive command interface over the USB serial port. It is useful for diagnostics and configuration without needing access to the web interface.

## Connecting

Connect the ESP32-C3 via USB and open a serial monitor at **115200 baud** (8N1). Any terminal program works: PlatformIO Serial Monitor, Arduino IDE Serial Monitor, `screen`, `minicom`, etc.

```bash
# PlatformIO
pio device monitor --baud 115200

# macOS / Linux with screen
screen /dev/tty.usbmodem* 115200
```

Once connected, press Enter to get a prompt. Type `help` to list all available commands.

---

## Commands

### `help`

Prints a list of all available commands with a short description.

```
> help
Available commands:
  help                   List all commands
  status                 Device overview
  version                Firmware version
  ip                     Current IP address
  ssid                   Get current WiFi SSID
  ssid <value>           Set WiFi SSID (saved, requires reboot)
  password <value>       Set WiFi password (saved, requires reboot)
  hostname <value>       Set mDNS hostname (saved, requires reboot)
  rssi                   WiFi signal strength in dBm
  heap                   Free heap memory
  uptime                 Seconds since boot
  reboot                 Restart the device
```

---

### `status`

Prints a full device overview in a single command: IP address, SSID, signal strength, mDNS hostname, free heap, uptime, and firmware version.

```
> status
IP:       192.168.1.42
SSID:     MyNetwork
RSSI:     -58 dBm
Hostname: semaphore.local
Heap:     187432 bytes
Uptime:   3724 s
Version:  1.5.0
```

---

### `version`

Prints the firmware version string.

```
> version
1.5.0
```

---

### `ip`

Prints the current IP address assigned by DHCP (or the configured static IP).

```
> ip
192.168.1.42
```

---

### `ssid`

Without arguments, prints the currently configured WiFi SSID.

```
> ssid
MyNetwork
```

With an argument, sets a new SSID. The value is saved to `wifi.json` immediately; a reboot is required for the change to take effect.

```
> ssid MyOtherNetwork
SSID set to: MyOtherNetwork (reboot required)
```

---

### `password <value>`

Sets the WiFi password. The value is saved to `wifi.json` immediately; a reboot is required for the change to take effect. The password is not echoed back for security.

```
> password mysecretpass
Password updated (reboot required)
```

---

### `hostname <value>`

Sets the mDNS hostname. The device will be reachable at `http://<hostname>.local` after reboot. The value is saved to `wifi.json`.

```
> hostname trafficlight
Hostname set to: trafficlight (reboot required)
```

---

### `rssi`

Prints the current WiFi signal strength in dBm. A value closer to 0 means a stronger signal (e.g. -40 dBm is excellent, -80 dBm is weak).

```
> rssi
-58 dBm
```

---

### `heap`

Prints the amount of free heap memory in bytes. Useful for detecting memory leaks or checking headroom under load.

```
> heap
187432 bytes
```

---

### `uptime`

Prints the number of seconds elapsed since the last boot.

```
> uptime
3724 s
```

---

### `reboot`

Restarts the device immediately. Configuration changes that require a reboot (SSID, password, hostname) are applied after this command.

```
> reboot
Rebooting...
```

---

## Notes

- All configuration changes made via serial (`ssid`, `password`, `hostname`) are written to flash immediately but take effect only after a reboot.
- The serial console coexists with the Improv Wi-Fi Serial wizard used during first-boot setup; Improv takes priority immediately after flashing.
- The source code for the serial console is in `src/serialConsole.h`.
