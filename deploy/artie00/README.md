# Artie00 Helm Chart

This chart deploys the workloads specific to Artie00's hardware: the mouth and eyebrows
drivers. It does not deploy the platform they talk to (the API server, the RPC broker,
telemetry). That is ArDK's [`artie-base`](https://github.com/ArtieBots/ArDK/tree/main/deploy/artie-base)
chart.

## How it fits with artie-base

`artie00` and `artie-base` are two **separate Helm releases**, installed side by side in
the same namespace. `artie00` is *not* a subchart of `artie-base`, and it has no chart
dependencies: there is no `helm dependency update` step and no `charts/` directory. Keeping
them separate lets each chart live and version with the component that owns it, ArDK for
the platform and this repository for the robot.

Two consequences:

- **`artie-base` must be installed first.** It creates the cluster-wide
  `driver-priority-level` PriorityClass that the drivers here are scheduled with, and it
  runs the services the drivers connect to.
- **Neither release can read the other's values.** The settings they must agree on are
  duplicated in both `values.yaml` files, under the "platform contract" heading in this
  chart's: `namespace`, `labels`, `constantKeys`, `ports`, `baseEnvironment`,
  `controllerNodeName` and `driverPriorityClass`. They are also mirrored in
  `artie_tooling/kubespec.py` and `artie_util/constants.py` in ArDK. If you change one, change
  all of them.

The full design is in ArDK's
[Helm architecture overview](https://github.com/ArtieBots/ArDK/blob/main/deploy/HELM_ARCHITECTURE.md).

## What is in the chart

```
deploy/artie00/
├── Chart.yaml           # Chart metadata. No dependencies, on purpose.
├── values.yaml          # This robot's settings, plus the platform contract
└── templates/
    ├── driver-eyebrows.yaml   # DaemonSet + Service for the eyebrows driver
    ├── driver-mouth.yaml      # DaemonSet + Service for the mouth driver
    └── NOTES.txt
```

Each driver is a DaemonSet pinned to this robot's controller node (by the
`artie/node-role` and `artie/artie-id` node labels), plus a ClusterIP Service named
`<driver>-<artieId>` that the platform reaches it through.

## Deploying with Artie Tool

This is the normal way. Artie Tool installs each chart as its own release:

```bash
artie-tool deploy base     # artie-base, from ArDK  -> release "artie-base"
artie-tool deploy artie    # this chart             -> release "artie-reference"
```

Both go into the `artie` namespace. For each release, Artie Tool passes the values that
vary between deployments with `--set`, so they stay consistent across the two releases
without editing either `values.yaml`:

| Value          | Where it comes from |
|----------------|---------------------|
| `artieId`      | `--artie-name`, or the one Artie on the cluster if there is exactly one |
| `imageTag`     | `--chart-version`, if given (this also sets `appVersion`) |
| `imageTags.*`  | the `images` section of the release manifest given with `--release-file` |
| `repository`   | `--deployment-repo`, if given |

Anything not set this way comes from `values.yaml`. In particular, without
`--chart-version` or `--release-file` the images are pulled with the default `imageTag`
in `values.yaml`.

To deploy a known-good combination of image versions, pass a release manifest:

```bash
artie-tool deploy artie --release-file artie-release.yaml
```

To remove the robot's drivers (leaving the platform running):

```bash
artie-tool deploy artie --delete
```

## Deploying with Helm directly

From your Artie workspace directory (`~/artie-workspace` by default), where each component
is a clone named after it:

```bash
helm install artie-base      ardk/deploy/artie-base --namespace artie --create-namespace --set artieId=<name>
helm install artie-reference artie00/deploy/artie00 --namespace artie --set artieId=<name>
```

Set `artieId` on both, to the same value. The two charts' defaults differ, and the drivers
find the platform's services by names that end in the `artieId`.

## Images

The drivers run `<repository>/artie-eyebrow-driver` and `<repository>/artie-mouth-driver`,
tagged `<tag>-arm64`, where `<tag>` is that image's entry in `imageTags` if there is one,
and `imageTag` otherwise. The images are built by this repository's `driver-eyebrows` and
`driver-mouth` build tasks.

## Changing the chart

- **A new driver**: add a template modelled on `driver-mouth.yaml`, add its port under
  `ports`, and add a build task for its image. A port is part of the platform contract, so
  add it to `artie-base`'s `values.yaml` too.
- **A platform contract value**: change it here, in `artie-base`'s `values.yaml`, and in
  ArDK's `kubespec.py` / `constants.py` together.
- **A new robot**: copy this chart into that robot's repository and follow
  "Adding a new robot" in the
  [Helm architecture overview](https://github.com/ArtieBots/ArDK/blob/main/deploy/HELM_ARCHITECTURE.md).
