# DC-01 / DC-01B 验收检验报告

> 验收日期：2026-12-15（Asia/Shanghai）\
> 源码版本：`core/version.py` = `2.4.0`\
> 原始基线：`e79c8de98a03f0428e5148f76bc6435cf39763c3`，tag `dc01-baseline-2.4.0`\
> DC-01B 代码验证提交：`ebd5003a91996cf2a75814597c23806df0e88543`（Git tree `63e3e882ab47ee7618242f624c07bbeb77d658c0`）\
> 本报告只把已有命令输出、JUnit、构建日志、哈希与回读结果记为通过；干净机安装、人工签署和真实线上业务仍单独列为未验证。

## 1. 验收结论

| 范围 | 结论 | 说明 |
| --- | --- | --- |
| DC-01 源码基线与审计文档 | **通过** | 基线 tag 完整保留原始 1181 个源码文件与 9 个审计文件；DC-01B 的 43 个已跟踪文件修改均在后续独立提交中，可审计、可回退 |
| DeepCode MCP / 公网隧道 | **通过，保留历史波动记录** | 启动阶段曾为 4/5（1 次瞬时 502），随后两组独立探针分别 10/10、10/10；MCP `initialize` 与 `tools/list` 返回 35 个工具 |
| DC-01B 基线固化 | **通过（自动化验收门）** | 六组 DC-01B 门全部有最终证据；全量 Python `4138 passed / 176 skipped / 0 failed / 0 errors`；Desktop 构建链与 NSIS 重构建通过 |
| 干净机器安装与人工验收 | **未验证** | 未安装新 NSIS 到干净机器，未进行真实账号、模型、支付、GUI 与更新端到端验收；项目负责人人工签署待确认 |

**总判定：** DC-01 与 DC-01B 的自动化基线验收通过。`D:\DeepCode` 安装目录保持未改动；本次新构建产物位于隔离目录，不能替代干净机安装验收。

## 2. DC-01B 修复与闭环

| 提交 | 内容 |
| --- | --- |
| `afd3f8d` | Anthropic `X-Api-Key` 与密钥轮换兼容；Workflow 文本字节边界后统一换行；Windows Goal 检查定位 Git `sh.exe`；WebSocket 崩溃测试改用 `spawn` 真实解释器 PID；Windows 绝对配置路径与 cwd 缺失回退；`pytest-asyncio` loop scope；symlink 能力探测夹具 |
| `f747bfe` | Windows TUI 路径显示/补全与 Ctrl-C 草稿保护；Windows 验证命令固定 venv `python.exe`；含反斜杠命令退出 native fast path；Windows 管道关闭不强等阻塞读；NTFS ACL 断言；端口/管道/进程 ID/测试隔离适配 |
| `ebd5003` | Ctrl-C 回退兼容无 `default_buffer` 的提示桩；Windows `spawn` 服务启动预算由 15 秒调整为 30 秒、总预算 60 秒，保留进程存活与幂等性断言 |

首次绑定 `f747bfe` 的全量执行专门保留了失败证据：`4136 passed / 176 skipped / 2 failed`。两项失败分别为测试桩缺少 `default_buffer` 与服务冷启动超过 15 秒。该次运行的初版 `summary.json` 未纳入失败的 `batch-10`（因此显示 `missing_count=258`）；上述总数按 20 份 `batch-*/run.log` 汇总，其中 `batch-10/run.log` 明确为 `2 failed / 252 passed / 4 skipped`。上述最小修复提交为 `ebd5003` 后重新执行全量，结果如下；没有通过删除安全断言或放宽幂等性检查消除失败。

## 3. 最终实测结果

### 3.1 实时检查

