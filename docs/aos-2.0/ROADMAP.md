# Roadmap：DeepCode Agent OS 2.0

> 更新日期：2026-12-15 · 基线：源码 `2.4.0`，DC-01B 代码验证提交 `ebd5003` · 文档状态以实际交付证据为准。
> 本路线图只覆盖总控 Prompt 已提供的 01–08.1；8.2 及之后内容在提供的附件中截断，暂不排期、不臆造。

## 1. 里程碑总览

| 里程碑 | 任务 ID | 状态 | 前置依赖 | 核心结果 | 验收摘要 |
| --- | --- | --- | --- | --- | --- |
| 源码基线与架构审计 | DC-01 | **已完成（文档审计）** | 无 | 六份审计文档 + 原始测试日志 + 任务卡 | 论断可定位到源码符号；区分已实现/提案/未验证；附件截断与 Windows 限制已记录 |
| 基线固化 | DC-01B（M0） | **已完成（自动化验收）** | DC-01 | 依赖/红灯治理后的可复现全量基线 | 4314 tests：4138 passed / 176 skipped / 0 failed；Desktop 14 项质量门通过；干净机安装与人工签署另列未验证 |
| 可恢复执行与跨重启审批 | DC-02（M1） | 待办 | DC-01、建议先做 DC-01B | `run_suspensions`、恢复快照、`ResumeCoordinator`、幂等恢复 | 杀 worker→跨进程审批→续跑同一 Turn；重复 resume 幂等；权限变化拒绝恢复；不重放非幂等副作用 |
| 后台任务、队列与诊断 UI | DC-06（M2） | 待办（范围待细化） | DC-02 | 持久化任务队列、优先级/并发、后台任务中心、诊断面板 | 客户端退出不丢任务；事件重放可还原；并发上限与取消有测试 |
| 统一模型能力、角色路由与预算 | DC-03（M3） | 待办 | DC-01B；可与 DC-02 并行设计，落地依赖 M1 预算事件 | 能力元数据、`ModelRouter`、`BudgetPolicy`、角色画像 | 路由不丢状态；预算超限可暂停/终止；简单任务直通；无无控循环 |
| 独立 Verifier 与证据绑定 | DC-05（M4） | 待办 | DC-02、DC-03 | `VerificationReport`、统一验证编排、`RecoveryPlanner` | 模型自述不能替代实际检查；证据缺失不得完成；恢复有上限 |
| Computer Use / Browser Use 执行层 | DC-04（M5） | 待办 | DC-02、DC-03、DC-06 与安全策略评审 | `ExecutionBackend`、L1–L6 后端、截图/DPI、人工接管 | 多后端独立测试；全部经权限审批；Windows 边界如实；默认仅 L1 |
| 生态与治理硬化 | 后续 | 待办 | M2–M5 | 应用适配器、经验记忆、Emergency Stop、隐私过滤、更新签名 | 安全审计与独立测试通过；更新端点配置后启用 |

## 2. 已完成：DC-01 / DC-01B 证据链

- 文档：`ARCHITECTURE_CURRENT.md`、`ARCHITECTURE_TARGET.md`、`TECHNICAL_DEBT.md`、`BUILD_BASELINE.md`、`MIGRATION_PLAN.md`、`ROADMAP.md`（均位于 `docs/aos-2.0/`），以及 `TASKS.md`。
- Python（DC-01 历史）：收集 `4310 tests`；定向套件识别 Anthropic SDK、Windows 换行/PID/符号链接/shell 与 sandbox 启动问题。
- Python（DC-01B 最终）：绑定 `ebd5003` 收集并执行 `4314 tests`，`4138 passed / 176 skipped / 0 failed / 0 errors`；20 个批次节点无缺失；跳过来源逐项归档。
- Desktop：隔离副本 `npm ci`、`check:version`、`check:tauri`、`check:protocol`、`typecheck`、`lint`、`vitest 63 files / 448 tests`、`vite build`、sidecar 构建、Tauri NSIS 打包、`cargo test 5 passed`、`clippy`、`fmt --check` 全部通过。
- DC-01B 最终构建产物：`DeepCode_0.1.0_x64-setup.exe`（29,767,740 bytes，SHA256 `b008acc4fbe7592e0652e53aa3011e08796cb8ea9a617c73da2d1f7ef61d7b8f`），仍只在隔离目录构建，未安装执行。
- 未验证：干净 Windows 机器安装与运行、真实账号/模型/支付/更新端到端链路、人工签署；均不宣称完成。

## 3. 下一步优先级（建议执行顺序）

### P0 — 立刻可做（无需新决策）

1. **DC-02 设计评审 + 契约测试**：以 `docs/HITL_SUSPEND_RESUME.md` 为基础确认 `run_suspensions` 最小字段与恢复快照边界；编写跨重启审批的失败测试。

### P1 — 架构地基

2. **DC-02 实现**：`SuspensionService` + `ResumeCoordinator`，与 `ApprovalService`/`TurnService`/`ExecutionCoordinator` 融合。
3. **DC-03 能力契约**：与 DC-02 并行设计能力元数据与预算事件格式，避免后补字段破坏协议。
4. **DC-06 最小投影**：复用事件表与 `event/replay`，先做可读状态与诊断，再做 UI 打磨。

### P2 — 高风险新能力

5. **DC-04 Computer Use**：必须等持久化挂起、预算与安全边界（TD-03 策略）明确后启动；按 L1→L2→L3→L5/L6 逐级交付。
6. **DC-05 Verifier/Recovery**：与 M1/M3 接口对齐后交付。
7. **应用适配器与治理硬化**：按真实使用场景增量添加，不预置无法运行的占位。

## 4. 缺口（需要用户后续补充或决策的事项）

| 事项 | 现状 | 对路线图的影响 |
| --- | --- | --- |
| 总控 Prompt 8.2 及之后 | 附件在 8.1“截图版本管理”处结束（共 421 行） | 无法为桌面感知后续条目、Computer Use 其余细节排验收标准；需用户补充全文 |
| 正式 Git 工作区 / 发布基线 | **已解决**：`e79c8de` tag `dc01-baseline-2.4.0`；`ebd5003` 为代码验证提交 | 后续迁移可按提交与证据链回溯 |
| 产品版本轨 | Python `2.4.0`、Desktop `0.1.0`、本机安装版 `0.8.3`（另一形态） | 需明确 AOS 2.0 发布版本号与面向用户的安装形态 |
| Anthropic SDK 目标版本 | **已解决**：Provider 兼容 `0.116.0` 与 `2.21.0`，两组各 53 passed | 后续仍建议 CI 同时覆盖区间边界 |
| Windows 安全边界接受度 | 当前仅 Job Object，无写围栏/网络隔离 | 决定 Computer Use 在 Windows 上的审批策略与是否投入受限令牌后端 |

## 5. 完成定义（Definition of Done）

一个任务可标记“已完成”仅当：

1. 任务卡状态与执行记录已更新；
2. 代码/文档/产物有真实路径与可复现证据；
3. 新功能有自动化测试且相关回归通过；失败项如实列出；
4. 未引入第二套重复的 Runtime / Provider / Tool Broker；
5. 用户要求的交付形态已验证（例如安装包需实际安装或明确标注未执行）；
6. 计划、提案与已实现能力在文档中明确区分。
