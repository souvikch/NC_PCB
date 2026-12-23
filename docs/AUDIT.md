# Audit Record

## Audit entry — NCPCB-AUD-0001

- **Date:** 2026-12-23
- **Repository:** souvikch/NC_PCB
- **Operation:** Initial repository governance and version-control bootstrap
- **Target branch:** `main`
- **Baseline version:** `0.1.0`
- **Status:** Documentation bootstrap recorded

### Pre-change inspection

- Repository metadata was retrieved from GitHub.
- Repository was reported as public and writable by the connected GitHub integration.
- Default branch reported by GitHub: `main`.
- Repository size reported as zero before the bootstrap, indicating no existing tracked project content.
- No existing design files or documentation were available to preserve or reconcile.

### Changes made

- Created `docs/README.md`.
- Created `docs/VERSION.md`.
- Created `docs/VERSIONING.md`.
- Created `docs/CHANGELOG.md`.
- Created this `docs/AUDIT.md`.
- Created `docs/REPOSITORY_WORKFLOW.md`.
- Created root `.gitignore` for KiCad/Git transient files.

### Engineering and validation impact

- No schematic, PCB, footprint, symbol library, BOM, or manufacturing file was created or modified.
- No circuit decisions were made.
- No ERC or DRC execution was performed.
- No electrical, mechanical, or manufacturing validation is claimed.
- No existing source design was changed.

### Follow-up controls

- Record each substantive repository or board change in the changelog.
- Add an audit entry for material design, library, workflow, or release changes.
- Retain actual ERC/DRC reports and identify the exact KiCad version and source commit used.
- Do not promote a board to a validated or released state without corresponding evidence.

### Commit evidence

The documentation/bootstrap commits completed in this sequence:

1. `0e508bf56f9ab646b2fd7e2e31509cf968cfe47a` — documentation index
2. `8560a2fd55189064a38fa3a4dd83b89bbbf90a78` — version baseline
3. `71f4f47984545eb26609ee25a4696a79e6cf5f4b` — versioning policy
4. `650bd2bc7458c0eccdf4d418ff35e242aeeb52f8` — changelog
5. `7982ff18d1ef5a0f13af2675490e44e5fbbdbbe6` — audit record
6. `646d631ef5d251e2f6b0ce155d0c3085a50cb8ec` — repository workflow
7. `d9d35b9a25608846f9ddc865f6ea0eff78296cac` — KiCad `.gitignore`

The audit finalization update is committed separately after these entries. The resulting GitHub commit history is the authoritative record of the finalization commit.

---

## Audit entry — NCPCB-AUD-0002

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Board:** NC-HW-PHTDS-001
- **Board design revision:** 0.2
- **Repository development version:** 0.2.0-dev.1
- **Operation:** Initialize first KiCad board workspace and capture source-grounded design requirements
- **Status:** Workspace and documentation committed; schematic implementation incomplete

### Source inspection

Retrieved and reviewed:
1. `souvikch/controller/docs/hardware/ph-tds-combined-board.md` — blob SHA `cb3a023faa61fbdd2911f0d3237c374e4e5b567b`.
2. `souvikch/controller/docs/hardware/controller-sensor-box-pinout-v1.0.md` — blob SHA `984b3f8f6c2cee352e29f95c6c50404ce5c279ff`.

### Changes made

- Added `boards/NC-HW-PHTDS-001/ph-tds-combined.kicad_pro`.
- Added `boards/NC-HW-PHTDS-001/ph-tds-combined.kicad_sch` as an empty KiCad schematic workspace sheet.
- Added `docs/boards/NC-HW-PHTDS-001/README.md`.
- Added `docs/boards/NC-HW-PHTDS-001/DESIGN_SPECIFICATION.md`.
- Added `docs/boards/NC-HW-PHTDS-001/INTERFACE_CONTROL_DOCUMENT.md`.
- Added `docs/boards/NC-HW-PHTDS-001/VALIDATION.md`.
- Updated repository documentation index, version and changelog.

### Engineering decisions captured

