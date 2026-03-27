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

| `type` | Parameters | Description |
|---|---|---|
| `setLed` | `led` (0-2), `on`, `r`, `g`, `b`, `blink` | Set LED state and color |
| `all_off` | — | Turn off all LEDs |
| `setCycle` | `cycle` (bool), `topLedTime`, `middleLedTime`, `bottomLedTime` | Cycle effect |
| `setParty` | `party` (bool), `partyMadness` (1-10) | Party effect |
| `setRainbow` | `rainbow` (bool), `rainbowCycleTime` | Rainbow effect |
| `randomYesNo` | — | Trigger yes/no animation |
| `morse` | `text` (string) | Flash text in Morse code |
| `guess` | `led` (0-2) | Start guess game with target LED |
| `weatherColor` | — | Apply weather color effect |
| `setLocation` | `latitude`, `longitude` | Update weather location |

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
