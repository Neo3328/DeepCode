# 技术债与基线风险清单

> 审计任务：`DC-01` / `DC-01B` · 证据截止：2026-12-15 20:04 +08:00
> 分级：**P0** = 阻塞 AOS 2.0 目标或直接影响数据/安全边界；**P1** = 影响可靠性、跨平台正确性或交付可信度；**P2** = 卫生、文档、测试体验。
> 每一项均标注证据来源；未经验证的推测不列为债务事实。

## 0. DC-01B 关闭记录

下表覆盖原始历史记录；未列出的能力缺口仍保持原状态。最终代码验证提交：`ebd5003a91996cf2a75814597c23806df0e88543`。

| ID | DC-01B 状态 | 关闭依据 |
| --- | --- | --- |
| TD-01 | **已关闭** | Git 基线 `e79c8de` 与 tag `dc01-baseline-2.4.0` 固化；后续 3 个修复提交可追溯；全量测试前后工作树干净 |
| TD-03 | **保留（设计边界）** | Windows 仍无用户态写围栏/网络隔离；本轮只修复命令启动、验证 PATH 与错误契约，不宣称隔离已完成；Computer Use 上线前仍需单独后端与威胁建模 |
| TD-06 | **已关闭** | Anthropic Provider 使用 `X-Api-Key` 并支持动态轮换；`anthropic 0.116.0` 与 `2.21.0` 各 53 passed；全量锁定环境通过 |
| TD-09 | **已关闭** | WebSocket 崩溃测试使用 `spawn` 真实解释器 PID；None/pending/accepted 三场景通过，保留副作用不重复与恢复断言 |
| TD-10 | **已关闭** | Goal 检查定位 Git `sh.exe`；验证命令在 Windows 定位项目 PATH 的 `python.exe`；相关测试并入最终全量通过 |
| TD-11 | **已关闭（能力边界明确）** | `make_symlink` 仅在 `WinError 1314` 时明确跳过；最终 83 个 `WinError 1314` 跳过与 6 个其他符号链接平台边界跳过均记录原因，安全语义与具备权限平台断言保留 |
| TD-12 | **已关闭** | Workflow 预览先按原始字节截断，再仅对展示文本归一化 `CRLF/CR`；源文件字节不变，测试通过 |
| TD-15 | **已关闭** | `pyproject.toml` 显式设置 `asyncio_default_fixture_loop_scope = "function"`；最终全量日志无该配置告警 |
| TD-16 | **已关闭** | 最终提交全量 `4314 tests：4138 passed、176 skipped、0 failed、0 errors`；20/20 批次、JUnit 合计与逐节点一致 |

DC-01B 仍未关闭、或只完成基线的项：TD-02/TD-07（跨重启挂起与审批恢复）、TD-03（Windows 写围栏）、TD-04/TD-05（执行后端与预算路由）、TD-08（工作流自动恢复）、TD-13/TD-14（版本线与更新签名）、TD-17/TD-18/TD-19/TD-20/TD-21（工程卫生与环境边界）以及第 4 节能力缺口。

## 1. P0 — 必须先解决

| ID | 债务 | 证据 | 影响 | 建议方向 |
| --- | --- | --- | --- | --- |
| TD-01 | 工作区无 Git 元数据，只是源码快照 | `DeepCode-main` 根无 `.git`；`core/version.py` 仅能证明版本字符串 `2.4.0` | 无法核对分支、基线 commit、未提交差异，迁移与回滚缺少可追溯锚点 | 在允许写仓库的正式工作区恢复/建立 Git 基线并打 tag；在此之前所有变更以审计日志与文件哈希留证 |
| TD-02 | Turn 不能在进程重启后挂起/恢复 | `approval_service.py:42-43,71-81` 等待者是进程内 `asyncio.Future`；`docs/HITL_SUSPEND_RESUME.md` 首行 `Status: design proposal`；`TurnService.recover_orphaned_execution` 在 worker 死亡后中断 Turn | 需要人工审批的长任务无法跨重启续跑；与总控 Prompt“暂停、恢复、异常恢复”目标直接冲突 | 按 `ARCHITECTURE_TARGET.md` §2.4 落地持久化 `run_suspensions` + 恢复快照 + `ResumeCoordinator`；保留“外部调用前挂起”规则 |
| TD-03 | Windows 沙箱没有写围栏或网络隔离 | `core/harness/windows_sandbox.py` 文件头 `Honest boundary: on Windows there is no userspace write-fence ...`；仅 Job Object 进程树清理 | 一旦开放通用 Computer Use/更强自主执行，Windows 上的文件写入边界只能依赖审批，不能宣称沙箱隔离 | 在 Computer Use 上线前明确策略边界；评估受限令牌/AppContainer 后端并单独威胁建模，保留失败回退为显式审批 |
| TD-04 | 尚不存在第一方 Computer Use / 桌面操作引擎 | 全源码检索 `uiautomation|pywinauto|win32gui|computer_use|ComputerUse` 无命中；Playwright 仅通过 MCP 预设与 `webapp-testing` Skill 接入 | AOS 2.0 核心目标（Windows 桌面、截图、DPI、键鼠、应用适配）没有执行层 | 新增 `ExecutionBackend` 抽象与 L1–L6 后端，复用 `ToolRegistry`/`PermissionEngine`，不另建工具分发系统 |
| TD-05 | 无统一预算与多模型角色路由治理 | `core/providers/registry.py` 仅证明多 Provider 注册；`turn_usage.py`/`token_meter.py` 是计量；未发现 Router、预算账本、成本上限组件 | “禁止无控制循环调用模型”“每任务 Token/时间/工具/重试/成本预算”无法强制 | 增加 `ModelRouter` 与 `BudgetPolicy`，挂在 `AgentRunner` 调用边界与 `ExecutionCoordinator` 租约上；保持现有 Provider 接口 |
| TD-06 | 开发环境依赖约束过宽，已出现真实兼容性红灯 | 根 `requirements.txt` 为 `anthropic>=0.40.0`，本轮 venv 解析到 `anthropic 2.21.0`；`tests/test_provider_protocols.py` **3 failed**（`Pass at most one of api_key=, auth_token=`）；`desktop/sidecar-requirements.lock` 固定 `anthropic==0.116.0`；`core/providers/anthropic.py:104-106` 同时传 `api_key` 与 `auth_token=""` | 源码测试与 sidecar 打包环境行为不一致；Anthropic 构造在新 SDK 下直接失败，可能误伤真实登录/密钥路径 | 先确认目标 SDK 版本策略：要么锁根依赖并给出约束，要么在 Provider 内仅传一种凭证参数；二者都需回归该测试组。本轮审计不改业务源码 |

