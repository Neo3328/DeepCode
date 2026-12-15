# 迁移计划：从 2.4.0 基线到 Agent OS 2.0

> 文档性质：**计划**。本文件不表示任何阶段已实现；DC-01 之后的任务须逐项建立任务卡、写代码、跑测试并更新证据。
> 约束：优先扩展现有 Runtime / Agent Host / Checkpoint / Provider / Tool Broker；禁止无关重构；每阶段可回退；每阶段完成即归档命令、退出码与测试数量。

## 0. 复用清单（全程不得重写）

| 现有能力 | 模块 / 符号 | 用法 |
| --- | --- | --- |
| App Server 与 RPC | `app_server/server.py:32 AppServer`、`host.py:17 ServiceHost`、`peer.py:33 RpcPeer`、`protocol/methods.py` | 新增方法在同一协议与 dispatcher 注册 |
| 应用聚合与服务 | `core/application/application.py:67 DeepCodeApplication` | 新服务依赖注入于此，不造并行 app |
| Turn 与执行所有权 | `turn_service.py:217 TurnService`、`execution_coordinator.py:93 ExecutionCoordinator`、`execution_registry.py:17 ExecutionRegistry`、`application_lease.py` | 恢复/入队/租约均在其上扩展 |
| 审批 | `approval_service.py:46 ApprovalService`、`ApprovalService.request` | 持久化审批沿用，新增挂起协调 |
| 持久化 | `core/persistence/database.py Database`、各 Repository、`migrations` | 新表走既有迁移机制 |
| 会话 | `core/sessions/store.py:100 SessionStore`（JSONL 真相源） | 恢复快照引用 JSONL 游标，不复制转写 |
| Agent 循环 | `core/agent_runtime/runner.py:396 AgentRunner`、`goal_runtime.py:141 GoalRuntimeRouter` | 角色画像与路由在其内扩展 |
| 验证与证据 | `goal_checks.py:43 GoalCheckSpec`、`goal_verifier.py:160/271`、`evidence_ledger.py:112 EvidenceLedger` | 独立 Verifier 复用证据格式 |
| Provider | `core/providers/base.py:152 LLMProvider`、`profiles.py:105 ConnectionResolver`、`catalog_service.py:116 ModelCatalogService` | 路由只选配置，不替换适配器 |
| 工具与安全 | `tools/registry.py:14 ToolRegistry`、`harness/permissions.py:982 PermissionEngine`、`core/mcp/*`、`core/skills/*` | 新执行后端作为工具/后端注册，经同一权限门 |
| 桌面桥 | `desktop/src-tauri/src/sidecar.rs:109 RpcBridge`、`desktop/src/rpc/` | 新 UI 只加 RPC 客户端与视图 |

## 1. 阶段总览

| 阶段 | 对应任务 | 目标 | 依赖 | 回退方式 |
| --- | --- | --- | --- | --- |
| M0 基线固化 | DC-01 收尾 | 消除“不知道在测什么”的风险：锁定依赖、处理已知红灯、建立可重复全量基线 | 无 | 仅配置/测试修改，可按文件回退 |
| M1 可恢复执行 | DC-02 | 跨重启审批与挂起恢复；保留现有 fail-closed 默认 | M0 | feature flag 关闭新挂起路径，回到中断语义 |
| M2 后台任务与可视化 | DC-06（拆分） | 持久化任务队列、优先级/并发、后台任务中心与诊断 | M1 | 新方法可选，旧 Turn 流程不变 |
| M3 模型能力统一 | DC-03 | 角色画像、`ModelRouter`、能力元数据、预算与成本治理 | M0（必要时部分 M1） | Router 默认直通原模型选择 |
| M4 验证与恢复智能 | DC-05 | 独立 Verifier 绑定证据、RecoveryPlanner 与重试/换路 | M1、M3 | 保留规则验证为唯一门，关闭实验编排 |
| M5 Computer Use 执行层 | DC-04 | `ExecutionBackend`、L1–L6 后端、截图/DPI/审计、人工接管 | M1、M2、安全评审 | 后端按能力开关逐个启用；默认仅 L1 |
| M6 生态与硬化 | 后续任务 | 应用适配器 SDK、经验记忆、Emergency Stop/隐私过滤、更新交付 | M2–M5 | 各后端独立开关 |

