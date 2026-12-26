<div align="center">

<img src="assets/deepcode-bridge.png" width="100%" alt="DeepCode Bridge 连接代码编辑器与 AI 对话客户端">

# Deep Code

**把编辑器里打开的项目，连接到你常用的 AI 客户端。**

[![Desktop 0.8.3 r7 Fix 1](https://img.shields.io/badge/Desktop-0.8.3_r7_Fix_1-2563EB?style=flat-square)][release]
![Windows x64](https://img.shields.io/badge/Windows-x64-334155?style=flat-square)
![MCP Streamable HTTP](https://img.shields.io/badge/MCP-Streamable_HTTP-087F73?style=flat-square)

[**下载 Windows x64 修正版**][setup] · [版本说明][release] · [SHA-256 校验文件][checksum] · [反馈问题][issues]

</div>

Deep Code 将代码编辑器、聊天和 **Bridge** 放在同一个桌面应用里。你可以在编辑器中打开项目，让支持 MCP（模型上下文协议）的客户端直接查找文件、读取代码、查看诊断或应用补丁，减少在聊天窗口和编辑器之间反复复制代码的操作。

> [!IMPORTANT]
> **安装后仍提示“安装似乎损坏”？** 请[下载 0.8.3 r7 Fix 1][setup]。原版 r7 的三个界面脚本与打包时的校验清单不一致，重复安装旧包无法解决。修正版保留了全部完整性检查，并将 Windows 显示名称统一为 **Deep Code**。
>
> 已安装 r7 的用户请保存工作、完全退出，再选择原来包含 `DeepCode.exe` 的目录覆盖安装。无需卸载、清缓存或删除用户设置。**此次修复需要手动下载**，详见[升级说明](#更新)。

**Bridge 无需登录、订阅或激活。** 桌面版已内置 Bridge，无需另装 MCP 服务。第三方模型和隧道服务仍遵循各自的账号、密钥与计费规则。

[快速开始](#快速开始) · [使用示例](#使用示例) · [工具清单](#工具清单) · [配置参数](#配置参数) · [验证结果](#验证结果) · [更新](#更新) · [参与贡献](#参与贡献)

## 快速开始

| 你想做什么 | 选择 |
| --- | --- |
| 使用编辑器、聊天和完整的 Bridge 工作区工具 | [Deep Code 0.8.3 r7 Fix 1 · Windows x64][setup] |
| 只需要本地文件工具，客户端使用标准输入输出（stdio） | [独立本地 MCP 1.0.0][standalone]，不含桌面编辑器 |

**连接方式二选一**：客户端与 Deep Code 在同一台电脑上时，选择上方的本机路径；跨设备时，选择下方的隧道路径。

```mermaid
flowchart LR
    A["本机 MCP 客户端"] -->|"127.0.0.1"| B["DeepCode Bridge"]
    C["远程 MCP 客户端"] -->|"公网地址"| D["Cloudflare 或 ngrok"]
    D --> B
    B --> E["当前工作区"]
    style B fill:#0f766e,color:#fff,stroke:#14b8a6
```

### 第一次连接：只在本机使用

1. 下载并运行 [`Deep-Code-0.8.3-r7-fix1-win-x64-Setup.exe`][setup]，首次安装请选择空目录。安装完成后，从开始菜单打开 **Deep Code**。
2. 打开你信任的项目文件夹。首次试用时，可以新建一个只含 `README.md` 的测试目录。
3. 在聊天面板打开 **Bridge**，勾选 **仅本机连接**，再点击 **启动 Bridge**。此模式只监听 `127.0.0.1`，不需要公网隧道。
4. 在同一台电脑的 MCP 客户端中新建连接，传输方式选择 **Streamable HTTP**，将 Bridge 显示的完整地址粘贴到 URL 栏。
5. 刷新客户端的工具列表，确认能看到 `list_directory` 和 `read_files`，然后尝试下面的只读示例。

### 打开文件夹后 Bridge 报 429 怎么办？

日志先出现 `local health verified`，随后出现 `quick tunnel provisioning failed with status 429`，说明当时本机检查通过，但 Cloudflare 限制了临时公网地址的申请。无需删除项目或重新安装。

1. **本机使用**：打开自己的项目，停止 Bridge，勾选「仅本机连接」，再点「启动 Bridge」。r7 新安装默认勾选，升级会保留原有选择。
2. **检查连接**：状态应为运行中，地址以 `http://127.0.0.1:` 开头。将完整地址更新到同一台电脑上的 MCP 客户端，尝试列出目录。
3. **远程使用**：本机地址不能跨设备使用。不要反复点击重试。等限流解除后取消勾选并重启 Bridge，或配置自己的固定隧道。
4. **仍然失败**：在「视图 → 输出」选择 DeepCode，查看最新的第一条错误。若本地检查也未通过，请先核对已打开文件夹、工作区信任状态和端口占用。

### 如何恢复白色界面？

r7 默认使用 DeepCode Seabreeze 浅色主题。若旧版已指定深色，按 Ctrl+K，松开后按 Ctrl+T，选择 **Light 2026**。如重启后又变黑，打开设置，关闭 `window.autoDetectColorScheme`，检查项目的 `workbench.colorTheme` 是否覆盖用户设置。

> Bridge 能修改文件、运行终端命令，请勿公开完整连接地址，也不要把它贴到 Issue 或截图里。

### 从其他设备连接

先停止 Bridge，取消勾选「仅本机连接」，在 **连接设置** 中选择隧道，再重新启动。远程客户端需要使用新的公网地址，不能使用本机回环地址。

| 隧道 | 适用场景 | 注意事项 |
| --- | --- | --- |
| Cloudflare Quick Tunnel | 临时连接 | 不需要账号或域名；重启后地址可能变化 |
| Cloudflare Named Tunnel | 使用固定域名 | 需要配置域名、隧道令牌和本地端口 |
| ngrok | 已有 ngrok 开发域名 | 需要配置 ngrok 客户端、账号凭据和域名 |

## 使用示例

以下是发给已连接客户端的提示词，不是需要在终端执行的命令。

**先读项目，不做修改**

> 列出当前工作区根目录，读取 README.md，概括项目用途和启动步骤。找不到的信息请标注「未说明」。不要写文件或执行命令。

**让客户端做一次可核对的修改**

> 在测试目录中新建 bridge-check.txt，内容为 hello DeepCode。写入后重新读取文件，返回相对路径和实际内容。若文件已存在，请停止，不要覆盖。

第二个示例对应的调用顺序是：`list_directory` 检查文件是否存在 → `apply_patch` 新建文件 → `read_files` 读回验证。你也可以在编辑器中直接打开该文件核对。

## 工具清单

r7 桌面版在本地测试工作区中返回了 **17 个工具**。下表按用途分组，实际可见列表以当前工作区和客户端为准。

| 用途 | 工具 |
| --- | --- |
| 浏览与检索 | `list_directory`、`find_files`、`search_files` |
| 读写文件 | `read_files`、`read_image`、`apply_patch` |
| 管理终端任务 | `run_command`、`get_command_output`、`send_command_input`、`cancel_command` |
| 查看诊断与语言服务 | `get_diagnostics`、`lsp` |
| 跟踪任务与进度 | `set_todos`、`update_plan`、`report_progress` |
| 技能与 MCP 配置 | `list_skills`、`configure_mcp` |

## 配置参数

在设置中搜索下表中的完整配置名，或将需要的字段合并到**用户设置** `settings.json`。下面的示例适用于仅在本机使用、手动启动 Bridge 的场景：

```json
{
  "deepcode.bridge.localOnly": true,
  "deepcode.bridge.workspaceScope": "workspace",
  "deepcode.bridge.persistentMode": false,
  "deepcode.updates.autoCheck": true
}
```

| 配置项 | r7 默认值 | 说明 |
| --- | --- | --- |
| `deepcode.bridge.localOnly` | `true` | 设为 `true` 后仅监听本机；停止并重新启动 Bridge 后生效 |
| `deepcode.bridge.workspaceScope` | `"workspace"` | 文件工具默认面向工作区；`"device"` 扩大文件访问范围 |
| `deepcode.bridge.persistentMode` | `false` | 是否随 Deep Code 启动 Bridge |
| `deepcode.bridge.tunnelProvider` | `"cloudflare"` | 公网模式可选 `cloudflare`、`cloudflare-named`、`ngrok` |
| `deepcode.bridge.cloudflareNamedLocalPort` | `48271` | Named Tunnel 本地端口，范围 1024–65535 |
| `deepcode.bridge.startupTimeoutMs` | `20000` | 启动超时，范围 5000–120000 毫秒 |
| `deepcode.bridge.toolConcurrency` | `16` | 工具并发数，范围 1–64 |
| `deepcode.bridge.skillsEnabled` | `true` | 是否启用 Bridge 技能 |
| `deepcode.updates.autoCheck` | `true` | 是否自动检查桌面稳定版更新 |

## 验证结果

**r7 Fix 1 · Windows x64**：修复前，用空白用户目录启动原版 r7 也能复现告警。修复后，两份清单各通过 10/10 项校验；隔离安装后连续两次冷启动、覆盖安装后从桌面快捷方式启动，均未出现该告警。覆盖安装前后 `settings.json` 内容一致。

以下是 **原版 r7** 在隔离工作区的功能测试记录，不代表 Fix 1 重新测试了全部 Bridge 功能。

| 检查项 | 实测结果 |
| --- | --- |
| 全新安装 r7 | 安装程序退出码为 `0`，安装后的桌面端成功加载更新命令 |
| Bridge 生命周期 | 启动、停止、再次启动通过 |
| MCP 握手与工具发现 | `initialize`、`tools/list` 均返回 HTTP 200，列出 17 个工具 |
| 文件操作 | 列目录、读取、写入补丁、再次读取并核对内容通过 |
| 更新包校验 | 本地完整包测试通过；篡改签名、截断文件被拒绝，取消后未残留部分下载文件 |

工具发现不代表逐项功能测试。上述结果不涵盖全部 17 个工具、所有公网隧道或第三方模型。

<details>
<summary>核对 r7 Fix 1 安装包的 SHA-256</summary>

在安装包所在目录打开 PowerShell：

```powershell
(Get-FileHash -Algorithm SHA256 -LiteralPath '.\Deep-Code-0.8.3-r7-fix1-win-x64-Setup.exe').Hash
```

预期结果（不区分大小写）：

```text
1f31bb07043a710a07bb228ad67e38bdbabad38e845a940fa30b233ec6bf3ef1
```

此摘要仅适用于 [r7 Fix 1][release]，也可下载[校验文件][checksum]。本包未作 Windows 代码签名。如果摘要不匹配，请勿运行，重新从本页下载。

</details>

## 更新

**从 r7 升级到 Fix 1**：Windows 版本号仍为 `0.8.3.7`，旧客户端的「检查更新」不会识别 Fix 1 后缀。请[手动下载安装包][setup]并核对上方摘要。重新打开 **Deep Code** 后，若仍看到告警，先检查快捷方式是否指向本次安装目录，再查看本次启动的 `renderer.log`。不要关闭完整性检查。独立本地 MCP 无需更新。

其他采用标准版本号的桌面稳定版可按 <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>，搜索 **DeepCode Desktop: 检查更新**。默认每天自动检查一次，独立 MCP 和预发布版本不会作为桌面稳定版更新推送。

- **发现新版本**：查看版本号、更新说明和包大小，选择下载、稍后提醒或跳过此版本。
- **下载与校验**：带更新签名的版本支持应用内下载、查看进度和取消。客户端验证 Ed25519 发布签名和安装包 SHA-256；没有更新签名时可前往 GitHub 发布页。
- **安装**：校验通过后点击 **定位安装包**，保存工作并退出 Deep Code，运行安装程序后重新打开应用。r7 不会静默安装或强制重启。

## 仓库结构

这是**发行仓库**。安装包位于 [GitHub Releases][releases]，不在 Git 目录中。请下载以 `Setup.exe` 结尾的桌面安装包，而不是 GitHub 自动生成的源代码归档。

```text
DeepCode/
├── README.md           使用指南与发布说明
└── assets/
    ├── deepcode-bridge.png    项目横幅
    └── alipay.jpg             自愿赞助二维码
```

## 参与贡献

- **报告问题**：在 [Issues][issues] 提供桌面版本、Windows 版本、连接模式、复现步骤、预期与实际结果。上传日志前请移除连接地址、令牌和私人路径。
- **改进文档**：欢迎通过 [Pull Request][pulls] 修正文档或补充经过验证的客户端配置示例。请注明客户端名称和版本。
- **提出功能建议**：描述具体任务、当前操作步骤和遇到的限制，方便复现使用场景。

## 许可证

本仓库未提供独立的项目许可证，也未公开桌面端工程源码。安装包内的 `resources/app/LICENSE.txt` 包含 Microsoft 的 MIT 许可声明，第三方组件声明见 `resources/app/ThirdPartyNotices.txt`。这些声明不代表 DeepCode 整体以 MIT 许可证发布。

## 自愿赞助

如果 Deep Code 为你节省了时间，欢迎通过支付宝支持开发。赞助不解锁功能，也不影响 Bridge 的使用。

<details>
<summary>查看支付宝赞助二维码</summary>

<img src="assets/alipay.jpg" alt="支付宝自愿赞助二维码" width="280">

</details>

[setup]: https://github.com/Neo3328/DeepCode/releases/download/desktop-v0.8.3-r7-fix1/Deep-Code-0.8.3-r7-fix1-win-x64-Setup.exe
[checksum]: https://github.com/Neo3328/DeepCode/releases/download/desktop-v0.8.3-r7-fix1/Deep-Code-0.8.3-r7-fix1-win-x64-Setup.exe.sha256
[release]: https://github.com/Neo3328/DeepCode/releases/tag/desktop-v0.8.3-r7-fix1
[releases]: https://github.com/Neo3328/DeepCode/releases
[standalone]: https://github.com/Neo3328/DeepCode/releases/tag/local-mcp-v1.0.0
[issues]: https://github.com/Neo3328/DeepCode/issues
[pulls]: https://github.com/Neo3328/DeepCode/pulls
