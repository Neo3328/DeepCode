# 目标架构（To-Be）：DeepCode Agent OS 2.0

> 文档性质：**设计基线 / 提案**。本文描述的扩展点、表结构、协议与组件尚未实现；实现必须基于 `ARCHITECTURE_CURRENT.md` 中已核实的现有模块增量演进，禁止另起第二套 Runtime、Agent Host、Checkpoint Store、Provider 或 Tool Broker。
> 需求来源：《DeepCode Agent OS 2.0 — 项目总控 Prompt》第 01–08.1 节；第 8.1 节之后原文截断，本文不臆造其细节。

## 1. 设计原则

1. **模型决策 / Runtime 可靠执行 / Execution Engine 操作环境 / Security 管边界 / Verifier 验结果**，五者职责不混。
2. **单写者 + 事件溯源优先**：所有执行状态变更经现有 `ExecutionCoordinator`/`EventRepository` 落盘；SQLite 事务记录事实，JSONL 保留会话原文。
3. **先挂起、后外部调用**：不可逆副作用调用前必须可恢复或明确不可恢复；恢复时先校验，再动作，不盲目重放。
4. **能力统一抽象、实现分层**：模型、工具、桌面/浏览器/终端能力全部经稳定接口注册，不绑定单一供应商或单一操作系统 API。
5. **渐进可回退**：每个阶段以独立适配器或 feature flag 落地，保留现有 RPC 与会话兼容。

## 2. 目标分层与现有代码落点

```text
Presentation         desktop/src (React) ── Tauri Bridge ── App Server RPC
Control Plane        DeepCodeApplication + TurnService + ExecutionCoordinator
                     + 新增：TaskScheduler / BudgetPolicy / SuspensionService
Cognitive Engine     AgentRunner + GoalRuntimeRouter + EvidenceLedger
                     + 新增：ModelRouter / Verifier 编排 / RecoveryPlanner
Durable Runtime      Database + SessionStore + ExecutionRegistry + EventRepository
                     + 新增：RunSuspensionStore / TaskQueue / Lease 续期 / ResumeCoordinator
Execution Fabric     ToolRegistry + core/harness/tools + core/mcp + core/skills
                     + 新增：ExecutionBackend 接口与 Computer/Browser/App Adapter
Security & Governance PermissionEngine + ApprovalService + CredentialStore + EgressPolicy
                     + 新增：EmergencyStop / PrivacyFilter / 统一审计投影
```

### 2.1 Presentation Layer

- 复用：`desktop/src/rpc/`、`desktop/src/features/thread`、`goal`、`workflows`、`skills`、`mcp`、`plugins`、`settings`、`execution`、`inspector`、`management`。
- 新增（提案）：
  - 后台任务中心：订阅 `task/*` 事件，展示排队、运行、挂起、失败、恢复状态；不直接执行任务。
  - 桌面操作预览：展示 Computer Use 会话的截图版本、窗口/坐标信息与人工接管按钮。
  - 权限与审批中心：聚合待审批、历史审批与审计条目，复用 `approval/respond`。
  - 诊断面板：展示执行所有权、租约、事件游标、预算消耗。
- UI 不持有长期任务生命周期；Webview 关闭只影响展示，执行仍由 App Server 承担。

### 2.2 Control Plane

- 复用：`DeepCodeApplication`、`TurnService`、`ExecutionCoordinator`、`ExecutionRegistry`、`SessionRuntimeRegistry`、`ApplicationLease`、`ApprovalService`、`AutomationScheduler`。
- 演进（提案）：
  - **TaskScheduler**：在现有 Turn 队列之上增加持久化任务队列（优先级、并发上限、公平性），不绕过 `ExecutionCoordinator`。
  - **BudgetPolicy**：为每个 Turn/Task 记录 token、墙钟时间、工具调用数、重试次数与成本上限；超限按策略暂停或终止并写事件。
  - **SuspensionService**：统一管理挂起点（审批、用户输入、预算耗尽、人工接管），与 `ApprovalService` 协作而非替换。
  - **人工接管状态机**：`RUNNING → SUSPENDED → HUMAN_TAKEOVER → RESUMING → RUNNING`，每次迁移写事件并校验版本。
