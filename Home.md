# ESP32-C3 Semaphore

A smart RGB traffic light based on the **Seeed XIAO ESP32-C3**, controllable via browser with a PWA web interface, MQTT/Home Assistant integration, and scheduled timers.

## Pages

- [[Installation]] — Flash via web installer or USB
- [[Web Interface]] — Browser-based control panel
- [[Effects]] — LED effects and games
- [[MQTT and Home Assistant]] — Integration and auto-discovery
- [[Alexa]] — Local-network voice control via Hue Bridge emulation
- [[OTA Update]] — Wireless firmware updates
- [[Wiring]] — Hardware connections
- [[HTTP API]] — HTTP endpoints and WebSocket protocol
- [[Serial Console]] — Interactive serial command interface
- [[BambuLab]] — BambuLab printer integration and printer mode

## Editions

| Edition | Installer | Description |
|---|---|---|
| **Standard** | [Web Installer](https://gabemx5.github.io/ESP32-C3-Semaphore/) | Default firmware |
| **Halloween** 🎃 | [Halloween Installer](https://gabemx5.github.io/ESP32-C3-Semaphore/halloween/) | Seasonal theme with orange colour scheme |

## Quick Start

1. Open the [Web Installer](https://gabemx5.github.io/ESP32-C3-Semaphore/) in Chrome or Edge
2. Connect the device via USB and click **Install**
3. Follow the Wi-Fi setup wizard (Improv Serial)
4. Open `http://semaphore.local` in your browser

## Hardware

| Component | Detail |
|---|---|
| MCU | Seeed XIAO ESP32-C3 with built-in SSD1306 OLED 128×64 |
| LEDs | 3× WS2812B (NeoPixel) on GPIO 10 |
| Storage | LittleFS on internal flash |

The three LEDs are arranged vertically: **top = LED 2**, **middle = LED 1**, **bottom = LED 0**.
