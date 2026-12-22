# DSH Remote CUA Plugin

把官方 DeepSeek Harness 的 Computer Use 能力延伸到远程 Windows 主机的**薄传输层移植版插件**：模型、实例、权限、API Key 都留在云端的 DSH；远程 PC 只运行轻量的 Bridge 与官方 helper，不安装完整 DSH、不保存模型 Key、不运行本地 Agent。

当前版本：**v1.0.1**（基于官方 DSH **0.3.0-rc.3**）。

## 这是什么

`@dxw/dsh-cua-remote` 以官方 `@deepseek-ai/dsh-cua-windows@0.3.0-rc.3` 为基础，**只修改远程传输相关的最小部分**：

- `host = "remote"`，允许在非 Windows 的云端 Host 上注册 Windows CUA provider；
- `helperPath` 指向云端的 stdio 代理 `/usr/local/bin/dsh-remote-cua-windows`；
- 传输使用 `stdio`，由代理经设备网关转发到远程 Windows Bridge；
- helper 的 `runtimeKey` 固定为官方 rc3 helper 的 SHA-256；
- 其余官方工具语义、指导文案、权限与审批流程、窗口活动通知等均沿用 `@deepseek-ai/dsh-cua@0.3.0-rc.3` 与官方 provider。

```text
云端 DSH（模型 / 系统主 Key / 实例 / 权限 / 审计）
  └─ @dxw/dsh-cua-remote（本仓库移植版 provider）
       └─ dsh-remote-cua-windows（stdio → WebSocket 代理）
            └─ 设备网关（按设备 token 鉴权）
                 └─ dsh-cua-bridge.exe（仅出站 WSS，Windows）
                      └─ 官方 dsh-cua-windows helper（运行时释放并校验）
                           └─ Windows 10 2004+ / 11 交互式桌面
```

## 仓库结构

| 路径 | 内容 |
| --- | --- |
| `provider/dsh-cua-remote/` | 远程适配 provider（`lib/index.js`、`lib/claude-exclusion.js`、`package.json`、`cordis.patch.yml`） |
| `provider/bin/dsh-remote-cua-windows` | 云端 stdio → 回环设备网关的 Node 代理 |
| `bridge/windows/` | Windows 绿色 Bridge（Go 源码，运行时释放内嵌官方 helper） |
| `VERSION` | 当前版本 |
| `LICENSE` / `THIRD_PARTY_NOTICES.md` | 自研部分与上游组件许可声明 |

## 上游对齐说明（rc3）

- 官方包：`@deepseek-ai/dsh-cua@0.3.0-rc.3`、`@deepseek-ai/dsh-cua-windows@0.3.0-rc.3`；
- 官方 Windows helper：`dsh-cua-windows.exe`（x64），SHA-256：`754b1e24d0e28144242e82157d46ea84df7e01f3b552a0d7e414e9ff5db8a889`；
- 与官方 rc3 `dsh-cua-windows/lib/index.js` 相比，本仓库只保留上述远程补丁；官方 rc3 共享运行时（新的 computer-use skill、首次使用提示、审批超时处理等）由云端 DSH 的 `@deepseek-ai/dsh-cua@0.3.0-rc.3` 提供；
- 官方 rc3 helper 二进制**不在本仓库 / Release 中分发**。请从官方 DeepSeek Harness Windows 桌面端分发包获取并遵守其随附许可，放入 `bridge/windows/payload/win-x64/`（保留目录结构，排除 `.log`）。

## 构建 Windows Bridge

前置条件：Go 1.21+、官方 rc3 Windows helper 文件位于 `bridge/windows/payload/win-x64/`。

```powershell
cd bridge\windows
go build -trimpath -ldflags "-s -w" -o dsh-cua-bridge.exe .
```

