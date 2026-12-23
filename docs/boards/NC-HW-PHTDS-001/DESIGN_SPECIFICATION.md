# pH + TDS Combined Measurement Board — Design Specification

- **Board ID:** NC-HW-PHTDS-001
- **Design revision:** 0.5
- **Lifecycle:** Design in progress
- **Repository:** `souvikch/NC_PCB`
- **KiCad project:** `boards/NC-HW-PHTDS-001/ph-tds-combined`
- **Primary source brief:** `souvikch/controller/docs/hardware/ph-tds-combined-board.md`
- **Primary source pinout:** `souvikch/controller/docs/hardware/controller-sensor-box-pinout-v1.0.md`

## 1. Purpose

Create one combined PCB for the existing pH and TDS sensor modules. The board is an interface/power-switching/ADC board; it does not redesign either sensor's analog front end.

This specification records confirmed design direction and separates it from unresolved engineering details. It is not a fabrication release.

## 2. Confirmed architecture

- Two independent sensor-module power branches, one for pH and one for TDS.
- Two ADS1115 ADCs, continuously powered from the 3.3 V logic rail.
- One ADC dedicated to pH and one to TDS.
- One TS5A3157 analog switch per sensor for the initial single-ended signal path.
- Reserve AIN0/AIN1 routing and component positions for optional differential measurement.
- Reserve the ability to isolate both differential conductors: a fully switched differential implementation requires a second analog switch per sensor unless the negative/reference leg is proven safe to remain connected.
- Sensor power branches are mutually exclusive during normal firmware operation.
- Both sensor power branches default OFF during reset.
- Analog paths default disconnected during reset.
- The pH and TDS analog-isolation controls are exposed on an external connector as `PH_AISO_EN` and `TDS_AISO_EN`; they are not assigned to GPIO16/17.
- The TCA9548A is upstream in the controller/sensor-box interface. Its channel routing must be preserved and checked against the physical connector definition.

## 3. Power domains and protection

The owner-selected nominal sensor-module rail remains 3.3 V for this design revision. The owner has confirmed that both selected sensor modules support a 3.0–5.0 V supply; the exact module output characteristics and loaded current still require confirmation. ADS1115 and TS5A3157 devices use the 3.3 V logic rail.

The controller-to-sensor-box pinout separately records a 3.4 VDC I2C/GPIO interface and a 12 VDC sensor-box input converted to 3.4 VDC. These are not silently treated as interchangeable with the 3.3 V sensor/ADC rail. Confirm the actual connector voltage domains, pull-up voltage, and absolute-maximum ratings before wiring the interface.

Provide independent reverse-polarity protection for the pH module, TDS module, ADS_PH and ADS_TDS supply branches. Prefer a low-drop MOSFET/ideal-diode approach; do not select a series Schottky without checking the 3.3 V headroom. Exact devices and ratings remain to be selected.

Initial local decoupling provision:
- 100 nF + 1 µF per sensor module.
- 100 nF at each ADS1115 and TS5A3157.
- Optional 10 µF bulk footprints where layout and measured load justify them.

Optional ferrite/RC filtering remains DNP until module current, output impedance, signal range and bandwidth are measured.

## 4. Sensor power switching

Use one AO3407A-HXY P-channel MOSFET per sensor as a high-side switch, subject to exact manufacturer/ordering-code verification.

Initial topology per branch:
- Source to protected 3.3 V sensor rail.
- Drain to the corresponding module VCC.
- Gate drive through a 100 Ω starting-value resistor.
- Gate-to-source 10 kΩ starting-value pull-up to hold the MOSFET OFF.
- Active-low control: LOW = ON; HIGH/high-impedance with pull-up = OFF.

These resistor values are starting values, not final validated selections. Confirm MOSFET suffix, pinout, package land pattern, VGS limits and thermal/current suitability against the exact manufacturer datasheet.

## 5. Analog isolation

Use TI TS5A3157 SPDT switches. For the initial single-ended signal path, use the NC-to-COM path:
- Pin 1 NO: unused, explicit no-connect.
- Pin 2 GND: ground.
- Pin 3 NC: sensor analog output.
- Pin 4 COM: ADS1115 AIN0.
- Pin 5 V+: 3.3 V.
- Pin 6 IN: external isolation control.

