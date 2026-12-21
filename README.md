# Imperial Corridor extension snapshots

This repository hosts two independent, optional London data releases for the [Canopy viewer](https://github.com/CANOPY-WORLD/canopy). Neither release replaces the live White City publication.

- [53 station interiors](snapshots/london-tube-stations-180-20261202/manifest.json) from [data PR #18](https://github.com/CANOPY-WORLD/canopy-scenario-imperial-corridor-8km/pull/18)
- [B064 street geometry](snapshots/london-walking-064-r02-transparent-letters/manifest.json) from [data PR #19](https://github.com/CANOPY-WORLD/canopy-scenario-imperial-corridor-8km/pull/19)

The two manifests are preserved byte for byte. Eight prerequisite snapshots are mirrored from [the original data repository](https://github.com/CANOPY-WORLD/canopy-scenario-imperial-corridor-8km/tree/928f4713e39758fc5ad4303584237c05f9db4f1d) because the viewer resolves source_snapshot paths on the same host. Each shared file is stored once per source path.

See the [catalogue](catalog.json) for hashes and [original source notes and restrictions](https://github.com/CANOPY-WORLD/canopy-scenario-imperial-corridor-8km/blob/928f4713e39758fc5ad4303584237c05f9db4f1d/README.md). Preserve embedded credits, including OpenStreetMap contributors and ODbL. The displays are illustrative. No simulation was rerun and no new license is granted.

Run `python3 tools/check_data.py` before publication. Preserve published snapshots and create a new ID for every revision.
