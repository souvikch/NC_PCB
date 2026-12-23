# Changelog

All notable repository changes are recorded here. Entries distinguish repository infrastructure from board design changes.

## [0.1.0] — 2026-12-23

### Added
- Established NC_PCB as the NimbleController PCB/KiCad source repository.
- Added documentation index and repository governance.
- Defined Semantic Versioning for repository releases.
- Defined separate repository and per-board revision tracking.
- Added change-control, validation-evidence, and release-gate requirements.
- Added repository workflow and audit conventions.

### Validation
- GitHub repository metadata and write access checked.
- Initial repository state confirmed empty before bootstrap.
- No KiCad design files were added.
- ERC: NOT RUN.
- DRC: NOT RUN.
- Hardware/manufacturing validation: NOT RUN.

### Notes
- Version 0.1.0 is a repository-process baseline only, not a hardware release.

## [0.2.0-dev.1] — 2026-12-23

### Added
- Initialized KiCad project workspace for NC-HW-PHTDS-001 under `boards/`.
- Added pH/TDS combined-board design specification, interface-control document and validation plan under `docs/boards/NC-HW-PHTDS-001/`.
- Recorded the agreed sensor power switching, dual ADS1115, TS5A3157 isolation, TCA9548A channel intent and optional differential-input provisions.
- Preserved unresolved connector, voltage-domain, component identity, module-characterization and differential-reference questions.
- Added the board project to the documentation index.

### Validation
- Source design brief and controller/sensor-box pinout retrieved from `souvikch/controller` branch `feature/controller-foundation-3mb`.
- KiCad project workspace files committed.
- Schematic remains an empty sheet; symbol-level wiring and netlist are not implemented.
- ERC: NOT RUN.
- DRC: NOT RUN.
- Electrical/physical/manufacturing validation: NOT RUN.

### Notes
- This is a development milestone, not a board release or fabrication authorization.


## [0.2.0-dev.2] — 2026-12-23

### Added
- Implemented a first component-level KiCad schematic draft for NC-HW-PHTDS-001.
- Added a local KiCad symbol library and project symbol-library table.
- Added two ADS1115 devices with distinct address straps, ALERT/RDY pull-ups and connector exposure.
- Added two TS5A3157 NC-to-COM analog isolation paths with default-HIGH control pull-ups.
- Added two active-low P-channel sensor power-switch channels with gate resistors and gate-source pull-ups.
- Added power, controller-control, I2C, sensor-module and ALERT/RDY connector symbols.
- Added four DNP placeholders for the required independent reverse-polarity protection stages.

### Validation
- Schematic text structural check: balanced parentheses; unique UUIDs.
- KiCad parser/open test: NOT RUN.
- ERC: NOT RUN.
- Netlist verification: NOT RUN.
- PCB layout and DRC: NOT RUN.
- Datasheet/footprint verification: pending exact purchased parts.
- Physical/manufacturing validation: NOT RUN.

### Notes
- DNP protection placeholders are not functional protection circuits.
- AO3407A-HXY pin assignment remains provisional pending exact manufacturer datasheet verification.
- Differential AIN1 reference path is not isolated in this draft.
- This is a schematic development draft, not a fabrication release.


## [0.2.0-dev.3] — 2026-12-23

### Added
- Added GitHub Actions workflow `.github/workflows/kicad-erc.yml` for automated KiCad schematic ERC.
- Workflow runs on relevant KiCad source changes in pushes and pull requests, and supports manual dispatch.
- Workflow installs KiCad CLI on Ubuntu 24.04, enables all ERC severities, fails on violations, and uploads the ERC report for 90 days.
- Documented the CI behavior and execution status in the board validation plan.

### Validation
- Workflow source committed and reviewed for expected triggers, CLI invocation and report artifact handling.
- GitHub-hosted workflow execution: pending.
- ERC result: pending first CI run; no pass claimed.


## [0.2.0-dev.4] — 2026-12-23

### Changed
- Standardized the pitch of every NC-HW-PHTDS-001 PCB connector to 2.54 mm (0.1 in), superseding the earlier 2.50 mm connector requirement.
- Confirmed the vertical through-hole ADS1115 breakout header uses the same 2.54 mm pitch.
- Recorded the dual-layer PCB requirement and maximum outline of 63.5 × 38.1 mm in the board mechanical specification.

### Validation and limitations
- Documentation and design constraints updated only.
- Exact ADS1115 breakout pin order, row spacing, module outline, hole positions and insertion orientation remain unverified; footprint release is blocked pending those dimensions.
- No schematic, footprint or PCB layout was changed in this milestone.
- ERC, DRC, mechanical fit and hardware validation: NOT RUN.


