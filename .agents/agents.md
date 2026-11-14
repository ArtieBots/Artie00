# Artie00 – Agent Guidelines

## Overview

`Artie00` is the Artie Project's reference robot, which simulates a newborn infant.
This repository holds everything specific to this one robot: its hardware manifest, bill of
materials and KiCad schematics, the firmware and user-space drivers it runs, and the Helm
chart that deploys it. The platform it runs on (base images, services, libraries) is ArDK.

The project documentation, getting started guide and architecture overview live
in the main repository: https://github.com/ArtieBots/Artie

## Key Components

- `artie00.yml` – hardware manifest describing components and connections.
- `bom.md` – detailed bill of materials.
- `electrical-schematics/` – KiCad projects and gerbers, one directory per board, each with a
  `REVISIONS.md` (licensed under `HW-LICENSE`, not `LICENSE`).
- `firmware/` – C firmware for the MCUs (Raspberry Pi Pico), built against ArDK's
  `firmware/libraries/`. Built with Docker images derived from ArDK's `pico-base-image`.
- `drivers/` – user-space drivers that run on the SBCs and put the hardware onto the
  microservices plane.
- `deploy/artie00/` – Helm chart that deploys this robot's drivers. It is installed as its
  own release alongside ArDK's `artie-base`, not as a subchart of it (see its `Chart.yaml`).
- `.artie/tasks/` – this component's Artie Tool task definitions (build, test, deploy), and
  `.artie/compose-files/` – the Docker compose files its driver tests use.

Firmware and drivers live here only until they have a home of their own; they are not
specific to Artie00. Their contribution guides stay in the main repository for that reason.

## Development & Testing

- Build and test through Artie Tool, e.g. `artie-tool build all --component artie00` and
  `artie-tool test all-unit --component artie00`. Task names are workspace-wide, so name new
  tasks after what they build (`fw-<board>`, `driver-<name>`).
- Each driver has unit, sanity, integration and hardware test tasks under
  `.artie/tasks/test-tasks/drivers/<driver>/`. Hardware tests need a real robot and never
  run in CI.
- `VERSION` is the version of this component's images.
- CI (`.circleci/config.yml`) builds the firmware on amd64, hands the firmware files to the
  arm64 job that builds the drivers, assembles multi-arch manifests, then runs the unit and
  sanity suites. Everything upstream (ArDK's images, `artie-cli`) is pulled from the
  registry, not rebuilt.

## Contribution Guidelines

- Follow the guides for this robot's hardware: `docs/contributing/electronic-design.md` and
  `docs/contributing/mechanical-design.md`. Firmware and driver guides are in the main
  repository's `docs/contributing/`.
- Keep the hardware manifest in sync with the schematic and BOM.
- Code changes must pass tests.
- Drivers should be documented and include a `README.md` explaining usage.
