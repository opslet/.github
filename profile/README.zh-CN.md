<p align="center">
  <img src="https://raw.githubusercontent.com/opslet/.github/main/assets/opslet-icon.svg" alt="opslet" width="72" height="72" />
</p>

<h1 align="center">opslet</h1>

<p align="center">
  <strong>通过 MQTT 穿透双端 NAT 纳管设备 —— 零依赖纯 C11 单文件受控端，无需公网 IP、无需 VPN、无需部署服务端。</strong>
</p>

<p align="center">
  <a href="https://github.com/opslet/.github/blob/main/profile/README.md">English</a> | 简体中文
</p>

<p align="center">
  <a href="https://opslet.github.io/web-console/">在线 Web 控制台</a> ·
  <a href="https://github.com/opslet/opslet/blob/main/README.zh-CN.md#30-秒快速体验mqtt-双端-nat-穿透">30 秒快速体验</a> ·
  <a href="https://github.com/opslet/opslet/blob/main/docs/README.zh-CN.md">中文文档</a>
</p>

`opslet` 是一套轻量级远程运维生态，由零依赖纯 C11 受控端（`opslet`）、命令行工具（`opsctl`）、离线单文件 Web 控制台以及可嵌入的 Python / Node.js SDK 组成，面向服务器、边缘网关与嵌入式设备（含 MIPS / OpenWrt），覆盖 Linux 与 Windows 复杂网络环境。

## 30 秒快速体验

1. 打开在线单文件 **[Web 控制台](https://opslet.github.io/web-console/)**（纯浏览器运行，无需部署后端）。
2. 在引导页复制已自动生成随机 `--mqtt-prefix` 的一键安装命令，在任意 Linux、OpenWrt 或 Windows 目标机上运行。
3. 点击 **预填此节点**，粘贴终端输出的随机 Token，即可跨双端 NAT 直接纳管。

> 需要查看原始命令、卸载清理或切换自建 Broker 的步骤，请参阅 `opslet` 中的 [30 秒快速体验](https://github.com/opslet/opslet/blob/main/README.zh-CN.md#30-秒快速体验mqtt-双端-nat-穿透)。公共测试 Broker（`broker.emqx.io`）仅用于快速体验，请勿用于生产或敏感数据；生产环境请替换为自建 Mosquitto / EMQX。

## 仓库列表

| 仓库 | 说明 | 技术栈 | 许可证 |
| :--- | :--- | :--- | :--- |
| [opslet](https://github.com/opslet/opslet) | 零依赖纯 C11 受控端（`opslet`）与命令行控制端（`opsctl`），支持 Linux、Windows 与 OpenWrt | C11 | GPL-2.0-only |
| [web-console](https://github.com/opslet/web-console) | 无后端单文件多节点 Web 控制台（`opslet-console.html`，亦提供[在线版](https://opslet.github.io/web-console/)） | Vue 3 / TypeScript | Apache-2.0 |
| [sdk-js](https://github.com/opslet/sdk-js) | 官方 Node.js / TypeScript SDK（`@opslet/sdk`），内置 `DirectClient`、`ConsoleHub` 与 `MqttBridge` | TypeScript / Node.js | Apache-2.0 |
| [sdk-python](https://github.com/opslet/sdk-python) | 官方 Python `asyncio` SDK（`opslet-sdk`），内置 `DirectClient`、`ConsoleHub` 与 `MqttBridge` | Python | Apache-2.0 |
| [docker-integration](https://github.com/opslet/docker-integration) | 基于 Docker Compose 与 pytest 的端到端集成测试套件 | Docker / pytest | — |

> **许可证说明**：`opslet` 与 `opsctl` 采用 `GPL-2.0-only` 并作为独立二进制部署运行；`web-console`、`sdk-js` 与 `sdk-python` 均采用 `Apache-2.0`，便于直接集成到业务平台。

## 核心能力

- **MQTT 双端 NAT 纳管（兼支持直连与反向回连）**：受控端与控制端接入任意标准 MQTT Broker 即可跨内网互通，无需公网 IP、端口映射、VPN 或自建中转服务端；同时内置 HTTP/WebSocket 正向直连与反向回连模式。
- **零依赖纯 C11 单文件**：支持编译期按需裁剪传输协议与 TLS 后端（无 TLS / 内置轻量 TLS 1.3 / Mbed TLS / OpenSSL），提供 Linux musl（`amd64`、`mipsle` / OpenWrt）与 Windows（`amd64`）静态二进制。
- **远程执行与可靠文件传输**：支持流式输出、`stdin` 交互与进程树强杀；全协议支持分段 SHA-256 校验、原子落盘与断点续传。
- **跨网默认安全**：默认强制全协议 AK/SK（`HMAC-SHA256`）双向认证与防重放，支持可选 TLS / mTLS 与 `--root-dir` 目录隔离。

## 文档与发布

- 在线 Web 控制台：[opslet.github.io/web-console](https://opslet.github.io/web-console/)
- 文档中心：[opslet 中文文档](https://github.com/opslet/opslet/blob/main/docs/README.zh-CN.md) · [快速开始](https://github.com/opslet/opslet/blob/main/docs/guides/quick-start.zh-CN.md) · [English Docs](https://github.com/opslet/opslet/tree/main/docs)
- 发行版下载：[opslet Releases](https://github.com/opslet/opslet/releases) · [web-console Releases](https://github.com/opslet/web-console/releases)

## 安全与联系

请勿通过公开 Issue 披露安全漏洞。请遵循各仓库的 `SECURITY.md` 进行私密报告，或发送邮件至 `ztj1993@gmail.com`。
