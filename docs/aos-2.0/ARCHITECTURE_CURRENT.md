# 当前架构基线（As-Is）

> 审计任务：`DC-01` · 审计日期：2026-12-15 · 源码版本：`2.4.0`（`core/version.py`）
> 适用范围：`DeepCode-main` 源码快照。本文只记录可由源码、命令输出或既有仓库文档直接证明的现状；未验证项单独标注，不把设计提案写成已实现能力。

## 1. 工作区与边界

| 项目 | 事实 | 证据 |
| --- | --- | --- |
| 源码根目录 | `C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\DeepCode-main` | 目录清单 |
| 版本控制 | 无 `.git` 目录，是源码快照，无法报告分支、commit、未提交差异 | `Get-ChildItem -Force` |
| 安装版目录 | `D:\DeepCode`，含 `DeepCode.exe` 与 `resources/app/extensions/deepcode/src`（扩展 `0.8.3`），非本任务工作区 | 目录清单 |
| Python 版本声明 | `core/version.py` 为 `2.4.0`；`pyproject.toml` 以 Python 3.12/3.13 为 CI 主矩阵 | 源码 |
| Desktop 版本声明 | `desktop/package.json` 与 `desktop/src-tauri/tauri.conf.json` 均为 `0.1.0`，与 Python `2.4.0` 不同轨 | `npm run check:version` 输出 `0.1.0` |
| 安装产物形态 | 本源码构建的是 **Tauri v2 桌面端 + 捆绑 Python sidecar**，不是 Electron | `desktop/src-tauri/tauri.conf.json` |

仓库内既有的设计文档（只作导航，不作为实现证据）：`docs/P1_APP_SERVER_ARCHITECTURE.md`、`docs/P2_AGENT_EXECUTION_ARCHITECTURE.md`、`docs/P3_DESKTOP_RUNTIME_ARCHITECTURE.md`、`docs/SERVICE_RUNTIME.md`、`docs/AUTOMATION_ARCHITECTURE.md`、`docs/HITL_SUSPEND_RESUME.md`（明确标注 design proposal）。

## 2. 代码规模与模块地图

| 目录 | 源文件数（不含依赖/缓存） | 职责 |
| --- | --- | --- |
| `app_server/` | 32 个 `.py` | 共享后台服务宿主、JSON-RPC 协议、stdio relay、WebSocket、服务状态与生命周期 |
| `core/` | 278 个 `.py` | 应用层、Agent Runtime、工具、Provider、持久化、会话、MCP、Skills、插件 |
| `desktop/src/` | 192 个 `.ts/.tsx` | React UI、RPC 客户端、平台适配、功能模块（thread/goal/mcp/skills/plugins/workflows 等） |
| `desktop/src-tauri/src/` | 4 个 `.rs` | Tauri 壳、sidecar 监督、RPC 桥 |
| `tests/` | 300 个 `.py` | Python 单元/集成测试 |
| `workflows/` | 18 个 `.py` | 规划、代码实现、索引、评审等高层工作流 |
| `cli/` | 51 个 `.py` | CLI/headless 入口与命令实现 |
| `protocol/`、`schema/` | 各 1 个 JSON Schema | App Server 协议与配置 schema |

## 3. 进程与通信拓扑（已实现）

```text
React UI (desktop/src)
  -> Tauri v2 Rust shell (desktop/src-tauri/src/sidecar.rs:109 RpcBridge)
  -> sidecar supervisor / native stdio relay (app_server/stdio_relay.py)
  -> installed App Server service (app_server/server.py:32 AppServer, host.py:17 ServiceHost)
  -> protocol JSON-RPC 2.0 dispatcher (app_server/peer.py:33 RpcPeer, app_server/protocol/methods.py)
  -> core/application/application.py:67 DeepCodeApplication
  -> Agent Runtime / Providers / Tools / Persistence
```

- 协议面：`app_server/protocol/methods.py` 共 **112** 个方法常量，覆盖 `project/*`、`provider/*`、`model/*`、`thread/*`、`turn/*`、`workflow/*`、`approval/*`、`event/replay`、`artifact/*`、`file/*`、`git/*`、`terminal/*`、`test/*`、`automation/*`、`mcp/*`、`skills/*`、`plugins/*`、`diagnostics/*` 等。
- 服务生命周期：`app_server/host.py:17 ServiceHost`、`core/application/service_lifecycle.py`、`app_server/service.py`、`app_server/windows_task.py`、`systemd_user.py`、`launchd.py` 提供跨平台后台服务管理；`tests/application/test_service_lifecycle.py` 本轮 **3 passed**。
- 真实进程崩溃/重连链路：`tests/app_server/test_websocket.py` 本轮 **16 passed, 3 failed**（失败均为 Windows 下对子进程 PID 的断言 `41428 == 26424`，不是拒绝连接或数据错乱）；说明 WebSocket/重连路径存在但 Windows 崩溃测试基线未通过，详见 `TECHNICAL_DEBT.md`、`BUILD_BASELINE.md`。
- 多客户端与桌面断线恢复：`event/replay`、`turn/read`、`turn/input/read` 为只读重放与状态查询接口；共享服务带实例锁、私密 token、Origin 限制与输入 receipt（见 `docs/SERVICE_RUNTIME.md`、`app_server/connection.py`、`core/application/input_identity.py`）。这些是既有实现，不应另起一套 IPC。

