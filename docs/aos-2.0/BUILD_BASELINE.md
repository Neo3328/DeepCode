# 构建与测试基线

> 审计任务：`DC-01` / `DC-01B` · 日期：2026-12-15 · 宿主：Windows（PowerShell 7），时区 Asia/Shanghai。
> 当前结论绑定代码验证提交 `ebd5003a91996cf2a75814597c23806df0e88543`；原始 DC-01 失败记录保留为历史对照，不覆盖最终复验结果。
> 所有复现命令按总控 Prompt 3.2 以 **Bash** 语法书写；Windows 本机实测时，`C:\Windows\System32\bash.exe` 无可用 WSL 发行版，`D:\Git\bin\bash.exe`（Git Bash / MINGW64）可用且返回 `bash-ok`。

## 1. 工作区与隔离原则

- 源码工作区：`C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\DeepCode-main`；原始快照由 `e79c8de` / tag `dc01-baseline-2.4.0` 固化，Python 版本 `2.4.0`。DC-01B 修改提交为 `afd3f8d`、`f747bfe`、`ebd5003`。
- 为不修改正式目录，Node 依赖安装、sidecar 构建与 Tauri 打包在隔离副本 `D:\UserData\Temp\dc01b-build` 完成；最终 Python 测试使用 `...\dc01b-venv`，原始 DC-01 使用 `dc01-venv` 与 `deepcode-aos-audit-venv-20261215`。
- 最终代码验证前后工作树 clean；随后只更新 `docs/aos-2.0/` 验收记录。`D:\DeepCode` 安装目录未被写入。
- **未写入**：`D:\DeepCode` 安装目录、账号、支付订单与用户数据；公网隧道仅执行健康/协议读取探针，并观察安装版重启后的自动恢复，未修改隧道配置。

## 2. 工具链实测版本

| 工具 | 版本 | 来源 |
| --- | --- | --- |
| Python | 3.13.17 | `python --version` |
| Node.js | v24.19.0 | `node --version`（CI 使用 Node 22，见 `.github/workflows/desktop-ci.yml`） |
| npm | 11.17.0 | `npm --version` |
| rustc / cargo | 1.99.1 | `rustc --version`、`cargo --version`；`rust-toolchain.toml` 为 stable + clippy + rustfmt |
| Tauri CLI | 2.12.4 | `desktop/node_modules/.bin/tauri --version` |
| Git | 2.56.1.windows.2 | `git --version` |
| Git Bash | MINGW64_NT-10.0-26200 | `D:/Git/bin/bash.exe -lc 'echo bash-ok; uname -s'` |
| WSL | 不可用 | `C:/Windows/System32/bash.exe -lc ...` 报未安装 WSL 发行版 |

## 3. 依赖与构建入口

| 范围 | 清单 / 锁文件 | 入口命令（Bash） |
| --- | --- | --- |
| Python 核心 | `pyproject.toml`、`requirements.txt`、`uv.lock`、`scripts/ci/requirements.lock` | `python -m pytest`；`ruff check .`（配置在 `pyproject.toml`） |
| Desktop 前端 | `desktop/package.json`、`desktop/package-lock.json` | `cd desktop && npm ci`；`npm run typecheck`、`npm run lint`、`npm test`、`npm run build` |
| 协议一致性 | `protocol/app-server.schema.json` → 生成 TS 类型 | `cd desktop && npm run check:protocol` |
| sidecar | `desktop/sidecar-requirements.in/.lock`、`desktop/scripts/setup-sidecar-env.py`、`build-sidecar.py` | `cd desktop && npm run setup:sidecar && npm run build:sidecar` |
| Tauri | `desktop/src-tauri/Cargo.toml`、`Cargo.lock`、`tauri.conf.json` | `cd desktop && npm run tauri:build -- --bundles nsis` |
| CI 依据 | `.github/workflows/python-ci.yml`、`desktop-ci.yml`、`release-desktop.yml` | 见对应 workflow |

注意：根 `requirements.txt` 对 Anthropic SDK 仅有下限 `anthropic>=0.40.0`；sidecar lock 固定 `anthropic==0.116.0`。DC-01B 已让 Provider 同时兼容 `0.116.0` 与 `2.21.0`（两组各 53 passed），不再依赖单一 SDK 构造参数；根依赖未额外上锁，仍按兼容区间验证。

