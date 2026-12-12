# Skyvern - Windows 兼容性分析

> 生成时间: 2026-12-12
> 分析基线: 提交 `6ce1d70c7`，包版本 `skyvern` 1.0.58
> 评估对象: 原生 Windows（非 WSL）与 “Windows + Docker Desktop（Linux 容器）” 两条路线

## 总体评估

| 指标 | 结果 |
|------|------|
| 总体评级 | ⚠️ 部分兼容（原生 Windows）；✅ 完全兼容（Docker Desktop 路线） |
| 高危问题 | 3 |
| 中危问题 | 8 |
| 低危问题 | 6 |
| 已正确适配项 | 16 |

### 评级说明

| 等级 | 含义 |
|------|------|
| ✅ 完全兼容 | 项目可在 Windows 上正常构建和运行 |
| ⚠️ 部分兼容 | 可构建但部分功能不可用，需少量修复 |
| ❌ 不兼容 | 无法在 Windows 上构建或核心功能不可用 |

**一句话结论**: 项目明确支持原生 Windows（`README.md:560`：“The Skyvern CLI supports Windows, WSL, macOS, and Linux environments.”），后端 API 服务与浏览器任务在代码层面做了充分的 Windows 适配；但**所有在本地启动 Web UI 的命令在原生 Windows 上都会失败**，根因是前端的 npm 启动脚本使用了 POSIX shell 语法。要完整功能，Windows 用户应走 Docker Compose。

### 评估方式与可信度

| 结论 | 依据类型 |
|------|---------|
| npm 启动脚本在 cmd.exe 下失败 | **本机实测**：用只含 `echo` 的等价脚本执行 `cmd.exe /d /s /c "<脚本>"`，得到 `此时不应有 -d。`，退出码 1 |
| 数组形式 `Popen(["npm", ...])` 在 Windows 失败 | **本机实测**：`FileNotFoundError [WinError 2]`（`shutil.which("npm")` 解析到 `npm.CMD`） |
| CI 的 pip 冒烟作业是空跑 | **上游 CI 日志**：运行 ID 48958869743 中 5 个成功标记全部缺失，作业却通过 |
| 其余安装、启动、浏览器任务相关结论 | **静态代码阅读**，未在本机安装并端到端运行 |

本机环境: Windows 10.0.26300、Python 3.13.0、Node.js（`D:\soft\nodejs`）、Git Bash；Docker Desktop 未运行，未做容器实测。

## 1. 构建系统兼容性

### 1.1 package.json Scripts

`skyvern-frontend/package.json:6-20`：

| Script | 命令 | 问题 | 严重程度 |
|--------|------|------|----------|
| `dev` | `vite` | 无 | ✅ |
| `build` | `tsc --noEmit && vite build` | 无（`&&` 在 cmd 中可用） | ✅ |
| `lint` / `format` / `preview` / `test` | eslint / prettier / vite / vitest | 无 | ✅ |
| `artifact-server` | `node artifactServer.js` | 无 | ✅ |
| `prepare` | `cd .. && command -v pre-commit >/dev/null 2>&1 && pre-commit install \|\| echo …` | `command -v`、`>/dev/null` 是 POSIX 语法；`.npmrc` 的 `ignore-scripts=true` 使其不随 `npm install` 执行（推断，未实测） | 低 |
| `start-local` | `npm run dev & npm run artifact-server` | 单个 `&` 在 cmd 中是**顺序**执行符，`vite` 不退出，artifact-server 永远不启动 | **高** |
| `serve` | `if [ -d dist.template ]; then … exec bash ./entrypoint-skyvernui.sh; else npm run build && node localServer.js; fi` | 纯 bash 语法，cmd 直接语法错误（实测） | **高** |
| `start` | 同上，末尾为 `npm run serve & npm run run-artifact-server` | 同上（实测） | **高** |

`skyvern-ts/client/package.json` 的脚本全部是 `tsc`、`biome`、`vitest`、`node scripts/…`，跨平台，无问题。

### 1.2 生命周期 Hooks