- Owner-selected 3.3 V nominal sensor-module rail is distinguished from the 3.4 V interface requirement recorded in the controller/sensor-box pinout.
- GPIO14 and GPIO15 remain the source-recorded pH/TDS power controls; GPIO15 strap behavior remains a required review.
- GPIO16 and GPIO17 are retained for ADC1/ADC2 interrupt signals, not analog isolation control.
- Analog isolation controls are documented as external connector signals `PH_AISO_EN` and `TDS_AISO_EN`.
- TCA9548A CH5 is documented as a passive parallel three-port I2C splitter destination; CH6 and CH7 are assigned to the TDS and pH ADC paths respectively.
- Blank SDA destination cells in the source pinout remain unspecified; no connector endpoint was inferred.
- Differential mode is documented as a provision requiring a second isolation switch per sensor if both legs need to be isolated.

### Validation and limitations

- KiCad CLI availability: not available in the authoring environment.
- Schematic symbol-level wiring: NOT IMPLEMENTED.
- Netlist: NOT GENERATED.
- ERC: NOT RUN.
- PCB layout: NOT IMPLEMENTED.
- DRC: NOT RUN.
- Footprint/datasheet verification: pending exact orderable part numbers and package review.
- Bench, mechanical and manufacturing validation: NOT RUN.
- No fabrication readiness or electrical validation is claimed.

### Commit evidence

- `529f13d5bbc84e99ad1701aa46530bfd3b7b79c2` — design specification.
- `79e4887f0e2bc1d26d9ddf5a18d0e9f7f2b14d6c` — interface control document.
- `ba922f0407cc1acb70f1532dda1cf9cedf5c033d` — validation plan.
- `04ab5a5341472b10a02eb8b753634e272c03bc58` — KiCad project settings shell.
- `cbdc6097a79395a5578a39ec8801363b4c0141c8` — empty KiCad schematic workspace.
- `62e1754bc72b681cff0bc5a6221a8b80e302c4b5` — board documentation index.

The documentation index, version and changelog updates are committed after the above board files. Their resulting commit SHAs are recorded in GitHub history.


---

## Audit entry — NCPCB-AUD-0003

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Board:** NC-HW-PHTDS-001
- **Board design revision:** 0.3
- **Repository development version:** 0.2.0-dev.2
- **Operation:** First component-level schematic implementation
- **Status:** Draft committed; KiCad validation and engineering review pending

### Source and design basis

Continued from audit NCPCB-AUD-0002 and the two controller source documents identified there. The implementation follows the documented pH/TDS dual-channel architecture and preserves unresolved voltage, connector, sensor and component identity questions.

### Changes made

- Expanded `ph-tds-combined.kicad_sch` from an empty sheet to a component-level draft.
- Added custom local symbol definitions for ADS1115, TS5A3157, P-channel MOSFET placeholder, connectors, resistors, capacitors and reverse-polarity protection placeholders.
- Added two ADS1115 channels. pH ADDR is strapped to GND (0x48); TDS ADDR is strapped to its protected ADC supply (0x49).
- Added two TS5A3157 NC-to-COM analog signal paths. IN is pulled HIGH by default to select the unused NO throw and isolate the sensor signal.
- Added two active-low high-side P-channel sensor switch channels with gate series resistors and gate-source pull-ups.
- Added controller control, power, I2C, sensor-module and ADC ALERT/RDY connectors.
- Added 10 kΩ ALERT/RDY pull-up placeholders.
- Added four DNP reverse-polarity protection stage placeholders for the pH module, TDS module, ADS_PH and ADS_TDS power branches.
- Added local symbol library file and `sym-lib-table`.

### Explicit limitations retained

- D1-D4 are DNP placeholders, not implemented protection circuits.
- AO3407A-HXY pin numbering (1=G, 2=S, 3=D) is provisional and must be verified against the exact purchased manufacturer datasheet.
- ADS1115 AIN1 is connected to the sensor module reference pin for future differential use, but that leg has no analog isolation switch in this draft.
- Exact 3.3 V / 3.4 V voltage-domain compatibility and I2C pull-up voltage remain unresolved.
- Connector part numbers, mating orientation and final pin numbering remain unapproved.
- Sensor model, output range, current, source impedance and warm-up behavior remain unverified.
- No footprints are assigned for the custom symbols.

### Validation evidence

- Schematic text structural check: balanced parentheses and unique UUIDs.
- KiCad application/parser check: NOT RUN (KiCad CLI unavailable in authoring environment).
- ERC: NOT RUN.
- Netlist: NOT GENERATED / NOT VERIFIED.
- PCB: NOT IMPLEMENTED.
- DRC: NOT RUN.
- Bench/manufacturing validation: NOT RUN.

### Commit evidence

