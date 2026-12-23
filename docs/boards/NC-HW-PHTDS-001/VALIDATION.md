# pH + TDS Combined Board — Validation Plan

- **Board ID:** NC-HW-PHTDS-001
- **Revision:** 0.5
- **Status:** Planning; no validation executed

## Schematic draft checks

- [x] Add two ADS1115 device symbols and assign distinct address straps in the draft.
- [x] Add two TS5A3157 analog switches with NC-to-COM signal topology and HIGH default isolation intent.
- [x] Add two active-low P-channel sensor power-switch channels with gate series/pull-up resistors.
- [x] Add separate pH/TDS sensor, controller control, I2C and ADC ALERT/RDY connector symbols.
- [x] Add four DNP reverse-polarity protection placeholders to prevent the protection requirement from being silently omitted.
- [ ] Review all schematic pin coordinates, labels and nets in KiCad.
- [ ] Replace DNP protection placeholders with selected circuits and verified footprints.

## Design-stage checks

- [ ] Verify exact manufacturer datasheets and package drawings for ADS1115, TS5A3157 and AO3407A-HXY.
- [ ] Verify that every board connector footprint uses 2.54 mm pitch; reject 2.50 mm-pitch connector footprints.
- [ ] Verify the vertical through-hole ADS1115 breakout header pitch is 2.54 mm and confirm pin count/order, row spacing, module outline and insertion orientation before footprint release.
- [ ] Verify the 63.5 × 38.1 mm maximum board outline and dual-layer stack-up against enclosure/mounting constraints.
- [ ] Verify every symbol pin number against the datasheet.
- [ ] Verify every footprint pad number against the manufacturer land pattern.
- [ ] Verify sensor module voltage, current, analog output range and source impedance.
- [ ] Verify all power domains and I2C pull-up voltage compatibility.
- [ ] Verify TS5A3157 IN reset default is HIGH.
- [ ] Verify sensor MOSFET gate defaults OFF during reset/brownout.
- [ ] Verify the TDS power-control pin's ESP32 boot-strap interaction.
- [ ] Verify ADS1115 addressing and TCA9548A downstream routing.
- [ ] Verify ALERT/RDY open-drain pull-ups.
- [ ] Verify differential common-mode and PGA limits.
- [ ] Analyze all possible sensor-to-ADC and sensor-to-supply back-power paths.

## KiCad checks

- [ ] Run ERC in the project-target KiCad version.
- [ ] Resolve all ERC errors and review all warnings.
- [ ] Generate and inspect the netlist.
- [ ] Assign and verify footprints.
- [ ] Run PCB DRC.
- [ ] Inspect 3D view, connector orientation and mechanical clearances.
- [ ] Generate Gerbers and drill files only after design review.
- [ ] Independently inspect manufacturing outputs.

## Selectable analogue input checks

- [x] Add JP-PH and JP-TDS 1×3, 2.54 mm headers to the schematic source (PCB placement pending).
- [x] Add one 18 kΩ / 22 kΩ, 1% divider per channel, ahead of the TS5A3157 in the schematic source.
- [ ] Verify jumper pin mapping: 1–2 DIRECT; 2–3 DIVIDED; pin 2 is the selected output.
- [ ] Verify the sensor output is no more than 3.0 V before permitting DIRECT mode.
- [ ] Verify the divided path remains below 3.3 V for the documented worst-case sensor output, including resistor tolerance.
- [ ] Verify each module tolerates the approximately 40 kΩ divider load.
- [ ] Verify ADS1115 settling, conversion accuracy and TS5A3157 leakage with approximately 9.9 kΩ divider Thevenin resistance.
- [ ] Verify the raw 5 V-range signal cannot reach the TS5A3157 or ADS1115 in DIVIDED mode.
- [ ] Record bench measurements for both channels and both jumper positions.

## Bench checks

- [ ] Verify power-branch polarity and current limiting.
- [ ] Verify both sensor power rails default OFF at reset.
- [ ] Verify mutual exclusion and break-before-make behavior.
- [ ] Verify analog paths default disconnected.
- [ ] Verify each TS5A3157 control state and signal path.
- [ ] Verify ADC I2C communication and conversion.
- [ ] Test with a known voltage source before connecting sensor modules.
- [ ] Measure noise, settling and leakage in both powered and unpowered sensor states.
- [ ] Validate differential operation if/when populated.

## Automated ERC

GitHub Actions workflow: [KiCad ERC](../../.github/workflows/kicad-erc.yml)

- Runs on pushes and pull requests that change KiCad schematic/project/library files, and supports manual dispatch.
- Uses the KiCad CLI installed on an Ubuntu 24.04 GitHub-hosted runner.
- Installs KiCad 10.0 from the official KiCad stable PPA; Ubuntu 24.04's base repository provides KiCad 7.0.11, whose CLI does not implement the sch erc subcommand.
- Runs ERC with all severities enabled and `--exit-code-violations`; any reported violation makes the job fail.
- Uploads `erc-report.rpt` as a workflow artifact for 90 days, including when ERC fails.
- This workflow validates the pH/TDS schematic only. It does not run PCB DRC, footprint checks, simulation or hardware tests.

Run #2 (commit 00a9947d0da52a5c269a9e35fd716724de008dba) failed before schematic analysis because the runner installed KiCad 7.0.11 and its CLI rejected the sch erc subcommand. This was a CI toolchain mismatch, not an ERC result. The workflow now installs KiCad 10.0. Run #3 (ID 51267718528) has started; the install step is still in progress and ERC has not yet executed. No ERC pass is claimed.

## Execution record

| Date | Tool / instrument | Source commit | Check | Result | Evidence |
|---|---|---|---|---|---|
| 2026-12-23 | GitHub source review | Source SHAs listed in design specification | Requirements review | Completed; unresolved items retained | Design specification and ICD |

The schematic source received a structural text check (balanced parentheses and unique UUIDs), and the new jumper/divider instances and their global signal labels are present. This is not a KiCad parser, netlist or electrical check. KiCad ERC/DRC and physical checks remain **NOT RUN**.