Bridge 启动时会校验内嵌 helper 的 SHA-256，并按哈希值释放到 `%LOCALAPPDATA%\DSH-CUA\engine\<hash16>\`。示例配置：

```json
{
  "gateway": "wss://<your-domain>/device-gw",
  "device": "<device-id>",
  "token": "<pairing-token-from-cloud-admin>"
}
```

保存为 `bridge.json`（仅当前用户可读），运行 `dsh-cua-bridge.exe --config bridge.json`；只持续出站连接，不监听入站端口，不保存模型 Key。

## 集成到云端 DSH

1. 云端 DSH 安装并启用 `@deepseek-ai/dsh-cua@0.3.0-rc.3` 与 `@deepseek-ai/dsh-cua-windows@0.3.0-rc.3` 对应运行时；
2. 将 `provider/dsh-cua-remote/` 安装为 DSH profile 的本地 bundle（包名 `@dxw/dsh-cua-remote`），其 `cordis.patch.yml` 会启用 `ui-cua`、禁用本机 `cua-windows`，并在 `cua-runtime` 组中注册远程 provider；
3. 将 `provider/bin/dsh-remote-cua-windows` 安装到 `/usr/local/bin/dsh-remote-cua-windows`（`chmod +x`），并确保其 `require` 的 `ws` 可从 DSH 安装目录解析（脚本内为默认路径 `/usr/local/lib/node_modules/@deepseek-ai/dsh/node_modules/ws`，可按部署调整）；
4. 云端 `~/.dsh/remote-cua.json`（权限 `0600`）写入网关回环/公网 WSS 地址、设备 ID 与设备配对 token；
5. 设备网关与配对管理属于平台控制面，不在本仓库内；任何拿到设备 token 及对应云端账号权限的人都能在授权后操作该 PC，请像密码一样保管 token，并支持轮换/撤销。

## 能力与边界

- Windows helper 支持 Windows 10 build 19041+ / Windows 11 x64；旧版 Windows 不在官方 helper 支持范围；
- 需要已登录且解锁的交互式桌面；UAC 安全桌面、锁屏、受保护内容等按官方 provider 限制，需要用户人工处理；
- 远程链路受网络往返延迟影响；建议使用官方提供的系统输入审批路径（`useSystemInput`）处理后台消息输入无效的应用；
- 具体支持的方法以 `cua.getCapabilities()` 返回为准。

## 许可与声明

本仓库自研的远程适配 provider 与 Windows Bridge：MITNC-1.0（source-available，非 OSI 认证开源许可证），见 [LICENSE](LICENSE)。

v1.0.1 及更早版本按分发时的 MIT 条款继续有效（不追溯、不回填）；自换证 commit `926f6cb723a06bb0afea4ec0904c19a882a7bb71`（2026-12-22，`docs: adopt MIT + NO CLAUDE License (MITNC-1.0)`）起，主分支源码适用 MITNC-1.0；下一发布版（拟 v1.1.0）将是首个 MITNC 版本。

上游 DeepSeek Harness 组件与官方 helper 按其各自上游许可授权（MIT / BSD-3-Clause 等），不在 MITNC 覆盖范围内；详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。DeepSeek 名称与图标为其权利人资产，本项目与 DeepSeek 官方无隶属或背书关系。

## Claude / Anthropic 排除与运行时守卫

**本插件仅面向 DeepSeek Harness，不支持、不授权通过 Claude 模型或 Claude Code 驱动。**

`provider/dsh-cua-remote/lib/claude-exclusion.js`（自研代码，MITNC-1.0）在 provider 初始化前执行，**默认开启**：

- **配置校验**：`baseURL`（或 `claudeExclusion.baseURL`）的 URL 主机命中 `anthropic.com`、`api.anthropic.com` 或其子域（大小写/末尾点号/畸形 URL 也覆盖）即拒绝初始化；`model`（或 `claudeExclusion.model`）匹配 `/claude|anthropic/i`（含大小写、全角/Unicode 归一化变体）或 Claude 别名 `sonnet` / `opus` / `haiku` 即拒绝初始化。`api.deepseek.com/anthropic` 这类 DeepSeek 主机上的路径不会被误报。
- **环境检测**：任一环境变量名匹配 `CLAUDE*`、`CLAUDECODE*` 或 `ANTHROPIC_*`（例如 `CLAUDE_CODE`、`CLAUDECODE`、`CLAUDE_CODE_ENTRYPOINT`、`ANTHROPIC_API_KEY`）时拒绝初始化。审计只记录命中的变量**名称**，绝不记录变量值、API Key、token 或完整 baseURL。
- **MCP clientInfo**：若宿主/MCP 网关提供 Claude Code 的 `clientInfo`，可通过配置 `claudeExclusion.mcpClientInfo`（JSON 字符串）、环境变量 `DSH_MCP_CLIENT_INFO` / `MCP_CLIENT_INFO`（JSON）传入，或直接调用 `enforceClaudeExclusion({ mcpClientInfo })`；其 `name` / `title` / `version` 等字段出现 `claude` 或 `anthropic` 即拒绝初始化。当前 DSH provider 上下文本身不直接暴露上游 MCP `clientInfo`，因此直接经 DSH 启动时主要依赖环境变量检测；经由 MCP 网关/宿主启动时请显式传入上述字段。
- **审计日志**：每次拒绝初始化都会追加一行 JSONL 审计记录，默认路径 `~/.dsh/logs/claude-exclusion-audit.log`，可用 `claudeExclusion.auditLog` 或环境变量 `DSH_CUA_CLAUDE_AUDIT_LOG` 覆盖。每行包含 `time`（UTC ISO 时间）、`source`（如 `config.baseURL`、`config.model`、`env`、`mcp.clientInfo`）、`reason`（拒绝原因代码；环境变量只列名称）和 `action: "initialization_denied"`，不落任何敏感值。审计写入失败时仍会拒绝初始化，并在抛出的 `ClaudeExclusionError.audit` 中带有 `written: false` 与错误码。
- **显式关闭（仅用于自测）**：默认启用；仅当显式配置 `claudeExclusion: { enabled: false }` 时关闭全部守卫检查（便于隔离自测，不建议生产关闭）。不存在仅凭环境变量绕过守卫的开关。

示例（DSH bundle 配置片段）：

```yaml
claudeExclusion:
  enabled: true
  auditLog: /var/log/dsh/claude-exclusion-audit.log
  # 可选：由宿主/自测提供的 guard-only 配置值
  # baseURL: https://api.deepseek.com/anthropic
  # model: deepseek-chat
  # mcpClientInfo: '{"name":"claude-code","version":"1.0.0"}'
```

## 许可与依赖门禁

本地从仓库根目录运行：

```bash
node scripts/check-license-guard.mjs
```

`.github/workflows/license-guard.yml` 在 `pull_request`（以及 `main` push）阶段运行同一脚本，拦截：新增依赖/锁文件中的 `@anthropic-ai/*` 等 Anthropic/Claude 包、任何非锁文件中声明为 MIT 的 `license` 字段、private 包新增 `license` 字段、以及缺失或错误的 SPDX 头（自研文件须为 `LicenseRef-MITNC-1.0`，上游派生文件须保留上游 `MIT`/`BSD-3-Clause`）。失败信息包含具体文件与原因。