| Hook | 命令 | 问题 | 严重程度 |
|------|------|------|----------|
| `prepare`（前端） | 见上表 | POSIX 语法；因 `ignore-scripts=true` 基本不会执行，仅失去自动安装 git hook 的便利 | 低 |

没有 `preinstall` / `postinstall`。

### 1.3 构建工具链

| 工具 | Windows 支持 | 说明 |
|------|-------------|------|
| Vite 6 + `@vitejs/plugin-react-swc` | ✅（推断） | swc、esbuild 均有 Windows 预编译二进制 |
| rollup | ✅ | 已被覆盖为纯 wasm 的 `@rollup/wasm-node`（`skyvern-frontend/package.json:128-131`），没有原生模块 |
| TypeScript / ESLint / Prettier / vitest | ✅ | 纯 JS 工具 |
| Biome（TS SDK） | ✅（推断） | 有 win32-x64 预编译包 |
| uv / pip / hatchling | ✅ | 官方支持 Windows |
| ruff / mypy / isort / pre-commit | ✅ | 官方支持 Windows |
| Playwright 1.61.0 | ✅ | 官方支持 Windows，但需要 Proactor 事件循环（已适配，见第 7 节） |

## 2. 源代码兼容性

### 2.1 子进程调用

前端与 TS SDK 源码中没有 `child_process` 的平台相关用法（仅 `scripts/app-version.mjs:1,10` 用 `execSync` 执行 `git rev-parse`，带异常回退）。问题集中在 Python 侧的 CLI：

| 文件 | 行号 | 调用方式 | 问题 |
|------|------|---------|------|
| `skyvern/cli/run_commands.py` | `624-630` | `subprocess.Popen(["npm", "run", "start-local"], …)`，数组形式无 shell | Windows 找不到 `npm`（实为 `npm.cmd`），抛 `FileNotFoundError`（实测）。影响 `skyvern run dev` |
| `skyvern/cli/run_commands.py` | `595-613` | `subprocess.Popen(["uvicorn", …])`，数组形式 | 依赖 venv 的 `Scripts` 目录在 PATH 中（未实测） |
| `skyvern/cli/run_commands.py` | `454, 457` | `subprocess.run("npm install --silent", shell=True)`、`subprocess.run("npm run start", shell=True)` | cmd 能找到 `npm.cmd`，但 `npm run start` 的脚本本身在 cmd 下语法错误（实测）。影响 `skyvern run ui` |
| `skyvern/cli/run_commands.py` | `488, 491` | `"npm ci"`、`"npm run start-local"` | 同上。影响 `skyvern run ui-dev` |
| `skyvern/cli/run_commands.py` | `338` | `taskkill /PID {pid} /F`（仅 windows/wsl 分支） | ✅ 已适配 |
| `skyvern/cli/utils.py` | `67-76` | `asyncio.create_subprocess_exec(sys.executable, "-m", …)` | ✅ 已适配 |
| `skyvern/cli/database.py` | `34, 267, 296` | `shell=True` 运行 `psql`、`createuser`、`createdb` 等 | 仅配置本地 PostgreSQL 时触发，需要这些工具在 PATH（低） |
| `run_streaming.py` | `69` | `xwd -root \| xwdtopnm \| pnmtopng`（X11） | 仅由容器入口启动（`entrypoint-skyvern.sh:114`），原生运行不受影响 |
| `skyvern/webeye/video_utils.py` | `19-20, 201` | `ffmpeg` / `ffprobe`，先 `shutil.which` | 可选；缺失时录像不压缩、不做时长探测（低） |

### 2.2 平台相关代码