- Control Plane 只做调度与状态决策，不实现鼠标/键盘/文件动作。

### 2.3 Cognitive Engine

- 复用：`AgentRunner`、`GoalRuntimeRouter`、`GoalCheckSpec`、`RuleBasedVerifier`、`CompletionGate`、`EvidenceLedger`、`context.py` 与压缩模块。
- 演进（提案）：
  - **角色画像而非多套进程**：Supervisor/Planner/Observer/Operator/Engineer/Verifier/Recovery/Memory 作为 `core/agent_presets` 或运行配置中的角色画像，由同一个 `AgentRunner` 驱动；简单任务走轻执行路径，复杂任务启用规划—执行—验证—恢复链。
  - **ModelRouter**：读取 `ModelCatalogService` 能力元数据（文本/图像/工具/结构化/上下文/流式/延迟/成本/可用性），按角色与预算选择 provider/model；切换时只改下一次调用配置，任务状态仍在 Runtime。
  - **独立 Verifier 编排**：在 `CompletionGate` 之外，将外部命令/文件/UI 证据绑定到 `EvidenceLedger`；Verifier 输出必须是可复核的结构化结论，不采信模型自述。
  - **RecoveryPlanner**：根据失败事件与已观察状态生成重试/换路径/重观察/请求人工决策，受 `repeat_guard.py` 与预算约束，禁止无控循环。
  - **MemoryManager**：在现有 `memory.py` 指令/主题记忆之上，增加“已验证经验”索引，仅写入带证据且经用户/任务确认的条目。

### 2.4 Durable Runtime

- 复用：`Database`、`core/persistence/*`、`SessionStore`、`Snapshotter`、`ExecutionRegistry`、`EventRepository`。
- 新增（提案，落实 `docs/HITL_SUSPEND_RESUME.md`）：
  - `run_suspensions` 表：`suspension_id`、`thread_id`、`turn_id`、`kind`、`status`、`resume_token`、`payload_ref`、`created_at`、`resolved_at`。
  - 持久化恢复快照：模型消息前缀、待执行工具调用的**已校验参数**、工作区/权限/执行 profile 版本、事件游标；不含未验证副作用。
  - `ResumeCoordinator`：发现可恢复挂起 → 重新校验工作区/信任/权限/文件指纹 → 在新的 Worker 中继续同一 assistant 消息。外部调用已发出但结果未落盘时，必须通过幂等键或人工确认决定，不可默认重放。
  - Worker 心跳与租约续期：沿用 `ExecutionCoordinator`，为长工具调用加租约续期与失联检测；保留 fail-closed 语义。
- Workflow：现有 `recover_incomplete` 的 `WORKFLOW_INTERRUPTED` 保留；后续仅对显式标记可续跑且校验通过的节点提供恢复，不改变默认 fail-closed。

### 2.5 Execution Fabric

统一执行后端接口（提案，放在现有 `ToolRegistry` 之后，不替换它）：

```text
ExecutionBackend
  capability() -> BackendCapabilities            # 平台、动作、观测、成本、风险
  observe(target) -> Observation                 # 窗口/焦点/截图/DOM/文件状态
  execute(action, guard) -> ActionResult         # 经 Policy 与 Approval 门禁
  verify(action, result, expectation) -> Evidence
  cancel(token) / cleanup()
```

- **L1 正式 API 与 MCP**：复用 `core/mcp`、`MCPToolWrapper`、现有 MCP 预设。
- **L2 浏览器 DOM / Playwright**：复用 `playwright` MCP 预设与 `webapp-testing` Skill，增加统一 Browser 会话后端封装、截图版本与可验证选择器策略。
- **L3 Windows UI Automation**：新增第一方后端（独立模块 + 可选依赖），仅暴露窗口枚举、焦点、边界、控件树、动作；所有动作经 `PermissionEngine`。
- **L4 应用适配器**：按应用插件化（`core/plugins` 扩展点），声明可识别版本、稳定动作与匹配校验。
- **L5 视觉/OCR**：截图版本、区域/多屏/DPI 映射与变化检测；模型只消费结构化观察结果或受控图片输入。
- **L6 键鼠坐标操作**：最后手段，默认需审批；记录前后截图与动作坐标供验证与审计。
- 坐标系统一以逻辑坐标对外、物理坐标在适配器内换算，并携带 DPI 与显示器标识。
- **优先级策略**：L1→L2→L3→L4→L5→L6；降级必须记录原因并满足验证条件。

