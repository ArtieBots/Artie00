# Artie00 – Agent Guidelines

## Overview

`Artie00` is the Artie Project's reference robot that simulates a newborn infant.
This repository holds (or will hold) all hardware‑specific assets: bill of materials, KiCad schematics,
software that is specific to this robot, and the Helm chart for deploying the robot services.

## Key Files & Directories

- `artie00.yml` – hardware manifest describing components and connections.
- `bom.md` – detailed bill of materials.
- `firmware/` – C code for the MCUs.
- `drivers/` – User‑space drivers that run on the SBCs.
- `electrical-schematics/` – KiCad project and gerbers (see `HW-LICENSE`).
- `deploy/artie00/` – Helm chart that deploys the robot’s micro‑services onto an Artie cluster.

## Development Workflow

1. Update `artie00.yml` when hardware changes.
2. Build components using Artie Tool.
3. Run tests using Artie Tool.

## Contribution Guidelines

- Keep the hardware manifest in sync with the schematic and BOM.
- Code changes must pass tests.
- Drivers should be documented and include a `README.md` explaining usage.
