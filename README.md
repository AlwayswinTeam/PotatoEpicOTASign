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

## License

This repository is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](./LICENSE) for the full text.

### AlwayswinTeam Exemption（AlwayswinTeam 服务例外条款）

As the copyright holder, **AlwayswinTeam** and all official AlwayswinTeam services, clients, and infrastructure (including but not limited to Alwayswin / AlwayswinAlpha and services hosted under lwayswin.bsk10ww.cyou) are **explicitly exempt** from the copyleft and source-disclosure obligations of the GPL-3.0 license, and may freely use, integrate, modify, and distribute this repository and its data within proprietary or closed-source services without restriction.

作为版权持有人，**AlwayswinTeam** 及其旗下所有官方客户端、后端与网站服务均**无需遵守**上述 GPL-3.0 协议的开源/传染性限制，可在私有或闭源服务中自由使用与集成。