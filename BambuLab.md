# BambuLab Integration

The device can connect to a **BambuLab printer** on the local network via MQTT TLS and display the print status on the three LEDs in real time.

---

## How It Works

The device connects to the printer's built-in MQTT broker on port **8883** using TLS (certificate not verified). After connecting it subscribes to the printer's status topic and waits for the printer to publish its state — the printer sends periodic state updates autonomously within seconds of a new subscriber connecting, so no explicit state request is needed. The printer publishes its `gcode_state` field every few seconds.

---

## Configuration

Open the **BAMBU tab** in the web interface. In the **Connection** section you will find the following fields:

| Field | Description |
|---|---|
| **Enable BambuLab** | Master toggle — must be checked to connect |
| **Printer IP** | Local IP address of the printer (e.g. `192.168.1.156`) |
| **Serial Number** | Printer serial number (visible on the printer display or the BambuStudio app) |
| **Access Code** | 8-character LAN access code (Settings → Network → LAN access code on the printer) |

Press **Save** to apply. The connection is established immediately without a reboot.

### State Colors

In the **State Colors** section of the BAMBU tab, you can customise the LED colors for each printer state.

Select a state from the drop-down. Three rows appear — **LED Top**, **LED Middle**, **LED Bottom** — each with a colored dot. Click a dot to open the color picker and change the color. Changes are applied and saved immediately.

The default mapping matches the hardcoded behavior: Idle/Finished → bottom green, Printing → middle orange, all other active states → top red, Unknown/Offline → all off.

The connection status and current printer state are shown below the form:

| Status | Meaning |
|---|---|
| Disabled | BambuLab integration is turned off |
| Disconnected | Enabled but not connected (wrong IP/credentials, or printer offline) |
| Idle / Preparing / Printing / … | Connected — printer state updated in real time |

Credentials are stored in `/bambu.json` on the device (excluded from version control). They are included in the **Backup / Restore** function.

---

## Printer States

| State | Display label |
|---|---|
| `IDLE` | Idle |
| `PREPARE` | Preparing |
| `RUNNING` | Printing |
| `PAUSE` | Paused |
| `FINISH` | Finished |
| `FAILED` | Failed |
| `INIT` | Init |
| `SLICING` | Slicing |
| `OFFLINE` | Offline |

---

## Printer Mode (BAMBU Tab)

When BambuLab is connected, the **BAMBU tab** shows a **Bambulab Mode** section at the top.

### Printer mode toggle

Enabled only while the printer is connected. When turned ON:

- Stops any active Cycle, Party, or Rainbow effect
- Overrides all other effects — maps the printer state to the LEDs in real time:

| Printer state | LED | Color |
|---|---|---|
| Printing / Failed | Top (LED 2) | Red |
| Preparing / Pausing / Init / Slicing | Middle (LED 1) | Yellow |
| Idle / Finished | Bottom (LED 0) | Green |
| Unknown / Offline | — | All off |

The LED overlay does **not** modify the saved LED colors — disabling the mode restores the LEDs to their previous state exactly.

### Idle off (min)

Number of minutes after which all LEDs are turned off when the printer has been **Idle** or **Finished** for that duration. Set to `0` to disable the timeout.

As soon as the printer enters a new state (e.g. a new print starts), the LEDs come back on automatically.

The mode toggle and idle timeout are persisted in `config.json` together with the other effect settings.

> The idle timer runs independently of Printer mode — the INFO tab always shows how long the printer has been idle, even when Printer mode is OFF.

---

## Timers

BambuLab mode can be scheduled via the **TIMER tab**:

| Action | Description |
|---|---|
| `Printer Mode ON` | Enables BambuLab mode at the scheduled time |

`Printer Mode ON` with a **duration** automatically turns the mode off when the duration expires — useful for enabling printer mode only during working hours.

---

## Serial Console

BambuLab can also be configured from the [[Serial Console]] or the CON tab:

```
bambu                   — show config and status
bambu ip 192.168.1.x    — set printer IP
bambu serial XXXXXXXX   — set serial number
bambu code xxxxxxxx     — set access code
bambu enable            — enable BambuLab
bambu disable           — disable BambuLab
```

---

## Serial Log

The firmware logs only state changes:

```
[BambuLab] connected, state: idle
[BambuLab] state: running
[BambuLab] state: finished
```