TS5A3157 logic for this connection:
- IN LOW: NC-to-COM connected.
- IN HIGH: NO-to-COM selected; sensor path disconnected.

Provide a pull-up on each IN line so the sensor signal defaults disconnected. A 100 kΩ value is only a starting placeholder pending leakage, reset and drive review. Do not use a pull-down for this NC-connected signal path.

The switch is not a zero-leakage isolator and does not prove that all possible back-power paths are eliminated. Evaluate off-state leakage, signal range, module output topology, shared references and ADC protection.

## 6. ADC and mux interface

- ADS_PH: ADS1115 dedicated to pH.
- ADS_TDS: ADS1115 dedicated to TDS.
- Both continuously powered from 3.3 V.
- TCA9548A CH7 is assigned to ADC 1 / pH.
- TCA9548A CH6 is assigned to ADC 2 / TDS.
- TCA9548A CH5 is assigned to I2C-HUB1, a passive three-port parallel I2C splitter, not an active hub.
- Confirm actual SDA and SCL connector pin assignments. The source pinout lists destination labels on the CH5/CH6/CH7 SCL rows but leaves corresponding SDA destination cells unspecified; do not infer those blank cells as source facts.
- ADS1115 ALERT/RDY signals are open-drain. Pull-up voltage and topology require review.

Address plan must be checked in the context of the TCA9548A channels and any devices sharing each downstream segment. Do not assume both ADCs share one I2C segment.

## 7. Controller signal mapping

Source pinout mapping:
- GPIO14: PH SW / pH enable.
- GPIO15: TDS SW / TDS enable.
- GPIO16: ADC 1 interrupt.
- GPIO17: ADC 2 interrupt.

GPIO15 boot-strapping implications must be checked for the exact ESP32 variant and reset circuitry.

The external analog isolation connector signals are:
- `PH_AISO_EN`
- `TDS_AISO_EN`

Their external controller endpoint and connector pin numbers remain to be assigned. GPIO16/17 are reserved for ADS1115 ALERT/RDY interrupt use and must not be reassigned as analog isolation controls.

## 8. Differential provision

Reserve ADS1115 AIN0/AIN1 for the future differential pair on each channel:
- Positive/signal path to AIN0.
- Negative/reference path to AIN1.
- Matched optional RC footprints and protection footprints on both legs.
- Test points on both legs.
- Optional second TS5A3157 per sensor to isolate the negative leg if required by circuit analysis.

Differential inputs must satisfy ADS1115 input absolute maximum, common-mode and selected PGA differential-range limits. Do not connect a bare pH electrode directly to the ADS1115; this board is intended to connect to the existing buffered sensor-module outputs.

## 8A. Selectable analogue input scaling

Provide independent 1×3, 2.54 mm-pitch shunt jumpers for pH and TDS. Each jumper selects DIRECT sensor output or a resistor-divider output. Use R_TOP=18 kΩ and R_BOTTOM=22 kΩ, both 1%, as provisional values; the nominal divider ratio is 0.55. The divider is placed before the TS5A3157 so the 3.3 V analogue switch never sees an unattenuated 5 V-range signal.

- JP-PH pins 1–2: DIRECT; pins 2–3: DIVIDED.
- JP-TDS pins 1–2: DIRECT; pins 2–3: DIVIDED.
- Jumper pin 2 is the selected output routed to the corresponding TS5A3157 NC input.
- DIRECT is permitted only when the sensor output is verified not to exceed 3.0 V.
- DIVIDED is intended for verified sensor outputs up to 5.5 V; nominal output is 0.55× input.
- Each divider permanently loads its sensor output by approximately 40 kΩ; verify the module can drive this load.
- The divided node has approximately 9.9 kΩ Thevenin resistance. Confirm settling and accuracy with the ADS1115 and TS5A3157 before release.
- Sensor supply voltage does not determine which jumper position is safe. Select by measured/documented analogue output range.

See [ANALOG_INPUT_SELECTION.md](ANALOG_INPUT_SELECTION.md) for the circuit definition and validation requirements.

## 9. Layout requirements