| 文件 | 行号 | 问题类型 | 说明 |
|------|------|---------|------|
| `skyvern/browser_extension/auth.py` | `59, 76` | Unix 专有 API 无守卫 | `os.fchmod` 在 Windows 上不存在。配对令牌的创建/读取会抛 `AttributeError`，浏览器扩展的配对流程在 Windows 上不可用（预设 `SKYVERN_BROWSER_EXTENSION_TOKEN` 环境变量可绕开创建路径） |
| `skyvern/webeye/cdp_download_interceptor.py` | `2905-2912` | 依赖 POSIX 标志 | 需要 `os.O_DIRECTORY` 与 `os.O_NOFOLLOW`，Windows 两者都没有，直接抛 `OSError(ENOTSUP)`。影响 `cdp-connect` / 外部 CDP 会话下的“受限目录下载”；本地启动的浏览器走另一条路径，不受影响 |
| `skyvern/cli/commands/browser.py` | `227-247, 259-276` | 缺少 win32 分支 | 复制配对令牌到剪贴板只支持 `pbcopy` / `xclip` / `xsel`；打开 `chrome://extensions` 只支持 macOS / Linux。函数会安全地返回 `False`，属体验降级 |
| `skyvern/file_parser/service.py` | `277` | 硬编码路径 | sidecar 临时目录默认 `/tmp/skyvern-file-parser`，Windows 上会落到当前盘根目录下，可以工作但不规范 |
| `skyvern/file_transfer/service.py` | `328` | 硬编码路径 | 同上，默认 `/tmp/skyvern-file-transfer` |
| `skyvern/forge/sdk/api/files.py` 等 | `306, 318` | 硬链接 | 用 `os.link` 做原子发布。NTFS 可用；exFAT / FAT 上会失败（推断，罕见） |

### 2.3 Unix 专用 API

| API | 文件 | 行号 | Windows 上的行为 | 守卫情况 |
|-----|------|------|-----------------|---------|
| `fcntl.flock` | `skyvern/library/local_browser_profile.py` | `72-80` | 不可用 | ✅ `sys.platform == "win32"` 时短路（`:190, 209, 709, 731`），回退到普通临时目录 |
| `os.getuid` | `skyvern/library/local_browser_profile.py`、`skyvern/browser_extension/auth.py` | `:116`、`:56` | 不可用 | ✅ win32 短路；`hasattr(os, "getuid")` 守卫 |
| `os.killpg` | `skyvern/library/local_browser_profile.py` | `336, 350` | 不可用 | ✅ win32 短路 |
| `os.fchmod` | `skyvern/browser_extension/auth.py` | `59, 76` | 不可用 | ❌ 无守卫 |
| `os.O_DIRECTORY` / `os.O_NOFOLLOW` | `skyvern/webeye/cdp_download_interceptor.py` | `2905-2912` | 不存在 | ⚠️ 有检测，但结果是拒绝执行 |
| `resource.RLIMIT_AS` | `skyvern/forge/sdk/utils/capped_subprocess.py` | `40, 268-281` | 不可用 | ✅ 仅 Linux 生效，其他平台跳过并记录日志 |
| X11 / `fcntl` / `SIGUSR1` | `skyvern/webeye/display_recorder.py` | `36-41, 166-167` | 不可用 | ✅ 导入容错；只有 `platform.system() == "Linux"` 且开启 `EXCLUSIVE_DISPLAY_RECORDING`（默认关闭）时才启用 |
| `loop.add_signal_handler` | `skyvern/file_parser/service.py`、`file_transfer/service.py` | `295`、`339` | Proactor 循环抛 `NotImplementedError` | ✅ 用 `suppress(NotImplementedError)` 包裹 |
| `termios` / `tty` | `skyvern/cli/masked_prompt.py` | `103, 137-139` | 不可用 | ✅ `os.name == "nt"` 时改用 `msvcrt.getwch` |
| `select.poll` | `skyvern/cli/run_commands.py` | `186` | 不存在 | ✅ `hasattr` 判断后走 `peek` 回退（“Windows pipe fallback”） |
| `start_new_session` | `skyvern/cli/run_commands.py` | `613, 629` | 被忽略 | 无害（Python 语义） |

## 3. 文件系统兼容性

### 3.1 路径处理

