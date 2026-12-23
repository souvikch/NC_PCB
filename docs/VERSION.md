# Repository Version

- **Repository:** souvikch/NC_PCB
- **Version:** 0.2.0-dev.8
- **Status:** Development — selectable pH/TDS analogue input scaling implemented in schematic source
- **Effective date:** 2026-12-23

## Scope of this version

Version 0.2.0-dev.8 adds independent DIRECT/DIVIDED analogue input selection for the pH and TDS channels to the KiCad schematic source. Each channel has a 1×3 2.54 mm jumper and a provisional 18 kΩ / 22 kΩ, 1% divider (nominal ratio 0.55×) placed ahead of its 3.3 V TS5A3157 analogue switch. New 0603 resistor and through-hole jumper footprints are assigned.

The resistor values are tunable and do not hold up continued design. Structural text validation passed. KiCad parse, ERC, netlist, PCB layout, DRC, electrical characterization and manufacturing validation remain pending. No fabrication readiness is claimed.

## Version update rule

Update this file whenever a repository development milestone or release version is created. Record the same version in [CHANGELOG.md](CHANGELOG.md).
