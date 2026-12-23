# Repository Version

- **Repository:** souvikch/NC_PCB
- **Version:** 0.2.0-dev.4
- **Status:** Development — connector pitch standard updated to 2.54 mm
- **Effective date:** 2026-12-23

## Scope of this version

Version 0.2.0-dev.4 standardizes all NC-HW-PHTDS-001 board connectors at 2.54 mm pitch, including the vertical through-hole ADS1115 breakout header. It also records the 63.5 × 38.1 mm maximum outline and dual-layer construction constraint. Exact breakout-module geometry remains pending verification.

The prior development milestone (0.2.0-dev.3) added a GitHub Actions workflow that installs KiCad CLI on Ubuntu 24.04, runs schematic ERC for NC-HW-PHTDS-001 on relevant pushes and pull requests, fails the job on reported ERC violations, and uploads the report as a workflow artifact.

The workflow has been committed but its first hosted execution has not yet been observed. No ERC pass is claimed.

## Version update rule

Update this file whenever a repository development milestone or release version is created. Record the same version in [CHANGELOG.md](CHANGELOG.md).
