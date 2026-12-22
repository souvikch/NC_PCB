# Repository Workflow

## Scope

NC_PCB stores editable KiCad design sources and their associated engineering records. All human-readable project documentation belongs under `docs/`.

## Suggested layout

```text
NC_PCB/
├── .gitignore
├── docs/
│   ├── README.md
│   ├── VERSION.md
│   ├── VERSIONING.md
│   ├── CHANGELOG.md
│   ├── AUDIT.md
│   ├── REPOSITORY_WORKFLOW.md
│   └── boards/
│       └── <board-id>/
│           ├── DESIGN_SPECIFICATION.md
│           ├── INTERFACE_CONTROL_DOCUMENT.md
│           ├── BOM_NOTES.md
│           ├── VALIDATION.md
│           └── CHANGELOG.md
└── boards/
    └── <board-id>/
        ├── <board>.kicad_pro
        ├── <board>.kicad_sch
        ├── <board>.kicad_pcb
        ├── sym-lib-table
        ├── fp-lib-table
        ├── symbols/
        ├── footprints/
        └── fabrication/
```

The layout is a convention, not a claim that these directories or board files already exist. Create board-specific directories when a board is actually introduced.

## Working with KiCad and GitHub

1. Clone the repository locally.
2. Open the relevant `.kicad_pro` file in KiCad.
3. Make schematic and PCB edits locally.
4. Run ERC and DRC in the intended KiCad version.
5. Review the reports and inspect the generated diffs.
6. Commit source files and relevant validation evidence.
7. Push the branch and open a pull request when review is required.

## File handling

- Commit editable KiCad project, schematic, PCB, symbol and footprint sources.
- Commit custom libraries required to reproduce the design.
- Avoid committing temporary lock files, editor state, backups, and transient caches.
- Do not silently replace custom library symbols or footprints with different upstream versions.
- Record external library provenance and version where practical.
- Keep fabrication outputs associated with a specific source commit and board revision.

## Documentation requirements

All documentation must be stored under `docs/`. At minimum, each board should have a design specification and validation record. Record unresolved assumptions explicitly.

For each material change, update the repository changelog and audit. Board-specific changes should also be recorded in that board's documentation.

## Validation evidence

A validation record must include:
- KiCad version and platform.
- Source commit SHA.
- ERC/DRC command or GUI procedure used.
- Result and severity counts.
- Any exclusions, waivers, or unresolved violations.
- Report file location.

A successful tool invocation is not by itself proof that all engineering risks are resolved.