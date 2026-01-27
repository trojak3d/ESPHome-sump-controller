# ESPHome Sump Controller (ESP32‑S3) — **WIP**

> ⚠️ **Work in Progress**
>
> This project is actively evolving. Hardware, probe geometry, thresholds, and firmware logic may change.  
> If you build from this repo, **test thoroughly** and treat this as a DIY controller, not a certified safety device.

A high‑reliability sump pump controller built with **ESPHome** for an **ESP32‑S3**. It monitors multiple conductive level probes and controls a pump relay (and an optional crawlspace light relay) with safety protections, diagnostics, and Home Assistant integration.

---

## Disclaimer

This project is provided for educational and personal use. The author is not responsible for flooding, damage, injury, or any other issues caused by hardware failure, wiring mistakes, misconfiguration, or incorrect use.

**Do not rely on this as your only safety mechanism.** Always use secondary protections such as:
- a mechanical float switch / backup pump
- a high‑water alarm
- a leak sensor outside the pit

---

## Features

### Water level detection (5 states)
Derived from **4 conductive probes**:

- **Dry** (no probes triggered)
- **Very Low**
- **Low**
- **Medium**
- **High**

Noise mitigation:
- **consecutive-sample confirmation** (configurable) to reduce false triggers from splashes and electrical noise

### Pump control logic (with hysteresis)
- **Pump turns ON** when water reaches **Medium** or **High**
- **Pump turns OFF** when water drops to **Very Low** or **Dry**
- **Low** acts as a hysteresis band (pump generally holds state)

Anti short-cycling:
- configurable **Min Pump ON Time**
- configurable **Min Pump OFF Time**

### Safety & protection
- **Fault detection** if probe sequence is inconsistent (e.g., Medium reads wet while Low reads dry)
- **Max Pump Runtime** protection (overrun → pump OFF + killswitch latches)
- **Watchdog protection** enabled via ESP-IDF task WDT options
- Pump relay defaults **OFF on boot** (logic corrects state immediately after)

### Home Assistant integration
Exposes:
- level states (Dry → High) and `Fault Alarm`
- pump state and timing diagnostics
- tunable parameters in HA:
  - Threshold (ADC trigger)
  - Samples
  - Min Pump ON/OFF Time
  - Max Pump Runtime
- manual controls:
  - pump override mode
  - pump killswitch
  - crawlspace light relay

---

## How it works (high-level)

### Switched ground probe sampling
To reduce ghost readings and limit continuous current through the probes, the firmware uses a **switched ground** approach:

1. Enable probe common reference (switched ground)
2. Wait briefly for voltages to settle
3. Sample all ADC channels
4. Disable switched ground again

Sampling occurs every **100ms**.

### Consecutive-sample counters
Each probe maintains a counter that increments only if its ADC reading stays below the configured threshold for `Samples` consecutive reads. This avoids triggering from splashes or transient noise.

### Fault detection
A fault is raised if probe activation is non-monotonic (e.g. a higher level reads wet while any lower level reads dry). Faults are intended to highlight wiring issues, corrosion, broken probes, or unexpected conduction paths.

> Note: Conductive probe systems can show coupling effects where readings shift as more probes become submerged. This is expected and handled with consecutive sampling, conservative thresholds, and fault detection.

---

## Hardware

### Controller
- **ESP32‑S3‑DevKitC‑1** (ESPHome, `esp-idf`)

### Probes (current WIP setup)
- Conductive probes made from copper rods:
  - one common reference electrode (probe “ground”) spanning the water column
  - four sense probes at increasing heights, insulated except ~5mm exposed at the tip

Each sense probe uses:
- **3.3V → 10k resistor → ADC GPIO → probe tip**

> ⚠️ This repo currently assumes **10k pull-ups**. Resistor values and probe geometry may be tuned later for better separation and stability across water conductivity changes.

### Relays
- Pump relay output
- Crawlspace light relay output

---

## Wiring / Pinout

