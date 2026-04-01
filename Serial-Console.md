# Serial Console

The firmware exposes an interactive command interface over the USB serial port. The same commands are also available in the **CON tab** of the [[Web Interface]], without needing a USB connection.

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

## Console Format

The console follows Tasmota conventions:

- Characters are **echoed** as you type them
- **Backspace** (DEL or `\b`) deletes the last character
- Each submitted command is prefixed with `CMD:` before being processed
- Each response line is prefixed with `RST:`
- A `>` prompt is printed after every command

```
> status
CMD: status
RST: Version  : 0.7.9
RST: IP       : 192.168.1.42
RST: SSID     : MyNetwork
RST: RSSI     : -58 dBm
RST: Hostname : semaphore.local
RST: Heap     : 187432 bytes
RST: Uptime   : 3724 s
>
```

---

## Commands

### `help`

Prints a list of all available commands with a short description.

---

### `status`

Prints a full device overview: firmware version, IP address, SSID, signal strength, mDNS hostname, free heap, and uptime.

```
> status
CMD: status
RST: Version  : 0.7.9
RST: IP       : 192.168.1.42
RST: SSID     : MyNetwork
RST: RSSI     : -58 dBm
RST: Hostname : semaphore.local
RST: Heap     : 187432 bytes
RST: Uptime   : 3724 s
>
```

---

### `version`

Prints the firmware version string.

```
> version
CMD: version
RST: 0.7.9
>
```

---

### `ip`

Prints the current IP address (DHCP-assigned or static).

```
> ip
CMD: ip
RST: 192.168.1.42
>
```

---

### `ssid`

Without arguments, prints the currently configured WiFi SSID.

```
> ssid
CMD: ssid
RST: MyNetwork
>
```

With an argument, sets a new SSID. Saved immediately; reboot required.

```
> ssid MyOtherNetwork
CMD: ssid MyOtherNetwork
RST: SSID saved. Reboot to apply.
>
```

---

### `password <value>`

Sets the WiFi password. Saved immediately; reboot required.

```
> password mysecretpass
CMD: password mysecretpass
RST: Password saved. Reboot to apply.
>
```

---

### `hostname`

Without arguments, prints the current mDNS hostname.

```
> hostname
CMD: hostname
semaphore.local
>
```

With an argument, sets the mDNS hostname. Saved to `wifi.json`; reboot required.

```
> hostname trafficlight
CMD: hostname trafficlight
RST: Hostname saved. Reboot to apply.
>
```

---

### `dhcp`

Without arguments, shows whether DHCP is currently enabled.

```
> dhcp
CMD: dhcp
RST: on
>
```

With `on` or `off`, enables or disables DHCP. Saved immediately; reboot required.

```
> dhcp off
CMD: dhcp off
RST: DHCP disabled. Reboot to apply.
>
```

---

### `staticip <value>`

Sets the static IP address. Only used when DHCP is disabled. Saved immediately; reboot required.

```
> staticip 192.168.1.100
CMD: staticip 192.168.1.100
RST: Static IP saved. Reboot to apply.
>
```

Without arguments, shows the currently configured static IP.

---

### `subnet <value>`

Sets the subnet mask. Without arguments, shows the current value.

```
> subnet 255.255.255.0
CMD: subnet 255.255.255.0
RST: Subnet saved. Reboot to apply.
>
```

---

### `gateway <value>`

Sets the default gateway. Without arguments, shows the current value.

```
> gateway 192.168.1.1
CMD: gateway 192.168.1.1
RST: Gateway saved. Reboot to apply.
>
```

---

### `dns <value>`

Sets the DNS server. Without arguments, shows the current value.

```
> dns 8.8.8.8
CMD: dns 8.8.8.8
RST: DNS saved. Reboot to apply.
>
```

---

### `rssi`

Prints the current WiFi signal strength in dBm. Closer to 0 = stronger signal.

```
> rssi
CMD: rssi
RST: -58 dBm
>
```

---

### `heap`

Prints the amount of free heap memory in bytes.

