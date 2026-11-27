# ESPHome Sump Controller (ESP8266)

> [!IMPORTANT]
> **Work in progress:** Verify the wiring and pump behavior with the pump disconnected before putting the controller into service.

> [!NOTE]
> V3 is currently WIP - This will feature ESP32-S3 WROOM Module and a complete PCB Design (However, may be a while!)

> [!WARNING]
> This DIY controller, designed as a means to explore electronics and ESP Home. This is not a certified safety device and should not be the only protection against flooding.

This ESPHome configuration targets a NodeMCU v2 ESP8266. It reads an analog fuel sender for a continuous level estimate and monitors a two-level float switch. The fuel sender percentage currently drives automatic pump control; see [Current configuration notes](#current-configuration-notes) for important details about how the float switches and safety controls behave in the YAML.

## Hardware and wiring

| Function | ESP8266 pin | Configuration |
|---|---:|---|
| Fuel sender signal | A0 | ADC input; `Sender Raw Voltage` |
| Low float status | GPIO12 (D6) | Digital input; `Float Low` |
| High float status | GPIO13 (D7) | Digital input; `Float High` |
| Pump control | GPIO14 (D5) | Output to external control/relay circuit; internal ESPHome switch |
| I2C SDA | GPIO4 | SHT4x and BMP280 |
| I2C SCL | GPIO5 | SHT4x and BMP280 |

![Sump controller wiring diagram](image.png)

The diagram shows the external float/relay logic and sender divider. GPIO12 and GPIO13 read the circuit's low/high status signals; the float switches are not wired directly to those pins. GPIO14 controls the external circuit. Use an analog signal-conditioning circuit compatible with your board's ADC input range, and verify the sender voltage before connecting it. The YAML does not configure internal pull-up or pull-down resistors for the status inputs, so ensure the external circuit gives them defined states.

The I2C sensors configured are an SHT4x (humidity and temperature) and a BMP280 at address `0x76` (pressure). They are optional to the sender/float/pump functions, but the YAML expects them on the I2C bus.

![alt text](image.png)

## Level measurement and pump control

`Sender Raw Voltage` is sampled every 100 ms. The `Level` sensor converts it to a percentage using the configurable `Sender Min Voltage` and `Sender Max Voltage` endpoints, then clamps the result to 0–100%. The default endpoints are 0.05 V and 1.52 V. Calibrate these to the sender at the empty and full levels, and keep the maximum endpoint greater than the minimum.

Automatic pump control checks the percentage every 100 ms:

- Turns the pump on at or above `Pump On %` (default 60%).
- Turns the pump off at or below `Pump Off %` (default 20%).
- Holds the current state between the two thresholds.
- Applies `Pump Min ON Time` (default 3 seconds) and `Pump Min OFF Time` (default 20 seconds) to reduce short cycling.
- Turns the pump off and sets the killswitch if `Pump Max Runtime` is exceeded (default 60 minutes), except while override mode is active.

`Pump Override Mode` forces the pump on. `Pump Killswitch` requests it off; however, see the precedence warning below before relying on it as a safety cutoff.

## Home Assistant entities

### Configuration numbers

- `Pump On %` and `Pump Off %`
- `Pump Min ON Time` and `Pump Min OFF Time` (seconds)
- `Pump Max Runtime` (minutes)
- `Sender Min Voltage` and `Sender Max Voltage` (volts)

### Sensors

- `Level` (calculated sender percentage)
- `Sender Raw Voltage`
- `Float Low` and `Float High` binary sensors
- `Pump State` and `Fault Alarm` binary sensors
- `Humidity`, `Temperature`, and `Pressure` (I2C sensors)

### Switches

- `Pump Override Mode`
- `Pump Killswitch`

The GPIO14 pump relay switch is internal and is not exposed as a regular Home Assistant switch.

## Setup

1. Create `secrets.yaml` with the keys used by the configuration:
   - `wifi_ssid`
   - `wifi_password`
   - `sump_controller_v2__encryption_key`
   - `sump_controller_v2__ap_password`
   - `sump_controller__web_password`
2. Wire the sender, float switches, relay, and any I2C sensors according to the pin table. Confirm the sender voltage is safe for the board's ADC.
3. Configure and flash `sump-controller.yaml` using the ESPHome Dashboard or CLI.
4. In Home Assistant, check the raw sender voltage and both float states. Calibrate the sender endpoints and pump thresholds.
5. Test the relay and all pump-control behavior with the pump disconnected before operating it.

## Current configuration notes

These are behaviors of the current YAML, not assumptions about intended operation:

- The float inputs are monitored, but automatic pump control uses the sender percentage thresholds; the floats do not currently start or stop the pump.
- `Fault Alarm` reports a high float active without the low float, or the pump relay active without the low float. The fault check inside pump logic is commented out, so this alarm does not currently inhibit the pump.
- `Pump State` is calculated as the relay being on **or both float inputs being active**. It may therefore report on even when the relay itself is off.
- Override mode is checked before the killswitch. If both are enabled, override mode turns the pump on; max-runtime protection is also bypassed during override. Do not treat the killswitch as an independent hard safety cutoff while override mode can be active.

Review these points against the desired safety behavior before relying on the controller. In particular, if the floats are intended as backup pump controls or a safety interlock, the YAML pump logic needs to be changed and tested accordingly.

## License

MIT License
