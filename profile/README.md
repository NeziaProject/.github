<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NeziaProject/nezia/main/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/NeziaProject/nezia/main/assets/banner-light.svg">
  <img alt="Nezia — Self-Hosted VPN Control Plane &amp; Security Auditor" src="https://raw.githubusercontent.com/NeziaProject/nezia/main/assets/banner-dark.svg" width="100%">
</picture>

<p>
  <strong>Self-hosted, zero-exposure VPN Control Plane &amp; Security Auditor</strong><br/>
  for <strong>AmneziaWG 3.1+ Mode A</strong>, <strong>Xray Reality</strong>, and native <strong><a href="https://github.com/AmnisProject/amnis">Amnis</a></strong> router orchestration.
</p>

<p>
  <a href="https://neziaproject.github.io/nezia">Documentation (EN)</a> ·
  <a href="https://neziaproject.github.io/nezia/ru/">Документация (RU)</a> ·
  <a href="https://github.com/NeziaProject/nezia/releases">Server Releases</a> ·
  <a href="https://github.com/NeziaProject/nezia-helper/releases">Nezia Helper</a>
</p>

</div>

---

### Ecosystem Repositories

| Repository | Role | License |
| :--- | :--- | :---: |
| [**`NeziaProject/nezia`**](https://github.com/NeziaProject/nezia) | Single-binary Go Control Plane (`~19–25 MiB RAM`), embedded Svelte 5 PWA, SQLite WAL, pull-only `nezia-agent`, D-47 Security Auditor, L4 Relays & Smart Entry | `AGPL-3.0-only` |
| [**`NeziaProject/nezia-helper`**](https://github.com/NeziaProject/nezia-helper) | Portable, zero-persistence desktop companion (Windows / macOS / Linux — no install, no UAC) for 1-click VDS setup, `Safe-Merge`, OTA updates & SSH panel tunnels | `AGPL-3.0-only` |
| [**`AmnisProject/amnis`**](https://github.com/AmnisProject/amnis) | Companion policy-based AmneziaWG 3.1+ router engine for Keenetic & OpenWrt with native `/sub/<token>` JSON v2 sync | `AGPL-3.0-only` |

### Core Principles

- **Zero-Exposure by Default:** Management panel stays off the public internet unless `--domain` is explicitly opted in.
- **Privilege Separation:** `nezia serve` runs unprivileged (`User=nezia`); server VPN private keys never enter SQLite.
- **Zero Vendor Lock-In:** Adopt existing AmneziaVPN Docker setups (`--lite` Safe-Merge) and uninstall cleanly (`sudo nezia uninstall --keep-vpn`).
- **Verifiable Supply Chain:** Every release ships with `checksums.txt`, keyless Sigstore Cosign `.bundle`, Syft SPDX SBOM, and GitHub SLSA Build Provenance attestations.

---

**Maintainer:** [@a1exbart](https://github.com/a1exbart) · [a1go.dev](https://a1go.dev)
