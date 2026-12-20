> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Quant Guardian

> A safety-first Windows monitor for QMT and Quantclass environments, with controlled **QMT-only** recovery and optional private messaging.

Quant Guardian is a standalone Windows desktop monitoring tool for observing the QMT API, the XTQuant read-only link, and the Quantclass trading system kernel. It performs controlled recovery only on QMT, and only when strict continuous-failure evidence and safety gates are both satisfied. An optional standalone Gateway can broadcast via Telegram or personal WeChat iLink private chat and accepts a limited, auditable set of fixed commands.

[![CI](https://github.com/Samadhi-Chi/quant-guardian/actions/workflows/ci.yml/badge.svg)](https://github.com/Samadhi-Chi/quant-guardian/actions/workflows/ci.yml)
[![CodeQL](https://github.com/Samadhi-Chi/quant-guardian/actions/workflows/codeql.yml/badge.svg)](https://github.com/Samadhi-Chi/quant-guardian/actions/workflows/codeql.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

> **Public preview notice:** v0.5.0-beta.2 has not been code-signed, and Windows SmartScreen may warn about an unknown publisher. The app, messaging Gateway, and remote control all use conservative defaults; before enabling any recovery capability in a live trading environment, you must complete local verification and understand the risks.

## Interface Preview

### Status: Current health and whether action is needed

![Quant Guardian status page, mock data, no real account information](docs/assets/screenshots/status-healthy.png)

*Mock data, no real account information.*

### Monitoring: Trends, recovery statistics, and operation details

![Quant Guardian monitoring page, mock data, no real account information](docs/assets/screenshots/monitoring-operations.png)

*Mock data, no real account information.*

### Settings: Automatic recovery safety gates

![Quant Guardian settings page, mock data, no real account information](docs/assets/screenshots/settings-recovery-safety.png)

*Mock data, no real account information.*

### Settings: Telegram and personal WeChat private chat

![Quant Guardian messaging channel settings page, mock data, no real account information](docs/assets/screenshots/settings-messaging.png)

*Mock data; contains no real tokens, user IDs, or account information.*

## Download

Download the latest Windows x64 preview from [GitHub Releases](https://github.com/Samadhi-Chi/quant-guardian/releases):

- Quant-Guardian-v0.5.0-beta.2-windows-x64.zip
- Quant-Guardian-v0.5.0-beta.2-SHA256SUMS.txt
- Quant-Guardian-v0.5.0-beta.2-SBOM.cdx.json

After downloading, verify the SHA-256 first, then extract to a normal user directory. The ZIP is a portable one-folder package containing `Quant Guardian.exe` and an isolated `Quant Guardian Gateway.exe`, but it does not include QMT, XTQuant, Quantclass, real configuration, credentials, logs, or the monitoring database.

## Capabilities and Boundaries

| Scope | What is monitored | Actions Quant Guardian can perform automatically |
|---|---|---|
| QMT API | QMT process, XTQuant session, read-only account queries, order/fill/position count summaries | Controlled QMT restart when safety conditions are met |
| Trade System · Data | Recent Fuel tasks, data freshness, state files, and incremental logs | Monitoring and alerts only |
| Trade System · Stock Selection | Automatically detects Fusion, compatible with Aqua/Zeus; aggregates process, logs, and daily state files | Monitoring and alerts only |
| Trade System · Order Placement | Rocket process, log heartbeats, and execution status | Monitoring and alerts only |

Quant Guardian is not a trading strategy, does not generate trading plans, and does not place or cancel orders. Starting with Quantclass Client 4.2.1, Fusion handles stock-selection tasks compatible with existing Aqua/Zeus configurations, while legacy kernels can still be explicitly selected; Rocket is the only order-placement kernel. SCM is a configuration tool and is not used as a health condition for the trading chain. Automatic recovery will never start, stop, or repair Quantclass, Fuel, Fusion, SCM, Aqua, Zeus, or Rocket.

### Messaging and Remote Operations

| Channel | Connection method | Available scope |
|---|---|---|
| Telegram | Official Bot API long polling | Private-chat broadcasts, status, checks, faults, operation logs, QMT restart after secondary confirmation |
| Personal WeChat | WeChat iLink Bot QR-code login and long polling | Private-chat text broadcasts, the same set of fixed commands, QMT restart after one-time text confirmation |

The Gateway does not include an LLM, Agent, Shell, file access, or free-text executor. Each channel allows only one paired private chat; group chats are disabled at the configuration, adapter, and command layers. The remote end can never control Quantclass, Fuel, Fusion, SCM, Aqua, Zeus, or Rocket, nor trigger order placement or cancellation.

## Quick Start

### Using a Release

1. Download the ZIP and SHA256SUMS.txt.
2. Verify in PowerShell:

~~~powershell
Get-FileHash .\Quant-Guardian-v0.5.0-beta.2-windows-x64.zip -Algorithm SHA256
~~~

3. After extracting, run Quant Guardian\Quant Guardian.exe directly, or use the hardened scripts\install-app.ps1 included in the package to install to the current user directory.
4. Enter the local QMT and Quantclass paths on the settings page; keep it running in observation mode for at least one full trading day.

### Configuring Messaging Channels

1. Open "Settings → Messaging Channels". Telegram uses a BotFather token; personal WeChat uses in-app QR-code login to iLink Bot.
2. Generate a one-time pairing code and send it in the private chat you want to bind. The first private chat to use the code correctly becomes the only authorized session.
3. First enable only broadcasts and read-only commands, and verify "Status / Checks / Faults / Operations".
4. If you really need remote QMT restart, then separately enable the "Remote Control" configuration and the local `REMOTE_CONTROL_ENABLED` authorization; this authorization and the automatic-recovery authorization do not substitute for each other.

The personal WeChat feature does not require installing Hermes Agent. It is a minimal text adapter built into Quant Guardian that independently implements the MIT-licensed iLink protocol structure from Hermes Agent and retains attribution. The QR-code connection links to an iLink Bot identity, not a regular WeChat client that can be controlled freely; actual availability depends on WeChat services and account status.

### Running from Source

~~~powershell
git clone https://github.com/Samadhi-Chi/quant-guardian.git
cd quant-guardian
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\bootstrap.ps1 -Dev
.\.venv\Scripts\python.exe -m quant_guardian --simulate
.\.venv\Scripts\python.exe -m quant_guardian
~~~

源码支持 Python 3.11–3.14 x64。XTQuant 原生探针运行在独立的 Python 3.11 子进程中，不导入到主 UI 进程。

## 兼容性

当前实测基线：

| 组件 | 已验证版本 | 说明 |
|---|---:|---|
| Windows | Windows 10 / 11 x64 | 仅支持 Windows |
| QMT | 2.0.23.0 | 其他版本未验证 |
| Quantclass Client | 4.2.1 + Fusion 3.0.2/3.0.2a；兼容 4.1.1 | 可选，仅监控；Fusion 自动识别 |
| XTQuant | 250807.1.2 | 独立 Python 3.11 探针 |
| Python 源码运行 | 3.11–3.14 x64 | Release 使用 Python 3.14 构建 |

这些版本是测试基线，不是兼容承诺。详见 [兼容性说明](docs/COMPATIBILITY.md)。

## 安全模型

- 默认观察模式，不执行自动恢复。
- 自动恢复需要 mode=recover、未过期授权和内容完全匹配的本机哨兵。
- QMT 关键链路需在 45 秒内累计三次一致失败，并排除外部网络、Trade System 单独异常和日志单独异常。
- 恢复前再次核验 PID、进程创建时间和可执行文件路径；PID 复用、路径不匹配或同名进程均不得终止。
- Rocket 活跃时默认阻止自动 QMT 恢复。
- 人工重启必须由操作员点击确认；它不绕过进程身份和并发锁保护。
- 远程 QMT 重启还要求绑定私聊、短时一次性确认、DPAPI 凭据、本机独立授权、网络可用、Rocket 未运行且 QMT 不要求人工登录。
- Gateway 只能通过带 HMAC 认证的本机 IPC 请求 Guardian 执行固定动作，不能直接枚举或终止进程。
- 诊断导出会遮蔽账户、token、用户名和 QMT/Quantclass 本机根路径。

完整设计见 [安全模型](docs/SAFETY_MODEL.md)。安全问题请按 [SECURITY.md](SECURITY.md) 私下报告，不要提交包含真实账户或日志的公开 Issue。

## 与 Quantclass、QMT 的关系

Quant Guardian 是独立、非官方的兼容工具，与量化小讲堂/Quantclass、迅投/QMT、任何券商均不存在隶属、合作或背书关系。

本项目不包含、不复制、不修改、也不再分发 Quantclass Client Pro、QMT 或 XTQuant。用户必须自行取得这些软件，并遵守各自许可与服务条款。

个人微信适配器参考了 [Nous Research Hermes Agent](https://github.com/NousResearch/hermes-agent) 的 MIT 许可 Weixin iLink 适配器协议结构；Quant Guardian 不包含或运行 Hermes Agent，也不带入其 Agent、模型、Shell、媒体或其他通道能力。完整归属见 [第三方声明](THIRD-PARTY-NOTICES.md)。

[Quantclass Client Pro](https://github.com/qtcls/quantclass-client-pro) 当前采用 BUSL-1.1，是 **source-available（源码可见）** 项目，并明确声明当前不是 Open Source；其许可在 2028-08-22 前不提供生产使用授权。该项目及许可证不属于 Quant Guardian 的 Apache-2.0 授权范围。

## 开发与文档

- [安装与卸载](docs/INSTALLATION.md)
- [架构](docs/ARCHITECTURE.md)
- [安全模型](docs/SAFETY_MODEL.md)
- [兼容性](docs/COMPATIBILITY.md)
- [排障](docs/TROUBLESHOOTING.md)
- [开发与测试](docs/DEVELOPMENT.md)
- [贡献指南](CONTRIBUTING.md)
- [第三方声明](THIRD-PARTY-NOTICES.md)

常用命令：

~~~powershell
.\.venv\Scripts\python.exe -m pytest --cov=quant_guardian --cov-report=term-missing
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m bandit -c pyproject.toml -r src -ll
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\test-install-safety.ps1
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\build.ps1
~~~

## 许可证与风险

Quant Guardian 自有代码采用 [Apache License 2.0](LICENSE)，版权为 Copyright 2026 Joe.Sun。第三方组件继续受各自许可证约束，见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) 与 licenses/。

本项目涉及实盘交易基础设施，但不提供任何收益、可用性或适用性保证。使用者需自行验证路径、账户、交易日历、恢复阈值和券商客户端行为，并承担运行风险。


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