| 问题 | 文件 | 行号 | 说明 |
|------|------|------|------|
| 已适配 | `skyvern/forge/sdk/artifact/storage/local.py` | `64-79, 126-179` | `WINDOWS = os.name == "nt"`：时间戳去掉冒号、清洗非法字符、避开 `Path.as_uri` 的 `file:///C:/` 问题 |
| 已适配 | `skyvern/webeye/browser_factory.py` | `1719` | 从 `%LOCALAPPDATA%` 查找 Chrome 的 User Data 目录 |
| 已适配 | `skyvern/browser_extension/runtime.py` | `506-510` | 从 `%LOCALAPPDATA%`、`%ProgramFiles%` 查找 `chrome.exe` |
| 已适配 | `skyvern/config.py` | `35` | 默认数据库用 `Path.home() / ".skyvern" / "data.db"`，不依赖 `$HOME` |
| 已适配 | `skyvern/utils/env_paths.py` | `94-103` | env 文件只用 `Path.cwd()` 与 `Path.home()` |
| 已适配 | `skyvern/forge/sdk/db/id.py` | `1-6` | worker id 的计算用到 `platform`、`os`，未见 POSIX 专有调用 |
| 轻微 | `skyvern/file_parser/service.py`、`file_transfer/service.py` | `277`、`328` | 默认临时目录硬编码为 `/tmp/…` |
| 轻微 | `run_alembic_check.sh` | `12` | 把 `.venv/bin` 加到 PATH，Windows 的 venv 是 `.venv\Scripts` |

### 3.2 符号链接

| 文件 | 行号 | Windows 处理 | 说明 |
|------|------|-------------|------|
| `skyvern/forge/sdk/api/files.py` | `306, 318` | 未特殊处理 | 用 `os.link` 创建硬链接做原子发布，NTFS 支持 |
| `skyvern/forge/sdk/services/file_download_utils.py` | `16` | 未特殊处理 | 同上 |
| `skyvern/forge/sdk/services/credential/skyvern_credential_vault_service.py` | `176` | 未特殊处理 | 同上 |
| `skyvern/browser_extension/auth.py` | `82, 92` | 未特殊处理 | 同上 |

代码中没有使用符号链接；`.gitattributes:5` 强制 `*.sh text eol=lf`，Windows 检出不会破坏脚本，但这对原生运行没有帮助（见下节）。

## 4. Shell 和脚本兼容性

### 4.1 Shell 脚本

仓库有 14 个 `.sh` 脚本和 1 个 `.ps1`，**没有任何 `.sh` 有对应的 `.ps1` 或 `.cmd`**：

| .sh 文件 | 对应 .ps1 | 对应 .cmd | 说明 |
|----------|-----------|-----------|------|
| `run_skyvern.sh` | ✗ | ✗ | 用 `lsof` 清理端口（`:3`），再执行 `run_alembic_check.sh` 与 `python -m skyvern.forge`。Windows 等价：`skyvern run server` |
| `run_ui.sh` | ✗ | ✗ | 用 `lsof`（`:3`），再执行 `npm run start`。Windows 等价：`skyvern run ui`，但它同样会失败 |
| `run_alembic_check.sh` | ✗ | ✗ | `/bin/sh`；Windows 等价：设置 `DATABASE_STRING` 后执行 `alembic upgrade head` 与 `alembic check` |
| `install.sh` | ✗ | ✗ | 明确拒绝 Windows（`:62-69`），提示用 WSL 或 `pip install skyvern` |
| `entrypoint-skyvern.sh` | 不需要 | 不需要 | 仅容器内使用：迁移、建组织、Xvfb/VNC、启动服务 |
| `entrypoint-skyvernui.sh` | 不需要 | 不需要 | 仅容器内使用：注入运行时配置并启动两个 Node 服务 |
| `bitwarden-cli-server/entrypoint.sh` | 不需要 | 不需要 | 仅容器内使用 |
| `kubernetes-deployment/k8s-deploy.sh` | ✗ | ✗ | 逐条 `kubectl apply`，可在 PowerShell 中手工执行等价命令 |
| `scripts/build-skyvern-ui-package.sh` | ✗ | ✗ | 发布脚本 |
| `scripts/test-install.sh`、`scripts/test-pip-ui-package.sh` | ✗ | ✗ | CI 用的 Docker 冒烟脚本 |
| `scripts/start_vnc_streaming.sh` | 不需要 | 不需要 | X11 工具，仅容器内 |
| `.github/actions/setup-ai-env/uv-sync.sh` | — | — | 目录内只有这一个文件，没有 `action.yml`，也没有工作流引用它 |
| `scripts/windows_chrome_inspect_cdp.ps1` | — | — | **唯一的 PowerShell 脚本**：在 Windows + Docker Desktop 场景下把 Chrome 的调试端口代理给容器，并写入 `.env` |

