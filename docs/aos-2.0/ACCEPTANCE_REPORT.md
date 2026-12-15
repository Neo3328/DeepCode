# DC-01 / DC-01B 验收检验报告

> 验收日期：2026-12-15（Asia/Shanghai）  
> 源码基线：`DeepCode-main` 源码快照，`core/version.py` = `2.4.0`  
> 本报告区分：本轮实时复测、归档测试证据、已知失败、未验证项。  
> DC-01B 尚未开始实施；本文同时给出其可执行的验收门，不把计划当作已完成结果。

## 1. 验收结论

| 范围 | 结论 | 说明 |
| --- | --- | --- |
| DC-01 源码基线与架构审计 | **通过** | 六份审计文档和任务卡已落盘；1181 个原始文件未改动；关键论断有源码、构建或测试证据 |
| DeepCode MCP / 公网隧道恢复 | **条件通过** | 冷启动后本地 Bridge、Named Tunnel、`initialize` 与 `tools/list` 均通过；公网健康探针 4/5 成功，出现 1 次瞬时 502，重试后恢复 |
| DC-01B 基线固化 | **未开始 / 未通过验收** | 无业务源码修改；Anthropic 3 项、CRLF 1 项、Windows PID 3 项、Windows sandbox/shell/symlink 4 项失败仍待处理 |
| DC-02 可恢复执行 | **未启动** | DC-01B 和恢复契约评审尚未完成，不满足进入实现阶段的前置条件 |

**总判定：** DC-01 审计成果可验收；连接恢复功能可用但存在公网链路波动风险；DC-01B 尚不具备“已完成”条件。

## 2. 本轮实时复测结果

复测时间：2026-12-15 17:07–17:10 +08:00。

| ID | 检验项 | 方法 | 结果 | 结论 |
| --- | --- | --- | --- | --- |
| ACC-01 | 源码快照完整性 | 将 `DeepCode-source-main.zip` 的 1181 个文件与 `DeepCode-main` 逐文件 SHA-256 对比 | `changed=0`、`missing=0`、原始文件均未改动 | PASS |
| ACC-02 | 审计文档落地 | 检查 `docs/aos-2.0/` 六份审计文档与任务卡 | 原快照之外共有 7 个审计文件，均存在；本报告与矩阵是随后新增的验收产物（当前共 9 个额外非缓存文件） | PASS |
| ACC-03 | Git 基线固化 | 检查 `.git` 与版本锚点 | 工作区无 `.git`，无 commit/tag | **FAIL（DC-01B-01 待办）** |
| ACC-04 | Bridge 配置 | 解析 `settings.json` 与 `config.toml` | JSON/TOML 解析成功；`cloudflare-named`、域名、端口、URL 均匹配；`[mcp_servers.deepcode]` 仅 1 处 | PASS |
| ACC-05 | 隧道令牌持久化 | 通过扩展 SecretStorage 密钥解密回读 | `secret_roundtrip=True`；globalState 域名为 `mcp.neooxy.ccwu.cc` | PASS |
| ACC-06 | 安装版扩展未被补丁修改 | 比较当前 `extension.js` 与恢复前备份 SHA-256 | 两侧均为 `C543778B80B766C25A1B6D09236777317280901748BDFB0CC98AB1A3F63D4424` | PASS |
| ACC-07 | 本地 Bridge 健康 | 连续 5 次请求 `127.0.0.1:62479/healthz/<routeToken>` | **5/5 返回 HTTP 200**；返回 `deepcode-bridge 0.8.2` | PASS |
| ACC-08 | 冷启动后自动恢复 | DeepCode 于 16:36 退出后重新启动，观察监听与扩展日志 | 6 秒内恢复 `62479` 监听；日志确认 Named Tunnel 启动并验证公网健康 | PASS |
| ACC-09 | 公网健康稳定性 | 经 Clash 连续 5 次请求 `https://mcp.neooxy.ccwu.cc/healthz/<routeToken>` | **4/5 返回 HTTP 200**；第 1 次返回 502，后续 4 次 200；重启期间另见 QUIC 重连与 TLS 瞬时失败 | **PASS WITH NOTE** |
| ACC-10 | 公网 MCP 协议握手 | 实际 POST `initialize`、`notifications/initialized`、`tools/list` | `initialize` HTTP 200，`serverInfo.name=deepcode-bridge`，版本 `0.8.2`；`tools/list` HTTP 200，**35 个工具**（基础 17 个 + Computer Use 18 个） | PASS（首次超时后重试成功） |

### 2.1 公网链路观察

