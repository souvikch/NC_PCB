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
