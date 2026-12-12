<p align="center">
  <img src="./assets/status.svg" alt="Claude App Mirror — mirror pipeline" width="100%">
</p>

<p align="center">
  <img src="./assets/logo.png" width="200" alt="claude-app-mirror logo">
</p>

<h1 align="center">claude-app-mirror</h1>

<p align="center">
  Mirror the official Claude desktop app installers into GitHub Releases.
</p>

<p align="center">
  <a href="https://claudeapp.agentsmirror.com"><img src="https://img.shields.io/badge/website-claudeapp.agentsmirror.com-D97757?logo=cloudflare&logoColor=white" alt="Website claudeapp.agentsmirror.com"></a>
  <a href="https://claudeapp.agentsmirror.com"><img src="https://img.shields.io/endpoint?url=https://claudeapp.agentsmirror.com/stats/downloads.json" alt="Cumulative installer downloads"></a>
  <a href="https://github.com/Wangnov/claude-app-mirror/releases/latest"><img src="https://img.shields.io/github/release-date/Wangnov/claude-app-mirror?label=updated&logo=github" alt="Latest update time"></a>
  <a href="https://github.com/Wangnov/claude-app-mirror/actions/workflows/mirror.yml"><img src="https://img.shields.io/github/actions/workflow/status/Wangnov/claude-app-mirror/mirror.yml?branch=main&label=mirror&logo=githubactions" alt="Mirror workflow"></a>
  <a href="https://github.com/Wangnov/claude-app-mirror/actions/workflows/mirror.yml"><img src="https://img.shields.io/badge/polling-every%2015%20minutes-2ea44f" alt="15 minute polling"></a>
  <a href="https://github.com/Wangnov/claude-app-mirror/releases/latest"><img src="https://img.shields.io/badge/macOS-universal-D97757?logo=apple&logoColor=white" alt="macOS universal"></a>
  <a href="https://github.com/Wangnov/claude-app-mirror/releases/latest"><img src="https://img.shields.io/badge/Windows-x64%20%7C%20arm64%20MSIX-0078d4?logo=windows&logoColor=white" alt="Windows x64 and arm64 MSIX"></a>
  <a href="https://github.com/Wangnov/claude-app-mirror/releases/latest"><img src="https://img.shields.io/badge/Linux-x64%20%7C%20arm64%20deb-FCC624?logo=linux&logoColor=black" alt="Linux x64 and arm64 deb"></a>
  <a href="https://linux.do/"><img src="https://img.shields.io/badge/LINUX%20DO-community-f0a020?logo=discourse&logoColor=white" alt="LINUX DO community"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/Wangnov/claude-app-mirror?label=license&color=D97757" alt="License"></a>
</p>

<p align="center">
  GitHub Release · Regional download links · macOS DMG · Windows MSIX · Linux deb · checksums · release manifest
</p>

<p align="center">
  <a href="#readme-cn">中文</a> · <a href="#readme-en">English</a> · <a href="./TERMS.md">服务条款 · Terms of Service</a>
</p>

> [!WARNING]
> **防骗与开源公益镜像合规提示 · Anti-Scam & Public-Interest Mirror Compliance Notice**
>
> 本项目完全**免费开源**，没有任何公众号扫码/回复密码门槛、付费引导或收费代下服务；在线下载域名（`claudeapp.agentsmirror.com`）属于 **`agentsmirror` 开源公益镜像基础设施**，**严禁任何商业软件、含充值/会员的管理工具、API 中转配置器、公众号密码引流页或电商倒卖者内嵌、反向代理或盗用本公益基础设施**（详见[《镜像与分发服务使用条款》](./TERMS.md)）。所有安装包均原样镜像自 Anthropic 官方渠道，零第三方捆绑，随附 `SHA256SUMS.txt` 供校验。请仅通过本仓库（`github.com/Wangnov/claude-app-mirror`）获取下载链接。
>
> This project is **100% free and open source** with no WeChat password gates, paywalls, or paid download links. The hosted download endpoints (`claudeapp.agentsmirror.com`) are part of the **`agentsmirror` non-commercial open-source public-interest mirror infrastructure** — **embedding, proxying, or exploiting this hosted mirror inside commercial, recharge-enabled, API-relay, or password-gated tools is strictly prohibited** (see [Terms of Service](./TERMS.md)). All installers are mirrored verbatim from Anthropic's official distribution channels with zero bundled software, accompanied by `SHA256SUMS.txt` for verification.