### 4.2 环境变量

| 变量 | 文件 | 行号 | 问题 |
|------|------|------|------|
| `HOME` | — | — | 代码统一用 `Path.home()`，无问题 |
| `LOCALAPPDATA` / `PROGRAMFILES` | `skyvern/browser_extension/runtime.py`、`skyvern/webeye/browser_factory.py` | `506-510`、`1719` | ✅ 已用于 Windows 下的路径查找 |
| `DISPLAY` | `run_streaming.py` | `69` | 仅容器内的 Xvfb 使用 |
| `SKYVERN_ENV_FILE` | `skyvern/utils/env_paths.py` | `83-91` | ✅ 显式指定 env 文件，路径经 `expanduser` |

## 5. 测试和 CI 兼容性

### 5.1 CI 配置

`.github/workflows/` 下 11 个工作流，**所有作业都是 `runs-on: ubuntu-latest`**，没有任何 `windows-latest` 或操作系统矩阵：

| 工作流 | Runner | Windows 支持 | 说明 |
|--------|--------|-------------|------|
| `ci.yml` | ubuntu-latest | 无 | 5 类作业：pre-commit + alembic 检查、pytest（4 分片）、汇总门禁、前端 lint/build、pip 包冒烟 |
| `build-docker-image.yml` | ubuntu-latest | 无 | 构建并推送镜像到 ECR |
| `sdk-release.yml`、`ts-sdk-release.yml` | ubuntu-latest | 无 | 发布到 PyPI / npm |
| `auto-release.yml`、`auto-merge-sync.yml`、`sync-skyvern-cloud.yml` | ubuntu-latest | 无 | 仓库管理 |
| `claude.yml`、`claude-code-review.yml`、`inactive-issues-and-prs.yml`、`zizmor.yml` | ubuntu-latest | 无 | 自动化辅助 |

### 5.2 测试覆盖

| 测试类型 | Windows 是否覆盖 | 说明 |
|----------|-----------------|------|
| Python 单元测试 | ❌ | 仅在 ubuntu + PostgreSQL 18 上运行 |
| 浏览器集成测试 | ❌ | CI 不安装 Playwright 浏览器，不运行 |
| 前端 lint / build / vitest | ❌ | 仅 ubuntu |
| pip 包冒烟 | ❌ | 仅 ubuntu，且实际上是空跑（见下） |

**pip 包冒烟作业是空跑。** `scripts/test-pip-ui-package.sh` 用 `docker run --rm -v … "$PYTHON_IMAGE" bash -s <<'BASH'` 把测试脚本喂给容器，但 5 处调用（`:17, 67, 136, 175, 226`）**都没有 `-i`**，容器标准输入没有接上，`bash -s` 读到 EOF 立即以 0 退出。证据：上游针对本提交的 CI 运行（ID 48958869743）中，脚本本应打印的 `BASE_SMOKE_OK`、`UI_EXTRA_SMOKE_OK`、`SERVER_EXTRA_SMOKE_OK`、`ALL_EXTRA_SMOKE_OK`、`AUTO_INSTALL_SMOKE_OK` 一个都没出现，五个 `Checking …` 之间只有拉取镜像的输出，作业却以 success 结束。这也掩盖了另一个问题：该脚本断言的 `skyvern[ui]`、`skyvern[all]` 与 `skyvern.cli.ui_runtime` 早已在提交 `d548ff1f6` 中删除。

对 Windows 的含义：即使加上 Windows 作业，这个冒烟测试也测不出任何东西。

## 6. 依赖兼容性

### 6.1 原生模块

