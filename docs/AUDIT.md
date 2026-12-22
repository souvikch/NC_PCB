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