> 顺序原则：先把“可恢复、可观测、可预算”的可靠性地基补齐，再打开桌面操作这一高风险面；Computer Use 不应在没有挂起/审计/预算之前上线。

## 2. M0 — 基线固化（DC-01 收尾）

- **范围**：不改业务行为。
  1. 固定 Python 依赖策略（解决 TD-06）：明确支持哪个 Anthropic SDK 版本区间，根依赖与 `sidecar-requirements.lock` 对齐；或修正 `core/providers/anthropic.py:104-106` 构造参数。二选一需先以兼容矩阵决策。
  2. 设置 `asyncio_default_fixture_loop_scope`（TD-15），消除弃用告警。
  3. 在 Windows 环境标明哪些测试需要符号链接权限/shell 能力，给出明确 skip 条件或修复夹具（TD-10、TD-11）。
  4. 在锁定依赖环境中运行全量 `python -m pytest`，归档 `test-results/python.xml`；记录 Windows 专属跳过/失败清单。
- **交付**：绿色或“有据可查的红灯清单”的全量基线；`BUILD_BASELINE.md` 更新。
- **验收门**：无新增失败；TD-06 对应 3 项测试通过；全量结果可复现；Desktop 质量门维持通过。
- **风险**：升级/降级 SDK 可能影响其他 Provider 测试 → 只改依赖/单一构造点，跑 `tests/test_provider_protocols.py` 全量。

## 3. M1 — 可恢复执行与审批（DC-02）

- **复用**：`ApprovalService`、`TurnService`、`ExecutionCoordinator`、`EventRepository`、`SessionStore`、`WorkflowService`。
- **实施步骤**：
  1. 先写契约测试：审批等待中杀掉 worker → 新进程投票 approve → 同一 Turn/assistant 消息继续；重复 resume 请求幂等；工作区/权限变更则拒绝恢复。
  2. 新增迁移：`run_suspensions` 与恢复快照存储；`SuspensionService` 在 `ApprovalService.request` 前登记挂起点；Worker 释放租约并停止阻塞等待。
  3. `ResumeCoordinator`：由 `application/` 启动恢复扫描，校验工作区指纹、项目信任、权限 profile 与 `resume_token`；不满足条件保持挂起并写事件，不静默取消。
  4. 外部调用边界：为有副作用工具定义 `idempotency_key` 与“调用已发出但结果未记录”的保守规则（默认请求人工确认）。
  5. RPC 扩展：`approval/respond` 兼容；新增只读 `suspension/list`、`suspension/read` 与 `suspension/cancel`（名称以最终契约为准，需同步 schema）。
  6. Workflow 保持 `WORKFLOW_INTERRUPTED` 默认；仅对显式可续且节点幂等的运行接入。
- **验收门**：
  - 新增集成测试覆盖：跨进程审批自动续跑；重启后事件游标不重放工具副作用；重复 resume 幂等；权限/文件变化拒绝恢复；取消后资源释放。
  - 既有 `test_cross_process_approval.py`、`test_execution_coordinator.py`、`test_execution_coordination_integration.py`、`test_websocket.py`（先修 TD-09）全部通过。
  - `docs/HITL_SUSPEND_RESUME.md` 状态从 proposal 更新为实现说明。
- **不变量**：不自动重放非幂等外部调用；不持有无效 worker 租约；不绕过 `PermissionEngine`。
- **回退**：配置开关 `execution.durable_suspensions=false` 恢复原先中断语义。

## 4. M2 — 后台任务与可视化的最小闭环（DC-06）

- **范围**：先做任务队列与观测，不新增桌面动作能力。
  1. `TaskScheduler`：持久化队列、优先级、并发上限，复用 `ExecutionCoordinator` 租约。
  2. 事件投影：任务状态、预算消耗、挂起原因、恢复尝试，复用 `EventRepository`。
  3. 桌面：新增后台任务视图与诊断面板，复用现有 `features/execution`、`inspector`、`management` 组件与 RPC 约定。