- Keep analog traces short and away from switching, gate-drive and I2C edges.
- Maintain a continuous ground reference unless a reviewed return-current analysis requires otherwise.
- Place local bypass capacitors close to IC supply pins.
- Keep sensor power current loops away from high-impedance analog inputs.
- Route optional differential legs with similar geometry and matched filter positions.
- Provide labelled test points for sensor rails, MOSFET gates, analog signals before/after isolation, ADC inputs, I2C, 3.3 V and ground.
- Mark connector polarity, pin 1 and component orientation.
- Prefer hand-assembly-friendly spacing and footprints for the first prototype.

## 9A. Mechanical and connector standard

- PCB maximum outline: 63.5 × 38.1 mm (2.5 × 1.5 in).
- PCB stack-up: dual copper layers.
- Standard pitch for **all board connectors**: 2.54 mm (0.1 in), including controller, sensor-module, power, I2C, ALERT/RDY and external-control connectors.
- ADS1115 breakout module: vertical through-hole mounting; its header pitch is 2.54 mm and therefore follows the same board standard.
- Do not introduce 2.50 mm-pitch connectors in this design.
- The exact ADS1115 breakout module pin count/order, row spacing, module outline, hole positions and insertion orientation remain unverified. The footprint must not be finalized from a generic product image; obtain a dimensioned drawing or physical measurements first.
- Confirm the exact mating connector series, pin numbering, body dimensions, insertion direction and edge clearances before PCB placement.

## 10. Open engineering items

The following are blocking schematic freeze and/or fabrication release:
1. Exact Elecrow Crowtail pH module revision, connector and analogue output characteristics.
2. Exact TDS module manufacturer/model, connector and output characteristics.
3. Measured sensor rail and current in both operating and startup conditions.
4. Confirmed 3.3 V versus 3.4 V voltage-domain interface and I2C pull-up rail.
5. Exact AO3407A-HXY datasheet, suffix, pinout and footprint.
6. Exact TS5A3157 and ADS1115 orderable package variants and library footprints.
7. Physical controller-to-board connector part, pin numbering, mating orientation and cable definition.
8. Exact TCA9548A downstream SDA/SCL connector routing and address plan.
9. ALERT/RDY pull-up strategy and electrical interface.
10. Differential negative/reference topology for each sensor.
11. Input protection and RC values based on measured signal range/source impedance.
12. Exact ADS1115 breakout module pin count/order, row spacing, board dimensions, hole locations and orientation.
13. Board mounting, enclosure and connector placement constraints.\n14. Verify the pH/TDS divider loading, output range, settling and input fault behaviour; finalize resistor values and footprints.\n15. Add JP-PH/JP-TDS and divider components to the KiCad schematic, verify connectivity/netlist, then run ERC.

## 11. Schematic implementation status

A first component-level schematic draft is committed at `boards/NC-HW-PHTDS-001/ph-tds-combined.kicad_sch`. It contains the two sensor power-switch channels, two TS5A3157 signal switches, two ADS1115 ADCs, separate power/control/I2C/sensor/ALERT-RDY connectors, ADC address straps (pH ADDR=GND, TDS ADDR=VDD), ALERT/RDY pull-ups and local bypass capacitor symbols.

Four DNP two-pin placeholders mark the independent reverse-polarity protection stages for the pH module, TDS module, pH ADC and TDS ADC. These are not implemented protection circuits and must be replaced with reviewed low-drop circuits before schematic freeze. The AO3407A-HXY symbol pin mapping is provisional (1=G, 2=S, 3=D) and must be checked against the exact purchased manufacturer part. The differential reference is currently connected to AIN1 without a second isolation switch; this is a draft-only connection pending confirmation that the reference leg is safe.

The external ALERT/RDY connector exposes GPIO16/17 signal paths as recorded in the controller pinout. The analog isolation controls remain separate external signals and are not assigned to GPIO16/17.

## 12. Validation status

| Check | Status |
|---|---|
| Source-document review | Completed for cited source revisions |
| Electrical design review | In progress |
| Symbol/pin-level schematic | Draft implemented; KiCad parse/ERC not yet verified |
| Netlist verification | Not run |
| ERC | Not run — KiCad CLI not available in authoring environment |
| PCB layout | Not implemented |
| DRC | Not run |
| Datasheet/footprint verification | Pending exact orderable parts |
| Physical testing | Not run |
| Manufacturing release | Not authorized |

No ERC/DRC pass or fabrication readiness is claimed.