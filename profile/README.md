<p align="center">
  <img src="https://raw.githubusercontent.com/opslet/.github/main/assets/opslet-icon.svg" alt="opslet" width="72" height="72" />
</p>

<h1 align="center">opslet</h1>

Lightweight remote operations ecosystem built around a zero-dependency C11 agent (`opslet`), CLI control client (`opsctl`), official SDKs, and a single-file Web Console.

Designed for servers, edge gateways, embedded devices (including MIPS / OpenWrt), and Linux / Windows hosts across complex network topologies.

## Repositories

| Repository | Description | Stack | License |
| :--- | :--- | :--- | :--- |
| [opslet](https://github.com/opslet/opslet) | Remote operations agent (`opslet`) and CLI control client (`opsctl`) | C11 | GPL-2.0 |
| [web-console](https://github.com/opslet/web-console) | Standalone single-file multi-node Web Console (`opslet-console.html`) | Vue 3 / TypeScript | Apache-2.0 |
| [sdk-js](https://github.com/opslet/sdk-js) | Official Node.js / TypeScript client and Control Hub SDK (`@opslet/sdk`) | TypeScript / Node.js | Apache-2.0 |
| [sdk-python](https://github.com/opslet/sdk-python) | Official Python `asyncio` client and Control Hub SDK (`opslet-sdk`) | Python | Apache-2.0 |
| [docker-integration](https://github.com/opslet/docker-integration) | Docker Compose & pytest end-to-end integration test suite | Docker / pytest | — |

## Key Capabilities

- **Three communication modes**: Direct connection (HTTP / WebSocket), outbound Reverse Console connection (HTTP / WebSocket) for NAT traversal, and MQTT broker access.
- **Remote execution**: Non-PTY command and script execution, streaming output, interactive `stdin`, and process-tree termination.
- **Reliable file transfer**: Chunked SHA-256 verification across all transports, atomic writes, and resumable transfers.
- **Security by default**: Mandatory cross-protocol AK/SK (`HMAC-SHA256`) mutual authentication and anti-replay, optional TLS / mTLS, and directory isolation (`--root-dir`).

## Documentation & Releases

- Main documentation: [opslet/docs](https://github.com/opslet/opslet/tree/main/docs) · [简体中文文档](https://github.com/opslet/opslet/blob/main/README.zh-CN.md)
- Quick start: [Quick Start Guide](https://github.com/opslet/opslet/blob/main/docs/guides/quick-start.md)
- Latest binaries & packages: [opslet Releases](https://github.com/opslet/opslet/releases) · [web-console Releases](https://github.com/opslet/web-console/releases)

## Security & Contact

Please do not report security vulnerabilities via public issues. Follow each repository's `SECURITY.md` for private vulnerability reporting or contact `ztj1993@gmail.com`.