- `444551cd0cdad25dcc835f4d503a9a10b17707f6` — initial local schematic symbol library.
- `577a3b5dc08e4954b501bc13335ebf98f9f5131a` — first component-level schematic draft.
- `945cb86ef7c129a335524a9a68fa897dc0d5d6e9` — ADC address and ALERT/RDY connector update.
- `4923f14f5d3d43d771c68755cd62ea36b9504a93` — protection placeholder symbol library update.
- `ed7951335adbe7249f56630a256549ab48a74a5e` — four independent protection placeholder instances.
- `79e8a08385e9a39d8980d70b81a134cb1f64d519` — sensor power branch pull-up correction.
- `0fa29d51542e705cdac4ad11240f6bcdbfe20795` — project symbol library table.

This audit entry records implementation activity only; it does not certify electrical correctness or fabrication readiness.


---

## Audit entry — NCPCB-AUD-0004

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Board:** NC-HW-PHTDS-001
- **Repository development version:** 0.2.0-dev.3
- **Operation:** Add GitHub Actions automation for KiCad schematic ERC
- **Status:** Workflow committed; first hosted execution pending

### Changes made

- Added `.github/workflows/kicad-erc.yml`.
- Workflow triggers on relevant KiCad source/project/library changes for pushes and pull requests, plus manual dispatch.
- Workflow installs KiCad CLI on `ubuntu-24.04`.
- Workflow runs schematic ERC with all severities enabled and `--exit-code-violations`.
- Workflow uploads `erc-report.rpt` as a 90-day artifact, including on failure when the report exists.
- Updated `docs/boards/NC-HW-PHTDS-001/VALIDATION.md` with CI behavior and status.

### Validation

- Workflow source committed.
- No GitHub Actions run result has been retrieved or verified during this change.
- ERC: PENDING FIRST CI EXECUTION.
- No ERC pass or electrical correctness claim is made.

### Commit evidence

- `b581cfe74db45eafe99b8f966dad1770492add8f` — GitHub Actions KiCad ERC workflow.
- `a2ec78611efc8edd63c3467a9d44029dfdaf6ab8` — board validation documentation update.

Repository version and changelog updates are committed after the workflow and validation-plan changes.


---

## Audit entry — NCPCB-AUD-0005

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Board:** NC-HW-PHTDS-001
- **Board design revision:** 0.4
- **Repository development version:** 0.2.0-dev.4
- **Operation:** Standardize all PCB connector pitch to 2.54 mm and record mechanical constraints
- **Status:** Documentation updated; CAD footprint/layout changes not yet made

### Change authorization and decision

The owner directed that 2.54 mm be the standard pitch. This supersedes the previous 2.50 mm pitch requirement for non-ADC connectors. The 2.54 mm ADS1115 breakout header remains unchanged and is included in the common standard.

### Changes made

- Updated `docs/boards/NC-HW-PHTDS-001/DESIGN_SPECIFICATION.md` to record 2.54 mm pitch for all connectors, vertical through-hole ADS1115 breakout mounting, dual-layer construction and a maximum 63.5 × 38.1 mm board outline.
- Updated `docs/boards/NC-HW-PHTDS-001/INTERFACE_CONTROL_DOCUMENT.md` to establish 2.54 mm as the connector pitch standard.
- Updated `docs/boards/NC-HW-PHTDS-001/VALIDATION.md` with pitch, module geometry and mechanical-envelope checks.
- Updated repository version and changelog.

### Validation and limitations

- Documentation consistency update: completed in this commit set.
- Existing CAD connector symbols/footprints and schematic: not changed by this documentation-only milestone.
- Exact ADS1115 breakout module pin count/order, row spacing, outline, hole locations and insertion orientation: NOT VERIFIED.
- PCB placement/routing, ERC, DRC, mechanical fit and hardware tests: NOT RUN.
- No fabrication readiness is claimed.

### Commit evidence

Commit SHAs are the GitHub commits created for the documentation updates and are authoritative in repository history.


---

## Audit entry — NCPCB-AUD-0006

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Repository development version:** 0.2.0-dev.5
- **Operation:** Add ADS1115 module technical documentation and pinout illustration
- **Status:** Documentation committed; breakout characterization remains pending

