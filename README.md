# PotatoEpicOTASign

[![Potato Epic Status](https://alwayswin.bsk10ww.cyou/pechangelog/badge.svg)](https://alwayswin.bsk10ww.cyou/pechangelog)

Remote hot-update configuration for AlwaysWin's Potato Epic (`potatoepic`) Dypatch baseline and overrides.

## Files

- [`baseline.json`](./baseline.json) — Current game baseline (`version`, `gameBuild`, `integrity`, `functions`, `snapshotManifestHash`, `snapshotContentHash`, `bundleHash`, `environment`).
- [`overrides.json`](./overrides.json) — Hot-update overrides:
  - `hashOverrides` (`f` file hashes, `i` inline script hashes `0–19`)
  - `fingerprintOverrides` (function fingerprint hashes)

## Raw URLs

- Baseline: `https://raw.githubusercontent.com/AlwayswinTeam/PotatoEpicOTASign/main/baseline.json`
- Overrides: `https://raw.githubusercontent.com/AlwayswinTeam/PotatoEpicOTASign/main/overrides.json`
