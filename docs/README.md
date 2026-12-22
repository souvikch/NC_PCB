# NC_PCB — NimbleController PCB Repository

This repository is the source of truth for NimbleController PCB and KiCad hardware design assets.

## Repository policy

- All project documentation is maintained under `docs/`.
- KiCad source projects are maintained alongside their board-specific design assets, not embedded in documentation directories.
- Changes are version-controlled through Git and reviewed through commits and pull requests.
- Hardware design status must be explicit: concept, in design, review, validated, released, or obsolete.
- Never describe a schematic as ERC-passed or a PCB as DRC-passed unless the corresponding KiCad checks were actually executed and the reports are retained.
- Every material design change must be recorded in [CHANGELOG.md](CHANGELOG.md) and [AUDIT.md](AUDIT.md).
- Design assumptions, unresolved decisions, and source references must be documented before a design is treated as release-ready.

## Documentation index

- [Version policy](VERSIONING.md)
- [Current repository version](VERSION.md)
- [Changelog](CHANGELOG.md)
- [Audit log](AUDIT.md)
- [Repository structure and workflow](REPOSITORY_WORKFLOW.md)

## Initial baseline

Version `0.1.0` establishes repository governance and documentation only. It does not represent a released PCB, validated schematic, or manufacturing-ready design.