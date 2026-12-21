# Support — NeziaProject

> Open-source support is provided on a best-effort basis by the maintainer (`@a1exbart` · [a1go.dev](https://a1go.dev)).

## Where to Get Help

| Need | Channel | Notes |
| --- | --- | --- |
| **Documentation & Setup** | [neziaproject.github.io/nezia](https://neziaproject.github.io/nezia/) ([RU](https://neziaproject.github.io/nezia/ru/)) | VDS install, Nezia Helper, Nezia Lite, AWG 3.1+ migration |
| **Bugs & Feature Requests** | [Nezia Issues](https://github.com/NeziaProject/nezia/issues) · [Nezia Helper Issues](https://github.com/NeziaProject/nezia-helper/issues) | Public bug reports, client compatibility, feature requests |
| **Community Q&A (RU)** | [@amnis_help](https://t.me/amnis_help) | Shared Amnis & Nezia Telegram forum (`🟣 Nezia & Helper` topic) |
| **Private Support & Logs (RU / EN)** | [@a1go_support_bot](https://t.me/a1go_support_bot?start=nezia) | Self-service FAQ + private ticket bridge for redacted VDS logs |
| **Release News** | [@hardened_stack](https://t.me/hardened_stack) · [a1go.dev](https://a1go.dev) | Release announcements across all projects |
| **Security Vulnerabilities** | [Private Security Advisories](https://github.com/NeziaProject/nezia/security/advisories/new) | **Never** post exploits, private keys, or real VDS IPs publicly |

## Before Opening a Ticket or Issue

1. Include your Nezia / Nezia Helper version, VDS OS (Debian 13 / Ubuntu 24.04), and deployment mode (Standalone / `--lite`).
2. Attach redacted `journalctl -u nezia -n 50 --no-pager` output.
3. Strip all private keys, tokens, and real server IPs before sharing.