- **验收门**：客户端退出/重连不丢状态；任务不因 Webview 关闭中断；调度公平性与并发上限有自动化测试；`npm test`、`typecheck`、`check:protocol` 通过。
- **风险**：与 Automation 定时任务冲突 → 复用 `automation_scheduler.py` 的触发入口，统一入队。

## 5. M3 — 模型能力统一与预算（DC-03）

- **步骤**：
  1. 固化能力元数据契约（文本/图像/工具/结构化输出/上下文/流式/延迟/成本/可用性），首先映射现有 `ModelCatalogService` 与 `LLMProvider` 能力声明，避免重复声明。
  2. `ModelRouter`：按角色画像 + 当前步骤 + 预算选择模型；路由结果写入事件；切换不重置 Turn 状态（会话状态在 Runtime，不在模型客户端）。
  3. `BudgetPolicy`：在 Turn/Task 级统计 Token、墙钟时间、工具调用、重试次数与估算成本；超限触发挂起或终止，写审计事件。
  4. 角色画像：至少先用配置/预设表达 Planner、Engineer、Verifier；简单任务直通，不强制多角色。
  5. Provider 测试补齐本地模型（vLLM/Ollama/custom）与降级策略。
- **验收门**：Mock Provider 下验证路由与预算终止；无无限循环（配合 `repeat_guard.py`）；既有 provider 测试通过；切换模型不丢 Turn 事件序列。
- **回退**：默认 Router 直通当前用户选定模型，预算默认仅观测不阻断。

## 6. M4 — 验证与恢复（DC-05）

- **步骤**：
  1. 定义 `VerificationReport` 与证据引用格式，复用 `EvidenceLedger`；每条结论必须链接原始命令/文件/截图证据。
  2. 将现有 `RuleBasedVerifier`、`CompletionGate` 纳入统一 Verifier 编排；后续可接独立模型 Verifier，但模型结论不得替代实际检查。
  3. `RecoveryPlanner`：输入失败事件 + 当前观察；输出重试/换后端/重观察/请求人工；受预算与 `repeat_guard` 限制。
  4. Desktop 展示验证结果与证据，不把模型自述当作成功。
- **验收门**：至少覆盖“命令失败但模型声称成功”被门禁拦下；证据缺失不允许标完成；恢复循环有上限测试。

## 7. M5 — Computer Use 执行层（DC-04）

- **前置门**：M1 完成（崩溃可恢复 + 审批持久化）、M2 可观测、M3 预算可阻断；Windows 安全边界（TD-03）有书面策略。
- **步骤**：
  1. 定义 `ExecutionBackend` 与 `Observation`/`ActionResult`/`Evidence`，接入 `ToolRegistry` 与 `PermissionEngine`。
  2. L1：复用 MCP/Skills。
  3. L2：Playwright 会话后端，选择器优先 + DOM 观察 + 截图兜底。
  4. L3：Windows UI Automation 后端（窗口枚举、焦点、边界、控件树、动作），按 DPI/多屏坐标约定输出。
  5. L5/L6：截图版本、变化检测、OCR 与键鼠兜底，全部需审批并带前后观测。
  6. 人工接管：由 `SuspensionService` 暂停执行，人类操作后重新观察再继续。
- **验收门**：每个后端有独立自动化测试与失败降级测试；操作前后证据可复核；取消能清理进程/会话；禁止未经审批的坐标点击/输入；Windows 边界说明与实现一致。
- **回退**：按后端开关逐级启用；默认只启用 L1。

## 8. M6 — 生态、治理与交付

- 应用专用适配器、经验记忆、Emergency Stop、隐私过滤、统一审计投影。
- 配置更新公钥与端点（TD-14）后才启用“应用内更新”对外功能。
- 文档、README、发布说明与版本映射同步（TD-13、TD-21）。

## 9. 跨阶段工程纪律

- 每个阶段：先更新 `TASKS.md` → 写失败测试 → 最小实现 → 回归 → 记录原始输出 → 更新文档。
- 新增模块必须提供类型、校验、错误处理、取消、超时、资源清理与测试。
- 任何架构重大变更、权限扩大、不可逆操作或外部资源缺失必须先报告。
- 不把测试桩、设计文档或安装版行为当作已完成能力。
