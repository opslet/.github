<p align="center">
  <img src="https://raw.githubusercontent.com/opslet/.github/main/assets/opslet-icon.svg" alt="opslet" width="72" height="72" />
</p>

<h1 align="center">opslet</h1>

<p align="center">
  <strong>Manage Linux, Windows &amp; OpenWrt devices behind double NAT — via MQTT, with a zero-dependency C11 agent and no server to deploy.</strong>
</p>

<p align="center">
  English | <a href="https://github.com/opslet/.github/blob/main/profile/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://opslet.github.io/web-console/">Live Web Console</a> ·
  <a href="https://github.com/opslet/opslet#try-it-in-30-seconds-double-nat-via-mqtt">Try in 30s</a> ·
  <a href="https://github.com/opslet/opslet/tree/main/docs">Documentation</a>
</p>

`opslet` is a lightweight remote operations ecosystem built around a zero-dependency C11 agent (`opslet`), CLI control client (`opsctl`), an offline single-file Web Console, and embeddable Python / Node.js SDKs — designed for servers, edge gateways, and embedded devices (including MIPS / OpenWrt) across Linux and Windows.

## Try It in 30 Seconds

1. Open the hosted single-file **[Web Console](https://opslet.github.io/web-console/)** (no backend required).
2. Copy the generated one-line install command from the welcome guide (with a random `--mqtt-prefix`) and run it on any Linux, OpenWrt, or Windows host.
3. Click **Prefill Node**, paste the random token printed in your terminal, and connect immediately over double NAT.

> Need the raw CLI commands or uninstall / self-hosted broker steps? See [Try It in 30 Seconds](https://github.com/opslet/opslet#try-it-in-30-seconds-double-nat-via-mqtt) in `opslet`. The public EMQX test broker is for quick evaluation only — switch to a self-hosted Mosquitto / EMQX broker for production.

## Repositories

| Repository | Description | Stack | License |
| :--- | :--- | :--- | :--- |
| [opslet](https://github.com/opslet/opslet) | Zero-dependency C11 agent (`opslet`) and CLI control client (`opsctl`) for Linux, Windows & OpenWrt | C11 | GPL-2.0-only |
| [web-console](https://github.com/opslet/web-console) | Zero-backend single-file multi-node Web Console (`opslet-console.html`, also [hosted online](https://opslet.github.io/web-console/)) | Vue 3 / TypeScript | Apache-2.0 |
| [sdk-js](https://github.com/opslet/sdk-js) | Official Node.js / TypeScript SDK (`@opslet/sdk`) with `DirectClient`, `ConsoleHub`, and `MqttBridge` | TypeScript / Node.js | Apache-2.0 |
| [sdk-python](https://github.com/opslet/sdk-python) | Official Python `asyncio` SDK (`opslet-sdk`) with `DirectClient`, `ConsoleHub`, and `MqttBridge` | Python | Apache-2.0 |
| [docker-integration](https://github.com/opslet/docker-integration) | Docker Compose & pytest end-to-end integration test suite | Docker / pytest | — |

> **Licensing note**: `opslet` and `opsctl` are licensed under `GPL-2.0-only` and deployed as standalone binaries; `web-console`, `sdk-js`, and `sdk-python` are licensed under `Apache-2.0` for easy platform integration.

## Key Capabilities

- **Double-NAT management via MQTT (plus Direct & Reverse)**: Connect both agents and controllers to any standard MQTT broker with no public IP, port forwarding, VPN, or custom control server. Direct HTTP/WebSocket and outbound Reverse Console modes are also built in.
- **Zero-dependency C11 single binary**: Compile-time protocol and TLS pruning (`none` / built-in TLS 1.3 / Mbed TLS / OpenSSL), distributed as static binaries for Linux musl (`amd64`, `mipsle` / OpenWrt) and Windows (`amd64`).
- **Remote execution & reliable file transfer**: Streaming stdout/stderr, interactive `stdin`, and process-tree termination; chunked SHA-256 verification, atomic writes, and resumable transfers across all transports.
- **Secure over untrusted networks by default**: Mandatory cross-protocol AK/SK (`HMAC-SHA256`) mutual authentication and anti-replay protection, optional TLS / mTLS, and `--root-dir` filesystem isolation.

## Documentation & Releases

- Live Web Console: [opslet.github.io/web-console](https://opslet.github.io/web-console/)
- Documentation: [opslet/docs](https://github.com/opslet/opslet/tree/main/docs) · [Quick Start](https://github.com/opslet/opslet/blob/main/docs/guides/quick-start.md) · [简体中文文档](https://github.com/opslet/opslet/blob/main/README.zh-CN.md)
- Latest binaries & packages: [opslet Releases](https://github.com/opslet/opslet/releases) · [web-console Releases](https://github.com/opslet/web-console/releases)

## Security & Contact

Please do not report security vulnerabilities via public issues. Follow each repository's `SECURITY.md` for private vulnerability reporting or contact `ztj1993@gmail.com`.