- 重启窗口内出现过一次 TLS/握手超时和一次 502；重试后恢复。
- `cloudflared` 日志可见 QUIC 连接超时、重连及重新注册连接。
- 当前机器直连公网域名被重置，经本机 Clash `127.0.0.1:7897` 才成功；因此该波动至少部分来自本机网络/代理链路，不应误判为 Bridge MCP 实现缺陷。
- 这不抹去稳定性问题：公网 5 次探针未达到 5/5。恢复公网高可用或确认可接受的重试策略前，建议将公网链路标记为“可用但有波动”。

## 3. 归档测试证据核对

以下结果来自 `C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\` 下的原始日志和 `BUILD_BASELINE.md`；本轮核对了日志文件存在性、产物大小与哈希，未重新跑完长套件。

| ID | 检验项 | 证据 | 结果 | 结论 |
| --- | --- | --- | --- | --- |
| ACC-11 | Python 定向基线 | `dc01-pytest-coordinator.txt`、`...coordination-integration...`、`...cross-process-approval...`、`...service-lifecycle...`、`...workflow-service...`、`...websocket...`、`...remaining-core...` | 定向合计 **383 passed, 11 failed, 67 skipped**；协调器 10、协调集成 8、跨进程审批 7、服务生命周期 3 均通过 | **条件通过（保留失败）** |
| ACC-12 | Desktop 质量门 | 隔离副本 `DeepCode_0.1.0_x64-setup.exe` 构建记录 | `check:version`、`check:tauri`、`check:protocol`、`typecheck`、`lint`、Vitest 448 tests、Vite build、sidecar、Tauri NSIS、Cargo 5 tests、clippy、fmt 均通过 | PASS（归档证据） |
| ACC-13 | 安装包产物完整性 | 重新计算现有 NSIS 产物哈希 | 文件存在；`29,764,997` bytes；SHA-256 `D060B72568F82116D8CECF6BDDE686635B423D331077C99240FD4D0339C108A6`，与基线一致 | PASS |
| ACC-14 | 全量 Python 回归 | 检查测试收集与执行日志 | 已收集 `4310 tests`，但未完成全量执行；`dc01-pytest-core.txt` 仅到 17%，不能当完整结果 | **NOT VERIFIED** |
| ACC-15 | 干净机器安装与真实运行 | 检查执行记录 | 安装器未安装到干净环境；真实账号、模型、支付、更新 E2E 未验证 | **NOT VERIFIED** |

### 3.1 已确认的失败项

1. **Anthropic Provider（3 项）**：`anthropic 2.21.0` 下同时传 `api_key` 与 `auth_token=""`，触发参数互斥错误；sidecar 锁为 `0.116.0`。
2. **Windows 工作流 CRLF（1 项）**：测试期望 `verified output\n`，实际 `verified output\r\n`。
3. **WebSocket PID 假设（3 项）**：服务记录的 PID 与 `Popen.pid` 不同；需核对真实执行进程所有权，不能只删断言。
4. **Windows Goal 检查 / sandbox（2 项）**：沙箱 `WinError 2`、exit 127；Goal 命令把 Windows 路径交给 bash。
5. **符号链接权限（2 项）**：`WinError 1314`，当前用户无创建符号链接权限；必须保留安全语义，记录平台限制，不能删除安全测试。
6. **配置告警**：`pytest-asyncio` 未显式设置 `asyncio_default_fixture_loop_scope`。

## 4. DC-01B 验收检验套件

以下六组是 DC-01B 的验收门；每组必须留存命令、输出和文件哈希，不能用“人工看起来正常”替代。

| ID | 检验目标 | 必做检验 | 通过标准 | 当前状态 |
| --- | --- | --- | --- | --- |
| DC-01B-01 | 固化源码及依赖基线 | 建立/确认正式 Git 工作区；冻结基线 commit/tag；生成文件清单与哈希；保留现有修改备份 | `.git` 可追溯；基线 tag/commit 存在；变更清单可审计；`git status --porcelain` 结果与计划一致 | **PENDING**；当前无 `.git` |
| DC-01B-02 | 修复 Anthropic Provider 兼容 | 确认目标 SDK 版本；调整凭证传参或依赖约束；运行 provider、版本、协议组合测试 | 组合测试 **0 failed**；根依赖与 sidecar lock 策略一致；鉴权与错误投影回归通过 | **PENDING**；当前 3 failed |
| DC-01B-03 | 修复 Windows 工作流换行 | 明确预览文本换行契约；处理输出边界；在 Windows 复跑 `test_workflow_service.py` | 该套件全部通过；不对二进制内容误做文本归一化；有跨平台说明 | **PENDING**；当前 1 failed |
| DC-01B-04 | 修复 WebSocket PID 假设 | 追踪服务进程与子进程 PID 语义；让断言绑定真实执行所有者；复跑三个崩溃场景 | 3 个场景全过；崩溃后不重复执行既有副作用；不降低幂等性断言 | **PENDING**；当前 3 failed |
| DC-01B-05 | 处理 Windows sandbox 与权限边界 | 修复沙箱启动与 shell 路径；符号链接做能力探测并在无权限环境明确跳过；保留安全测试 | Windows sandbox 缺陷修复；symlink 仅按环境能力跳过且记录 `WinError 1314`；禁止删除或淡化安全测试 | **PENDING**；当前 4 failed |
| DC-01B-06 | 完成回归与交付报告 | 在锁定环境运行全量 pytest 并归档 JUnit；复跑 Desktop 质量门、sidecar、Tauri 构建；输出版本/命令/哈希 | 全量结果可复现；无未说明新失败；skip 均有原因；报告包含环境和产物哈希；不把未执行写成通过 | **PENDING**；当前仅定向运行 |

### 4.1 DC-01B 完成判定

DC-01B 只有同时满足以下条件才可通过：

1. ACC-03（Git 基线）由 FAIL 变为 PASS；
2. DC-01B-02 至 DC-01B-05 的已知失败均有修复或经评审的明确平台 skip；
3. DC-01B-06 全量 pytest 和桌面构建有可复现原始证据；
4. 未删除安全测试、未降低幂等性/权限边界、未引入重复 Runtime；
5. `TASKS.md` 与 `TECHNICAL_DEBT.md` 状态与证据一致；
6. 公网 MCP 验收至少达到约定稳定性阈值（建议连续 10 次请求 10/10；若受外部代理影响，须单独记录并复验）。

## 5. 复验命令

在 Git Bash（`D:/Git/bin/bash.exe`）中使用以下命令；路径按本机固定。

```bash
cd /c/Users/33286/WorkBuddy/2026-12-14-16-51-24/DeepCode-main

