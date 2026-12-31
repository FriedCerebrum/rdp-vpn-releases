# RDP-VPN releases — legal & source compliance assets

Public release repository for RDP-VPN / Phase 6 compliance assets: source packages, notices,
license texts and the source offer. The main source repository `FriedCerebrum/rdp-vpn`
remains **PRIVATE**; only release/legal-source assets are published here.

## Release package

**Tag:** [`compliance-2026-12-31`](https://github.com/FriedCerebrum/rdp-vpn-releases/releases/tag/compliance-2026-12-31)

> **Status:** published 2026-12-31 at tag `compliance-2026-12-31` (owner decision 2026-12-31;
> upload performed by the coordinator at publication 2026-12-31). Release, tag and asset URLs
> are live and downloadable free of charge, without password/key/authentication.

- **Source offer:** [`SOURCE_OFFER.md`](https://github.com/FriedCerebrum/rdp-vpn-releases/releases/download/compliance-2026-12-31/SOURCE_OFFER.md) — Corresponding Source for the AGPL-3.0-only Remnawave backend/node/frontend forks, MPL-2.0 Xray-core fork/WASM derivative, Apache-2.0 original RDP-VPN code, MIT builder and BSD-3-Clause Go runtime shim.
- **Source packages** (free, no password/key/authentication):
  - P1 Xray-core v26.11.9 RDP fork — `xray-core-v26.11.9-rdp-fork-2026-12-31.tar.gz`
  - P2 WASM source — `xray-wasm-source-v26.11.9-2026-12-31.tar.gz`
  - P3 Remnawave backend 3.4.7 / node 3.4.3 / frontend 3.4.7 forks — `remnawave-{backend-3.4.7,node-3.4.3,frontend-3.4.7}-rdp-fork-2026-12-31.tar.gz`
- **Licenses & notices:** `licenses-and-notices-2026-12-31.tar.gz` (includes Apache-2.0 `LICENSE`, `licenses/`, `NOTICE`, final fork notices), `NOTICE`, `LICENSE`.
- **Manifest / checksums:** `source-packages-manifest.json`, `SHA256SUMS`, `RELEASE_SHA256SUMS`.
- **Release notes:** `release-notes-compliance-2026-12-31.md`.

Asset URL template:
`https://github.com/FriedCerebrum/rdp-vpn-releases/releases/download/compliance-2026-12-31/<asset>`

## Contact

**https://github.com/FriedCerebrum/rdp-vpn-releases** — open an issue or use the repository
contact (email not required).

## Licenses (summary)

| Component | License |
| --- | --- |
| Original RDP-VPN code (sidecar, server, protocol, FreeRDP patches, harness/docs, WASM builder patch) | Apache-2.0 (`LICENSE`) |
| Xray-core v26.11.9 RDP fork and WASM derivative | MPL-2.0 |
| Remnawave backend/node/frontend 6b forks | AGPL-3.0-only |
| `xray-monaco-editor` builder | MIT (Copyright (c) 2024 mmmray) |
| Go 1.27.5 `wasm_exec.js` runtime shim | BSD-3-Clause (Copyright 2018 The Go Authors) |
| W4 sidecar third-party (FreeRDP 3.35.0 / OpenSSL 3.6.5 / zlib 1.3.2 / MSVC CRT) | Apache-2.0 / Apache-2.0 / zlib License / Microsoft license terms |

Upstream names (Remnawave, Xray/XTLS, FreeRDP, Microsoft) are used nominatively only; this
project is not affiliated with or endorsed by them. No upstream copyright/license notices are
removed; see `NOTICE` and `licenses-and-notices-2026-12-31.tar.gz`.

## Owner decision & disclaimer

Owner decision 2026-12-31: public release of the compliance package is approved;
C-01..C-13 are **accepted owner risk** (counsel not engaged). The source offer is published
here as part of the `compliance-2026-12-31` release package (published 2026-12-31; upload
performed by the coordinator at publication) with all placeholders replaced by real URLs; the
project repository `FriedCerebrum/rdp-vpn` stays PRIVATE. This repository and its assets are
**not legal advice**.

## W4 sidecar source package

W4 Windows sidecar source archive, notices and source offer are published in release [`rdp-sidecar-0.5.0-w4`](https://github.com/FriedCerebrum/rdp-vpn-releases/releases/tag/rdp-sidecar-0.5.0-w4): dpvp-sidecar-0.5.0-w4-src.tar.gz (195,552 B, SHA-256 `83220c413a8ec3af0730e44ac8330244b211f672f47d75066bc2b9a639ba2a34`), `SOURCE_OFFER.md`, `NOTICE`, `THIRD_PARTY_NOTICES.md`, `LICENSE`, `SHA256SUMS`, `RELEASE_SHA256SUMS`, `rdp-manifest.json`. Asset URL template: `https://github.com/FriedCerebrum/rdp-vpn-releases/releases/download/rdp-sidecar-0.5.0-w4/<asset>`.
