# NC-HW-PHTDS-001 — Selectable Analogue Input Scaling

- **Board:** NC-HW-PHTDS-001
- **Design revision:** 0.6
- **Status:** Schematic source implementation committed; KiCad validation pending
- **Applies to:** pH and TDS analogue output channels

## 1. Requirement

Provide an independent 3-position, 2.54 mm-pitch jumper for each sensor channel. The jumper selects whether the sensor analogue output reaches the ADS1115 path directly or through a passive attenuation network.

This is a signal-conditioning selection. It does not select the sensor supply voltage and it is not an I²C level shifter.

## 2. Circuit topology

Each channel uses a 1×3 header and a two-resistor divider:

- Header pin 1: raw sensor output (DIRECT).
- Header pin 2: selected output, routed to the existing TS5A3157 analogue-isolation switch.
- Header pin 3: divided output (5 V RANGE).
- Fit the shunt between pins 1–2 for DIRECT mode.
- Fit the shunt between pins 2–3 for DIVIDED mode.

The divider is connected from raw sensor output to analogue ground:

- R_TOP = 18 kΩ, 1%.
- R_BOTTOM = 22 kΩ, 1%.
- Divider node = junction of R_TOP and R_BOTTOM.

Nominal transfer ratio:

\[
V_{DIV}=V_{SENSOR}\times\frac{22}{18+22}=0.55V_{SENSOR}
\]

Examples:
- 3.0 V sensor output → 1.65 V at the ADC path in DIVIDED mode.
- 5.0 V sensor output → 2.75 V at the ADC path in DIVIDED mode.
- 5.5 V sensor output → 3.025 V nominal at the ADC path in DIVIDED mode.

The 1% worst-case high divider ratio is approximately 0.555, giving approximately 3.05 V for a 5.5 V input. This leaves margin below the 3.3 V supply rail, subject to actual resistor tolerance, sensor transient and fault limits.

The divider presents approximately 40 kΩ from the raw sensor output to ground. Its Thevenin resistance at the divided node is approximately 9.9 kΩ. Confirm that each sensor output can drive this load and that the ADS1115/TS5A3157 settling and leakage requirements are met. If not, revise the divider values or add a suitable buffer after analysis.

## 3. Placement in the signal chain

The selector and divider must be placed **before** the TS5A3157 analogue switch. The TS5A3157 is powered from 3.3 V and must never be exposed to the unattenuated 5 V-range signal.

Signal chain:

\[
\text{Sensor AOUT}\rightarrow\text{DIRECT/DIVIDED jumper}
\rightarrow\text{TS5A3157}\rightarrow\text{ADS1115 AIN0}
\]

The pH and TDS channels are independent. Use separate jumpers and divider pairs; do not combine their analogue outputs.

## 4. Configuration rules

| Jumper position | Intended sensor output range | Selected path |
|---|---:|---|
| Pins 1–2 (DIRECT) | Verified 0–3.0 V maximum | Raw sensor output |
| Pins 2–3 (DIVIDED) | Verified up to 5.5 V maximum | 0.55× attenuated output |

Do not select DIRECT merely because the sensor is powered from 3.3 V. Sensor supply voltage does not prove its analogue output range. Do not select DIVIDED as a substitute for input fault protection.

Silkscreen each jumper with **DIRECT** and **DIVIDED / 5V RANGE**. The latter is a nominal use label, not a claim that every sensor output is exactly 5.0 V.

## 5. Protection and verification requirements

- Confirm sensor output minimum, maximum, polarity, source impedance and transient/fault behaviour from the exact module documentation or measurement.
- Keep the conditioned signal within the ADS1115 normal input range (GND to VDD) and within the TS5A3157 powered signal range.
- Add any required series resistance, clamps or filtering only after reviewing leakage, clamp current, sensor source impedance and measurement settling.
- Verify that the divider's permanent 40 kΩ load does not disturb either sensor module.
- Verify both jumper modes with a calibrated 0–5.5 V source before connecting sensors.
- Test at resistor tolerance extremes and verify the ADC input never exceeds its rail.
- Never move a jumper while the sensor is powered unless the final hardware review explicitly permits hot switching.

## 6. Implementation status

The KiCad schematic source now contains JP-PH and JP-TDS (1×3, 2.54 mm headers), R9/R11=18 kΩ and R10/R12=22 kΩ (0603 footprints), with separate RAW, DIVIDED and SELECTED global nets. The sensor connector outputs feed the raw nets; jumper pin 2 feeds the corresponding TS5A3157 input. The divider is ahead of the TS5A3157. Component values remain provisional and can be changed without changing the architecture. Structural parenthesis/UUID checks passed. KiCad parse, ERC, netlist, PCB placement/routing, DRC and bench validation remain pending. No electrical or manufacturing validation is claimed.
