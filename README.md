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
| `provider/dsh-cua-remote/` | 远程适配 provider（`lib/index.js`、`package.json`、`cordis.patch.yml`） |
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
