# NC-HW-PHTDS-001 — pH + TDS Combined Measurement Board

**Design revision:** 0.6  
**Lifecycle:** Schematic draft — design review required  
**KiCad project:** [boards/NC-HW-PHTDS-001](../../../boards/NC-HW-PHTDS-001/ph-tds-combined.kicad_pro)

## Documents

- [Design specification](DESIGN_SPECIFICATION.md)
- [Interface control document](INTERFACE_CONTROL_DOCUMENT.md)
- [Validation plan and status](VALIDATION.md)
- [Analogue input selection](ANALOG_INPUT_SELECTION.md)

## KiCad source

- [Schematic](../../../boards/NC-HW-PHTDS-001/ph-tds-combined.kicad_sch)
- [Local symbol library](../../../boards/NC-HW-PHTDS-001/NC_PHTDS.kicad_sym)
- [Symbol library table](../../../boards/NC-HW-PHTDS-001/sym-lib-table)

## Current engineering state

A first component-level schematic draft has been committed. It includes two sensor high-side power switches, two TS5A3157 analog switches, two ADS1115 devices, power/control/I2C/sensor/alert connectors, ADC address straps, ALERT/RDY pull-ups, local decoupling symbols, and four DNP reverse-polarity protection placeholders.

The draft is not yet a fabrication-ready circuit. The reverse-polarity stages are placeholders without selected circuit topology or footprints. AO3407A-HXY pin mapping remains provisional pending the exact manufacturer datasheet. Voltage-domain compatibility, sensor module characteristics, connector pinout and the differential negative/reference path remain under review.

The KiCad schematic now includes independent JP-PH and JP-TDS 1×3 jumpers, 18 kΩ / 22 kΩ provisional divider pairs, and separate RAW / DIVIDED / SELECTED signal nets. The divider paths precede the TS5A3157 switches. Component footprints are assigned to the new 0603 resistors and 2.54 mm headers. Structural text validation passed; KiCad parser/ERC, netlist validation, PCB layout and DRC remain NOT RUN. Do not fabricate from this draft.
