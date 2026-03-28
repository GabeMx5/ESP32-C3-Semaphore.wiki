# Alexa

The device emulates a **Philips Hue Bridge** on the local network, allowing Alexa to discover and control each LED with voice commands — no cloud account, no external service, no skill required.

---

## How It Works

The firmware implements a custom Hue Bridge emulation (no external library). It responds to UPnP/SSDP discovery requests on the local network, presenting itself as a Hue bridge with three "extended color" light bulbs — one per LED.

Alexa communicates directly with the device over HTTP on the local network. No internet connection is involved after initial discovery.

---

## Setup

1. Make sure the device and the Alexa speaker are on the same Wi-Fi network.
2. Say **"Alexa, discover devices"** (or open the Alexa app → Add Device → Other → Discover).
3. Alexa finds three lights:

| Alexa device name | LED |
|---|---|
| Semaphore top | LED 2 (top) |
| Semaphore middle | LED 1 (middle) |
| Semaphore bottom | LED 0 (bottom) |

> **Note:** If you previously discovered the device with an older firmware version, delete the existing Semaphore devices from the Alexa app before running a new discovery.

---

## Voice Commands

| Command | Effect |
|---|---|
| "Alexa, turn on Semaphore top" | Turns LED 2 on (restores last color) |
| "Alexa, turn off Semaphore middle" | Turns LED 1 off |
| "Alexa, set Semaphore bottom to red" | Sets LED 0 to red |
| "Alexa, dim Semaphore top to 50%" | Sets LED 2 brightness to 50% |
| "Alexa, set Semaphore middle to blue" | Sets LED 1 to blue |

Color and brightness changes are applied immediately and broadcast to the web interface via WebSocket. If the **Make changes persistent** toggle is enabled (INFO tab), the new state is saved to flash.

---

## Notes

- Discovery must be re-run if the device IP address changes (e.g. after a DHCP lease renewal). Assigning a static IP or DHCP reservation avoids this.
- Each LED is controlled independently; there is no group.
- The Alexa integration runs entirely on the local network — no internet connection is required.
