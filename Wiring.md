# Wiring

## Components

- Seeed XIAO ESP32-C3 (with built-in SSD1306 OLED 128×64)
- 3× WS2812B LEDs (or a strip of 3)

---

## Diagram

```
                ┌─────────────────────┐
                │     ESP32-C3        │
                │   (built-in OLED)   │
                │                     │
           5V  ─┤ 5V              GND ├─ GND
                │                     │
                │         D10 (GPIO10)├──────────┐
                └─────────────────────┘          │
                                                 │
      ┌──────────────────────────────────────────┘
      │         WS2812B chain
      │
      ▼
┌──────────┐      ┌──────────┐      ┌──────────┐
│  LED 2   │      │  LED 1   │      │  LED 0   │
│  (top)   ├─DO──►│ (middle) ├─DO──►│ (bottom) │
│ DIN VCC GND    │ DIN VCC GND    │ DIN VCC GND
└──┬───┬───┘      └──────────┘      └──────────┘
   │   │
  5V  GND
```

---

## Pin Summary

| Signal | Pin |
|---|---|
| LED data | D10 (GPIO 10) |
| LED power | 5V |
| LED ground | GND |

---

## Notes

- Use a **data-capable** USB cable for flashing
- Power the LEDs from the 5V pin — do not use 3.3V
- A 300–500 Ω resistor on the data line is recommended to protect against signal reflections
- Add a 100–1000 µF capacitor between 5V and GND near the first LED to prevent power spikes
