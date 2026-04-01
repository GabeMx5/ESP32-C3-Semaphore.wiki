# Effects

All effects are mutually exclusive — enabling one automatically disables all others.

> **BambuLab mode** is also an effect and overrides all others when active. See [[BambuLab]] for details.

---

## Cycle

Activates LEDs sequentially: **top → middle → bottom**, then repeats.

- Configurable duration per phase (in seconds)
- Each LED uses its currently saved color

---

## Party

Random flashing on all LEDs simultaneously.

- **Madness** level (1–10) controls the flash speed and randomness

---

## Rainbow

Continuous HSV color spectrum scroll across all LEDs.

- **Cycle time** (seconds) controls how long a full color revolution takes

---

## Random Yes/No

The middle LED blinks with increasing speed, then reveals the answer:

- **Green** = Yes
- **Red** = No

Triggered by the dice button in the FX tab or via MQTT/HTTP.

---

## Guess

A guessing game:

1. The user picks a target LED (0, 1 or 2)
2. A 24-step animation runs, accelerating from 500 ms to 50 ms per step
3. The firmware reveals the winning LED
4. Result card shows **WINNER** or **LOSER**

---

## Morse Code

Flashes all LEDs in Morse code for any text entered by the user.

- Supported characters: A–Z, spaces
- Each character is separated by a short pause

---

## Weather Color

Sets each LED to a color based on real-time weather data from [Open-Meteo](https://open-meteo.com/):

| LED | Data | Color mapping |
|---|---|---|
| Top (LED 2) | Weather condition | Yellow = clear day · Dark blue = clear night · Steel blue = cloudy · Gray = fog · Light blue = drizzle · Blue = rain · Ice white = snow · Purple = storm |
| Middle (LED 1) | Temperature | Blue = 5 °C → Red = 30 °C (linear HSV) |
| Bottom (LED 0) | Humidity | Yellow = 0% → Green = 50% → Blue = 100% |

> Requires a location to be configured in the INFO tab. The button is disabled until weather data is available.

---

## Air Quality Color

Sets each LED to a color based on real-time air quality data from [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api):

| LED | Data | Color scale |
|---|---|---|
| Top (LED 2) | PM2.5 (µg/m³) | Green &lt;12 · Yellow &lt;35 · Orange &lt;55 · Red &lt;110 · Purple ≥110 |
| Middle (LED 1) | PM10 (µg/m³) | Green &lt;20 · Yellow &lt;40 · Orange &lt;140 · Red &lt;280 · Purple ≥280 |
| Bottom (LED 0) | NO₂ (µg/m³) | Green &lt;40 · Yellow &lt;100 · Orange &lt;200 · Red &lt;400 · Purple ≥400 |

The color scale follows standard AQI thresholds: green = good, yellow = moderate, orange = unhealthy for sensitive groups, red = unhealthy, purple = very unhealthy.

> Requires a location to be configured in the INFO tab. The button is disabled until air quality data is available. Data is updated every 30 minutes.
