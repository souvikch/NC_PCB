# pH + TDS Combined Board — Interface Control Document

- **Document ID:** NC-ICD-PHTDS-001
- **Board ID:** NC-HW-PHTDS-001
- **Revision:** 0.4
- **Status:** Draft — connector-level details incomplete

## 1. Purpose

Record known electrical and logical interfaces between the combined pH/TDS board, sensor modules and Controller/Sensor Box. This document does not invent connector pin numbers or electrical ratings absent from the source material.

## 2. Known signals

| Signal | Direction at board | Function | Current definition |
|---|---|---|---|
| PH_PWR_EN | Input | pH high-side switch control | GPIO14 in source pinout; active-low |
| TDS_PWR_EN | Input | TDS high-side switch control | GPIO15 in source pinout; active-low; ESP32 strap review required |
| PH_AISO_EN | Input | pH TS5A3157 IN control | External control connector; HIGH isolates, LOW connects NC to COM |
| TDS_AISO_EN | Input | TDS TS5A3157 IN control | External control connector; HIGH isolates, LOW connects NC to COM |
| ADS_PH_ALERT_RDY | Output | ADS1115 #1 alert/ready | GPIO16 in source pinout |
| ADS_TDS_ALERT_RDY | Output | ADS1115 #2 alert/ready | GPIO17 in source pinout |
| I2C_SCL_CH7 | Bidirectional bus | ADS 1 / pH downstream clock | LPT pin 12 per source pinout |
| I2C_SDA_CH7 | Bidirectional bus | ADS 1 / pH downstream data | LPT pin 13 per source pinout; destination label blank in source |
| I2C_SCL_CH6 | Bidirectional bus | ADS 2 / TDS downstream clock | LPT pin 10 per source pinout |
| I2C_SDA_CH6 | Bidirectional bus | ADS 2 / TDS downstream data | LPT pin 11 per source pinout; destination label blank in source |
| I2C_SCL_CH5 | Bidirectional bus | I2C-HUB1 downstream clock | LPT pin 8 per source pinout |
| I2C_SDA_CH5 | Bidirectional bus | I2C-HUB1 downstream data | LPT pin 9 per source pinout; destination label blank in source |
| SENSOR_3V3 | Output | Switched module supply | Owner-selected nominal 3.3 V; actual loaded voltage/current to verify |
| LOGIC_3V3 | Output | ADC and analog switch supply | 3.3 V nominal |
| GND | Reference | Common ground | Grounding/return plan pending review |

## 3. Analogue input range selection

Two local configuration jumpers are implemented in the schematic and do not consume controller GPIOs:

| Reference | Channel | Pins 1–2 | Pins 2–3 | Selected output |
|---|---|---|---|---|
| JP-PH | pH | DIRECT, verified 0–3.0 V max | DIVIDED, verified up to 5.5 V max | TS5A3157 pH input |
| JP-TDS | TDS | DIRECT, verified 0–3.0 V max | DIVIDED, verified up to 5.5 V max | TS5A3157 TDS input |

Each divided path uses a provisional 18 kΩ / 22 kΩ, 1% divider (nominal 0.55 ratio). The divider must precede the TS5A3157. Sensor output range, source impedance and the permanent approximately 40 kΩ divider load must be verified before values are frozen. The jumper selects signal scaling, not sensor supply voltage. See [ANALOG_INPUT_SELECTION.md](ANALOG_INPUT_SELECTION.md).

## 4. ALERT/RDY connector

The schematic exposes both ADS1115 open-drain ALERT/RDY outputs on a dedicated connector:
- Pin 1: `PH_ADC_ALERT_RDY` (source pinout GPIO16 / ADC 1 interrupt).
- Pin 2: `TDS_ADC_ALERT_RDY` (source pinout GPIO17 / ADC 2 interrupt).
- Pin 3: GND.
- Pin 4: `LOGIC_3V3_IN` reference supply.

Each ALERT/RDY net has a 10 kΩ pull-up placeholder to `LOGIC_3V3_IN`. Confirm the controller input voltage tolerance and pull-up requirements before wiring.

## 5. Voltage domains

The Sensor Box pinout document records:
- 12 VDC Sensor Box input.
- Internal conversion to 3.4 VDC.
- 3.4 VDC I2C/GPIO interface requirement.
- 3.4 VDC initial no-load converter setting; loaded value pending measurement and tuning.

The board design direction separately selects a nominal 3.3 V supply for sensor modules and ADS1115/TS5A3157 logic.

These values are not to be treated as interchangeable. Before connecting the board:
- Measure the actual loaded interface rail.
- Identify the I2C pull-up voltage on each side of any connector/mux.
- Verify every device's supply and input absolute maximum ratings.
- Decide whether level translation or separate rails are required.
- Confirm the ground reference and cable return path.

## 6. Connector definition status

Connector manufacturer/series, contact count, pin numbering, mating-face orientation, cable type, wire colours, supply-current ratings and protection are not established by the source pinout. These must be specified before the schematic connector symbols are finalized.

## 7. Connector pitch standard

The standard pitch for every connector mounted on this PCB is **2.54 mm (0.1 in)**. This applies to power, controller, sensor-module, I2C, ALERT/RDY and analog-isolation control connectors. The ADS1115 breakout module is mounted vertically through-hole and its header pitch is also 2.54 mm. No 2.50 mm-pitch connector is permitted in this design revision. Connector family, pin count, numbering and mating orientation remain subject to part selection and mechanical verification.

## 8. Source references

1. `souvikch/controller` — `docs/hardware/ph-tds-combined-board.md`, revision 0.1, blob SHA `cb3a023faa61fbdd2911f0d3237c374e4e5b567b`.
2. `souvikch/controller` — `docs/hardware/controller-sensor-box-pinout-v1.0.md`, revision 1.0.3, blob SHA `984b3f8f6c2cee352e29f95c6c50404ce5c279ff`.

The source pinout explicitly leaves the destination cells for the CH5/CH6/CH7 SDA rows unspecified. This ICD preserves that uncertainty.