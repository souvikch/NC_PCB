# Repository Version

- **Repository:** souvikch/NC_PCB
- **Version:** 0.2.0-dev.7
- **Status:** Development — selectable pH/TDS analogue input scaling specified
- **Effective date:** 2026-12-23

## Scope of this version

Version 0.2.0-dev.7 records independent DIRECT/DIVIDED analogue input selection for the pH and TDS channels. The provisional divider is 18 kΩ / 22 kΩ, 1%, nominally 0.55×, with a 1×3 2.54 mm jumper per channel. The divider is specified ahead of the 3.3 V TS5A3157 analogue switch.

This is a design/documentation milestone. The KiCad schematic and PCB have not yet been updated with the new components. Sensor output range, source impedance, divider loading, settling, netlist, ERC, DRC and physical operation remain unverified. No fabrication readiness is claimed.

## Version update rule

Update this file whenever a repository development milestone or release version is created. Record the same version in [CHANGELOG.md](CHANGELOG.md).