### Source basis
- User-supplied photograph showing the ADS1115 breakout header labels and order.
- Robu.in ADS1115 module product page: https://robu.in/product/ads1115-16-bit-adc-4-channel-programmable-gain-amplifier/
- Texas Instruments ADS1113/ADS1114/ADS1115 datasheet, SBAS444: https://www.ti.com/lit/ds/symlink/ads1115.pdf
- Texas Instruments application report SBAA565, I²C examples: https://www.ti.com/lit/an/sbaa565/sbaa565.pdf

### Changes made
- Added `docs/ADS1115_MODULE.md`.
- Added `docs/images/ads1115-module-pinout.svg`.
- Updated `docs/README.md` documentation index.
- Updated `docs/VERSION.md` and `docs/CHANGELOG.md`.

### Engineering notes and limitations
- The pinout illustration follows the user-supplied photograph's top-to-bottom header order: A3, A2, A1, A0, ALRT, ADDR, SDA, SCL, GND, VDD.
- IC-level electrical characteristics are distinguished from breakout-board implementation details.
- The documentation explicitly notes that PGA full-scale range does not permit analog input voltage above the module supply.
- Onboard I²C pull-ups, ALERT/RDY pull-up, address strap, regulators, level shifting and mechanical dimensions are not assumed; they require inspection or measurement of the actual module.
- No KiCad schematic, footprint or PCB layout was modified.
- ERC: NOT RUN.
- DRC: NOT RUN.
- Bench/electrical characterization: NOT RUN.
- Mechanical fit and manufacturing validation: NOT RUN.
- No fabrication readiness or accuracy claim is made.

### Commit evidence
- `47ec303be2c63bed74bb500d0b5c9dd7a0be5c31` — ADS1115 pinout SVG.
- `76072438aa66e8fa53972ea1c21f02b3dcceca28` — ADS1115 module reference.
- Subsequent documentation-index, version, changelog and audit commits are recorded in the GitHub history.


---

## Audit entry — NCPCB-AUD-0007

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Repository development version:** 0.2.0-dev.6
- **Operation:** Add ADS1115 breakout module and shipping specifications
- **Status:** Documentation updated; physical verification pending

### Source basis
- User-provided product specifications for model ADS1115.

### Changes made
- Updated `docs/ADS1115_MODULE.md` with operating voltage (2.0–5.5 V), PCB size (28 × 16 mm), module weight (2 g), shipping weight (0.005 kg) and shipping dimensions (9 × 8 × 5 cm).
- Explicitly distinguished module dimensions/weight from shipping package dimensions/weight.
- Updated repository version and changelog.

### Validation and limitations
- Values were transcribed from the user-provided specifications.
- PCB size has not been independently measured against the physical module.
- No schematic, footprint, PCB layout, ERC, DRC, bench or manufacturing validation was performed.


---

## Audit entry — NCPCB-AUD-0008

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Board:** NC-HW-PHTDS-001
- **Board design revision:** 0.5
- **Repository development version:** 0.2.0-dev.7
- **Operation:** Specify independent selectable analogue input scaling for pH and TDS
- **Status:** Design architecture documented; KiCad schematic implementation pending

### Change authorization and design decision

The owner approved a jumper-selectable direct or attenuated analogue path for each sensor channel. This selection is for analogue signal scaling only; it does not select the sensor supply voltage and does not require I²C level translation.

### Changes recorded

- Added `docs/boards/NC-HW-PHTDS-001/ANALOG_INPUT_SELECTION.md`.
- Updated the board design specification to revision 0.5.
- Updated the interface control document to revision 0.3.
- Updated board README and validation checklist.
- Updated repository version and changelog.
- Defined independent 1×3, 2.54 mm jumpers: pins 1–2 DIRECT; pins 2–3 DIVIDED.
- Defined provisional 18 kΩ / 22 kΩ, 1% divider values (nominal ratio 0.55) per channel.
- Required the divider and selector to precede the 3.3 V TS5A3157 analogue switch.

### Engineering rationale and limitations

- DIRECT mode is permitted only when the sensor output is verified to remain at or below 3.0 V.
- DIVIDED mode is intended for verified sensor outputs up to 5.5 V; nominal output at 5.5 V is 3.025 V.
- The divider permanently loads the sensor output by approximately 40 kΩ; module drive capability must be checked.
- The divider node has approximately 9.9 kΩ Thevenin resistance; ADC settling and accuracy must be verified.
- Sensor output range, source impedance, transient behaviour and exact sensor module revisions remain to be confirmed.
- The KiCad schematic has not been modified to include JP-PH, JP-TDS or the four divider resistors. No netlist or electrical connectivity claim is made.
- ERC, DRC, footprint checks, PCB layout, bench testing and manufacturing validation were not run.