---

<a id="readme-cn"></a>

# 中文

有时候你只是想下载 Claude 桌面应用的安装包，但官方链路在国内不配合：更新接口 `api.anthropic.com` 与安装包托管的 Google Cloud Storage（`downloads.claude.ai`）在中国大陆经常被墙或限速，导致下载缓慢、失败。

`claude-app-mirror` 做的事情很窄：它不构建、不修改、不重打包 Claude，只把官方当前的桌面安装包拉下来，按版本探测结果发布到 GitHub Release，并同步到 Cloudflare R2 和国内副镜像。

通过 `claudeapp.agentsmirror.com/latest/*` 下载时，中国大陆请求会跳转到 IHEP 的临时签名链接，其他地区走 Cloudflare R2。安装包链接有效期为 10 分钟，清单和校验文件链接为 2 分钟。请保存原始短链，签名过期时从短链重新获取地址。续传前请先确认清单中的版本和文件哈希未变，下载后再核对 SHA-256。

## 镜像内容

- macOS 通用包（Apple Silicon + Intel）：`Claude-mac-universal.dmg`
- Windows x64：`Claude-win-x64.msix`
- Windows arm64：`Claude-win-arm64.msix`
- Linux x64：`Claude-linux-x64.deb`
- Linux arm64：`Claude-linux-arm64.deb`
- `SHA256SUMS.txt`：本次 Release 内所有资产的校验和
- `release-manifest.json`：本次探测到的上游指纹（版本、URL、内容哈希、大小）

## 为什么镜像 MSIX 而不是官网那个 `.exe`

官网 Windows 下载按钮给的 `ClaudeSetup.exe`（约 7MB）并不是自包含安装包，而是一个 **在线引导器**：运行时它会再去 `downloads.claude.ai`（GCS）下载真正的 ~220MB MSIX 再本地安装，且下载基址写死在已签名二进制里、会校验签名，无法重定向到镜像。所以镜像这个 exe 对国内场景没有意义。本项目改为直接镜像 **自包含、可离线安装** 的 `.msix`（Windows）与 `.dmg`（macOS）。

## 关于 Linux

