# Artie00

**Artie00 is in significant flux right now and will change dramatically from what's in this repo right now**
See the [research roadmap](https://github.com/ArtieBots/Artie/blob/main/docs/research/projects/README.md#roadmap).

Artie00 - an Artie that simulates a newborn infant.

Everything specific to Artie00: its hardware manifest, bill of materials, MCU
firmware, user-space drivers, electrical schematics, and the Helm chart that deploys it.

- `artie00.yml` - the hardware manifest
- `bom.md` - bill of materials
- `firmware/` - MCU firmware (Pico, C)
- `drivers/` - user-space driver applications
- `electrical-schematics/` - KiCad schematics and gerbers, covered by
  [HW-LICENSE](./HW-LICENSE)
- `deploy/artie00/` - the Helm chart

## About the Artie Project

The Artie Project is an open source developmental robotics platform, research effort, and reference robot.
The documentation, the getting started guide, and the architecture overview live in the main
repository: https://github.com/ArtieBots/Artie
