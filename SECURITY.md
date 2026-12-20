# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities across `NeziaProject` repositories.

Report vulnerabilities privately via GitHub Security Advisories on the affected repository:
- **Nezia Control Plane & Agent:** [NeziaProject/nezia/security/advisories/new](https://github.com/NeziaProject/nezia/security/advisories/new)
- **Nezia Helper:** [NeziaProject/nezia-helper/security/advisories/new](https://github.com/NeziaProject/nezia-helper/security/advisories/new)

We aim to acknowledge reports within **48 hours** and coordinate disclosure once a fix is verified.

## Security Principles

- **Zero-Exposure by Default:** Management panels stay off the public internet (local/VPN or encrypted SSH tunnel) unless explicitly opted in.
- **Privilege Separation & Zero-Persistence:** `nezia serve` runs unprivileged (`User=nezia`) without server VPN private keys in SQLite; `nezia-helper` keeps SSH credentials strictly in RAM and wipes them on exit.
- **Verifiable Supply Chain:** Every tagged release ships with SHA-256 `checksums.txt`, keyless Sigstore Cosign `.bundle` signatures, Syft SPDX SBOMs, and GitHub SLSA Build Provenance attestations.