| 依赖 | 是否需要编译 | Windows 支持 |
|------|-------------|-------------|
| `uvicorn[standard]`（含 uvloop） | 否 | ✅ `uv.lock:8061` 中 uvloop 的 marker 排除了 `win32`，不会安装；代码强制 `loop="asyncio"` |
| `playwright==1.61.0` | 否 | ✅ 官方支持；需要 Proactor 事件循环（已适配） |
| `greenlet`、`pydantic-core`、`orjson`、`cryptography`、`grpcio`、`pyarrow`、`pandas` | 否 | ✅（推断）均有 Windows 预编译 wheel |
| `psycopg[binary, pool]`、`asyncpg` | 否 | ✅（推断）；代码在 Windows 上会自动把 psycopg 切换为 asyncpg |
| `onepassword-sdk==0.4.1` | 否 | ✅ 分领域调研查询 PyPI 确认有 win_amd64 wheel |
| `@swc/core`、`esbuild`（前端） | 否 | ✅（推断）有 win32-x64 预编译包 |
| rollup | 否 | ✅ 已覆盖为 wasm 实现 |

`README.md:75-77` 要求 Windows 上额外安装 Rust 与带 C++ 工具的 Visual Studio，说明某些安装路径需要编译。本次分析没有定位到具体是哪个依赖触发（未验证），建议先直接 `pip install "skyvern[server]"`，遇到编译错误再装工具链。

### 6.2 可疑依赖

| 依赖 | 问题 | 替代方案 |
|------|------|---------|
| `aioredlock` | 声明在 `server` extra（`pyproject.toml:125`），但 `skyvern/` 内没有任何 import；开源版用的是 `NoopLock` | 可从 OSS 依赖中移除 |
| `tornado` | 声明在 `local` / `server` extra，`skyvern/` 内没有任何 import | 同上 |
| `rustwright` | 非默认依赖组，仅作隔离探针 | 不影响本地安装 |
| `cloud` 组（`temporalio`、`redis` 等） | 仅云端部署使用 | 本地不安装 |

## 7. 已正确处理的适配

| 适配项 | 文件 | 行号 | 处理方式 |
|--------|------|------|---------|
| 事件循环策略 | `skyvern/utils/__init__.py` | `15-33` | 包导入时调用 `setup_windows_event_loop_policy()`，Windows 上强制 `WindowsProactorEventLoopPolicy`（Playwright 启动子进程所必需） |
| 数据库驱动 | `skyvern/config.py` | `1638-1659` | Windows 上把 `psycopg` / `psycopg2` 自动改写为 `asyncpg` |
| 禁用热重载 | `skyvern/forge/__main__.py` | `72-75` | `sys.platform != "win32"` 才开启 uvicorn reload，避免 Selector 与 Proactor 冲突 |
| 事件循环选择 | `skyvern/forge/__main__.py`、`skyvern/cli/run_commands.py` | `94`、`371` | 显式 `loop="asyncio"` |
| 默认数据库 | `skyvern/config.py` | `23-36` | 默认 SQLite，无需 PostgreSQL 或 Docker |
| 监听地址 | `skyvern/cli/run_commands.py` | `60-62` | Windows 上绑定 `127.0.0.1`（注释说明 quickstart 在 Windows 上绑不上 `0.0.0.0`） |
| 标准输入 EOF 监听 | `skyvern/cli/run_commands.py` | `186-203` | 没有 `select.poll` 时改用 `peek` 轮询 |
| 结束进程 | `skyvern/cli/run_commands.py` | `332-342` | Windows / WSL 用 `taskkill /PID … /F`，其余用 `os.kill` |
| 密码输入 | `skyvern/cli/masked_prompt.py` | `103, 137-139` | Windows 用 `msvcrt.getwch` |
| 浏览器 profile | `skyvern/library/local_browser_profile.py` | `190, 209, 709, 731` | win32 下跳过 `fcntl` 锁、`getuid`、`killpg`，回退到普通临时目录 |
| 整屏录制 | `skyvern/webeye/display_recorder.py` | `36-41, 166-167` | `fcntl` 导入容错；仅 Linux 且显式开启时启用 |
| 子进程内存上限 | `skyvern/forge/sdk/utils/capped_subprocess.py` | `40, 268-281` | `RLIMIT_AS` 仅 Linux 生效 |
| 浏览器扩展进程 | `skyvern/browser_extension/runtime.py` | `102, 506-510, 652` | Windows 用 `creationflags=0x208` 代替 `start_new_session`；从 `%LOCALAPPDATA%` / `%ProgramFiles%` 找 Chrome；broker 模式在 Windows 上自动回退到 legacy relay |
| 信号处理器 | `skyvern/file_parser/service.py`、`file_transfer/service.py` | `295`、`339` | `loop.add_signal_handler` 包在 `suppress(NotImplementedError)` 中 |
| 制品路径 | `skyvern/forge/sdk/artifact/storage/local.py` | `64-79, 126-179` | Windows 下的文件名清洗与 URI 构造 |
| Chrome 路径 | `skyvern/webeye/browser_factory.py` | `1719` | 从 `%LOCALAPPDATA%` 定位 |
| 行尾 | `.gitattributes` | `5` | `*.sh text eol=lf` |
| 前端构建 | `skyvern-frontend/package.json`、`.npmrc` | `128-131`、`5` | rollup 改为 wasm；禁用 npm 生命周期脚本 |
| 容器部署 | `docker-compose.yml` | `63, 74-76` | 默认 `BROWSER_STREAMING_MODE=cdp`，避开 VNC/X11；注释指向 Windows 专用脚本 `scripts/windows_chrome_inspect_cdp.ps1` |