## 2. P1 — 可靠性与交付可信度

| ID | 债务 | 证据 | 影响 | 建议方向 |
| --- | --- | --- | --- | --- |
| TD-07 | 审批轮询 + 内存等待双轨，跨进程仅覆盖“决定” | `approval_service.py:394-408` 注释说明另一进程无法访问本地 Future，只能周期读 DB | 崩溃窗口与高延迟；恢复路径不完整 | 与 TD-02 一并收敛到事件通知 + 持久化挂起 |
| TD-08 | Workflow 重启默认 fail-closed，仅支持显式重试 | `workflow_service.py:456 recover_incomplete`、`:473/:582 WORKFLOW_INTERRUPTED` | 长工作流无法自动续跑；若 UI 未引导会显得“卡死/丢失” | 保留安全默认；为可续节点定义幂等边界与校验清单，接入统一恢复协调器 |
| TD-09 | Windows 进程崩溃测试失败 3 项 | `dc01-pytest-websocket.txt`：`test_process_crash_interrupts_running_work_without_repeating_it[None|pending|accepted]` 均 `AssertionError: assert 41428 == 26424`（服务记录 PID ≠ Popen PID）；其余 16 passed | 崩溃中断与不重复副作用的自动化证据在 Windows 上缺失 | 诊断 Windows 包装进程/服务子进程 PID 语义，修正测试观测点或服务记录；明确断言的应是“执行进程所有权”而非外壳 PID |
| TD-10 | Windows 上 Goal 检查与沙箱启动失败 | `dc01-pytest-remaining-core.txt`：`test_a_check_that_leaves_a_process_behind_still_reports_its_exit` 报 `deepcode-windows-sandbox: failed to start: [WinError 2]`（exit 127）；`test_a_failing_stage_fails_a_piped_check` 因 `cli/goal_runner.py:281` 要求 bash 且把 `\` 视为非分隔符而失败 | Windows 下部分 Goal 检查不可运行；验证门在 Windows 弱化 | 明确 Windows 检查的 shell 契约（Git Bash 可用路径转换或 PowerShell 后端），修复沙箱子进程启动；补 Windows 平台测试 |
| TD-11 | 部分测试依赖 Windows 未默认授予的符号链接权限 | 同上日志：`WinError 1314` 导致 `test_denylist_follows_symlinks`、`test_bwrap_masks_a_symlinked_store_where_it_really_is` 失败 | 测试红灯并非产品逻辑错误，但污染基线、增加误判 | 在 Windows 无权限时显式 skip 或使用 junction/替代夹具，并单独在具备权限环境验证安全语义 |
| TD-12 | 工作流文本换行断言在 Windows 失败 | `dc01-pytest-workflow-service.txt`：`preview.content == "verified output\n"`，实际 `"verified output\r\n"`；18 passed, 1 failed | 跨平台文本处理不一致，预览内容比较脆弱 | 明确文本规范化边界（读取/展示/哈希），修测试或实现统一按 `\n` 规范化 |
| TD-13 | 桌面与 Python 版本轨分离，检查仅覆盖桌面三件套 | `desktop/package.json`、`tauri.conf.json`、`Cargo.toml` 为 `0.1.0`，`check-version.mjs` 只比对这三处；`core/version.py` 为 `2.4.0`；安装版 `D:\DeepCode` 扩展为 `0.8.3`（另一形态） | 用户、发布说明、协议诊断容易混淆“哪个 DeepCode”；安装版与源码构建产物属于不同产品线 | 在 README/诊断中明确产品线；为 Python 核心版本与桌面版本建立显式映射或统一版本策略 |
| TD-14 | 应用内更新未配置签名公钥与端点 | `desktop/src-tauri/tauri.conf.json` 中 `plugins.updater` 为 `{"pubkey":"","endpoints":[]}`；`desktop/package.json` 依赖 `@tauri-apps/plugin-updater` | 更新插件存在但无法安全验证远程发布 | 发布前配置真实公钥/端点与签名流程；在配置为空时 UI 不应宣称可自动更新 |
| TD-15 | `pytest-asyncio` 配置告警（默认 fixture loop scope 未设置） | 多份测试日志均出现 `PytestDeprecationWarning` | 升级 pytest-asyncio 后行为可能变化，基线噪声 | 在 `pyproject.toml` 显式设置 `asyncio_default_fixture_loop_scope` 并复跑关键异步套件 |
| TD-16 | 全量 Python 测试尚未在 DC-01 内跑完 | 已收集 `4310 tests`；本轮运行了多个定向套件与 `remaining-core`，未取得完整全量结果 | 无法宣称全量通过；跨套件副作用未知 | DC-02 开工前在锁定依赖的隔离环境跑全量并归档 JUnit；先处理已知红灯 |

## 3. P2 — 工程卫生与体验

| ID | 债务 | 证据 | 建议方向 |
| --- | --- | --- | --- |
| TD-17 | 前端单 chunk 偏大警告 | `npm run build` 输出 `editor.api-*.js 2,506.81 kB` 及 >500 kB 警告；`vite.config.ts` 未配置分包 | 评估 monaco/xterm 懒加载与 manualChunks；不阻塞功能 |
| TD-18 | 源码快照初始无 `desktop/node_modules`，构建需联网准备 | `DeepCode-main/desktop` 初始无依赖目录；`npm ci` + `npm run setup:sidecar` 在隔离副本完成 | 在 `BUILD_BASELINE.md` 保持复现命令；CI 继续使用 lockfile |
| TD-19 | 测试运行产生 `__pycache__`、`.pytest_cache` 与临时 venv | 本轮在源码目录与 `D:\UserData\Temp`、`WorkBuddy\...\dc01-venv` 可见 | 后续统一用 `PYTHONDONTWRITEBYTECODE=1`、隔离 venv 与 `.gitignore` 清理策略 |
| TD-20 | Windows 上 `bash` 默认指向不可用 WSL | `C:\Windows\System32\bash.exe` 报“未安装 Windows Subsystem for Linux”；`D:\Git\bin\bash.exe` 可用（MINGW64） | 文档统一 Bash 命令，并注明 Windows 上使用 Git Bash；必要时脚本显式检测 |
| TD-21 | README/架构文档与实际形态可能出现描述差 | 仓库已有 `P1..P6` 文档与多份专项文档；本轮仅建立 `docs/aos-2.0/` 审计基线，未同步改旧文档 | 后续每次阶段交付同步更新索引与 README，避免旧说明覆盖新事实 |

## 4. 能力缺口（非缺陷，但影响路线图）

以下项目在源码中**未发现**，属于 AOS 2.0 待建能力而非当前 bug：

- 统一 `ExecutionBackend` 与 Computer/Browser/Application Adapter 层；截图版本、多屏/DPI 坐标转换、OCR、鼠标键盘控制。
- 独立 Supervisor / Planner / Observer / Operator / Engineer / Verifier / Recovery / Memory 角色编排；当前仅 `GoalRuntimeRouter`、工作流编排与规则验证。
- 通用 `Verifier` 对外部证据的强制绑定与独立复核（现有 `RuleBasedVerifier` 仅覆盖 Goal 检查类型）。
- 持久化任务队列、优先级/并发策略、资源预算与成本治理。
- Emergency Stop、隐私过滤器、统一安全审计投影。
- 桌面端后台任务中心、权限审批中心、桌面操作预览与诊断视图。

## 5. DC-01B 后仍未验证 / 不宣称

- 最终全量 Python 已执行：`4314 tests / 4138 passed / 176 skipped / 0 failed / 0 errors`；跳过项为平台、符号链接权限、未启用沙箱后端或可选依赖边界，不宣称已在 macOS/POSIX 或具备符号链接权限的 Windows 主机复验。
- Desktop Rust `cargo fmt --check`、`cargo test --locked`（5 passed）与 `cargo clippy --all-targets -- -D warnings` 已通过；Ruff 未安装于 Python 隔离环境，`ruff check` 未验证。
- 最终 NSIS 只在隔离副本完成构建与哈希核对，未在干净 Windows 机器安装，也未启动安装后的应用。
- 真实账号、线上模型、支付、桌面 GUI 自动化与更新服务器连通性未执行；公网健康与 MCP 协议探针不等同于这些业务 E2E。
- Windows 用户态写围栏/网络隔离（TD-03）仍是平台边界；需要符号链接权限、macOS seatbelt/LaunchAgent、Linux systemd 或 POSIX PTY 的测试只做了明确平台 skip。
- 项目负责人人工签署与总控 Prompt 8.1 截断后的需求确认仍未完成。