### 2.6 Security & Governance

- 复用：`PermissionEngine`、`ApprovalService`、`risk_evaluator.py`、`exec_policy.py`、`sandbox.py`、`windows_sandbox.py`、`CredentialStore`、`EgressPolicy`、`automation_permission_policy.py`。
- 增强（提案）：
  - **统一策略门禁**：所有有副作用工具/后端调用前经过 `PermissionEngine`；审批决定与恢复 token 绑定，不得跨任务复用。
  - **Emergency Stop**：运行时全局停止开关（API/快捷键），中止执行树并保留证据；Windows 继续依托 Job Object 清理进程树。
  - **隐私过滤**：在把屏幕/文件内容送入模型前，按策略脱敏敏感字段与区域；保留原文审计仅限本地且受权限保护。
  - **审计投影**：将执行、审批、工具调用、策略决定汇总为可查询只读视图，不复制业务事实源。
  - **Windows 边界**：不宣称已有写围栏/网络隔离；如后续引入 AppContainer/受限令牌，需独立安全评审与回退。

## 3. 关键数据流（设计）

### 3.1 可恢复挂起

```text
AgentRunner 决定调用需审批工具
  -> ApprovalService 持久化审批请求 + SuspensionService 写入 run_suspensions
  -> Worker 释放租约并退出等待（不持有 Future/DB 锁）
  -> 任意 DeepCode 进程 approval/respond
  -> ResumeCoordinator 校验 工作区/信任/权限/profile/文件指纹/幂等键
  -> 新 Worker 绑定恢复快照，继续同一 Turn 与 assistant 消息
```

### 3.2 后台任务

```text
客户端 turn/start 或 automation 触发
  -> TaskScheduler 入队并持久化
  -> ExecutionCoordinator 授予以 single-writer 租约
  -> AgentRunner 执行，事件写 EventRepository
  -> 客户端可重连 event/replay；客户端退出不影响服务端执行
```

### 3.3 模型路由

```text
角色画像 + 当前步骤 + 预算剩余
  -> ModelRouter 查询 ModelCatalogService 能力/成本
  -> 选定 provider/model，生成新的调用配置（不重置任务状态）
  -> LLMProvider 流式返回；usage 计入预算账本
```

## 4. 协议演进

- 保持现有 JSON-RPC 方法兼容；新增方法建议命名空间：`task/*`、`suspension/*`、`approval/*`（扩展读接口）、`computer/*`、`browser/*`、`budget/*`、`recovery/*`。
- 协议变更走 `desktop/scripts/generate-protocol.mjs` 由 `protocol/app-server.schema.json` 生成，并保留 `npm run check:protocol` 门禁。
- 版本协商复用现有 `initialize`/`protocol_version`；新增字段必须可选，旧客户端忽略未知通知。

## 5. 明确非目标与边界

- 不复制任何第三方产品非公开内部实现；仅基于公开协议与自主实现。
- 不在本阶段绑定特定 UI 自动化库、OCR 引擎或模型供应商；接口先行，后端可替换。
- 不把 Prompt 截断前的某一条细节推导成 8.2 及之后的需求；届时以用户补充为准。
- 不将现有安装版目录 `D:\DeepCode` 或逆向产物作为实现基线。

## 6. 验收原则

每个目标组件落地时必须同时具备：职责边界、稳定公共接口、完整类型、参数校验、错误处理、取消、超时、资源清理、自动化测试与技术文档（总控 Prompt 3.3）。对应阶段与门禁见 `MIGRATION_PLAN.md`、`ROADMAP.md`。