## 4. Python 测试实测

### 4.1 DC-01B 最终结果（当前结论）

- 环境：`dc01b-venv`，Python `3.12.13`、pytest `9.1.1`、pytest-asyncio `1.4.0`、Anthropic `0.116.0`，`pip check` 通过。
- 绑定提交：`ebd5003a91996cf2a75814597c23806df0e88543`，Git tree `63e3e882ab47ee7618242f624c07bbeb77d658c0`。
- 收集与覆盖：`4314 tests collected`；20 个顺序隔离批次，逐节点清单无缺失；JUnit 合计 `tests=4314, failures=0, errors=0, skipped=176`。
- 最终结果：**4138 passed、176 skipped、0 failed、0 errors**，运行 18:57:04–19:50:29 +08:00（约 3204.8 秒）。
- 跳过构成：83 个 `WinError 1314` 符号链接权限、6 个其他符号链接平台边界；其余为 macOS seatbelt/LaunchAgent、POSIX 权限/PTY/fcntl、POSIX shell 脚本、未启用写围栏后端或可选 `tiktoken` 等；均保留明确原因。
- 首次绑定 `f747bfe` 的全量结果为 `4136 passed / 176 skipped / 2 failed`；最小修复提交 `ebd5003` 后全量重跑通过。该次运行初版 `summary.json` 未纳入失败的 `batch-10`，失败总数按 20 份批次日志汇总。失败证据保留在 `...\dc01b-evidence\final-f747bfe\`，最终证据在 `...\final-ebd5003\`。
- 双 SDK Provider 矩阵：`anthropic 0.116.0` 与 `2.21.0` 各 **53 passed**（`provider-locked.log`、`provider-221.log`）。
- Ruff 未安装于该隔离 venv，`ruff check` 标为 **NOT VERIFIED**；全部改动 Python 文件 `py_compile` 通过。

### 4.2 DC-01 原始基线（历史记录）

测试解释器：`C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01-venv\Scripts\python.exe`（pytest 9.2.0、pytest-asyncio 1.5.0、anthropic 2.21.0）。日志位于 `C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\`。

| 套件 / 命令 | 结果 | 日志 | 说明 |
| --- | --- | --- | --- |
| `python -m pytest --collect-only -q` | **4310 tests collected in 15.96s** | `dc01-pytest-collect.txt` | 仅收集，不代表通过 |
| `tests/application/test_execution_coordinator.py` | **10 passed in 10.57s** | `dc01-pytest-coordinator.txt` | 协调器核心 |
| `tests/application/test_execution_coordination_integration.py` | **8 passed in 31.96s** | `dc01-pytest-coordination-integration.txt` | 执行协调集成 |
| `tests/application/test_cross_process_approval.py` | **7 passed in 22.39s** | `dc01-pytest-cross-process-approval.txt` | 审批决定跨进程 |
| `tests/application/test_service_lifecycle.py` | **3 passed in 6.12s** | `dc01-pytest-service-lifecycle.txt` | 服务生命周期 |
| `tests/test_version_metadata.py tests/contract/test_protocol_schema.py tests/test_provider_protocols.py` | **50 passed, 3 failed in 26.86s** | 终端输出（摘要） | 3 项均为 Anthropic SDK `api_key` 与 `auth_token` 互斥报错：`test_anthropic_wire_keeps_selected_key_and_capability_overrides[None]`、`[False]`、`test_echoed_http_credentials_are_removed_before_error_projection[anthropic]` |
| `tests/application/test_workflow_service.py` | **18 passed, 1 failed in 54.73s** | `dc01-pytest-workflow-service.txt` | 失败：`test_completed_workflow_projects_progress_and_bounded_artifact` 断言 `"verified output\n"`，Windows 实际 `"verified output\r\n"` |
| `tests/app_server/test_websocket.py` | **16 passed, 3 failed in 37.88s** | `dc01-pytest-websocket.txt` | 3 项 `test_process_crash_interrupts_running_work_without_repeating_it[None/pending/accepted]` 断言 PID：服务记录 `41428` ≠ Popen `26424` |
| `tests/test_goal_checks.py tests/test_harness_permissions.py tests/test_harness_sandbox.py` 等剩余核心集合 | **271 passed, 4 failed, 67 skipped in 96.86s** | `dc01-pytest-remaining-core.txt` | 4 项失败：`test_a_check_that_leaves_a_process_behind_still_reports_its_exit`（`deepcode-windows-sandbox: failed to start: [WinError 2]`，exit 127）；`test_a_failing_stage_fails_a_piped_check`（`cli/goal_runner.py:281` 判定命令含 shell 语法且 `\` 在 bash 中非路径分隔符）；两项 symlink 测试 `WinError 1314`（当前用户无创建符号链接权限） |

其他记录：

- `dc01-pytest-core.txt` 是中途截取的运行输出（仅到 17%，含失败），**不作为完整结果引用**。
- 所有异步套件日志都出现 `pytest-asyncio` 的 `asyncio_default_fixture_loop_scope` 未设置告警。
- 未取得全量 4310 条的完整通过/失败结果，属于本轮未验证项。

## 5. Desktop 验证实测（隔离副本）

### 5.1 DC-01B 最终重建（当前结论）

工作目录：`D:\UserData\Temp\dc01b-build\desktop`。隔离树与源码树逐文件比较 1190 个 tracked files，`mismatches=0`；源码清单 SHA-256 `05ce06bfc191b9b067ef906071980221827a3384292db028ce527c339a294124`。

最终 14 个命令全部 exit 0：

- `npm ci --prefer-offline`、`setup:sidecar`、`check:version`、`check:tauri`、`check:protocol`、`typecheck`、`lint`；
- Vitest **63 files / 448 tests passed**；Vite build 通过；
- sidecar PyInstaller build 通过；venv 为 Python `3.12.13` + `anthropic 0.116.0`，`pip check` 通过；
- `cargo fmt --check`、`cargo test --locked`（**5 passed**）、`cargo clippy --all-targets -- -D warnings` 通过；
- Tauri NSIS 构建通过。首次环境 bootstrap 因 `py -3.12` 别名缺失而失败（`setup-attempt1.log`），显式指定 uv 管理的 Python 3.12.13 后最终重跑通过。

最终产物：

| 产物 | 大小 | SHA-256 |
| --- | ---: | --- |
| `build/sidecar/dist/deepcode-app-server/deepcode-app-server.exe` | 12,840,035 bytes | `266342bc60ba4f2a6ab7320da005b20c251e46f554a4c37fbffd6c48f7a710ac` |
| `src-tauri/target/release/deepcode-desktop.exe` | 14,539,264 bytes | `b152c6606b33ccebeeb8e72c9ad7de8995c3b5a5b42e5d3faf605249d12d8264` |
| `src-tauri/target/release/bundle/nsis/DeepCode_0.1.0_x64-setup.exe` | 29,767,740 bytes | `b008acc4fbe7592e0652e53aa3011e08796cb8ea9a617c73da2d1f7ef61d7b8f` |

sidecar 产物与 `src-tauri/target/release/app-server/deepcode-app-server.exe` 哈希一致（均 `266342bc...a710ac`）。以上仍只证明构建成功，未执行干净机安装。

### 5.2 DC-01 原始构建（历史记录）

工作目录：`D:\UserData\Temp\deepcode-dc01-desktop-copy\desktop`。

| 命令 | 结果 |
| --- | --- |
| `npm ci` + `npm run setup:sidecar` | 在隔离副本准备完成；`build/sidecar/.venv` 按 `sidecar-requirements.lock` 安装 |
| `npm run check:version` | 通过，输出 `0.1.0`（校验 `desktop/package.json`、`tauri.conf.json`、`Cargo.toml`） |
| `npm run check:tauri` | 通过：`Tauri plugin configuration is structurally valid.` |
| `npm run check:protocol` | 通过（`generate-protocol.mjs --check` 无差异） |
| `npm run typecheck` | 通过（`tsc --noEmit`） |
| `npm run lint` | 通过（`eslint .`，exit 0） |
| `npm test` | **63 test files passed（63）；448 tests passed（448）**；耗时 28.24s（Vitest 4.1.11） |
| `npm run build` | 通过；Vite 构建成功（5.50s），有 >500 kB chunk 警告（`editor.api-*.js` 约 2.51 MB） |
| `npm run build:sidecar` | 通过；产出 `build/sidecar/dist/deepcode-app-server/deepcode-app-server.exe`（12,838,976 bytes）及 `_internal/` |
| `npm run tauri:build -- --bundles nsis` | 通过；产出 `src-tauri/target/release/deepcode-desktop.exe` 与 NSIS 安装包 |
| `cargo test --manifest-path desktop/src-tauri/Cargo.toml` | **5 passed; 0 failed**（`sidecar::tests` 3 项、`diagnostics::tests` 2 项；main 0 tests） |
| `cargo clippy --all-targets -- -D warnings` | 通过，exit 0 |
| `cargo fmt --check` | 通过，exit 0 |

构建产物（仅核对文件存在、大小与哈希，**未执行安装器、未启动安装后的应用**）：

```text
D:\UserData\Temp\deepcode-dc01-desktop-copy\desktop\src-tauri\target\release\bundle\nsis\DeepCode_0.1.0_x64-setup.exe
size   = 29,764,997 bytes
sha256 = D060B72568F82116D8CECF6BDDE686635B423D331077C99240FD4D0339C108A6
```

## 6. Bash 复现命令（供后续阶段使用）

> 在 Windows 上使用 Git Bash：`D:/Git/bin/bash.exe -lc '...'`。以下假设位于仓库根目录。

```bash
# Python 测试环境（隔离）
python -m venv /d/UserData/Temp/deepcode-dc01-venv
source /d/UserData/Temp/deepcode-dc01-venv/Scripts/activate
python -m pip install -U pip
python -m pip install -r requirements.txt -r scripts/ci/requirements.lock pytest pytest-asyncio
python -m pytest --collect-only -q
python -m pytest -q tests/application/test_execution_coordinator.py \
  tests/application/test_execution_coordination_integration.py \
  tests/application/test_cross_process_approval.py