```
> heap
CMD: heap
RST: 187432 bytes
>
```

---

### `uptime`

Prints the number of seconds elapsed since the last boot.

```
> uptime
CMD: uptime
RST: 3724 s
>
```

---

### `reboot`

Restarts the device immediately. Configuration changes that require a reboot are applied after this command.

```
> reboot
CMD: reboot
RST: Rebooting...
>
```

---

## MQTT Commands

### `mqtt`

Without arguments, shows the full MQTT configuration and connection status.

```
> mqtt
CMD: mqtt
RST: Enabled  : yes
RST: Connected : yes
RST: Broker    : 192.168.1.10
RST: Port      : 1883
RST: Username  : mqttuser
RST: Client ID : semaphore
RST: Topic     : semaphore
>
```

---

### `mqtt broker <value>`

Sets the MQTT broker hostname or IP address. Saved and applied immediately.

```
> mqtt broker 192.168.1.10
CMD: mqtt broker 192.168.1.10
RST: Broker saved.
>
```

---

### `mqtt port <value>`

Sets the MQTT port (default: 1883). Saved and applied immediately.

```
> mqtt port 1883
CMD: mqtt port 1883
RST: Port saved.
>
```

---

### `mqtt user <value>`

Sets the MQTT username. Saved and applied immediately.

```
> mqtt user mqttuser
CMD: mqtt user mqttuser
RST: Username saved.
>
```

---

### `mqtt pass <value>`

Sets the MQTT password. Saved and applied immediately.

```
> mqtt pass mqttpass
CMD: mqtt pass mqttpass
RST: Password saved.
>
```

---

### `mqtt clientid <value>`

Sets the MQTT client ID. Saved and applied immediately.

```
> mqtt clientid semaphore
CMD: mqtt clientid semaphore
RST: Client ID saved.
>
```

---

### `mqtt topic <value>`

Sets the MQTT topic prefix used for all publish/subscribe topics. Saved and applied immediately.

```
> mqtt topic semaphore
CMD: mqtt topic semaphore
RST: Topic prefix saved.
>
```

---

### `mqtt enable` / `mqtt disable`

Enables or disables MQTT without changing any other settings. Saved and applied immediately.

```
> mqtt enable
CMD: mqtt enable
RST: MQTT enabled.
>
```

---

## BambuLab Commands

### `bambu`

Without arguments, shows the BambuLab configuration and current connection/printer status.

```
> bambu
CMD: bambu
RST: Enabled   : yes
RST: Connected : yes
RST: State     : running
RST: IP        : 192.168.1.156
RST: Serial    : 22E8BJ582801444
>
```

---

### `bambu ip <value>`

Sets the printer IP address. Saved and applied immediately.

```
> bambu ip 192.168.1.156
CMD: bambu ip 192.168.1.156
RST: Printer IP saved.
>
```

---

### `bambu serial <value>`

Sets the printer serial number.

```
> bambu serial 22E8BJ582801444
CMD: bambu serial 22E8BJ582801444
RST: Serial number saved.
>
```

---

### `bambu code <value>`

Sets the LAN access code (8 characters, visible in the printer's Network settings).

```
> bambu code 673aa3d7
CMD: bambu code 673aa3d7
RST: Access code saved.
>
```

---

### `bambu enable` / `bambu disable`

Enables or disables the BambuLab integration without changing credentials.

```
> bambu enable
CMD: bambu enable
RST: BambuLab enabled.
>
```

---

## Notes

- All WiFi configuration changes (`ssid`, `password`, `hostname`, `dhcp`, `staticip`, `subnet`, `gateway`, `dns`) are written to flash immediately but take effect only after a reboot.
- MQTT changes (`mqtt broker`, `mqtt port`, etc.) are saved and applied immediately without a reboot.
- During first-boot Improv Wi-Fi setup, the serial console runs concurrently. Bytes starting with `0x49` (`I`, the Improv magic header) are routed to the Improv handler; all other input is handled normally by the console.
- The source code for the serial console is in `src/serialConsole.h`.
