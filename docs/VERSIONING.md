# Versioning Policy

## Repository version

NC_PCB uses Semantic Versioning in the form `MAJOR.MINOR.PATCH`, with optional prerelease suffixes during development.

- **MAJOR:** incompatible repository-wide conventions, library interfaces, or release-process changes.
- **MINOR:** backward-compatible additions such as a new board design, a new supported hardware revision, or a substantial new library capability.
- **PATCH:** backward-compatible corrections to existing released design assets or documentation.

Development versions may use suffixes such as `0.2.0-rc.1`. A release tag must use the final version, for example `v0.2.0`.

## Board design revisions

Repository version and board revision are separate:

- Repository version tracks the state of the complete NC_PCB repository.
- Board revision tracks one physical PCB design.
- Schematic and PCB revisions for a board must be kept aligned unless a documented reason requires otherwise.

Each board's documentation must identify its board ID, revision, lifecycle status, source requirements, known limitations, and validation evidence.

## Release gates

A board must not be marked released or manufacturing-ready until its applicable evidence is recorded:

1. Schematic ERC report.
2. PCB DRC report.
3. Footprint and 3D-model review where applicable.
4. BOM and component availability review.
5. Manufacturing output review (Gerbers, drill files, and fabrication notes).
6. Electrical, mechanical, and functional validation appropriate to the design.

A missing or unexecuted check must be marked **NOT RUN**, not passed.

## Git workflow

- Use descriptive commits with a clear scope.
- Prefer feature branches for board development.
- Merge reviewed changes into the default branch.
- Create annotated Git tags for repository releases.
- Do not rewrite published release tags.
- Keep generated manufacturing outputs distinct from editable KiCad source files and record their source commit/version.

## KiCad generated and local files

Do not commit transient lock files, local editor state, backups, or build artefacts. The repository-level `.gitignore` is the controlling list; review it when the KiCad version or workflow changes.