| ID | 检验项 | 方法 | 最终结果 | 结论 |
| --- | --- | --- | --- | --- |
| ACC-01 | 原始源码完整性 | 原始 ZIP 与基线 tag 内 1181 文件逐文件 SHA-256 | `changed=0`、`missing=0`；DC-01B 仅后续提交修改 43 个已跟踪文件 | PASS |
| ACC-02 | 审计文档 | 检查 `docs/aos-2.0/` 9 个审计/验收文件 | 6 份审计文档 + 任务卡 + 报告 + 矩阵齐全 | PASS |
| ACC-03 | Git 工作区 | 检查 commit、tag 与验证前后 status | 基线 tag、3 个 DC-01B 提交存在；最终代码测试前后 `git status --porcelain` 均为空 | PASS |
| ACC-04 | Bridge 配置 | 解析 settings/config，读取公开域名与端口 | 配置一致，`mcp.neooxy.ccwu.cc`、端口 `62479` 匹配 | PASS |
| ACC-05 | 隧道令牌持久化 | 扩展 SecretStorage 解密回读 | `secret_roundtrip=True`；不在证据中保存令牌明文 | PASS（继承同一会话早先实测） |
| ACC-06 | 安装版未被改动 | 对比当前扩展与恢复前备份 SHA-256 | 两侧均为 `C543778B80B766C25A1B6D09236777317280901748BDFB0CC98AB1A3F63D4424`；本轮未写 `D:\DeepCode` | PASS |
| ACC-07 | 本地 Bridge 健康 | 连续请求本地 `/healthz/<routeToken>` | 5/5 HTTP 200；`deepcode-bridge` 标记为真 | PASS（启动后实测） |
| ACC-08 | 冷启动恢复 | 重启安装版并观察监听/扩展日志 | 6 秒内恢复 `62479`，Named Tunnel 启动 | PASS |
| ACC-09 | 公网健康稳定性 | 经 Clash 连续 10 次健康探针；另保留启动时 4/5 记录 | 最终两轮均 **10/10 HTTP 200**（17:19、20:02）；历史上曾出现 1 次瞬时 502 | PASS（保留历史波动） |
| ACC-10 | 公网 MCP 协议 | `initialize`、`notifications/initialized`、`tools/list` | `serverInfo.name=deepcode-bridge`、版本 `0.8.2`；35 个工具（基础 17 + Computer Use 18） | PASS（首次超时后重试成功） |
| ACC-11 | Python Provider/协议矩阵 | Anthropic 0.116.0 与 2.21.0 两组 provider/version/schema 测试 | 两组各 **53 passed**；密钥头、轮换、错误投影均通过 | PASS |
| ACC-12 | Desktop 质量门 | 最终隔离源码执行 version/tauri/protocol/typecheck/lint/Vitest/Vite/sidecar/fmt/test/clippy/NSIS | 14 个命令全部 exit 0；Vitest **63 files / 448 tests**；Rust **5 passed** | PASS |
| ACC-13 | 新安装包完整性 | 重新计算最终 NSIS 与 sidecar 哈希 | 安装包 `29,767,740 bytes`，SHA-256 `b008acc4fbe7592e0652e53aa3011e08796cb8ea9a617c73da2d1f7ef61d7b8f`；sidecar 与 release 资源哈希一致 | PASS |
| ACC-14 | 全量 Python 回归 | 最终提交上顺序执行 20 个隔离批次，汇总 JUnit 与逐节点状态 | **4314 tests：4138 passed、176 skipped、0 failed、0 errors**；20/20 批次完成，0 缺失节点 | PASS |
| ACC-15 | 干净机安装与真实运行 | 检查实际执行记录 | 未在干净机器运行新安装器；真实账号、支付、更新、GUI E2E 未验证 | NOT VERIFIED |

### 3.2 DC-01B 六组验收门

| ID | 验收目标 | 最终状态 | 证据 |
| --- | --- | --- | --- |
| DC-01B-01 | Git 与基线固化 | **PASS** | `e79c8de` tag `dc01-baseline-2.4.0`；`afd3f8d`、`f747bfe`、`ebd5003`；1190 个已跟踪文件；验证树 `63e3e88` |
| DC-01B-02 | Anthropic 兼容 | **PASS** | 双 SDK 各 53 passed；全量锁定环境 `anthropic 0.116.0` 含密钥轮换与无 `Authorization` 断言 |
| DC-01B-03 | Windows 换行 | **PASS** | 预览先按原始字节截断再归一化；源文件字节未被改写；workflow 回归在全量中通过 |
| DC-01B-04 | WebSocket PID | **PASS** | `spawn` 子进程 PID 与服务记录一致；None/pending/accepted 三崩溃场景全过，保留“副作用只执行一次”断言 |
| DC-01B-05 | Windows shell/sandbox/symlink | **PASS（边界已记录）** | Goal 命令与验证解释器路径修复；无 symlink 权限明确 skip；Windows terminal 明确断言 `NOT_SUPPORTED` + ConPTY；不宣称 Windows 已有用户态写围栏 |
| DC-01B-06 | 全量回归与交付构建 | **PASS（自动化）** | 4314 节点 JUnit/JSON 完整；14 项 Desktop/构建命令退出码 0；新产物哈希已归档；人工签署与干净机安装仍不包含 |

### 3.3 最终全量 Python 环境与覆盖

- 解释器：`dc01b-venv`，Python `3.12.13`、pytest `9.1.1`、pytest-asyncio `1.4.0`、Anthropic `0.116.0`；`pip check` 为 `No broken requirements found.`
- 运行时间：2026-12-15 18:57:04–19:50:29 +08:00，总计约 3204.8 秒；每项只计入一次最终状态。
- JUnit 合计：`tests=4314, failures=0, errors=0, skipped=176`；节点清单与逐节点日志一致，无缺失、无额外节点。
- 176 个跳过均有显式原因：83 个为 `WinError 1314` 无法创建符号链接，另有 6 个为其他符号链接平台边界；其余为 macOS seatbelt/LaunchAgent、POSIX 权限位/PTY/fcntl、仅 POSIX shell 脚本、未启用写围栏后端或可选 `tiktoken` 等平台边界。未把被跳过的安全用例写成通过。
- Ruff 未安装于该隔离环境，故 `ruff check` 为 **NOT VERIFIED**；`py_compile` 对全部改动 Python 文件通过，全量测试已导入并执行全部可收集节点。

