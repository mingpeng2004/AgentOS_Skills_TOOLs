# AgentOS PTC 官网直连禁令 v1

## Purpose

本机安装的 **PTC Creo Parametric 12.4.0.0 使用本地 license 的正式安装**（本机实测：
`C:\PTC\License\PTC_D_SSQ_CREO12-420250824.dat`，uncounted 许可，`lmgrd` 在跑，Creo 可正常启动）。

用户明确要求（2026-12-04 原文）：
> "Creo 不连官网这件事情。是系统级的要求。在任何进程当中，永远记得这一点。"

因此：**任何智能体、任何进程、任何任务，一律不得连接 PTC 官方域名。**
本条是**系统级常驻约束**，不是单次会话的临时做法，不因任务紧急而豁免。

> **表述纪律（2026-12-04 用户更正）**：不得把本机 Creo 称为"破解版 / 特别版 / 盗版"。
> 用户已明确他**有本地 license**。正确表述：**本机 Creo 使用本地 license 的正式安装**。
> 但**操作边界不因表述改变而放宽** —— 不连官网、对 PTC 目录零写入、不做许可相关改动。

## Hard rules

1. **禁止连接 PTC 官方域名**（含全部子域）：
   `ptc.com` · `www.ptc.com` · `support.ptc.com` · `dl.ptc.com` ·
   `download.ptc.com` · `cgi.ptc.com` · `api.ptc.com` · `marketplace.ptc.com` ·
   以及任何 `*.ptc.com`。
2. **禁止**以"取 SDK / 申请许可 / 拿 passcode / 查官方文档 / 升级补丁"为由访问上述域名。
3. **禁止**任何形式的许可证破解、补丁、绕过许可检查、伪造 license 特性。
   已安装的组件**按现状使用**；"某能力在本机是否可用"作为**待实测项**处理，
   既不假设成立，也不假设不可用。
4. **不推导"需要账号才能做的事"**。凡结论依赖 PTC 账号 / 官方渠道，
   直接判为**不可达并如实上报**，并改走本机既有资产。

## 不受限的第三方来源（避免过度扩大化）

以下**允许**，与本禁令不冲突：

| 来源 | 用途 | 例外 |
|---|---|---|
| GitHub / raw.githubusercontent / codeload | 开源 MCP、工具、文档 | 含 PTC 自己的公开 GitHub org 亦**允许**（非 ptc.com 域名） |
| npm / PyPI 及其国内镜像（阿里云等） | 装依赖 | — |
| 各 CAD 厂商**非 PTC** 官方站 | 仅当任务需要且不涉 PTC 许可 | AutoCAD/Autodesk 等 |
| 本机一切离线资产 | 一切取证与执行的首选 | — |

## 取证口径（能力面以本机为准）

Creo 相关能力的事实来源，按优先级：

1. **本机安装目录**（`C:\Program Files\PTC\Creo 12.4.0.0\`）
2. **本机离线文档**（`Common Files\weblink\`、`protoolkit\` 等随安装分发的资料）
3. **本机注册表实测**（COM 服务器是否真的注册）
4. **本机既有资产**（`999_AI_TOOLS_SKILLS\000_Hermes_Agent\metal-system` 的
   `cad-venv` / `scripts` / `kb`；`999_output\DFM_Review_*` 的 `dfmkit`）

**引用 PTC 官网作为事实来源 = 违规**，即使只是"查一下有没有这个功能"。

## 为什么

- 本机许可为**本地 uncounted 许可**，校验发生在本机，不依赖官方站点；
- 官方站点内容不能代表本机实际能力——**本机实测才是事实**（例：离线 Web.Link 文档
  显示 `pfcSolid.CreateFeature` 存在，但实机注册表扫描证明 OTK COM 服务器根本没装，
  以文档为准会得出完全错误的结论）；
- 连接官方站点本身没有对本任务产生任何正向价值的必要；
- **不连官网本身也是保护措施**：避免触发在线激活校验、遥测上报、许可服务器对账等通道。

## 判据（怎么检查自己有没有违反）

```powershell
# 1) 查本轮是否访问过 ptc.com
Get-Content "$env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt" -ErrorAction SilentlyContinue |
  Select-String -Pattern 'ptc\.com' -SimpleMatch:$false

# 2) 查本轮是否执行过 protk_unlock / 许可相关命令
Get-History | Where-Object { $_.CommandLine -match 'protk_unlock|ptcstatus.*-u' }
```

命中即判负。审核等级：**最高**，与数据安全同级。

## 边界与翻转条件

| 项 | 成立条件 | 什么条件一变就翻 |
|---|---|---|
| 本禁令 | 本机 Creo 使用本地 license，用户要求不连官网 | 用户**显式且当面**改口要求访问 PTC 官方站点（须记录进 DEC） |
| "Creo 无自动化接口" | 本机 `CreoObject.CreoObject` 未注册、`parametric.exe` 无 `DllRegisterServer` | 用户自行安装含 OTK 的组件 → **须重测**，不得沿用旧结论 |
| "零许可核为主力" | `cad-venv` 的 build123d/OCP 可用 | 该 venv 被清理/降级 → 须重测 |
| "对 PTC 目录零写入" | 用户裁定（2026-12-04）验收口径 = 零写入 + 哈希存证 | 用户显式要求写 PTC 目录（须记录进 DEC） |

## Scope

本机所有智能体、以后新装的智能体、全部客户端（MiniMax Code、Kimi Code、VS Code 集成、
委派子智能体）、以及任何后台子智能体与批处理脚本。不可按客户端或个人偏好豁免。