# Python 定向基线
/c/Users/33286/WorkBuddy/2026-12-14-16-51-24/dc01-venv/Scripts/python.exe -m pytest -q \
  tests/application/test_execution_coordinator.py \
  tests/application/test_execution_coordination_integration.py \
  tests/application/test_cross_process_approval.py \
  tests/application/test_workflow_service.py \
  tests/app_server/test_websocket.py \
  tests/test_goal_checks.py tests/test_harness_permissions.py tests/test_harness_sandbox.py

# Desktop 质量门（隔离副本；按 BUILD_BASELINE.md 先执行 npm ci / setup:sidecar）
cd /d/UserData/Temp/deepcode-dc01-desktop-copy/desktop
npm run check:version && npm run check:tauri && npm run check:protocol
npm run typecheck && npm run lint && npm test && npm run build
```

```powershell
# 本地与公网健康检查（<routeToken> 从扩展/配置中读取，不在报告中明文保存）
curl.exe --noproxy '*' "http://127.0.0.1:62479/healthz/<routeToken>"
curl.exe -x http://127.0.0.1:7897 --ssl-no-revoke "https://mcp.neooxy.ccwu.cc/healthz/<routeToken>"

# 安装包产物核对
Get-FileHash -Algorithm SHA256 -LiteralPath `
  'D:\UserData\Temp\deepcode-dc01-desktop-copy\desktop\src-tauri\target\release\bundle\nsis\DeepCode_0.1.0_x64-setup.exe'
```

## 6. 证据索引

- 审计文档：`C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\DeepCode-main\docs\aos-2.0\`
- 原始测试日志：`C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01-pytest-*.txt`
- 桌面隔离构建：`D:\UserData\Temp\deepcode-dc01-desktop-copy\desktop\`
- 基线构建说明：`C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\DeepCode-main\docs\aos-2.0\BUILD_BASELINE.md`
- 技术债清单：`C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\DeepCode-main\docs\aos-2.0\TECHNICAL_DEBT.md`
- 隧道配置与备份：`C:\Users\33286\.cloudflared\config.yml`、`D:\UserData\Temp\deepcode-tunnel-probe\backup-20261215-162431\`
- 本轮 MCP 探针输出：`D:\UserData\Temp\deepcode-tunnel-probe\public-tools.json`、`local-tools.json`
- 最新扩展日志：`C:\Users\33286\AppData\Roaming\DeepCode\logs\20261215T170731\window1\exthost\output_logging_20261215T170733\1-DeepCode.log`

## 7. 签署

| 角色 | 结论 | 日期 |
| --- | --- | --- |
| 自动验收检查 | DC-01 通过；MCP 条件通过；DC-01B 未开始 | 2026-12-15 |
| 项目负责人人工确认 | 待确认 | — |

> 本报告不替代 DC-01B 的代码修复与回归结果；任何修复完成后，应按第 4 节逐项更新状态并重新归档证据。