### 3.4 Desktop 与构建产物

隔离构建目录为 `D:\UserData\Temp\dc01b-build`。同步时逐一比较 1190 个已跟踪文件，源与隔离树 `mismatches=0`；源码清单 SHA-256：

```text
source commit   ebd5003a91996cf2a75814597c23806df0e88543
source git tree 63e3e882ab47ee7618242f624c07bbeb77d658c0
manifest sha256 05ce06bfc191b9b067ef906071980221827a3384292db028ce527c339a294124
```

| 产物 | 大小 | SHA-256 |
| --- | ---: | --- |
| `deepcode-app-server.exe`（sidecar 与 release 资源相同） | 12,840,035 bytes | `266342bc60ba4f2a6ab7320da005b20c251e46f554a4c37fbffd6c48f7a710ac` |
| `deepcode-desktop.exe` | 14,539,264 bytes | `b152c6606b33ccebeeb8e72c9ad7de8995c3b5a5b42e5d3faf605249d12d8264` |
| `DeepCode_0.1.0_x64-setup.exe` | 29,767,740 bytes | `b008acc4fbe7592e0652e53aa3011e08796cb8ea9a617c73da2d1f7ef61d7b8f` |

构建环境说明：第一次 `setup:sidecar` 因未显式提供 Python 3.12 bootstrap 路径而退出 1，保留为 `setup-attempt1.log`；指定 uv 管理的 Python 3.12.13 后重新执行，最终 14 个质量门全部 exit 0。Node 依赖由 `npm ci --prefer-offline` 从锁文件重建，sidecar venv 使用锁定依赖并再次 `pip check` 通过。

## 4. 复验命令与证据索引

```powershell
git checkout ebd5003a91996cf2a75814597c23806df0e88543

# 最终全量 Python（证据目录内的 runner 会重新收集并写入新目录）
& 'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-venv\Scripts\python.exe' -X utf8 `
  'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-evidence\final_runner.py'

# 最终源码同步与 Desktop 质量门
& 'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-venv\Scripts\python.exe' -X utf8 `
  'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-evidence\sync_build_source.py'
& 'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-venv\Scripts\python.exe' -X utf8 `
  'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-evidence\run_final_build.py'

# 公网健康稳定性探针（令牌从用户本机配置读取，不落盘）
& 'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-venv\Scripts\python.exe' -X utf8 `
  'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-evidence\health.py'
```

核心证据：

- 最终全量：`...\dc01b-evidence\final-ebd5003\summary.json`、`collect.log`、`nodes.txt`、`batch-01..20\results.xml`、`batch-01..20\cases.jsonl`
- 首次失败闭环：`...\dc01b-evidence\final-f747bfe\batch-01..20\run.log`（失败汇总按 20 份批次日志计算；初版 `summary.json` 未纳入失败的 `batch-10`）
- 修复后定向复验：`...\dc01b-evidence\retest-1\run.log`（16 passed, 2 skipped）
- 最终构建：`...\dc01b-evidence\final-build-ebd5003\summary.json` 与 14 份日志；源码哈希见 `final-build-source.json`
- 公网健康：`...\dc01b-evidence\final-health.log`（10/10）及历史 `health.log`（10/10）
- 双 SDK provider：`...\dc01b-evidence\provider-locked.log`、`provider-221.log`（各 53 passed）
- 审计文档与任务卡：`docs/aos-2.0/`、`TASKS.md`、`TECHNICAL_DEBT.md`、`BUILD_BASELINE.md`

## 5. 仍保留的边界

1. 未在干净 Windows 机器安装最终 NSIS，也未启动安装后的应用；不能把构建成功等同于发布安装验收。
2. 未验证真实账号、线上模型、支付、更新服务器与桌面 GUI 的端到端流程。
3. macOS seatbelt/LaunchAgent、POSIX 权限/PTY 与需要符号链接权限或 Linux systemd 的测试在本机被明确跳过；需在对应平台复验。
4. Windows 用户态沙箱仍没有写围栏与网络隔离能力（见 `TECHNICAL_DEBT.md` TD-03）；本次修复的是命令启动、验证 PATH、Windows terminal 错误契约与测试观测点，不把平台边界伪装成已实现的隔离。
5. 公网链路启动阶段有 1 次 502 历史记录；最终两轮连续 10/10 通过，但外部代理/隧道仍应保留可重试与独立监控。
6. 项目负责人人工签署待确认；后续文档提交只更新 `docs/aos-2.0/` 验收记录，不改变已测试的 `ebd5003` 代码树。

## 6. 签署

| 角色 | 结论 | 日期 |
| --- | --- | --- |
| 自动验收检查 | DC-01 通过；DC-01B 自动化门通过；公网稳定性最终 10/10 | 2026-12-15 |
| 项目负责人人工确认 | 待确认 | — |
| 干净机安装验收 | 未执行 | — |