### Validation

- Documentation content and cross-references updated.
- Divider arithmetic reviewed: nominal ratio 22/(18+22)=0.55; 5.5 V input gives 3.025 V nominal.
- KiCad parser/ERC: NOT RUN.
- Netlist: NOT GENERATED.
- PCB/DRC: NOT IMPLEMENTED / NOT RUN.
- Bench validation: NOT RUN.

This entry records the design decision and documentation changes only. It does not certify electrical correctness or fabrication readiness.


---

## Audit entry — NCPCB-AUD-0009

- **Date:** 2026-12-23
- **Repository:** `souvikch/NC_PCB`
- **Target branch:** `main`
- **Board:** NC-HW-PHTDS-001
- **Board design revision:** 0.6
- **Repository development version:** 0.2.0-dev.8
- **Operation:** Implement jumper-selectable analogue input scaling in KiCad schematic source
- **Status:** Schematic source updated; CAD validation pending

### Owner decision

The owner clarified that divider resistor values are adjustable component values and must not hold up continued design. The 18 kΩ / 22 kΩ pair is retained as an initial 1% value set, subject to later measurement and tuning.

### Changes implemented

- Added JP-PH and JP-TDS, independent 1×3, 2.54 mm through-hole jumper headers.
- Added R9/R11=18 kΩ (divider top) and R10/R12=22 kΩ (divider bottom), 0603 footprints.
- Added independent PH and TDS RAW, DIVIDED and SELECTED signal nets.
- Connected each raw sensor output to its direct jumper input and divider top.
- Connected each divider midpoint to the divided jumper input; the lower divider resistor returns to GND.
- Connected jumper common/selected pin 2 to the corresponding TS5A3157 NC input.
- Kept the scaling network ahead of the 3.3 V TS5A3157 switch.
- Aligned affected sensor connector, TS5A3157 and ADS1115 global labels/no-connect markers to symbol pin connection coordinates.
- Updated board design specification, ICD, validation plan, README, analogue selection note, changelog and repository version.

### Validation

- Structural schematic text check: PASS (balanced parentheses and unique UUIDs).
- New component references and signal-net labels: present in source.
- KiCad CLI parser/open: NOT RUN.
- ERC: NOT RUN.
- Netlist: NOT GENERATED / NOT VERIFIED.
- PCB layout/routing: NOT IMPLEMENTED.
- DRC: NOT RUN.
- Bench verification of actual sensor output range, divider loading, ADC settling and accuracy: NOT RUN.
- No electrical correctness or fabrication-readiness claim is made.

### Engineering note

The divider values are deliberately provisional and can be changed during component selection or tuning. Their exact values, source loading and settling performance are validation/tuning items; they are not blockers to progressing the schematic and PCB design.


---

## Audit entry — NCPCB-AUD-0010

- **Date:** 2026-12-23
- **Repository:** souvikch/NC_PCB
- **Target branch:** main
- **Board:** NC-HW-PHTDS-001
- **Board design revision:** 0.6
- **Repository development version:** 0.2.0-dev.9
- **Operation:** Correct KiCad ERC CI toolchain version
- **Status:** Workflow updated; run #3 in progress

### Evidence

GitHub Actions run #2 for schematic commit 00a9947d0da52a5c269a9e35fd716724de008dba installed KiCad 7.0.11 from the Ubuntu 24.04 base repository. The kicad-cli sch erc invocation failed with CLI usage showing only the sch export subcommand. The command therefore failed before parsing the schematic and did not produce an ERC report. The failure is not classified as an electrical-rule failure.

### Changes

- Updated .github/workflows/kicad-erc.yml to add the official KiCad 10.0 stable PPA before installing KiCad.
- Added a CLI capability check using kicad-cli sch erc --help.
- Updated the validation plan, changelog and repository version.

### Validation

- Workflow YAML content updated. GitHub Actions run #3 (ID 51267718528) started; KiCad installation is in progress.
- ERC: NOT YET EXECUTED WITH THE CORRECT CLI.
- Schematic parser/netlist: NOT VERIFIED.
- PCB DRC and bench validation: NOT RUN.

This audit entry distinguishes the CI environment failure from circuit validation. No ERC pass or fabrication readiness is claimed.
