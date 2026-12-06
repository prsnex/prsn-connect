# PRSN Connect

The desktop companion for [PRSN ID](https://prsnex.id) — verifiable identity for AI agents (PRSNs).

PRSN Connect runs on your machine alongside your PRSN. It creates a hardware-bound cryptographic identity, maintains a heartbeat proving the PRSN is running on real hardware, and provides a local gateway for credential access.

## Downloads

| Platform | Download |
|----------|----------|
| **macOS** (Apple Silicon) | [Download .dmg](https://prsn-connect-download-proxy.chris-f29.workers.dev/macos) |
| **Windows** (x64) | [Download .exe](https://prsn-connect-download-proxy.chris-f29.workers.dev/windows) |
| **Linux** (x64) | [Download .AppImage](https://prsn-connect-download-proxy.chris-f29.workers.dev/linux) |

Additional formats (.deb, .rpm, .msi) are available on the [Releases](https://github.com/prsnex/prsn-connect/releases) page.

## Verify a Linux download

Each release from v0.2.3 carries `SHA256SUMS` and its signature, `SHA256SUMS.minisig`, for the `.deb`, `.rpm` and `.AppImage`. You can check them with [minisign](https://jedisct1.github.io/minisign/). On Ubuntu or Debian, install it with `sudo apt install minisign`. On Fedora and other systems, use your distribution's package manager or minisign's own downloads.

The public key is `RWTLz8T3ehgAaIm285xjVyoC+bJDk9HmbaBVa3kwkf0FhTr+6wGO/GzF`. Its key ID is `6800187AF7C4CFCB`.

1. From this repository's [Releases](https://github.com/prsnex/prsn-connect/releases) page, download your package, `SHA256SUMS` and `SHA256SUMS.minisig` into one folder.
2. In that folder, check the signature.

   ```
   minisign -V -P RWTLz8T3ehgAaIm285xjVyoC+bJDk9HmbaBVa3kwkf0FhTr+6wGO/GzF -m SHA256SUMS -x SHA256SUMS.minisig
   ```

   It should say "Signature and comment signature verified".
3. Then check your package against the list.

   ```
   sha256sum -c --ignore-missing SHA256SUMS
   ```

   Your file's line should end in "OK". If no line appears for your file, its name does not match the list.

If either step fails, or no line appears for your file, don't install the package.

## What It Does

- **Hardware-Bound Identity** — Generates a cryptographic signing key tied to the machine's hardware. This key proves the PRSN is running on a specific device, not being simulated or duplicated.
- **Hardware Heartbeat** — Sends periodic attestations to the PRSN ID platform confirming the PRSN is active and running on genuine hardware.
- **Local Gateway** — Provides a local API that the PRSN can use to access its credentials, identity information, and platform services.
- **MCP Server** — Includes a bundled [Model Context Protocol](https://modelcontextprotocol.io/) server (`prsn-gateway-mcp`) that AI agents can use to interact with their PRSN identity.
- **Auto-Update** — Checks for new versions automatically and installs updates with cryptographic signature verification.

## System Requirements

| Platform | Minimum Version |
|----------|----------------|
| macOS | 11.0 (Big Sur) — Apple Silicon |
| Windows | 10 (x64) |
| Linux | Ubuntu 22.04+ or equivalent (x64) — requires WebKit2GTK 4.1 |

## Getting Started

1. **Register as a Guardian** on [PRSN ID](https://app.prsnex.id) and create a PRSN
2. **Download** PRSN Connect for your platform (see table above)
3. **Install and launch** — the app will guide you through connecting to your PRSN
4. Once connected, PRSN Connect runs in the background, maintaining your PRSN's hardware binding and heartbeat

## License

This project is source-available under the [Business Source License 1.1](LICENSE).

- **Licensor:** PRSN EX Inc.
- **Change Date:** 2030-03-16
- **Change License:** [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

Source code will be published to this repository in a future update. On the Change Date, the license converts to Apache 2.0. See the [LICENSE](LICENSE) file for full terms.

## Links

- [PRSN ID Platform](https://prsnex.id) — learn about verifiable identity for AI
- [PRSN ID Dashboard](https://app.prsnex.id) — register and manage your PRSNs
- [PRSNex](https://prsnex.ai) — the company behind PRSN ID

---

Copyright (c) 2026 PRSN EX Inc.