### ADC probe inputs
- 3.3v → 10k resistor → **GPIO5**  → Very Low probe ADC
- 3.3v → 10k resistor → **GPIO6**  → Low probe ADC
- 3.3v → 10k resistor → **GPIO7**  → Medium probe ADC
- 3.3v → 10k resistor → **GPIO4**  → High probe ADC

### Switched probe reference (common)
- **GPIO10** → switched reference (configured as open-drain)

Current ESPHome output configuration:

```yaml
output:
  - platform: gpio
    id: probe_ground
    pin:
      number: GPIO10
      mode: OUTPUT_OPEN_DRAIN
      inverted: true
```

### Relays
- **GPIO40** → Pump relay
- **GPIO39** → Crawlspace light relay

### Power
- ESP32 powered via USB‑C or 5V rail
- Relay board VCC from 5V, and **GND shared** with ESP32

---

## Home Assistant Entities

### Configuration (Numbers)
- `Threshold` (V): ADC trigger threshold (conductive wet tends to read lower)
- `Samples`: consecutive samples required for a probe to be considered triggered
- `Min Pump ON Time` (s)
- `Min Pump OFF Time` (s)
- `Max Pump Runtime` (s)

### Diagnostics (Sensors)
- Raw ADCs:
  - `01 - ADC Very Low`
  - `02 - ADC Low`
  - `03 - ADC Medium`
  - `04 - ADC High`
- Timing:
  - `21 - Pump On Duration`
  - `22 - Pump Off Duration`
  - `23 - Pump State Change Interval`

### State (Binary Sensors)
- `Dry`
- `Very Low Level`
- `Low Level`
- `Medium Level`
- `High Level`
- `Fault Alarm`
- `Pump State`

### Controls (Switches)
- `Crawlspace Light Relay`
- `Pump Override Mode` (forces pump ON)
- `Pump Killswitch` (forces pump OFF)

---

## Setup

1. Create `secrets.yaml` with:
   - `wifi_ssid`
   - `wifi_password`
   - `sump_key` (API encryption key)
   - `sump_ota_password`
   - `sump_ap_password`

2. Wire the hardware per the pinout above.

3. Flash using ESPHome Dashboard or CLI.

4. In Home Assistant:
   - Confirm ADC readings change when probes are submerged
   - Tune `Threshold` and `Samples` for your water/probe geometry
   - Verify pump relay logic with the pump disconnected first

---

## Tuning Guide (practical)

### Step 1 — Establish “dry” baseline
With probes out of water / pit empty, note each ADC reading.

### Step 2 — Wet each probe deliberately
Raise water level (or dunk carefully) to trigger probes in order:
1. Very Low
2. Low
3. Medium
4. High

Observe ADC values and pick a `Threshold` that:
- is safely above the “wet” readings you expect
- is safely below the “dry” readings
- works with `Samples` > 1 to filter noise

### Step 3 — Adjust `Samples`
- Increase if you see splash/noise false positives
- Decrease if you miss transitions

> Tip: If your readings shift upward when multiple probes are wet, that’s normal for conductive multi-probe systems. Use conservative thresholds and consecutive sampling.

---

## Troubleshooting

### Pump won’t start
- Check `Fault Alarm` (fault blocks normal pump start)
- Check `Pump Killswitch` (forces pump OFF)
- Confirm `Min Pump OFF Time` hasn’t locked out start
- Verify relay wiring / polarity / relay board logic level

### Fault Alarm triggers unexpectedly
- Inspect probe order/wiring (higher probes should never trigger without lower probes)
- Check for corrosion, mineral bridges, or wiring damage
- Lower `Threshold` slightly and/or increase `Samples`

### ADC readings look “too close” together
- Conductivity may be high and probes may be coupling through the water
- Increase `Samples` and tune `Threshold`
- Consider future hardware improvements (resistor value changes, reference stabilization)

---

## Future improvements (planned / ideas)
- More robust handling of probe coupling under varying conductivity
- Improved documentation & wiring diagrams
- Optional additional safety sensors (leak detector / float switch integration)
- More advanced calibration workflow (not included yet)

---

## License
MIT License
