# DeepCode Agent OS 2.0 — 任务卡

> 状态更新规则：只有获得代码、命令输出或文件内容的直接证据后，任务才可从 `待办 / 进行中` 改为 `已完成`。本文件不把计划内容视为已交付能力。

## 项目基线

| 项目 | 当前值 |
| --- | --- |
| 工程代号 | `DC-AOS-2.0` |
| 审计工作区 | `C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\DeepCode-main` |
| 工作区性质 | 源码快照；无 `.git` 目录，不是 Git checkout |
| 源码版本 | `2.4.0`（`core/version.py`） |
| 安装版目录 | `D:\DeepCode`（`0.8.3`，VS Code fork 安装产物；不是本任务源码工作区） |
| 审计日期 | 2026-12-15 |

## DC-01 — 源码基线与架构审计

| 字段 | 内容 |
| --- | --- |
| 稳定 ID | `DC-01` |
| 状态 | 已完成 |
| 优先级 | P0（后续所有实现工作的前置依赖） |
| 目标 | 确认实际开发源码、构建链与测试基线；还原当前 Runtime、Agent Host、持久化、Provider、Tool、安全、恢复与 UI 通信架构；形成目标架构、债务清单、迁移计划与路线图。 |
| 前置依赖 | 用户提供的《DeepCode Agent OS 2.0 — 项目总控 Prompt》第 04 节；现有源码快照。 |
| 涉及模块 | `app_server/`、`core/application/`、`core/agent_runtime/`、`core/persistence/`、`core/providers/`、`core/harness/`、`core/mcp/`、`core/skills/`、`desktop/`、`protocol/`、`workflows/`、`tests/`、构建与发布脚本。 |
| 实施步骤 | 1. 确认工作区与源码/安装产物边界；2. 映射进程与模块边界；3. 核对已有可靠执行、权限、恢复与检查点能力；4. 记录真实能力缺口；5. 采集工具链与可运行测试证据；6. 生成六份审计文档；7. 回写任务状态与阻塞项。 |
| 交付物 | `ARCHITECTURE_CURRENT.md`、`ARCHITECTURE_TARGET.md`、`TECHNICAL_DEBT.md`、`BUILD_BASELINE.md`、`MIGRATION_PLAN.md`、`ROADMAP.md`，均位于 `docs/aos-2.0/`；六份文件均已写入并复核。 |
| 验收标准 | 每项架构论断可定位到真实文件与符号；区分“已实现 / 部分实现 / 未发现 / 尚未验证”；不把安装版、逆向工程、测试桩或文档提案当作当前源码事实；构建与测试结果有原始命令和输出摘要；明确不重建第二套重复 Runtime。 |
| 当前风险 | 工作区是无 Git 元数据的快照，无法核对分支与未提交差异；初始缺少 Python/Node 依赖，构建与测试需先验证；总控 Prompt 在 8.1 处截断，8.2 及后续要求不可推断。 |
| 测试方法 | Python 测试收集与最小基线执行；Desktop 依赖安装和 TypeScript/Vitest 检查（若环境允许）；协议生成一致性检查；关键源码符号检索；记录未执行或失败原因。 |

### 执行记录

| 时间 | 状态变更 | 证据 / 结果 |
| --- | --- | --- |
| 2026-12-15 | 建档，DC-01 进行中 | 已确认 `D:\DeepCode` 为安装版目录且不是 Git 仓库；实际源码快照为 `DeepCode-main`，无 `.git`，`core/version.py` 为 `2.4.0`。 |
| 2026-12-15 | 完成源码/架构核对，DC-01 进行中 | 已定位 App Server、Tauri RPC、`DeepCodeApplication`、Turn/Execution、AgentRunner、ToolRegistry、MCP/Skills、Provider、权限、持久化与恢复路径；关键符号和行号写入 `ARCHITECTURE_CURRENT.md`。 |
| 2026-12-15 | 完成 Python 基线采集，DC-01 进行中 | 测试收集 `4310 tests collected`；定向套件原始结果：协调器 `10 passed`、协调集成 `8 passed`、跨进程审批 `7 passed`、服务生命周期 `3 passed`；Provider/版本/协议组合 `50 passed, 3 failed`（Anthropic SDK 参数兼容）；工作流 `18 passed, 1 failed`（Windows CRLF）；WebSocket `16 passed, 3 failed`（Windows PID 断言）；剩余核心集合 `271 passed, 4 failed, 67 skipped`（Windows shell/sandbox/符号链接权限）。未跑全量，失败原因与未验证项写入 `BUILD_BASELINE.md` 与 `TECHNICAL_DEBT.md`。 |
| 2026-12-15 | 完成 Desktop 隔离验证，DC-01 进行中 | `check:version`、`check:tauri`、`check:protocol`、`typecheck`、`eslint` 通过；Vitest `63 files / 448 tests` 全过；`cargo fmt -- --check`、`cargo test --locked`（5 passed）、`cargo clippy --all-targets -- -D warnings` 通过；NSIS 构建产出 `DeepCode_0.1.0_x64-setup.exe`（`29,764,997 bytes`）。 |
| 2026-12-15 | 六份文档写入并复核，DC-01 已完成 | 六份交付物均位于 `docs/aos-2.0/`；目标方案明确复用现有 Runtime、不重建第二套系统；未把目标能力标为已实现，且记录 Prompt 8.1 截断、无 Git、Python 部分失败、安装/真实环境未验收等边界。 |

## 后续任务（DC-01 已完成，以下均未开始）

> ID 与 `MIGRATION_PLAN.md`、`ROADMAP.md` 保持一致。DC-01 验收评审通过前不启动实现。

| ID | 对应阶段 | 候选目标 | 当前状态 | 启动条件 |
| --- | --- | --- | --- | --- |
| `DC-01B` | M0 | 基线固化：依赖锁定/Anthropic 兼容、pytest-asyncio 配置、Windows 平台测试治理、全量 pytest 归档 | 待办 | DC-01 完成；确认 Anthropic SDK 目标版本策略与正式 Git 工作区 |
| `DC-02` | M1 | 可恢复执行与跨重启审批/挂起：`run_suspensions`、恢复快照、`ResumeCoordinator` | 待办 | DC-01B 完成；`docs/HITL_SUSPEND_RESUME.md` 契约评审通过 |
| `DC-03` | M3 | 统一模型能力、角色路由、预算与成本治理（`ModelRouter`/`BudgetPolicy`） | 待办 | DC-01B 完成；能力元数据与预算事件契约确认 |
| `DC-04` | M5 | Computer Use / Browser Use 执行层（`ExecutionBackend`、L1–L6、人工接管） | 待办 | DC-02/DC-03/DC-06 完成；Windows 安全边界策略评审；Prompt 8.1 之后规格补充 |
| `DC-05` | M4 | 独立 Verifier 与证据绑定、`RecoveryPlanner` | 待办 | DC-02、DC-03 接口稳定 |
| `DC-06` | M2 | 后台任务队列、响应式仪表盘与诊断 UI | 待办 | DC-02 接口稳定 |
| 后续 | M6 | 应用适配器、经验记忆、Emergency Stop、隐私过滤、签名更新通道 | 待办 | DC-04/DC-05/DC-06 完成；更新公钥与端点确认 |

> 上述后续任务仅为范围与依赖占位，不代表已实现能力；具体步骤、验收门与回退方式见 `MIGRATION_PLAN.md`、`ROADMAP.md`。