## [0.2.0-dev.5] — 2026-12-23

### Added
- Added `docs/ADS1115_MODULE.md`, a module-level ADS1115 technical reference covering pinout, electrical limits, PGA scaling, I²C addressing, ESP32/Wemos wiring, example firmware, input conditioning and PCB integration checks.
- Added `docs/images/ads1115-module-pinout.svg`, a vector pinout illustration transcribed from the supplied module photograph.
- Added the ADS1115 reference to the documentation index.

### Validation and limitations
- Documentation content checked against the Texas Instruments ADS1115 datasheet and TI I²C application report.
- The supplied breakout module has not been bench-characterized.
- Exact breakout header geometry, onboard pull-ups, ADDR strap implementation and other board-specific components remain to be verified on the purchased module.
- No schematic, footprint, PCB layout, ERC, DRC or manufacturing validation was performed.


## [0.2.0-dev.6] — 2026-12-23

### Changed
- Extended `docs/ADS1115_MODULE.md` with the supplied module and shipping specifications: model name, 2.0–5.5 V operating voltage, 28 × 16 mm PCB size, 2 g module weight, 5 g shipping weight and 9 × 8 × 5 cm shipping dimensions.
- Clarified that shipping package dimensions and weight are not the module's physical dimensions or mass.

### Validation and limitations
- Specifications were transcribed from the user-provided product details.
- PCB dimensions remain product-listing data and should be checked against the physical breakout before footprint release.
- No schematic, footprint, PCB layout, ERC, DRC or bench validation was performed.


## [0.2.0-dev.7] — 2026-12-23

### Added
- Defined independent DIRECT/DIVIDED analogue input selection for pH and TDS.
- Specified 1×3, 2.54 mm jumper headers with pins 1–2 for DIRECT and pins 2–3 for DIVIDED.
- Recorded provisional 18 kΩ / 22 kΩ, 1% divider values (nominal ratio 0.55) and placement ahead of each TS5A3157.
- Added analogue input selection interface and validation requirements.

### Engineering notes and limitations
- DIRECT mode is permitted only after verifying sensor output does not exceed 3.0 V.
- DIVIDED mode is intended for verified outputs up to 5.5 V; nominal divided output at 5.5 V is 3.025 V.
- Each divider permanently loads its sensor output by approximately 40 kΩ; source drive capability and settling must be verified.
- Sensor supply voltage does not establish analogue output voltage.
- The KiCad schematic has not yet been updated with the jumper/divider components. Netlist, ERC, PCB layout, DRC and bench validation remain pending.
- No fabrication readiness or electrical validation is claimed.


## [0.2.0-dev.8] — 2026-12-23

### Implemented
- Added JP-PH and JP-TDS as independent 1×3, 2.54 mm jumper headers in the KiCad schematic.
- Added R9/R11=18 kΩ and R10/R12=22 kΩ, 1%, as provisional 0603 divider components.
- Added separate RAW, DIVIDED and SELECTED nets for each sensor channel.
- Routed each selected jumper output to the corresponding TS5A3157 input through global-net labels; the divider is upstream of the analogue switch.
- Aligned the affected sensor connector, TS5A3157 and ADS1115 signal labels to their symbol pin connection coordinates.
- Updated board design revision to 0.6 and the interface/validation documents.

### Validation and limitations
- Schematic text structural check passed: balanced parentheses and unique UUIDs.
- KiCad application parse, ERC and netlist generation: NOT RUN.
- PCB placement/routing and DRC: NOT IMPLEMENTED / NOT RUN.
- Bench validation of sensor output ranges, divider loading and settling: NOT RUN.
- Divider resistor values remain provisional and are intentionally tunable; these measurements are validation/tuning tasks, not blockers to continuing schematic and PCB design.
- No fabrication readiness or electrical correctness claim is made.


## [0.2.0-dev.9] — 2026-12-23

### Changed
- Corrected the KiCad ERC workflow to install KiCad 10.0 from the official stable PPA on Ubuntu 24.04.
- Added an explicit kicad-cli sch erc --help capability check before running ERC.

### Validation and limitations
- Run #2 failed because Ubuntu's base repository installed KiCad 7.0.11, whose CLI supports schematic export but not the sch erc subcommand.
- The failure occurred before schematic parsing/ERC and is classified as a CI toolchain mismatch, not an electrical-rule result.
- The updated workflow requires a fresh GitHub Actions run; ERC result remains pending.
