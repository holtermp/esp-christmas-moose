# Christmas Moose – Plan

Backlighting for three plastic mooses sitting on the balcony rail, driven by a
Wemos D1 mini pro and two Adafruit NeoPixel star strands. Controlled through a
small web interface with effect selection and an on/off schedule.

![Mooses on the rail](images/02-three-mooses-on-rail.jpg)

## Hardware

| Part | Details |
|------|---------|
| Controller | Wemos D1 mini pro (ESP8266) |
| LEDs | 2 × [Adafruit #5982 NeoPixel Star Shape Pixel Strand](http://adafru.it/5982), 20 × RGB 5050 each, 5 V, ~15 cm pixel pitch |
| Power | 3 A USB charger into the D1 mini USB port |
| Mooses | 3 translucent plastic mooses: blue (left), faded red (middle), blue (right) |

![LED strand](images/01-led-strand-adafruit-5982-star.jpg)

### Wiring

The three wires of strand 1 are soldered directly to the D1 mini; strand 2 is
plugged into the output of strand 1, giving a single chain of 40 pixels.

| D1 mini pro | Strand 1 input |
|-------------|----------------|
| 5V          | +5V (red)      |
| GND         | GND            |
| D2 (GPIO4)  | DIN            |

Strand 1 DOUT → strand 2 DIN (JST connector). The joint ends up inside moose 2.

Notes:

- **Current limit:** USB 5 V reaches the 5V pin through a small diode (and on
  some revisions a polyfuse) rated well below 3 A. The firmware caps total
  brightness to stay around **≤ 1 A**. 40 pixels at full white would draw ~2.4 A.
  If more brightness is ever needed, feed the strand's +5V/GND directly from the
  charger instead of through the board.
- **Data level:** the ESP8266 outputs 3.3 V, the pixels expect ~0.7 × VDD. This
  usually works with a short first wire and the slightly reduced 5 V after the
  diode. If the first pixel flickers, add a 74AHCT125 level shifter.
- **Data pin:** D2 is safe. Avoid D3, D4, D8 (boot strapping pins).
- Optional: ~330 Ω series resistor in the data line, ≥ 470 µF capacitor across
  5V/GND at the strand input.

### Pixel layout

The controller sits at the **left end** of the rail (viewed from the front).
4 rail pixels separate the mooses, because adjacent pixels are only 15 cm apart.

| Index | Segment |
|-------|---------|
| 0–3   | Rail: lead-in |
| 4–11  | Moose 1 (blue, left) |
| 12–15 | Rail: gap 1 |
| 16–23 | Moose 2 (faded red, middle) – strand joint between 19 and 20 |
| 24–27 | Rail: gap 2 |
| 28–35 | Moose 3 (blue, right) |
| 36–39 | Rail: tail |

### Pixel positions inside a moose

Eight star pixels are glued into the existing holes on the back of each moose.
The numbering in the photo comes from the old installation, which was fed from
the right. Because the new chain is fed from the left, the order is **mirrored**:

![LED positions (back view)](images/03-moose-back-led-positions.jpg)

| New # | Photo # | Position |
|-------|---------|----------|
| 1 | 8 | base, photo left |
| 2 | 7 | hip, photo left |
| 3 | 6 | neck, photo left |
| 4 | 5 | antler, photo left |
| 5 | 4 | antler, photo right |
| 6 | 3 | neck, photo right |
| 7 | 2 | hip, photo right |
| 8 | 1 | base, photo right |

Pixels 4 and 5 are the **antlers**, 3 and 6 the **neck**, 1, 2, 7 and 8 the **body/base**.
The firmware uses a mapping table, so a different physical order is easy to fix.

## Software

PlatformIO, `espressif8266`, board `d1_mini_pro`, Arduino framework.

### Libraries

- `adafruit/Adafruit NeoPixel`: LED output
- `ottowinter/ESPAsyncWebServer-esphome`: web interface (as in esp-motor-tester)
- `bblanchon/ArduinoJson`: settings and REST API
- Core: `ESP8266WiFi`, `ESP8266mDNS`, `ArduinoOTA`, `LittleFS`

### Network

- Wi-Fi credentials in `include/secrets.h` (git-ignored; a `secrets.h.example`
  template is committed).
- Hostname / mDNS: `christmas-moose` → `http://christmas-moose.local`
- OTA updates via `espota` (`upload_port = christmas-moose.local`), serial upload
  as fallback.
- Time from NTP, time zone Europe/Berlin (`CET-1CEST,M3.5.0,M10.5.0/3`).

### Web interface

A single page served from the board:

- **Power:** on / off (manual override)
- **Brightness:** slider, always clamped by the firmware current limit
- **Effect set:** checkboxes to choose which effects take part in the rotation
- **Effect runtime:** one common duration (minutes). When it expires, a random
  *other* effect from the selected set is started.
- **Current effect:** shown, with a button to skip to the next one
- **Schedule:** daily on/off time window (e.g. 16:00–23:30). Windows that cross
  midnight are supported. Can be disabled (always on).
- Status: current time, Wi-Fi signal, uptime

Settings are saved as JSON in LittleFS and survive power cycles.

**Manual override:** switching on/off in the web interface overrides the schedule
only until the next scheduled on/off time. After that the schedule takes over again.

**Rotation details:** a random effect from the selected set is chosen, never the
one that is currently running. If only one effect is selected, it keeps running.
If none are selected, the first effect is used.

### Defaults (first boot / no settings file)

| Setting | Default |
|---------|---------|
| Power | on, schedule enabled |
| Schedule window | 16:30–23:30 daily |
| Brightness | 75 % of the firmware current limit |
| Effect runtime | 5 minutes |
| Effect set | all effects selected |

### Effects

Most effects use warm-white light on the mooses, which brings out the colour of
the plastic. Colour is used mainly on the rail. Each effect decides what the rail
pixels do.

| Effect | Mooses | Rail |
|--------|--------|------|
| **Breathe** | Each moose slowly fades up and down, out of step with the others | Dim warm glow |
| **Twinkle** | Warm base light with random sparkles | Random sparkles |
| **Antler glow** | Bodies dim, antlers (pixels 4/5) flicker like candles | Dim / off |
| **Fire** | Candle/fire flicker on all pixels | Fire flicker |
| **Wave** | Brightness moves from moose 1 to 3 and back ("passing the light") | Follows the wave between the mooses |
| **Snowfall** | White dots run down each moose, antlers → neck → body | Snowflakes drift along the rail |

### Planned code structure

```
include/
  config.h           pins, LED count, segment and moose mapping, current limit
  secrets.h          Wi-Fi credentials (git-ignored)
  secrets.h.example
src/
  main.cpp           setup/loop wiring everything together
  Layout.*           segment/index helpers (moose n, pixel k, rail segments)
  Effects.*          effect implementations + registry
  EffectManager.*    rotation through the selected set, runtime, random pick
  Settings.*         LittleFS JSON load/save
  Schedule.*         NTP time and on/off window
  WebUI.*            async web server, REST API, embedded HTML page
```

## Status & next steps

**Status (2026-12-03):** planning done. The project is a bare PlatformIO scaffold
(empty `setup()`/`loop()`, builds). No firmware has been written yet.
Repository: https://github.com/holtermp/esp-christmas-moose (public, so never commit `secrets.h`).

**Next steps:**

1. Implement the firmware following the code structure above. Add the libraries
   to `lib_deps`, and create `include/secrets.h.example` (`WIFI_SSID`, `WIFI_PASSWORD`,
   optional `OTA_PASSWORD`).
2. **First flash over USB** (`pio run -t upload --upload-port /dev/ttyUSB0`),
   because OTA only works once the firmware is running. After that, set
   `upload_protocol = espota` / `upload_port = christmas-moose.local` in
   `platformio.ini`, using the same comment style as esp-motor-tester.
3. Verify on hardware (see below), then fine-tune effects and the current limit.

## Open points / to verify on hardware

- [ ] Confirm the colour order (expected GRB) and that the pixel order matches the table above.
- [ ] Check whether the 3.3 V data line drives the first pixel reliably.
- [ ] Measure current at maximum allowed brightness and adjust the cap.
- [ ] Decide whether to enlarge the holes after the first gluing attempt.
- [ ] Weatherproofing of the controller on the balcony.