官方 Linux 桌面端目前处于 beta 阶段，提供 `.deb` 安装包（x64 与 arm64），适用于 Ubuntu 22.04 及以上、Debian 12 及以上，本项目一并镜像。官方文档见 [Claude Desktop on Linux (beta)](https://code.claude.com/docs/en/desktop-linux)。

Linux 版不会自更新。官方的升级方式是通过 Anthropic 的 apt 源，这个源同样托管在 `downloads.claude.ai`，国内经常无法访问或被限速，本项目不代理它。按官方文档，安装 `.deb` 时会同时注册这个 apt 源。如果不想在 `apt update` 时看到该源的连接错误，可以在安装前创建 `/etc/default/claude-desktop`，写入一行 `CLAUDE_DESKTOP_ADD_REPO="false"`。之后有新版本时，回到本镜像下载新的 `.deb` 重新安装即可。

## 版本号说明

macOS、Windows 与 Linux 当前来自同一发布、版本号锁步一致（例如 `2.9939.4`）。Release tag 形如：

```text
claude-app-v2.9939.4
```

版本号取自官方更新接口返回的 `currentRelease`，与安装包路径中的版本段一致。

## 怎么用

打开 [最新 GitHub Release](https://github.com/Wangnov/claude-app-mirror/releases/latest)，下载你的平台对应文件：

- macOS：`Claude-mac-universal.dmg`
- Windows x64：`Claude-win-x64.msix`
- Windows arm64：`Claude-win-arm64.msix`
- Linux x64：`Claude-linux-x64.deb`
- Linux arm64：`Claude-linux-arm64.deb`

也可以直接使用镜像短链接（面向国内与全球网络，只保留最新版；所有 `/latest/*` 短链均返回 HTTP `302` 重定向，命令行使用 `curl` 下载时请加上 `-L` 并用 `-o` 指定目标文件名）：

- macOS：[https://claudeapp.agentsmirror.com/latest/mac](https://claudeapp.agentsmirror.com/latest/mac)
- Windows x64：[https://claudeapp.agentsmirror.com/latest/win-x64](https://claudeapp.agentsmirror.com/latest/win-x64)
- Windows arm64：[https://claudeapp.agentsmirror.com/latest/win-arm64](https://claudeapp.agentsmirror.com/latest/win-arm64)
- Linux x64：[https://claudeapp.agentsmirror.com/latest/linux-x64](https://claudeapp.agentsmirror.com/latest/linux-x64)
- Linux arm64：[https://claudeapp.agentsmirror.com/latest/linux-arm64](https://claudeapp.agentsmirror.com/latest/linux-arm64)
- 校验和：[https://claudeapp.agentsmirror.com/latest/checksums](https://claudeapp.agentsmirror.com/latest/checksums)

```bash
curl -fL -o Claude-mac-universal.dmg https://claudeapp.agentsmirror.com/latest/mac
curl -fL -o SHA256SUMS.txt https://claudeapp.agentsmirror.com/latest/checksums
```

需要旧版本时，请到 [GitHub Releases](https://github.com/Wangnov/claude-app-mirror/releases) 按 tag 查找历史资产。

### 安装

- macOS：打开 `.dmg`，把 Claude 拖进“应用程序”。
- Windows：双击 `.msix`，由“应用安装程序”完成；或 PowerShell `Add-AppxPackage Claude-win-x64.msix`。MSIX 为已签名包，消费版 Windows 10/11 默认允许；锁策略企业机可能需要管理员放行已签名应用的侧载。
- Linux（Ubuntu 22.04+ / Debian 12+）：在下载目录执行 `sudo apt install ./Claude-linux-x64.deb`；arm64 设备使用 `Claude-linux-arm64.deb`。

建议同时下载 `SHA256SUMS.txt` 核对文件完整性。

## 社区

本项目链接并认可 [LINUX DO](https://linux.do/) 社区。欢迎在社区讨论帖中交流下载链路、安装体验、校验结果和改进建议。

## 自动轮询

Cloudflare Cron Worker 每 15 分钟触发一次 GitHub Actions 的 `Mirror Claude Desktop Installers` workflow（仓库内 GitHub `schedule` 每 6 小时作为兜底）。

每次运行先做轻量探测：

- 对五个 `api.anthropic.com/api/desktop/.../latest/redirect` 端点取 307 跳转目标（含版本号与内容哈希）
- 对落地的 `downloads.claude.ai` 产物做 HEAD，读取 `Content-Length`、`ETag`、`Last-Modified`
- 与最新 Release 的 `release-manifest.json` 比对

没有新版本时，工作流检查副镜像是否需要补同步。发现新版本后，工作流下载五个安装包、生成校验和与清单，发布到 GitHub Release 并同步到 R2。副镜像从 R2 复制安装包和校验文件，最后更新清单。

## 上游来源

- 更新/下载入口（稳定、无需鉴权）：`https://api.anthropic.com/api/desktop/<platform>/<arch>/<format>/latest/redirect`
  - `darwin/universal/dmg`、`win32/x64/msix`、`win32/arm64/msix`、`linux/x64/deb`、`linux/arm64/deb`
- 实际产物托管：`https://downloads.claude.ai/releases/...`（Google Cloud Storage）

## 这个仓库不会做什么

- 不修改 Claude 安装包
- 不重打包、不破解安装器或授权逻辑
- 不镜像官网的 `ClaudeSetup.exe` 在线引导器，也不镜像 Squirrel 增量包（`.nupkg` / 自动更新 `.zip`）
- 不代理 Anthropic 的 Linux apt 源，只镜像直链 `.deb` 安装包
- 不替代 Anthropic 的官方分发渠道

## 服务条款与许可范围

- 本仓库中的脚本与配置文件采用 [MIT License](./LICENSE) 开源；镜像原样分发的 Claude 桌面安装包归 Anthropic PBC 所有。
- 在线托管域名（`claudeapp.agentsmirror.com` / `claudeapp-r2.agentsmirror.com`）与边缘存储带宽不属于 MIT 授权标的，所有网络访问与第三方客户端接入均受 [《镜像与分发服务使用条款》（TERMS.md）](./TERMS.md) 约束。纯免费非商业开源客户端遵循 [`Open Client Policy`](./TERMS.md#open-client-policy) 规范即可免审批直接调用。

---

<a id="readme-en"></a>

# English

Sometimes you just want to download the Claude desktop app installer, but the official path is unreliable from mainland China: the update API (`api.anthropic.com`) and the Google Cloud Storage host that serves the installers (`downloads.claude.ai`) are frequently blocked or throttled there.

`claude-app-mirror` keeps the job deliberately narrow. It does not build, modify, or repackage Claude. It downloads the current official desktop installers, publishes them as GitHub Release assets when the upstream fingerprints change, and mirrors a copy to Regional download links for users behind a slow link.

## Mirrored assets

- macOS universal (Apple Silicon + Intel): `Claude-mac-universal.dmg`
- Windows x64: `Claude-win-x64.msix`
- Windows arm64: `Claude-win-arm64.msix`
- Linux x64: `Claude-linux-x64.deb`
- Linux arm64: `Claude-linux-arm64.deb`
- `SHA256SUMS.txt` for all assets in the release
- `release-manifest.json` with the upstream fingerprints (version, URL, content hash, size)

## Why MSIX, not the website `.exe`

The official Windows download button serves `ClaudeSetup.exe` (~7MB), which is not a self-contained installer but an **online bootstrapper**: at install time it re-downloads the real ~220MB MSIX from `downloads.claude.ai` (GCS), with the base URL baked into the signed binary and signature-checked, so it cannot be redirected to a mirror. Mirroring that stub is pointless for the slow-link use case. This project mirrors the **self-contained, offline-installable** `.msix` (Windows) and `.dmg` (macOS) instead.

## Linux

Anthropic's official Linux desktop app is in beta and ships as a `.deb` (x64 and arm64) for Ubuntu 22.04+ and Debian 12+. This project mirrors it too. See the official docs: [Claude Desktop on Linux (beta)](https://code.claude.com/docs/en/desktop-linux).

The Linux app does not update itself. Upgrades normally come from Anthropic's apt repository, which is also hosted on `downloads.claude.ai` and is often unreachable or throttled in mainland China, so this project does not proxy it. According to the official docs, installing the `.deb` also registers that apt repository. To avoid connection errors on `apt update`, create `/etc/default/claude-desktop` with the line `CLAUDE_DESKTOP_ADD_REPO="false"` before installing. When a new version ships, download the new `.deb` from this mirror and install it again.

## Version numbers

macOS, Windows and Linux currently come from the same release and share a lock-step version (for example `2.9939.4`). Release tags look like:

```text
claude-app-v2.9939.4
```

The version comes from the official update API's `currentRelease`, matching the version segment in the installer path.

## Usage

Open the [latest GitHub Release](https://github.com/Wangnov/claude-app-mirror/releases/latest) and download the asset for your platform:

- macOS: `Claude-mac-universal.dmg`
- Windows x64: `Claude-win-x64.msix`
- Windows arm64: `Claude-win-arm64.msix`
- Linux x64: `Claude-linux-x64.deb`
- Linux arm64: `Claude-linux-arm64.deb`

You can also use the mirror short links directly (latest-only; all `/latest/*` endpoints return HTTP `302` redirects, so pass `-L` and an explicit `-o` filename when using `curl`):

- macOS: [https://claudeapp.agentsmirror.com/latest/mac](https://claudeapp.agentsmirror.com/latest/mac)
- Windows x64: [https://claudeapp.agentsmirror.com/latest/win-x64](https://claudeapp.agentsmirror.com/latest/win-x64)
- Windows arm64: [https://claudeapp.agentsmirror.com/latest/win-arm64](https://claudeapp.agentsmirror.com/latest/win-arm64)
- Linux x64: [https://claudeapp.agentsmirror.com/latest/linux-x64](https://claudeapp.agentsmirror.com/latest/linux-x64)
- Linux arm64: [https://claudeapp.agentsmirror.com/latest/linux-arm64](https://claudeapp.agentsmirror.com/latest/linux-arm64)
- Checksums: [https://claudeapp.agentsmirror.com/latest/checksums](https://claudeapp.agentsmirror.com/latest/checksums)

```bash
curl -fL -o Claude-mac-universal.dmg https://claudeapp.agentsmirror.com/latest/mac
curl -fL -o SHA256SUMS.txt https://claudeapp.agentsmirror.com/latest/checksums
```

For older versions, use [GitHub Releases](https://github.com/Wangnov/claude-app-mirror/releases) and download assets from the matching tag.

### Install

- macOS: open the `.dmg` and drag Claude into Applications.
- Windows: double-click the `.msix` (App Installer), or run `Add-AppxPackage Claude-win-x64.msix`. The MSIX is signed; consumer Windows 10/11 allows it by default. Locked-down machines may need an admin to allow signed-app sideloading.
- Linux (Ubuntu 22.04+ / Debian 12+): run `sudo apt install ./Claude-linux-x64.deb` from the download directory; use `Claude-linux-arm64.deb` on arm64.

Download `SHA256SUMS.txt` as well if you want to verify file integrity.

## Community

This project links back to and recognizes the [LINUX DO](https://linux.do/) community. Feedback on download availability, installation results, checksums, and improvement ideas is welcome.

## Polling

A Cloudflare Cron Worker triggers the `Mirror Claude Desktop Installers` workflow every 15 minutes (the in-repo GitHub `schedule` runs every 6 hours as a fallback).

Each run starts with a lightweight probe:

- Resolve the 307 target of the five `api.anthropic.com/api/desktop/.../latest/redirect` endpoints (the target carries the version and a content hash)
- HEAD the resulting `downloads.claude.ai` artifacts for `Content-Length`, `ETag`, `Last-Modified`
- Compare against the latest release's `release-manifest.json`

The workflow reconciles the secondary mirror even when the upstream version is unchanged. For a new version it publishes the five installers, checksums and manifest to GitHub Releases, then syncs R2. The secondary mirror copies the files from R2 and commits the manifest last.

The short links redirect requests from mainland China to signed IHEP links. Other regions use Cloudflare R2. Installer links expire after 10 minutes and metadata links after 2 minutes. Reuse the short link after expiry. Before resuming, confirm that the manifest still lists the same version and file hash. Verify SHA-256 after the download finishes.

## Upstream sources

- Update/download entry points (stable, no auth): `https://api.anthropic.com/api/desktop/<platform>/<arch>/<format>/latest/redirect`
  - `darwin/universal/dmg`, `win32/x64/msix`, `win32/arm64/msix`, `linux/x64/deb`, `linux/arm64/deb`
- Actual artifact hosting: `https://downloads.claude.ai/releases/...` (Google Cloud Storage)

## Non-goals

- It does not modify Claude installer packages
- It does not repackage or bypass installer or authorization logic
- It does not mirror the website `ClaudeSetup.exe` online bootstrapper, nor Squirrel incremental packages (`.nupkg` / auto-update `.zip`)
- It does not proxy Anthropic's Linux apt repository; only the direct `.deb` installers are mirrored
- It is not a replacement for Anthropic's official distribution channels

## Terms of Service & License Scope

- Scripts and configuration files in this repository are licensed under the [MIT License](./LICENSE); mirrored Claude desktop installers belong to Anthropic PBC.
- Hosted endpoints (`claudeapp.agentsmirror.com` / `claudeapp-r2.agentsmirror.com`) and edge storage bandwidth are not covered by MIT and are governed by the [Mirror & Distribution Service Terms (TERMS.md)](./TERMS.md). Purely free, non-commercial open-source tools may integrate without prior approval under the [Open Client Policy](./TERMS.md#open-client-policy).
