# Artie00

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

## About Artie

Artie is an open source developmental robotics platform. The documentation,
the getting started guide and the architecture overview live in the main
repository: https://github.com/ArtieBots/Artie

This repository was split out of that one; its history is preserved.

---

This version of Artie is a robot that simulates a newborn infant.