## 8. 修复建议

### 8.1 必须修复 (HIGH)

1. **让前端的 `start` / `serve` / `start-local` 跨平台。** 把 `if [ -d dist.template ]` 的判断移到一个 Node 脚本里（`fs.existsSync`），并用 `concurrently` 或 `npm-run-all` 替代单个 `&`。或者至少提供 `start:win` 之类的备用脚本。
2. **`skyvern run dev` 改用 `shell=True` 或解析 `npm.cmd` 的完整路径**（`skyvern/cli/run_commands.py:624-630`）；`uvicorn` 建议改为 `sys.executable -m uvicorn`（`:595-613`）。
3. **在文档中明确 Windows 上启动 UI 的办法。** 在修复之前，原生 Windows 用户可以 `npm run build` 后在两个终端分别运行 `node localServer.js` 与 `node artifactServer.js`（这两个文件本身是跨平台的；此变通方法未实测）。

### 8.2 建议修复 (MEDIUM)

1. `skyvern/browser_extension/auth.py:59, 76`：把 `os.fchmod` 换成带 `hasattr` 判断的 `os.chmod`，或在模块入口对 win32 短路。
2. `skyvern/webeye/cdp_download_interceptor.py:2905-2912`：为 Windows 实现分支，或把错误信息改得更明确并写入文档。
3. `.pre-commit-config.yaml:110-121`：两个前端 hook 的 `entry` 是 `bash -c '…'`，改成 `npm --prefix skyvern-frontend run precommit` 这类跨平台入口；`alembic-check`（`:122-126`）在文档中给出 Windows 等价命令。
4. `run_skyvern.sh` 与 `run_ui.sh` 依赖 `lsof`：引导用户统一使用 `skyvern run server` / `skyvern run ui`。
5. `install.sh:62-69`：提供 PowerShell 版安装器，或在 README 中把 Windows 的 pip 路径写成一级选项。
6. `README.md:75-77`：说明 Rust / MSVC 工具链具体是为哪个依赖准备的，或按需精简。
7. **增加一个 Windows CI 作业**，至少覆盖：`pip install "skyvern[server]"`、`skyvern --help`、`skyvern run server` 健康检查。目前 Windows 兼容性没有任何回归保护。
8. 修复 `scripts/test-pip-ui-package.sh`：给 5 处 `docker run` 加上 `-i`，并把断言更新为当前实际存在的 extra 与模块。

### 8.3 可选改进 (LOW)