## 4. 分层现状对照总控 Prompt 第 05 节

| 目标层 | 现有对应实现 | 判定 |
| --- | --- | --- |
| Presentation | `desktop/src/features/{thread,goal,workflows,mcp,skills,plugins,settings,extensions,execution,inspector,automation,workbench,...}` | **已实现**；后台任务中心、统一权限中心、Computer Use 预览属于缺口 |
| Control Plane | `DeepCodeApplication`、`TurnService`、`ExecutionCoordinator`、`ExecutionRegistry`、`SessionRuntimeRegistry`、`AutomationService`、`WorkflowService`、`ApplicationLease` | **部分实现**：单机多进程执行所有权/租约已有；跨重启挂起、统一优先级队列、资源预算、通用人工接管未实现 |
| Cognitive Engine | `AgentRunner`、`GoalRuntimeRouter`、`GoalCheckSpec`/`RuleBasedVerifier`/`CompletionGate`、`EvidenceLedger`、`workflows/` | **部分实现**：目标循环、检查、证据账本已有；Supervisor/Model Router/Recovery Manager 没有独立一等组件，多模型角色路由未发现 |
| Durable Runtime | SQLite (`core/persistence/database.py`)、`SessionStore` JSONL、`ExecutionRegistry`/`ExecutionRepository`、`EventRepository`、`WorkflowRepository`、`Snapshotter` | **部分实现**：执行所有权与事件持久化已有；通用 `run_suspensions`、可恢复执行快照、任务队列与跨重启续跑未实现 |
| Execution Fabric | `core/harness/tools/*`、`core/agent_runtime/tools/*`、`core/mcp/*`、`core/skills/*`、`core/plugins/*`、`workflows/*` | **部分实现**：Shell/文件/搜索/Patch/Web/MCP/Skills/子代理已有；Windows UI Automation、通用浏览器操作、应用适配器未发现 |
| Security & Governance | `PermissionEngine`、`ApprovalService`、`command_guard`、`risk_evaluator`、`exec_policy`、`sandbox`、`windows_sandbox`、`CredentialStore`、`EgressPolicy`、`automation_permission_policy` | **部分实现（较强）**：审批与权限引擎成熟；Windows 仅进程树清理，无写围栏/网络隔离；无统一 Emergency Stop 与隐私过滤器 |

## 5. 各子系统现状

### 5.1 Control Plane 与应用层

- `app_server/server.py:32 AppServer` 暴露 RPC；`app_server/host.py:17 ServiceHost` 管理后台服务生命周期。
- `core/application/application.py:67 DeepCodeApplication` 聚合服务；`turn_service.py:217 TurnService` 负责 Turn 生命周期；`execution_coordinator.py:93 ExecutionCoordinator` 与 `execution_registry.py:17 ExecutionRegistry` 负责多进程执行所有权、租约与孤儿回收。
- `core/application/session_runtime.py:99 LiveSessionRuntime` / `:127 SessionRuntimeRegistry` 持有活跃会话；`approval_service.py:46 ApprovalService` 管理审批；`automation_service.py:140 AutomationService`、`workflow_service.py:102 WorkflowService`、`skill_service.py:84 SkillService` 覆盖自动化、工作流与 Skills。
- 账号/模型设置由 `settings_service.py`、`llm_configuration_service.py`、`provider_verification.py` 管理；与 `desktop/src/features/settings` 通过 RPC 对接。

### 5.2 Agent Runtime 与 Cognitive 能力

- `core/agent_runtime/runner.py:396 AgentRunner` 是主执行循环；上下文治理现有 `context.py`、`compaction/`、`microcompact/`、`pruner/`、`token_meter.py`、`repeat_guard.py`。
- 目标运行时：`goal_runtime.py:141 GoalRuntimeRouter` 在普通对话与 Goal 模式间路由；`goal_checks.py:43 GoalCheckSpec` 定义可执行检查；`goal_verifier.py:160 RuleBasedVerifier`、`:271 CompletionGate` 实现规则验证与完成门；`evidence_ledger.py:112 EvidenceLedger` 记录证据。
- 高层工作流：`workflows/planning_runtime.py`、`plan_review_runtime.py`、`code_implementation_workflow.py`、`codebase_index_workflow.py`、`agent_orchestration_engine.py`、`environment.py`。这些工作流是按任务类型编排的流程，**不是**按 Supervisor/Planner/Observer/Operator/Engineer/Verifier/Recovery/Memory 划分的一等角色框架。
- 权限提示与工具注册：`core/harness/permissions.py:982 PermissionEngine`；`core/agent_runtime/tools/registry.py:14 ToolRegistry`。