# Desktop 质量门（隔离副本，避免污染源码快照依赖）
cd desktop
npm ci
npm run check:version
npm run check:tauri
npm run check:protocol
npm run typecheck
npm run lint
npm test
npm run build

# sidecar 与 Tauri 打包
npm run setup:sidecar
npm run build:sidecar
npm run tauri:build -- --bundles nsis
cargo test --manifest-path src-tauri/Cargo.toml
cargo clippy --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
```

（`scripts/ci/requirements.lock` 与 `requirements.txt` 的实际安装组合以 CI workflow 为准。上述 Bash 块保留为原始环境搭建示意；DC-01B 最终证据由以下 PowerShell 命令在锁定目录复跑，原始脚本和输出位于 `dc01b-evidence`：）

```powershell
git checkout ebd5003a91996cf2a75814597c23806df0e88543

& 'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-venv\Scripts\python.exe' -X utf8 `
  'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-evidence\final_runner.py'
& 'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-venv\Scripts\python.exe' -X utf8 `
  'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-evidence\sync_build_source.py'
& 'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-venv\Scripts\python.exe' -X utf8 `
  'C:\Users\33286\WorkBuddy\2026-12-14-16-51-24\dc01b-evidence\run_final_build.py'
```

## 7. DC-01B 后仍未验证 / 已知限制

1. 最终全量 Python 已执行并归档 JUnit：4314 tests / 4138 passed / 176 skipped / 0 failed / 0 errors；跳过项为平台、符号链接权限、未启用写围栏后端或可选依赖边界，需要在对应平台单独复验。
2. 未在干净 Windows 机器上安装最终 `DeepCode_0.1.0_x64-setup.exe` 并启动验证；本轮只确认构建成功、sidecar 资源一致与产物哈希。
3. 未验证真实 sidecar 与 UI 运行时的账号/模型联网调用、桌面 UI 交互、支付或更新端点；公网 MCP 健康与协议探针不等同于业务 E2E。
4. WSL 不可用；所有 Bash 命令需通过 Git Bash 运行，Windows 原生路径与 bash 语义差异已在 TD-10/TD-20 记录。
5. Ruff 未安装于最终 Python venv，`ruff check` 未验证；已跟踪源码基线已绑定 `ebd5003`，验证前后工作树 clean。