1. `skyvern/cli/commands/browser.py`：增加 `clip.exe` 与 Windows 下打开 `chrome://extensions` 的分支。
2. `skyvern/file_parser/service.py:277`、`file_transfer/service.py:328`：默认临时目录改用 `tempfile.gettempdir()`。
3. `docs/developers/troubleshooting.mdx` 增加 Windows 条目（目前对 Windows / WSL / PowerShell 零提及）。
4. 修正 `docker-compose.yml:83` 指向的文档路径（`docs/developers/self-hosted/browser.mdx` 不存在）。
5. 清理 `packages/skyvern-ui/` 与 `.github/actions/setup-ai-env/` 这两处没有消费方的遗留内容。
6. 在文档中提示：需要压缩录像时请在 PATH 中安装 ffmpeg。

## 9. 兼容性流程图

```mermaid
flowchart TD
    START["Windows 用户"] --> Q1{"需要 Web UI 吗？"}
    Q1 -->|"需要"| Q2{"愿意用 Docker Desktop 吗？"}
    Q2 -->|"是"| DOCKER["docker compose up -d<br/>PostgreSQL + API + UI<br/>✅ 推荐"]
    Q2 -->|"否"| SRC["源码方式<br/>skyvern run ui 在原生 Windows 失败 ❌<br/>变通：npm run build 后<br/>手动运行两个 Node 服务"]
    Q1 -->|"不需要，只要 API / SDK / MCP"| PIP["pip install skyvern[server]<br/>✅ 代码层面可行"]
    PIP --> Q3{"用哪个浏览器？"}
    Q3 -->|"Playwright 自带 Chromium"| CH1["chromium-headful / headless<br/>✅"]
    Q3 -->|"本机已安装的 Chrome"| CH2["cdp-connect<br/>✅；受限目录下载不可用 ⚠️"]
    Q3 -->|"Skyvern 浏览器扩展"| CH3["配对流程在 Windows 不可用 ❌<br/>可预设令牌绕开"]
    DOCKER --> DONE["开始使用"]
    CH1 --> DONE
    CH2 --> DONE

    style DOCKER fill:#e1ffe1
    style PIP fill:#e1ffe1
    style CH1 fill:#e1ffe1
    style CH2 fill:#fff4e1
    style SRC fill:#ffe1e1
    style CH3 fill:#ffe1e1
```

## 附: 分场景结论

| 场景 | 原生 Windows | 依据 |
|------|-------------|------|
| (a) `pip install "skyvern[server]"` / `uv sync` | ✅ 可行（带保留） | 依赖普遍有 Windows wheel，uvloop 被 marker 排除；README 提到的 Rust / MSVC 工具链需求未定位到具体依赖 |
| (b) `skyvern quickstart` / `skyvern run server` | ✅ 可行 | 默认 SQLite、Proactor 策略、psycopg→asyncpg、绑定 `127.0.0.1`、禁用 reload，均为 Windows 适配 |
| (c) 运行一个浏览器任务 | ✅ 可行 | Playwright 官方支持；`fcntl` / `getuid` / `killpg` 路径在 win32 短路。降级项：无系统 ffmpeg 时录像不压缩 |
| (d) `skyvern run ui` / `run ui-dev` / `run all` / `run dev` | ❌ 不可行 | `npm run start` 在 cmd 下语法错误（实测）；`Popen(["npm"])` 找不到可执行文件（实测） |
| (e) 前端开发（`npm run dev`、`npm run build`） | ✅ 可行 | 构建工具链跨平台，rollup 已 wasm 化 |
| (f) 贡献者工作流（pre-commit、pytest） | ⚠️ 有条件可行 | Python 类 hook 无问题；两个前端 hook 需要 `bash` 在 PATH（Git Bash 可满足）；CI 不在 Windows 上跑 |
| (g) Docker Compose 部署 | ✅ 可行 | 默认使用预构建镜像，X11/VNC 封装在容器内，流式默认走 CDP |

---

**说明**：本报告由静态代码分析、两个定点实验和一次上游 CI 日志核查得出，未在 Windows 上实际安装并运行 Skyvern。标为“推断”的条目依据的是工具的公开行为，未逐一实测。技能脚本的原始输出见 `out/05-Windows兼容性检查.md`；该脚本假定项目根有 `src/` 与 `package.json`，对本仓库只扫描出了 shell 脚本清单、CI runner 与 Dockerfile，其余段落为空，本报告是补充分析的结果。