### 5.3 持久化、会话与事件

- 应用状态：`core/persistence/database.py` 管理 `deepcode_home()/state/deepcode.sqlite3`（WAL + 锚连接），`migrations`、`sqlite_journal.py`、`coordination_repository.py`、`execution_repository.py`、`event_repository.py`、`workflow_repository.py`、`automation_repository.py`、`thread_repository.py`、`project_repository.py` 分域落库。
- 会话：`core/sessions/store.py:100 SessionStore` 以 `session.jsonl` / `tasks.jsonl` 为**真相源**（追加即 fsync），`index.db` 为可重建 SQLite 索引；`core/sessions/transcript.py`、`continuation.py`、`search.py`、`thread_goal_store.py` 负责转写、续写、搜索与目标。
- 快照：`core/harness/snapshot.py:53 Snapshotter` 供回滚/差异；执行状态与事件通过 `ExecutionRegistry` 与 `EventRepository` 关联。
- 恢复边界：
  - `ApprovalService.request` 会写 `approvals` 行并轮询，使**审批决定**可跨进程；但等待者仍是进程内 `asyncio.Future`（`approval_service.py:42-43,71-81`），执行器进程死亡后 Turn 被 `TurnService.recover_orphaned_execution` 中断。
  - `docs/HITL_SUSPEND_RESUME.md` 首行即 `Status: design proposal · 2026-12-02`，右侧描述的挂起/恢复表与恢复协调器属于提案，源码中未发现。
  - `WorkflowService.recover_incomplete`（`core/application/workflow_service.py:456`）重启时将未完成运行标为 `WORKFLOW_INTERRUPTED`（:473、:582），保留 checkpoint 供显式重试，属于 fail-closed 而非自动续跑。

### 5.4 Provider 与模型

- 统一接口：`core/providers/base.py:105 LLMResponse`、`:141 GenerationSettings`、`:152 LLMProvider`；连接解析 `profiles.py:36 ResolvedConnection`、`:105 ConnectionResolver`；目录 `catalog_service.py:116 ModelCatalogService`；凭据 `credentials.py:48 CredentialStore`；出站策略 `egress.py:87 EgressPolicy`。
- 已注册 Provider（`core/providers/registry.py`）：`custom`、`openrouter`、`requesty`、`opper`、`forge`、`bedrock`、`anthropic`、`openai`、`deepseek`、`gemini`、`zhipu`、`dashscope`、`minimax`、`vllm`、`ollama`。
- 已覆盖流式、工具调用、推理、图片输入、上下文/输出限制、重试、超时、OAuth 与模型发现（`oauth.py`、`model_compat.py`、`protocol_config.py`、`timeouts.py`、`openai_responses/`）。
- **未发现**：按任务角色/复杂度的一等 Model Router、预算账本（Token/时间/工具次数/成本）、动态降级与成本治理；`core/application/turn_usage.py`、`token_meter.py` 存在计量能力，但不等于预算路由器。

### 5.5 工具、Skills、Memory、MCP、插件

- 内置工具目录 `core/harness/tools/`：`background`、`diagnostics`、`files`、`goal`、`notebook`、`patch`、`plan`、`replace`、`run_steps`、`search`、`shell`、`spawn_agent`、`user_input`、`web`、`web_search`。
- 运行时工具接口与 MCP 包装：`core/agent_runtime/tools/registry.py:14 ToolRegistry`、`mcp.py:55 MCPToolWrapper`；MCP 运行时/解析/探针/OAuth 在 `core/mcp/`（`runtime.py`、`resolver.py`、`probe.py`、`tools.py`、`tool_baseline.py`、`presets.json` 内置 `playwright`、`github`、`figma` 等 16 个预设）。
- Skills：`core/harness/skills.py:29 SkillRegistry`、`:122 SkillTool`；`core/skills/` 提供发现、聚合、能力、管理、监控与内置技能；`core/plugins/` 提供插件宿主与 skill provider。
- Memory：`core/harness/memory.py` 提供项目/用户指令加载、记忆索引、topic 检索、压缩摘要与 `:1139 MemoryTool`。它偏“指令/笔记/上下文记忆”，未发现独立长期经验检索服务。
- 浏览器自动化：Playwright 仅通过 MCP 预设与内置 `webapp-testing` Skill（`core/skills/builtin/webapp-testing/`）接入；桌面端 `@playwright/test` 只用于 E2E 测试。
- **未发现**第一方 Windows UI Automation / 屏幕截图 / OCR / 鼠标键盘执行引擎（全仓库源码检索 `uiautomation|pywinauto|win32gui|computer_use|ComputerUse` 无命中）。

