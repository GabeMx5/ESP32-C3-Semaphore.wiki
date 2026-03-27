# HTTP API

The device exposes a set of HTTP endpoints accessible at `http://<ip>` or `http://semaphore.local`.

All endpoints are on port **80**.

---

## GET `/ping`

Health check.

**Response:** `200 OK` — `pong`

```bash
curl http://semaphore.local/ping
```

---

## POST `/cmd`

Send any command to the device. Accepts the same JSON protocol as WebSocket.

**Request body:** `application/json`

**Response:** `200 OK` — `ok` · `400 Bad Request` — `invalid json`

```bash
curl -X POST http://semaphore.local/cmd \
  -H "Content-Type: application/json" \
  -d '{"type":"setLed","led":0,"on":true,"r":255,"g":0,"b":0}'
```

### Available commands

---

#### `setLed` — Set LED state and color

```json
{ "type": "setLed", "led": 0, "on": true, "r": 255, "g": 0, "b": 0, "blink": false }
```

| Field | Type | Description |
|---|---|---|
| `led` | int | LED index: `0` = bottom, `1` = middle, `2` = top |
| `on` | bool | Turn LED on or off |
| `r`, `g`, `b` | int (0–255) | RGB color |
| `blink` | bool | Enable blink mode (500 ms interval) |
| `brightness` | int (0–255) | Scale current color brightness (alternative to r/g/b) |

---

#### `all_off` — Turn off all LEDs

```json
{ "type": "all_off" }
```

---

#### `setCycle` — Cycle effect

```json
{ "type": "setCycle", "cycle": true, "topLedTime": 5, "middleLedTime": 5, "bottomLedTime": 5 }
```

| Field | Type | Description |
|---|---|---|
| `cycle` | bool | Enable / disable |
| `topLedTime` | int (seconds) | Duration for top LED |
| `middleLedTime` | int (seconds) | Duration for middle LED |
| `bottomLedTime` | int (seconds) | Duration for bottom LED |

---

#### `setParty` — Party effect

```json
{ "type": "setParty", "party": true, "partyMadness": 7 }
```

| Field | Type | Description |
|---|---|---|
| `party` | bool | Enable / disable |
| `partyMadness` | int (1–10) | Flash speed and randomness |

---

#### `setRainbow` — Rainbow effect

```json
{ "type": "setRainbow", "rainbow": true, "rainbowCycleTime": 5 }
```

| Field | Type | Description |
|---|---|---|
| `rainbow` | bool | Enable / disable |
| `rainbowCycleTime` | int (seconds) | Duration of a full color cycle |

---

#### `randomYesNo` — Yes/No animation

```json
{ "type": "randomYesNo" }
```

Middle LED blinks with increasing speed and reveals green (yes) or red (no).

---

#### `morse` — Morse code

```json
{ "type": "morse", "text": "SOS" }
```

| Field | Type | Description |
|---|---|---|
| `text` | string | Text to flash (A–Z, spaces) |

---

#### `guess` — Guess game

```json
{ "type": "guess", "led": 2 }
```

| Field | Type | Description |
|---|---|---|
| `led` | int | Target LED chosen by the player (0–2) |

---

#### `weatherColor` — Apply weather color effect

```json
{ "type": "weatherColor" }
```

Requires a location to be configured and weather data to be available.

---

#### `setLocation` — Update weather location

```json
{ "type": "setLocation", "latitude": 45.464664, "longitude": 9.188540 }
```

| Field | Type | Description |
|---|---|---|
| `latitude` | float | Decimal degrees |
| `longitude` | float | Decimal degrees |

---

#### `setConfig` — Persistence toggle

```json
{ "type": "setConfig", "makeChangesPersistent": true }
```

When `false`, LED and effect changes are not saved to flash.

---

#### `startOTA` — Start OTA update

```json
{ "type": "startOTA" }
```

Triggers a full OTA update (filesystem + firmware) from the latest GitHub release. Follows the same flow as the web UI update button.

---

## GET `/backup`

Download a full configuration backup as a JSON file.

**Response:** `200 OK` — `application/json` with `Content-Disposition: attachment; filename="semaphore-backup.json"`

The backup contains:

```json
{
  "config":  { ... },
  "wifi":    { ... },
  "mqtt":    { ... },
  "timers":  [ ... ]
}
```

```bash
curl http://semaphore.local/backup -o semaphore-backup.json
```

---

## POST `/restore`

Restore configuration from a backup file. The device does **not** reboot automatically — use `/restart` afterwards.

**Request body:** `application/json` — same format as `/backup` response

**Response:** `200 OK` — `restore completed` · `400 Bad Request` — `invalid json`

```bash
curl -X POST http://semaphore.local/restore \
  -H "Content-Type: application/json" \
  -d @semaphore-backup.json
```

---

## POST `/restart`

Reboot the device.

**Response:** `200 OK` — `restarting`

```bash
curl -X POST http://semaphore.local/restart
```

---

## WebSocket `/ws`

Real-time bidirectional communication. The web interface uses this for all live updates.

- Connects at `ws://<ip>/ws`
- Application-level ping/pong every 3 seconds (timeout 2 seconds)
- Same JSON command format as `POST /cmd`
- Device broadcasts state changes to all connected clients
