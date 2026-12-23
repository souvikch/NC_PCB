# Repository Version

- **Repository:** souvikch/NC_PCB
- **Version:** 0.2.0-dev.9
- **Status:** Development — KiCad 10 ERC toolchain configured
- **Effective date:** 2026-12-23

## Scope of this version

Version 0.2.0-dev.9 corrects the GitHub Actions ERC toolchain. The workflow now installs KiCad 10.0 from the official stable PPA and verifies that kicad-cli sch erc is available before attempting the schematic check. The prior CI run used Ubuntu's KiCad 7.0.11 package and failed before schematic analysis because that CLI does not support the ERC subcommand.

The pH/TDS selectable analogue input schematic implementation remains at board revision 0.6. The new CI run is pending; no ERC pass or fabrication readiness is claimed.

## Version update rule

Update this file whenever a repository development milestone or release version is created. Record the same version in [CHANGELOG.md](CHANGELOG.md).