### 5.6 安全与治理

- 权限与审批：`PermissionEngine`、`ApprovalService`、`approval_scope.py`、`approval.py`、`risk_evaluator.py`、`exec_policy.py`、`command_guard.py`、`policy.py`、`automation_permission_policy.py`。
- 沙箱：`core/harness/sandbox.py` 后端分派；macOS seatbelt、Linux bwrap；`core/harness/windows_sandbox.py` 文件头明确说明 Windows 仅提供 Job Object **进程树隔离与生命周期保证**，没有用户态写围栏，写限制仍依赖显式审批。
- 凭据与网络：`CredentialStore`、`EgressPolicy`、`core/network/`、`core/private_storage.py`（私有目录 ACL 硬化）。
- 审计：事件账本与执行记录落 SQLite；未发现覆盖所有工具的统一安全审计视图、Emergency Stop 全局开关和独立隐私过滤器。

## 6. 能力判定矩阵

| 能力 | 判定 | 依据 |
| --- | --- | --- |
| 独立后台 App Server 与多客户端 | 已实现 | `ServiceHost`、`AppServer`、服务生命周期测试 3 passed |
| Turn 执行、中断、审批、队列/steer | 已实现 | `TurnService` 与 112 个 RPC 方法 |
| 跨进程执行所有权与孤儿回收 | 已实现 | `ExecutionCoordinator` 10 passed、协调集成 8 passed、跨进程审批 7 passed |
| 审批决定跨进程，但 Turn 跨重启挂起恢复 | 部分实现 / 未实现 | `ApprovalService` Future + `HITL_SUSPEND_RESUME.md` design proposal |
| Workflow checkpoint 落盘 | 部分实现 | `WorkflowService`；重启 fail-closed 标 `WORKFLOW_INTERRUPTED` |
| 多 Provider 与统一模型适配 | 已实现 | `registry.py`、`base.py`、`profiles.py` |
| 多模型角色路由、预算与成本治理 | 未发现 / 部分计量 | 无 Router/预算账本组件；仅有 usage/token meter |
| 通用桌面 Computer Use（UIA/截图/键鼠） | 未发现 | 源码检索无第一方实现；仅 MCP Playwright |
| Skills、插件、MCP、Memory 工具 | 已实现 | `core/skills`、`core/plugins`、`core/mcp`、`core/harness/memory.py` |
| 规则验证与证据记录 | 部分实现 | `GoalCheckSpec`/`RuleBasedVerifier`/`CompletionGate`/`EvidenceLedger` |
| 通用 Verifier / Recovery Manager | 未发现 | 仅有 Goal 规则验证与失败测试；无独立恢复管理器 |
| 后台任务中心 UI / 权限管理中心 UI | 部分实现 | `desktop/src/features/{execution,inspector,management,automation,goal,...}`；无桌面预览/Computer Use 面板 |

## 7. 与目标架构的关系

- 现有系统已经具备目标架构的骨架：独立 App Server（Agent Host）、应用层协调器、SQLite + JSONL 持久化、Provider 适配、工具注册表、权限审批和桌面 RPC。
- **必须复用而非重建**：`ServiceHost`/`AppServer`/`RpcPeer`、`DeepCodeApplication`、`TurnService`、`ExecutionCoordinator`/`ExecutionRegistry`、`ApprovalService`、`SessionStore`、`Database`/相关 Repository、`LLMProvider` 与 `ConnectionResolver`、`ToolRegistry`、`PermissionEngine`、`AgentRunner`、`Goal*` 与 `EvidenceLedger`、`desktop/src-tauri/src/sidecar.rs`。
- 目标形态、接口演进与验收门见 `ARCHITECTURE_TARGET.md`；差异与风险见 `TECHNICAL_DEBT.md`；迁移阶段见 `MIGRATION_PLAN.md`。

## 8. 证据文件索引

- 源码符号：本文件所引路径与行号均由本轮检索确认（如 `ExecutionRegistry` 实际位于 `execution_registry.py:17`）。
- 测试日志（位于 `C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\`）：`dc01-pytest-collect.txt`、`dc01-pytest-coordination-integration.txt`、`dc01-pytest-coordinator.txt`、`dc01-pytest-cross-process-approval.txt`、`dc01-pytest-workflow-service.txt`、`dc01-pytest-service-lifecycle.txt`、`dc01-pytest-websocket.txt`、`dc01-pytest-remaining-core.txt`。
- 构建与前端验证：见 `BUILD_BASELINE.md`。
