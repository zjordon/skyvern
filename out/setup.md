# Skyvern - 源码构建与运行方案（原生 Windows）

> 评估日期: 2026-12-12
> 评估基线: 提交 `6d7632777`（`main` 分支），包版本 `skyvern` 1.0.58（`pyproject.toml:3`）
> 评估对象: 在本机以源码方式构建并运行 Skyvern（后端 API + Web UI + 浏览器自动化），不依赖 Docker 或 WSL
> 配套文档: `out/Windows兼容性分析.md`（完整的兼容性条目）、`out/使用指南.md`（功能与 API 用法）
> 构建状态: 2026-12-13 已按本方案在本机完成构建和启动验证，见下方“构建记录”。模型调用已单独验证通过（GLM-5.4）；界面里从对话到执行任务的完整流程还没有跑通，见 §5.3

## 0. 结论

**可行，有保留。**

构建所需的工具本机齐全，依赖层面没有任何一步需要源码编译。运行时默认会失败的只有 `skyvern run ui` 这一类启动命令，原因是 npm 默认用 cmd.exe 执行 bash 语法的脚本；让 npm 改用 bash，或者直接运行两条 `node` 命令，都能解决。

| 问题 | 结论 |
|------|------|
| 能构建吗 | 能。Python 侧要安装的 216 个第三方包全部有 Windows 可用的预编译 wheel，连同 `skyvern` 自身共 217 个；前端用到的原生二进制都有 win32-x64 版本。2026-12-13 已实际安装并构建成功 |
| 能运行吗 | 能，已在本机启动验证。后端默认使用 SQLite，首次启动自动建库、建组织、签发 API key；针对 Windows 的适配（绑定回环地址、Proactor 事件循环、数据库驱动切换）已经在代码里 |
| 有默认不可用的吗 | 有，但都能解决。`skyvern run ui`、`run ui-dev`、`run all` 在原生 Windows 上默认失败，因为 npm 用 cmd.exe 执行 bash 语法的脚本；让 npm 改用 bash 即可（§8.C）。`run dev` 另有原因，没有直接可用的写法，等价做法见 §8.B |
| 能不下载浏览器吗 | 能，已实测接管成功。改用本机已有的 Chrome（`BROWSER_TYPE=cdp-connect`），代价是没有任务录屏，任务里的文件下载在 Windows 上不可用（这两条来自读代码，没有实际触发），见 §5.2 |
| 模型能用 GLM 吗 | 能。2026-12-13 实测：用 `glm-5.4` 走 Coding Plan 端点，直连请求、Skyvern 的安全预检、带截图的请求都返回正常。此前失败是因为 `.env` 里填成了标准计费的 key（没有余额，返回 429 / 1113）。GLM-5.4 每次调用约 10 秒，Skyvern 有两处辅助调用默认限时 12 秒，要在 `.env` 里调大，见 §5.3。另外官方写明 Coding Plan 只限指定工具使用，Skyvern 不在名单里 |
| 最大的不确定 | 界面里的完整任务还没有跑通过。单独的模型调用（安全预检、截图输入）已验证；从对话到生成并执行任务这一整条链路还没有验证。上游 CI 也只跑 Ubuntu |

需要说明的限制：

1. **构建和启动已在 2026-12-13 实际执行；模型调用已单独验证，界面里的完整任务还没有跑通。** 第一次尝试失败是因为 key 填错了；换成正确的 key 后，安全预检和截图输入都通过了，但完整流程还没有重跑，见 §5.3。其余结果见下面的“构建记录”。文中“实测”指在本机执行命令得到的结果，“静态”指读代码得出的结论。
2. **磁盘偏紧。** 构建前 C 盘剩约 27 GB、D 盘剩约 49 GB，构建后是 25.1 GB 和 47.2 GB。够用，但运行产生的截图和录屏会持续增长。
3. **UI 的两个进程监听所有网卡。** 其中制品读取服务没有鉴权，能读取本机任意当前用户可读的文件。在不可信的局域网里使用前需要处理，见 §9.3。
4. **长路径支持未开启**（`LongPathsEnabled = 0`）。构建后逐个文件核对过：`.venv` 里最长 231 字符，`node_modules` 里最长 220 字符，都没有达到 260 的上限，见 §9.4。

## 构建记录（2026-12-13）

本方案已在这台机器上实际执行。两处选择：浏览器用 §5.2 的方案 B（本机 Chrome，不下载 Chromium），模型用 §5.3 的 GLM 配置（构建时 key 是占位值，之后才填入真实的 key）。

| 步骤 | 结果 | 实测数据 |
|------|------|----------|
| 安装 Python 依赖（§5.1） | 成功 | `uv sync` 解析 407 个包，下载并准备 54 秒，安装 217 个包 37 秒。没有任何第三方包需要编译；日志里唯一的 `Built skyvern` 是把项目自身装成可编辑包。另有一条 uv 警告 `Failed to hardlink files; falling back to full copy`，因为缓存和 `.venv` 不在同一个盘，属正常 |
| 前端依赖与构建（§5.5） | 成功 | `npm ci` 装了 790 个包，用时 2 分钟，结束时报告 `9 moderate severity vulnerabilities`（依赖树里的已知漏洞，没有处理）；类型检查通过，打包 28 秒，产物 15 MB |
| 首次启动后端（§6.1） | 成功 | 从启动到初始化完成约 45 秒，之后健康检查返回 200。自动建库、创建本地组织、签发 API key 并写入两个 `.env`。日志没有 error，有两条警告，见下方“执行中发现的问题” |
| 模型注册 | 成功 | 启动日志：`Registered OpenAI-compatible model with key OPENAI_COMPATIBLE`，`model_name=glm-5.4` |
| 诊断 | 通过 | `skyvern doctor` 没有 error 项。warn 都是 Docker 相关，或“端口 8000 已被占用”（就是刚启动的后端）、“未配置 MCP” |
| 浏览器接管（§5.2 方案 B） | 成功 | 通过正式接口 `POST /v1/browser_sessions` 创建会话：后端用 Playwright 1.61 连上本机 Chrome 159，复用已有上下文，把页面导航到 `https://example.com/`，会话状态 `running`，`stream_transport=cdp`，`recordings` 为空（符合预期）。关闭会话返回 200 |
| 有界面启动 Chrome（§5.2 方案 B） | 成功 | 用 §5.2 的 Git Bash 命令启动，配置目录换成临时目录：调试端口返回 `Chrome/159.0.8154.58`，只监听 `127.0.0.1:9222`。有界面窗口没有交给 Skyvern 接管过。测试后进程和临时目录都已清理 |
| UI 服务（§6.3） | 成功 | 用 Skyvern 自己的 UI 服务代码验证：首页与单页路由返回 200，前端包可下发，向后端换取会话成功，缺少防跨站凭证时返回 403 |
| 制品服务（§6.3） | 成功 | 读取文本和图片都正常 |
| 前端产物检查 | 通过 | 三个地址和 `cdp` 模式已写入产物；API key 没有出现在任何前端包里 |
| 用真实模型处理第一条消息（2026-12-13） | 失败 | 当时 `.env` 里填的是标准计费的 key，不是 Coding Plan 的 key。Skyvern 的安全预检要先调用一次模型，智谱返回 HTTP 429、错误码 1113（`余额不足或无可用资源包`），这一轮没有交给模型。对照实验见 §5.3 |
| 模型调用（同日，换成正确的 key 之后） | 通过 | 直连端点的最简请求返回 200；Skyvern 的安全预检函数返回 `clean`，6 次用时 9.1 到 11.1 秒；带截图的请求正确说出了图片的颜色。界面里的完整任务没有重跑 |

验证结束后所有进程都已停止，没有留下后台进程。

### 现在机器上有什么

| 位置 | 内容 | 占用 |
|------|------|------|
| `.venv\` | Python 环境 | 949 MB |
| `.env` | 后端配置，已含自动生成的 `SKYVERN_API_KEY`；`OPENAI_COMPATIBLE_API_KEY` 已换成可用的 key；另加了两行调大限时的配置，见 §5.3 | 很小 |
| `skyvern-frontend\node_modules\`、`dist\` | 前端依赖和已构建好的产物 | 356 MB、15 MB |
| `skyvern-frontend\.env` | 前端配置，已含自动生成的 `VITE_SKYVERN_API_KEY` | 很小 |
| `%USERPROFILE%\.skyvern\` | SQLite 数据库 | 5.5 MB |
| `%LOCALAPPDATA%\uv\cache` | uv 缓存 | 约 1 GB |
| `%LOCALAPPDATA%\npm-cache` | npm 缓存 | 没有单独测量 |
| 仓库根的 `log\`（空）和各处的 `__pycache__\` | 运行时生成的缓存目录 | 很小 |

已跟踪文件没有改动。以上内容都被 `.gitignore` 忽略，或在仓库之外。

### 还没做的

1. **重启后端。** 后端只在启动时读取 `.env`。换 key、改配置之后都要重启，否则内存里还是旧值。
2. **在界面里重发一次任务。** 单独的模型调用已经通过，但从对话到生成并执行任务的整条流程还没有跑过：页面元素抓取、提示词组装、动作解析都还没有执行到。也可以用 §7 第 8 项的脚本。
3. **日常启动。** 按 §12 的命令启动。用方案 B 时先启动带调试端口的 Chrome。

### 执行中发现的问题

- **`.env` 里的 key 两端带单引号。** 后端写入 `SKYVERN_API_KEY` 时用的是 python-dotenv 的默认写法，值被单引号包住。自己从文件里取 key 时如果只去掉双引号，会得到 403 `Could not validate credentials`。§7 和 §12 的脚本已改成同时去掉两种引号。
- **步数上限可以用 CLI 调整。** 后端运行时执行 `skyvern config set max_steps_per_run <数值>`，用 `skyvern config show` 查看。§9.7 已更正。
- **Chrome 会自动更新。** 评估当天是 158.0.8127.108，构建当天已经是 159.0.8154.58，接管照样成功。
- **接管模式下关闭会话不会关闭 Chrome。** Skyvern 关闭会话后，被接管的 Chrome 窗口和标签页仍然保留，需要自己关。
- **启动时有两条警告，都没有处理。** ① `Wildcard CORS origin configured`（`skyvern/cors.py:32`）：后端接受任何来源的跨域请求。后端只监听 `127.0.0.1`，影响限于本机上打开的网页。② PyJWT 的 `The HMAC key is 11 bytes long`：API key 是用 `SECRET_KEY` 签名的 JWT（`skyvern/forge/sdk/core/security.py:93-97`），`SECRET_KEY` 不设时取代码里的占位值 `PLACEHOLDER`（`skyvern/config.py:472`），正好 11 个字节。在 `.env` 里设一个长的随机 `SECRET_KEY` 可以消除这条警告，但按代码已有的 API key 会验签失败；后端会不会自动重新签发没有验证，所以本次没有改。
- **第一次启动会在仓库根建一个空的 `log\` 目录**，它已被 `.gitignore` 忽略。

## 1. 评估方法

| 证据等级 | 含义 | 本文中的例子 |
|----------|------|--------------|
| 实测 | 在本机执行命令得到 | 工具版本、端口占用、网络连通性、`uv sync --dry-run` 的输出、PyPI 上的文件大小，以及 2026-12-13 的构建与启动结果 |
| 静态 | 阅读仓库源码、锁文件得出，本身不含执行 | 端口绑定地址、UI 进程的安全边界、方案 B 的几条限制；其中一部分后来在构建中得到了验证 |
| 推断 | 由前两者推出，可能随环境变化 | 方案 A 的磁盘占用、npm 缓存的大小、GLM 的步速和输出是否会被截断 |

评估阶段（2026-12-12）执行过的检查（均为只读，没有安装任何依赖；实际构建见上面的“构建记录”）：

- **环境**：`uv --version`、`uv python find 3.11`、`uv python list --only-installed`、`node --version`、`npm --version`、`git --version`、`rustc --version`、`vswhere`；PowerShell 的 `Get-CimInstance`、`Get-NetTCPConnection`；注册表里的 `LongPathsEnabled`；`chcp`。
- **配置**：环境变量、`npm config get`、`git config`。
- **网络**：用 `curl` 访问 PyPI、npm registry、Playwright 的 CDN 及其跳转目标。
- **Python 依赖**：`uv sync --dry-run --locked --python 3.11 --extra server --no-dev`；再用脚本查询 PyPI，取得安装计划中 216 个第三方包的实际文件大小和 wheel 类型。
- **前端依赖**：解析 `skyvern-frontend/package-lock.json`，列出所有带操作系统或 CPU 限制的包。
- **npm 脚本的执行 shell**：在仓库外的临时目录用最小 npm 项目做对比实验，从 Git Bash 和 PowerShell 分别启动，比较默认设置与设置 `npm_config_script_shell` 后的结果。
- **本机 Chrome**：用临时配置目录无界面启动本机的 Chrome，访问它的调试端点，并用 Node 自带的 WebSocket 通过该协议打开页面、读取内容；结束后关闭进程并删除临时目录。
- **GLM**：查阅智谱官方文档（模型能力、端点地址、Coding Plan 的使用范围）。没有调用过接口。
- **浏览器**：读取 Playwright 仓库 tag `v1.61.0` 的源码，确定它要求的 Chromium 版本和下载地址，并对下载地址取首字节验证。
- **仓库状态**：探测前后 `git status` 一致，`uv.lock` 和 `pyproject.toml` 没有改动，没有生成 `.venv`。

## 2. 本机环境

### 2.1 硬件与系统（实测）

| 项目 | 实测值 |
|------|--------|
| 系统 | Windows 11 家庭版，10.0.26300，64 位 |
| CPU | Intel Core i7-10875H @ 2.30GHz，8 核 16 线程 |
| 内存 | 15.9 GiB，探测时空闲 7.4 GiB |
| 磁盘 | C: 共 199 GB，评估时剩 27 GB（已用 87%）；D: 共 276 GB，评估时剩 29 GB（已用 90%）。构建前（2026-12-13）C: 约 27 GB、D: 约 49 GB，构建后是 25.1 GB、47.2 GB，见 §11 |
| 端口 | 8000、8080、9090 均空闲 |
| 长路径 | `LongPathsEnabled = 0`，未开启 |
| PowerShell | 5.1.26100.10248，控制台代码页 936（GBK） |

### 2.2 工具链（实测）

| 工具 | 版本 | 与本方案的关系 |
|------|------|----------------|
| uv | 0.11.7 | 包管理。缓存在 `C:\Users\ZhuanZ\AppData\Local\uv\cache` |
| Python | uv 托管的 CPython 3.11.15；PATH 上另有 3.13.0、3.12.6、3.9.1 | 项目要求 `>=3.11.5,<3.15`（`pyproject.toml:6`）。本方案固定用 3.11 |
| Node.js | v24.22.2 | 仓库根 `.nvmrc:1` 写的是 24.22.1；官方镜像用 node 24.14（`Dockerfile.ui:2`） |
| npm | 11.19.1 | registry 是官方源；`script-shell` 未设置 |
| Git | 2.55.0.windows.4 | `core.autocrlf=input`、`core.symlinks=false`、`core.longpaths` 未设置；工作区干净 |
| Rust | rustc 1.93.1、cargo 1.93.1（MSVC） | README 对 Windows 的额外要求（`README.md:75-77`）。本方案用不到 |
| Visual Studio | VS 2022 Enterprise 17.12，MSVC 14.42（`cl.exe` 在 PATH 上） | 同上，本方案用不到 |
| ffmpeg | 在 PATH 上 | 录像压缩需要。`VIDEO_COMPRESSION_ENABLED` 默认开启（`skyvern/config.py:131`） |
| Docker | Docker Desktop 已安装，但引擎未运行；没有 WSL 发行版 | 备选方案 D 目前不能直接用 |
| 既有安装 | 没有全局的 `skyvern`；评估时 `~/.skyvern` 不存在 | 全新安装，没有残留配置。构建后 `~/.skyvern` 已由首次启动生成，见“构建记录” |

环境变量里没有 `HTTP(S)_PROXY`、`UV_*`、`PIP_*`、`NPM_CONFIG_*`，git 也没有全局代理，所以 uv 和 npm 都直连官方源。`PYTHONUTF8=1` 已经设置在用户级环境变量里，新开的终端自动生效。

### 2.3 网络连通性（实测，2026-12-12）

| 目标 | 用途 | 结果 |
|------|------|------|
| `pypi.org` | Python 包索引 | HTTP 200，约 1.2 秒 |
| `files.pythonhosted.org` | wheel 下载 | 可达，约 0.4 秒（根路径返回 404 属正常） |
| `registry.npmjs.org` | npm 包 | HTTP 200，约 1.5 秒 |
| `cdn.playwright.dev` → `storage.googleapis.com` | Chromium 下载 | 用 Range 请求取首字节返回 206；两个压缩包分别为 192.5 MB 和 119.1 MB |
| `openaipublic.blob.core.windows.net` | tiktoken 词表 | HTTP 200，约 2.7 秒 |

两份锁文件的来源都是单一的：`uv.lock` 里 406 个包全部来自 `https://pypi.org/simple`（另 1 个是仓库自身），`skyvern-frontend/package-lock.json` 里 852 个包全部来自 `registry.npmjs.org`。构建阶段不需要访问其他主机。

这里只验证了可达性和响应时间，没有测整包下载速度。模型供应商的 API 是否可达取决于你选哪家，本文没有测。

## 3. 可行性逐项分析

### 3.1 Python 依赖：可行，无需编译

- **实际安装通过（2026-12-13）。** `uv sync --python 3.11 --extra server --no-dev --locked` 输出 `Resolved 407 packages`、`Prepared 217 packages in 53.77s`、`Installed 217 packages in 37.08s`。带 `Building`、`Built` 字样的只有项目自身这一行，没有编译任何第三方包。评估阶段先跑过 `--dry-run`，结论相同。
- **每个包都有预编译 wheel。** 对照 PyPI 上这 216 个第三方包（另 1 个是 `skyvern` 自身）的实际文件：40 个 cp311-win_amd64、6 个 abi3-win_amd64、2 个 py3-win_amd64、168 个纯 Python，没有只提供源码包的。合计下载 232.6 MB。
- **锁文件覆盖 Windows。** `uv.lock:4-15` 的解析标记里包含多组 `sys_platform == 'win32'`。
- **需要源码构建的包不在安装集合里。** `pydevd-pycharm` 只属于 dev 组，锁文件里只有源码包（`uv.lock:5815-5819`）；`nono-py` 只属于 cloud 组。`uvloop` 在 Windows 上被标记排除（`uv.lock:8061`）。

README 要求 Windows 安装 Rust 和 C++ 工具链（`README.md:75-77`），本机已经具备；按本方案的依赖集合，这两样实际用不到。

### 3.2 前端构建：可行（已实测）

- 与构建相关的脚本只有 `build`（`tsc --noEmit && vite build`，`skyvern-frontend/package.json:8`）。它不含 bash 语法，`&&` 在 cmd.exe 下可用。
- `skyvern-frontend/package-lock.json` 共 853 个包，带操作系统或 CPU 限制的只有三族：`@esbuild/*` 和 `@swc/core*`（都是可选依赖，且都有 win32-x64 版本，例如 `@esbuild/win32-x64` 0.28.2，`skyvern-frontend/package-lock.json:1106-1107`），以及 `fsevents`（仅 macOS，可选，`skyvern-frontend/package-lock.json:6874`）。rollup 4.60.2 不再按平台拆包（`skyvern-frontend/package-lock.json:10297-10299`）。
- `skyvern-frontend/.npmrc:5` 设置了 `ignore-scripts=true`，所以带安装脚本的 6 个包（`@clerk/shared`、`@swc/core`、`core-js`、`esbuild`、`fsevents`，以及 vite 依赖的 esbuild）在 `npm ci` 时不会执行脚本。官方镜像也是这样构建的（`Dockerfile.ui:10`、`Dockerfile.ui:37`）。
- 内存：官方镜像构建时给 Node 4 GB 堆上限（`Dockerfile.ui:34`）。本机空闲内存 7.4 GiB，满足。

### 3.3 后端运行：可行（已在本机启动验证）

- 官方声明 CLI 支持 Windows（`README.md:560`）。
- 启动入口是 `skyvern run server`（`skyvern/cli/run_commands.py:345-378`）。它先加载当前目录的 `.env`（`skyvern/_cli_bootstrap.py:79-88`），再由 uvicorn 以工厂方式启动应用（`skyvern/cli/run_commands.py:362-369`），事件循环固定为 `asyncio`（`skyvern/cli/run_commands.py:371`）。
- Windows 下只绑定 `127.0.0.1`（`skyvern/cli/run_commands.py:60-62`，注释写明 Windows 上绑定 `0.0.0.0` 会失败），并使用 Proactor 事件循环策略（`skyvern/utils/__init__.py:26-34`）。
- 没有设置 `DATABASE_STRING` 时使用 `~/.skyvern/data.db`（`skyvern/config.py:23-36`）。首次启动时建表、建本地组织、签发 API key，并把 key 写回 `.env`（`skyvern/forge/api_app.py:384-427`，调用点在 `skyvern/forge/api_app.py:456-457`）。SQLite 不走 Alembic（`skyvern/utils/__init__.py:61-63`）。
- 以后如果改用 PostgreSQL，Windows 上驱动会自动从 psycopg 换成 asyncpg（`skyvern/config.py:1651-1656`）。
- 2026-12-13 实测：首次启动约 45 秒后初始化完成，健康检查返回 200，日志出现 `SQLite bootstrap complete`，见“构建记录”。

### 3.4 Web UI：`skyvern run ui` 默认不可用，可以修复

`run ui` 用 `subprocess.run("npm run start", shell=True)` 启动前端（`skyvern/cli/run_commands.py:457`），Windows 下 `shell=True` 由 cmd.exe 执行；而 `start`、`serve`、`start-local` 三个脚本含 `if [ -d … ]`、单个 `&` 等 bash 语法（`skyvern-frontend/package.json:16-19`），cmd.exe 会报语法错误。`run ui-dev` 是同一种写法（`skyvern/cli/run_commands.py:488-491`）。`run dev` 则是数组形式的 `Popen(["npm", …])`（`skyvern/cli/run_commands.py:624-630`），在 Windows 上找不到 `npm`，因为实际文件是 `npm.cmd`。

**这与在哪个终端里敲命令无关。** Python 的 `shell=True` 在 Windows 上固定交给 `COMSPEC` 指定的程序（默认 cmd.exe）执行；npm 执行脚本时用的是它自己的 `script-shell` 配置，Windows 上默认也是 cmd.exe。本机从 Git Bash 里实测，这两层都落在 cmd.exe：无论是直接 `npm run <脚本>`，还是经 Python 的 `subprocess.run(…, shell=True)` 启动，含 `if [ -d … ]` 的脚本都报 `此时不应有 -d。`、退出码 1。

有两个办法。一是让 npm 改用 bash：设置环境变量 `npm_config_script_shell` 后，同一个脚本在 Git Bash 和 PowerShell 里都能正常执行（实测），见 §8.C。二是直接运行这两个命令最终调用的 `node localServer.js` 和 `node artifactServer.js`，两个脚本没有 POSIX 专用代码，见 §6.3。

### 3.5 浏览器：默认要下载新版本，也可以不下载

- 仓库锁定 playwright 1.61.0（`uv.lock:5212-5213`）。它要求的 Chromium 内部版本是 1228（对应 Chrome 149.0.7827.55）。
- 本机 `%LOCALAPPDATA%\ms-playwright` 里已有 chromium-1255 和 chromium_headless_shell-1255，属于另一个 Playwright 版本，不能复用。ffmpeg-1011 和 winldd-1007 的版本号与 1.61.0 的要求一致。
- Playwright 1.61.0 在 Windows x64 上下载的是 Chrome for Testing 构建，地址形如 `https://cdn.playwright.dev/builds/cft/<版本>/win64/chrome-win64.zip`，再 307 跳转到 `storage.googleapis.com`（依据：Playwright 仓库 tag `v1.61.0` 的 `packages/playwright-core/src/server/registry/index.ts:133-142`、`packages/playwright-core/src/server/registry/index.ts:179`、`packages/playwright-core/browsers.json:5-8`）。
- 按这个地址实测，两个压缩包都能下载，共约 312 MB。
- **不下载也行。** 把 `BROWSER_TYPE` 设为 `cdp-connect`，接管本机已装的 Chrome（§5.2 方案 B）。这条路 2026-12-13 已实测可用，本次构建用的就是它；代价见 §5.2 的对比表。

### 3.6 资源与网络：够用，偏紧

磁盘和内存的余量见 §11。网络在探测时全部可达。两点需要留意：两个磁盘都已用近九成；Chromium 下载依赖 `storage.googleapis.com`，PyPI 和 npm 都是直连，没有镜像兜底。

## 4. 方案总览

```mermaid
flowchart LR
    Browser["浏览器<br/>localhost:8080"] -->|"HTTP 页面 /ui-session"| UI["node localServer.js<br/>:8080"]
    Browser -->|"HTTP 截图 / 录屏"| ART["node artifactServer.js<br/>:9090"]
    Browser -->|"HTTP + WebSocket API"| API["skyvern run server<br/>127.0.0.1:8000"]
    UI -->|"POST /ui-session 换会话令牌"| API
    API -->|"启动 / 控制"| CH["Chromium 1228"]
    API -->|"LLM 请求"| LLM["模型供应商 API"]
    API --> DB[("SQLite<br/>~/.skyvern/data.db")]
    API -->|"写制品"| FILES["artifacts / videos / har"]
    ART -->|"读文件"| FILES
```

| 端口 | 进程 | 绑定地址 | 依据 |
|------|------|----------|------|
| 8000 | `skyvern run server` | `127.0.0.1` | `skyvern/cli/run_commands.py:60-62` |
| 8080 | `node localServer.js` | 所有网卡 | `skyvern-frontend/localServer.js:515` |
| 9090 | `node artifactServer.js` | 所有网卡 | `skyvern-frontend/artifactServer.js:89` |

| 决策 | 选择 | 理由 |
|------|------|------|
| Python 版本 | uv 托管的 3.11.15 | 与上游 CI 使用的一致；不受 PATH 上其他 Python 版本影响 |
| 依赖集合 | `--extra server --no-dev` | `server` 是服务端运行的全集（`pyproject.toml:97`）。`dev` 组只在跑测试时需要（`pyproject.toml:209`），而且含需要源码构建的包 |
| 数据库 | 默认 SQLite | 本机没有 PostgreSQL；零配置 |
| UI 启动 | 直接运行两个 Node 脚本；或让 npm 改用 bash 后用 `skyvern run ui` | 默认配置下 `skyvern run ui` 在 Windows 不可用，原因和修复办法见 §8.C |
| 浏览器 | Playwright 自带的 Chromium（有界面） | 支持最完整的路径，不涉及 Windows 上已知不可用的浏览器扩展配对。**本次构建实际用的是下一行的替代方案** |
| 实时画面 | `cdp` | `vnc` 模式需要 VNC 服务端，原生 Windows 没有 |
| 浏览器（可选替代，本次构建采用） | 本机已有的 Chrome | 不用下载。代价是没有任务录屏、下载不可用，见 §5.2 方案 B |
| 模型（可选替代，本次构建采用） | GLM-5.4 | 浏览器任务需要能看图的模型。换成正确的 key 后模型调用已验证，见 §5.3 |

构建完成后会新增这些内容，全部已被 `.gitignore` 忽略或位于仓库之外。本次构建实际产生了哪些，见“构建记录”里的“现在机器上有什么”：

| 路径 | 内容 | 由哪一步产生 | 忽略规则 |
|------|------|--------------|----------|
| `.venv\` | Python 虚拟环境 | §5.1 | `.gitignore:120` |
| `.env` | 后端配置，含 `SKYVERN_API_KEY` | §5.3 手写；§6.1 追加 key | `.gitignore:119` |
| `skyvern-frontend\node_modules\` | npm 依赖 | §5.5 | `.gitignore:186` |
| `skyvern-frontend\.env` | 前端构建配置，含 `VITE_SKYVERN_API_KEY` | §5.4 手写；§6.1 追加 key | `.gitignore:119` |
| `skyvern-frontend\dist\` | 前端构建产物 | §5.5 | `.gitignore:23` |
| `%USERPROFILE%\.skyvern\` | SQLite 数据库、凭据保险库 | §6.1 | 仓库之外 |
| `%LOCALAPPDATA%\ms-playwright\chromium-1228` 等 | 浏览器。仅方案 A；本次构建用方案 B，没有下载 | §5.2 | 仓库之外 |
| `%LOCALAPPDATA%\skyvern-chrome` | 方案 B 里 Skyvern 专用的 Chrome 配置目录 | §5.2 启动 Chrome 时 | 仓库之外 |
| `videos\`、`har\`、`log\`、`temp\`、`downloads\`、`skyvern\artifacts\` | 运行数据 | 运行任务时 | `.gitignore:166`、`.gitignore:176`、`.gitignore:8`、`.gitignore:179`、`.gitignore:26`、`.gitignore:168` |

文中命令以 PowerShell 写法为主，工作目录是仓库根 `D:\dev\git\z_jordon\fork\reading\skyvern`。如果你的终端是 Git Bash，§12.2 给出了覆盖全部步骤的 Git Bash 写法，两种写法可以混用。

## 5. 构建步骤

### 5.0 预检

```powershell
cd D:\dev\git\z_jordon\fork\reading\skyvern
git status --short
uv --version
uv python find 3.11
node --version
npm --version
Get-NetTCPConnection -State Listen -LocalPort 8000,8080,9090 -ErrorAction SilentlyContinue
```

期望：`git status` 没有以 ` M` 或 ` D` 开头的行；`uv python find 3.11` 输出一个 `python.exe` 路径；端口查询没有输出。

### 5.1 安装 Python 依赖

```powershell
uv sync --python 3.11 --extra server --no-dev --locked
```

期望：输出里有 `Resolved 407 packages`、`Prepared 217 packages`、`Installed 217 packages` 三行。会有一行 `Building skyvern @ file:///…` 和一行 `Built skyvern`，那是把项目自身装成可编辑包，不是在编译第三方包。本机还会出现一条警告 `Failed to hardlink files; falling back to full copy`：uv 缓存在 C 盘，`.venv` 在 D 盘，跨盘无法硬链接，属正常现象。

| 参数 | 含义（`uv sync --help` 原文翻译） |
|------|------------------------------------|
| `--python 3.11` | 指定项目环境使用的解释器。这里会选中 uv 托管的 3.11.15，不会另外下载 |
| `--extra server` | 安装 `server` 这个可选依赖组 |
| `--no-dev` | 不安装 dev 依赖组 |
| `--locked` | 断言 `uv.lock` 保持不变；锁文件与 `pyproject.toml` 不一致时报错，而不是改写锁文件 |

验证：

```powershell
.\.venv\Scripts\skyvern.exe --help
```

期望列出 `run`、`doctor`、`status`、`stop` 等命令。

### 5.2 浏览器：二选一

两个方案都能跑。方案 A 由 Skyvern 自己启动浏览器；方案 B 用本机已装的 Chrome，不用下载任何浏览器。

| | 方案 A：Playwright 自带的 Chromium | 方案 B：本机已有的 Chrome |
|---|---|---|
| 需要下载 | 约 312 MB，占 C 盘约 0.75 GB | 不需要 |
| `.env` 里的 `BROWSER_TYPE` | `chromium-headful`（或 `chromium-headless`） | `cdp-connect` |
| 浏览器由谁启动 | Skyvern | 你自己 |
| 用哪个登录身份 | 默认是全新的配置目录 | 你指定的 Chrome 配置目录 |
| 任务录屏 | 有 | 接管已有浏览器时没有 |
| 任务里触发文件下载 | 由 Playwright 处理 | Windows 上不可用 |
| 按任务改时区 | 支持 | 不支持 |

#### 方案 A：Playwright 自带的 Chromium

```powershell
.\.venv\Scripts\python.exe -m playwright install chromium
```

会下载约 312 MB，安装到 `%LOCALAPPDATA%\ms-playwright\`。已有的 chromium-1255 不会被删除，那是别的 Playwright 版本在用。

验证：

```powershell
Test-Path "$env:LOCALAPPDATA\ms-playwright\chromium-1228"
```

期望返回 `True`。不要以 `skyvern doctor` 的浏览器检查为准：它只看目录里有没有 `chromium-*`（`skyvern/cli/doctor.py:129-143`），本机已有 1255，不装 1228 也会显示正常。

#### 方案 B：本机已有的 Chrome

本机装的是 Chrome 159.0.8154.58（评估当天是 158.0.8127.108，Chrome 会自动更新），路径 `C:\Program Files\Google\Chrome\Application\chrome.exe`。Skyvern 通过调试协议接管它，对应 `cdp-connect`（`skyvern/webeye/browser_factory.py:1742-1832`、`skyvern/webeye/browser_factory.py:1957`）。

`.env` 里用下面三行，并跳过方案 A 的下载步骤：

```dotenv
BROWSER_TYPE=cdp-connect
BROWSER_REMOTE_DEBUGGING_URL=http://127.0.0.1:9222
BROWSER_STREAMING_MODE=cdp
```

然后自己启动 Chrome，用一个专门给 Skyvern 用的配置目录和调试端口。Git Bash：

```bash
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --remote-debugging-port=9222 \
  --user-data-dir="$LOCALAPPDATA/skyvern-chrome" \
  --no-first-run --no-default-browser-check &
```

验证：

```bash
curl http://127.0.0.1:9222/json/version
```

期望返回 JSON，里面有 `"Browser": "Chrome/159…"` 和 `webSocketDebuggerUrl`。每次用 Skyvern 之前，这个 Chrome 窗口要开着。

这样做的考虑：

- 配置目录和日常用的 Chrome 分开，是两个互不相干的实例，日常的 Chrome 不用关。
- 不登录任何账号就能跑公开网页的任务；需要登录的网站，在这个窗口里单独登录。
- 不带 `--remote-debugging-address` 参数时，调试端口只监听 `127.0.0.1`（本机实测）。本机任何进程都能通过这个端口完全控制这个 Chrome，不要把它暴露到局域网。

Skyvern 的代码里还有另外两种接法，各有限制：

| 接法 | 怎么做 | 限制 |
|------|--------|------|
| 用日常的 Chrome 配置 | 在 Chrome 里打开 `chrome://inspect/#remote-debugging` 并启用，再把 `BROWSER_REMOTE_DEBUGGING_URL` 设成 `DevToolsActivePort` 文件里完整的 `ws://127.0.0.1:<端口>/devtools/browser/…` 地址（`skyvern/cli/browser.py:155-167`、`skyvern/webeye/cdp_connection.py:331-340`） | 代理以你的登录身份操作，并在你正在用的窗口里开标签页；Chrome 重启后地址会变，要改 `.env` 并重启后端。这种接法没有实测 |
| 让 Skyvern 代为启动 | 再加一行 `CHROME_EXECUTABLE_PATH=C:\Program Files\Google\Chrome\Application\chrome.exe` | 要求先关掉所有 Chrome 窗口（`skyvern/webeye/browser_factory.py:1776-1782`）；会把整个 Chrome 配置目录复制到仓库下的 `tmp\user_data_dir`，本机这个目录有 836 MB（`skyvern/webeye/browser_factory.py:1783-1797`、`skyvern/webeye/browser_factory.py:1714-1719`）；端口固定用 9222，启动参数里带 `--remote-debugging-address=0.0.0.0`（`skyvern/webeye/browser_factory.py:1801-1808`），在 Windows 上是否因此对外监听没有验证 |

方案 B 的限制（均来自读代码。接管本身已于 2026-12-13 实测通过，见本节末尾；下面前两条在验证时没有触发）：

- **没有任务录屏。** 录屏只在 Skyvern 自己启动浏览器时配置，接管已有浏览器时不会配置（`skyvern/webeye/attach_only.py:1-15`），而且会直接复用浏览器已有的上下文（`skyvern/webeye/browser_factory.py:1899-1919`）。UI 里的实时画面不受影响。
- **任务里触发文件下载会出错。** 任务启用下载时走的是另一套下载拦截器，它在 Windows 上缺少所需的系统特性，绑定时就报 `confined download writes are unsupported`（`skyvern/webeye/cdp_download_interceptor.py:2905-2911`、`skyvern/webeye/cdp_download_interceptor.py:1921`）。
- **不能按任务改时区**（`skyvern/webeye/browser_factory.py:1749-1750`）。方案 A 可以（`skyvern/webeye/browser_factory.py:961-965`）。
- **Chrome 没开或端口不对，任务会在启动浏览器这一步失败。**

验证情况（2026-12-13 构建后）：这条路已经用 Skyvern 自己跑通。通过正式接口 `POST /v1/browser_sessions` 创建会话，后端用 Playwright 1.61 连上本机 Chrome 159，把页面导航到了目标网址，会话进入 `running`；`stream_transport=cdp`，`recordings` 为空，和上面的限制一致。关闭会话后，被接管的 Chrome 窗口和标签页仍然保留。接管验证用的是无界面 Chrome 和临时配置目录。上面的 Git Bash 启动命令另外单独验证过：改成有界面启动后，调试端口返回 `Chrome/159.0.8154.58`，只监听 `127.0.0.1:9222`。有界面窗口没有交给 Skyvern 接管过，任务里的页面元素抓取也没有测，详见“构建记录”。

### 5.3 写后端配置 `.env`

在仓库根新建 `.env`。**不要直接复制 `.env.example`**：它带着指向 PostgreSQL 的 `DATABASE_STRING`（`.env.example:152`），本机没有 PostgreSQL，启动会失败；而且所有模型供应商都是关闭的，`LLM_KEY` 是空的（`.env.example:109`）。

用编辑器保存为 UTF-8（无 BOM）。不要在 PowerShell 5.1 里用 `>` 重定向生成，它写出的是 UTF-16；在 Git Bash 里用 heredoc 写入没有这个问题（实测写出的是无 BOM 的 UTF-8、LF 换行），写法见 §12.2。建议内容里只放 ASCII，不要加中文注释。

```dotenv
PORT=8000
SKYVERN_BASE_URL=http://localhost:8000
BROWSER_TYPE=chromium-headful
BROWSER_STREAMING_MODE=cdp
VIDEO_PATH=./videos
SKYVERN_TELEMETRY=false
ENABLE_OPENAI=true
OPENAI_API_KEY=sk-replace-with-your-key
LLM_KEY=OPENAI_GPT5_5
```

最后三行是模型配置，按你用的供应商替换，见下面的表。

| 变量 | 作用 | 不设的后果 |
|------|------|------------|
| `PORT=8000` | 后端端口 | 默认就是 8000（`skyvern/config.py:430`），写出来是为了明确 |
| `SKYVERN_BASE_URL=http://localhost:8000` | CLI 命令访问的服务地址 | 默认指向云端 `https://api.skyvern.com`（`skyvern/config.py:1105`），`doctor` 的连通性检查会去连云端而不是本地服务（`skyvern/cli/doctor.py:174-176`） |
| `BROWSER_TYPE=chromium-headful` | 用 Playwright 自带的 Chromium，弹出浏览器窗口 | 默认即此值（`skyvern/config.py:111`）。想要无界面，改成 `chromium-headless`；想用本机已有的 Chrome，改成 `cdp-connect`（§5.2 方案 B） |
| `BROWSER_STREAMING_MODE=cdp` | 在 UI 里实时观看浏览器画面 | 代码默认是 `vnc`（`skyvern/config.py:259`），需要 VNC 服务端，原生 Windows 跑不起来。`skyvern doctor` 也要求本地安装使用 `cdp`（`skyvern/cli/doctor.py:55`、`skyvern/cli/doctor.py:714-754`） |
| `VIDEO_PATH=./videos` | 录屏输出目录 | 默认是 `./video`（`skyvern/config.py:130`），这个目录没有被忽略（`.gitignore` 忽略的是 `videos/`，见 `.gitignore:166`），会让 `git status` 出现未跟踪文件 |
| `SKYVERN_TELEMETRY=false` | 关闭匿名使用统计 | 默认开启（`skyvern/config.py:552`，说明见 `README.md:590`） |

`DATABASE_STRING` 不要写，不写才用 SQLite（`skyvern/config.py:23-36`）。

模型供应商配置，四种任选其一（键名来自 `skyvern/config.py:643-709`）：

| 供应商 | 要写的行 | 说明 |
|--------|----------|------|
| OpenAI | `ENABLE_OPENAI=true`、`OPENAI_API_KEY=…`、`LLM_KEY=OPENAI_GPT5_5` | 其他可用键有 `OPENAI_GPT5_4`、`OPENAI_GPT5_4_MINI` 等（`skyvern/forge/sdk/api/llm/config_registry.py:298-518`） |
| Anthropic | `ENABLE_ANTHROPIC=true`、`ANTHROPIC_API_KEY=…`、`LLM_KEY=ANTHROPIC_CLAUDE4.6_SONNET` | 其他可用键有 `ANTHROPIC_CLAUDE5.5_SONNET` 等（`skyvern/forge/sdk/api/llm/config_registry.py:654-814`） |
| OpenAI 兼容端点 | `ENABLE_OPENAI_COMPATIBLE=true`、`OPENAI_COMPATIBLE_API_BASE=…`、`OPENAI_COMPATIBLE_API_KEY=…`、`OPENAI_COMPATIBLE_MODEL_NAME=…`、`OPENAI_COMPATIBLE_SUPPORTS_VISION=true`、`LLM_KEY=OPENAI_COMPATIBLE` | `LLM_KEY` 必须等于 `OPENAI_COMPATIBLE_MODEL_KEY`，默认值是 `OPENAI_COMPATIBLE`（`skyvern/config.py:829`）。模型需要支持图片输入，否则看不到截图；`OPENAI_COMPATIBLE_SUPPORTS_VISION` 默认是 false（`skyvern/config.py:827`） |
| Ollama（本机未安装） | `ENABLE_OLLAMA=true`、`OLLAMA_SERVER_URL=http://localhost:11434`、`OLLAMA_MODEL=…`、`OLLAMA_SUPPORTS_VISION=true`、`LLM_KEY=OLLAMA` | 注册逻辑在 `skyvern/forge/sdk/api/llm/config_registry.py:2060-2078`。16 GB 内存下同时跑浏览器、后端和本地模型会比较紧张（推断） |

#### 用 GLM（智谱）

Skyvern 没有内置的 GLM 供应商，按上表的“OpenAI 兼容端点”配置即可：

```dotenv
ENABLE_OPENAI_COMPATIBLE=true
OPENAI_COMPATIBLE_API_BASE=https://open.bigmodel.cn/api/coding/paas/v4
OPENAI_COMPATIBLE_API_KEY=replace-with-your-key
OPENAI_COMPATIBLE_MODEL_NAME=glm-5.4
OPENAI_COMPATIBLE_SUPPORTS_VISION=true
OPENAI_COMPATIBLE_MAX_TOKENS=16384
EMBER_RAW_SECRET_SAFETY_TIMEOUT_SECONDS=60
EMBER_COMPLETION_JUDGE_TIMEOUT_SECONDS=60
LLM_KEY=OPENAI_COMPATIBLE
```

| 事项 | 结论 | 依据 |
|------|------|------|
| 选哪个模型 | `glm-5.4`，它原生支持图片、视频和文件输入 | [官方模型页](https://docs.bigmodel.cn/cn/guide/models/glm-5.4)写明“原生支持图像、视频与文件输入的多模态理解”。图片用 OpenAI 风格的 `image_url` 内容块传递，和 Skyvern 发截图的方式一致 |
| 不要用 `glm-5.3` 驱动浏览器任务 | 它只支持文本，看不到截图 | [官方模型页](https://docs.bigmodel.cn/cn/guide/models/text/glm-5.3)写明“GLM-5.3 目前仅支持处理文本模态信息”。只能用它的话，把 `OPENAI_COMPATIBLE_SUPPORTS_VISION` 设为 `false`，Skyvern 会不再发送截图（`skyvern/forge/sdk/api/llm/api_handler_factory.py:777-778`） |
| 思考模式 | 关不掉，每一步都会先思考 | GLM-5.4 官方页写明 `thinking.type` 只支持 `enabled`；GLM-5.3 官方页写明“不支持禁用思考” |
| 输出上限要调大 | 默认只有 4096 token，思考内容可能把它耗尽，导致回答被截断 | 默认值在 `skyvern/config.py:678`，赋给 OpenAI 兼容端点的位置在 `skyvern/forge/sdk/api/llm/config_registry.py:2265`，覆盖项是 `OPENAI_COMPATIBLE_MAX_TOKENS`（`skyvern/config.py:825`）。GLM-5.4 的最大输出是 128K。“会被截断”是推断，没有实测 |
| Coding Plan 的使用范围 | **官方写明 Coding Plan 只限在指定工具中使用，Skyvern 不在其列** | [官方文档](https://docs.bigmodel.cn/cn/coding-plan/tool/others.md)原文：“仅限在以下官方支持的指定工具与产品环境中使用，用户不得将订阅权益用于以下范围之外的工具或场景。”名单里是 Claude Code、Cline、OpenCode 等编码工具和若干通用 Agent 产品，没有 Skyvern。[官方 FAQ](https://docs.bigmodel.cn/cn/coding-plan/faq)的问题“套餐额度有应用场景限制吗？”回答说，在指定工具之外调用“不可享用 Coding 套餐的额度”，自建应用等 API 集成场景要用标准 API 按协议计费。这是条款上的规定。2026-12-13 遇到的 1113 与此无关，是 key 填错了，见下方实测结果 |

端点地址（官方文档）：标准按量付费 key 的端点是 `https://open.bigmodel.cn/api/paas/v4`（[接口说明](https://docs.bigmodel.cn/cn/guide/develop/openai/introduction)）；上面的配置块写的是 Coding Plan 的端点 `https://open.bigmodel.cn/api/coding/paas/v4`。官方 FAQ 写明两种 key 分开管理、互不通用：套餐 key 要在 Coding Plan 页面新建。所有套餐都包含 `GLM-5.4`、`GLM-5.3`、`GLM-5.3-Flash`，所以模型名不是问题所在。

实测结果分两段。**第一次尝试（2026-12-13 上午，key 填错了）**：后端启动时注册模型成功，但第一次真正调用就失败了。Skyvern 在把聊天消息交给模型之前，会先单独调用一次模型做安全预检，判断消息里有没有粘贴密码或 API key（`skyvern/forge/sdk/ember/request_policy.py:5238`，限时 12 秒，`skyvern/config.py:277`）。预检没完成时它不放行：模型读不到这条消息，这一轮直接结束，界面显示 `I couldn't finish safety screening on that message, so I never read it…`（`skyvern/forge/sdk/ember/request_policy.py:634-637`），终端 1 里对应一条 `raw-secret safety provider failed`（`skyvern/forge/sdk/ember/request_policy.py:496-500`）。这次预检调用被智谱拒绝：HTTP 429，错误码 1113，`余额不足或无可用资源包,请充值。`，Skyvern 把它记为 `provider_error`。之后在进程内用同一个处理函数复现，结果相同。

为什么是 1113：`.env` 里填的是标准计费的 key，不是 Coding Plan 的 key。标准 key 的账户没有余额，所以哪个端点都是 1113。当天的对照实验全部用的是这条填错的 key：

| 请求 | 结果 |
|------|------|
| Skyvern 实际发出的请求（离线抓取后重放） | 429 / 1113 |
| 最简请求：纯文本内容、`max_tokens`，不带 Skyvern 的请求头 | 429 / 1113 |
| 在最简请求上逐项加回 Skyvern 的特征：内容分段、`max_completion_tokens`、`temperature 0`、全部请求头 | 4 项都是 429 / 1113 |
| Coding Plan 端点，`glm-5.3`、`glm-5.3-flash` | 都是 429 / 1113 |
| 标准端点 `api/paas/v4`，`glm-5.4`、`glm-5.3-flash` | 都是 429 / 1113 |
| Anthropic 协议端点 `api/anthropic`，`glm-5.4`、`glm-5.3` | 都是 429 / 1113 |
| 不存在的模型 id | 400 / 1211 `模型不存在`，不是 1113 |

这些结果说明 1113 与 Skyvern 的请求方式无关。官方 FAQ 也写明套餐 key 与标准 key 分开管理、互不通用，报“余额不足”是没有满足套餐的使用条件。

**换成正确的 key 之后（同日 09:30 之后）**：

| 检查 | 结果 |
|------|------|
| 直连 Coding Plan 端点的最简请求 | HTTP 200，2.2 秒 |
| Skyvern 的安全预检函数 `screen_raw_secret_safety` | 返回 `clean`；6 次用时 9.1、9.3、9.5、10.1、10.3、11.1 秒 |
| 带截图的请求（一张左红右蓝的小图） | 回答 `Red, blue`，9.5 秒 |

**要注意限时。** 安全预检默认只等 12 秒（`skyvern/config.py:277`），而 GLM-5.4 的思考模式关不掉，上面这个小请求就要 10 秒左右，余量只有一两秒；慢一点就会超时，界面又会出现那句 `I couldn't finish safety screening…`。因此 `.env` 里加了两行（上面的配置块已包含）：

```dotenv
EMBER_RAW_SECRET_SAFETY_TIMEOUT_SECONDS=60
EMBER_COMPLETION_JUDGE_TIMEOUT_SECONDS=60
```

第二行是同一类问题：判断任务是否完成的辅助调用默认也只等 12 秒（`skyvern/config.py:295`，用在 `skyvern/forge/sdk/ember/completion_verification.py:2950`）。它没有实测过，是按安全预检的耗时推断的。

没有验证的部分：界面里从对话到生成并执行任务的完整流程还没有用正确的 key 重跑过；GLM-5.4 能否稳定按 Skyvern 要求的 JSON 格式输出动作、一个任务要多久，都要到那时才知道。后端只在启动时读取 `.env`，换 key 或改配置后要重启后端。

`SKYVERN_API_KEY` 不用写。首次启动后端时会自动生成并追加到这个文件（§6.1）。

### 5.4 写前端配置 `skyvern-frontend\.env`

内容和 `.env.example:5-27` 相同，但去掉了 `VITE_SKYVERN_API_KEY=YOUR_API_KEY` 这一行（`.env.example:17`）。真实的 key 同样由后端首次启动时写入。

```dotenv
VITE_BROWSER_STREAMING_MODE=cdp
VITE_API_BASE_URL=http://localhost:8000/api/v1
VITE_ARTIFACT_API_BASE_URL=http://localhost:9090
VITE_WSS_BASE_URL=ws://localhost:8000/api/v1
VITE_ENABLE_LOG_ARTIFACTS=false
VITE_ENABLE_CODE_BLOCK=true
VITE_ENABLE_2FA_NOTIFICATIONS=true
```

这一步要在构建前端**之前**做。`VITE_` 开头的变量在构建时写进产物（读取位置：`skyvern-frontend/src/util/env.ts:1`、`skyvern-frontend/src/util/env.ts:14`、`skyvern-frontend/src/util/env.ts:17`、`skyvern-frontend/src/util/env.ts:34`），漏掉的话 `VITE_API_BASE_URL` 会是 `undefined`（它没有默认值），流媒体模式会回落到 `vnc`。以后改了这个文件，需要重新执行 `npm run build`。

### 5.5 构建前端

```powershell
cd D:\dev\git\z_jordon\fork\reading\skyvern\skyvern-frontend
npm ci
npm run build
cd ..
```

期望：`npm ci` 先装包，本机实测装了 790 个，用时 2 分钟（锁文件里是 853 个条目，差的部分应该是本平台用不到的可选包，这是推断）；`npm run build` 先做类型检查，再打包，本机实测 28 秒，结束时列出 `dist/` 下的文件。验证 `skyvern-frontend\dist\index.html` 存在。

本机实测时是直接带着下面这个设置构建的，没有测试不带它是否够用。如果构建因内存不足中断，同样这样放宽 Node 的堆上限后重试：

```powershell
$env:NODE_OPTIONS="--max-old-space-size=4096"
npm run build
```

`npm ci` 结束时会报告 `9 moderate severity vulnerabilities`。这是前端依赖树里已知的漏洞，由锁文件决定，不是本机配置造成的。`npm audit fix` 会改动锁文件，本文没有执行。

## 6. 运行步骤

### 6.1 首次启动后端（终端 1）

```powershell
cd D:\dev\git\z_jordon\fork\reading\skyvern
.\.venv\Scripts\skyvern.exe run server
```

必须在仓库根执行：后端读取的是**当前目录**下的 `.env`（`skyvern/utils/env_paths.py:28-36`、`skyvern/utils/env_paths.py:94-98`）。

期望终端出现 `Starting Skyvern API Server on port 8000...`（`skyvern/cli/run_commands.py:361`）。首次启动会自动完成（`skyvern/forge/api_app.py:384-427`、`skyvern/forge/sdk/services/local_org_auth_token_service.py:133-171`）：

1. 创建 `%USERPROFILE%\.skyvern\data.db` 并建表；
2. 创建本地组织；
3. 签发有效期 2 年的 API key（`skyvern/forge/sdk/core/security.py:17`），写入 `.env` 的 `SKYVERN_API_KEY`，同时写入 `skyvern-frontend\.env` 的 `VITE_SKYVERN_API_KEY`（`skyvern/forge/sdk/services/local_org_auth_token_service.py:154-159`）。

日志里应出现 `SQLite bootstrap complete — local org and API key created`。

本机实测（2026-12-13）：从启动到这行日志出现约 45 秒，之后健康检查才返回 200。日志是逐行 JSON，另外有两条警告，含义见“构建记录”的“执行中发现的问题”。

### 6.2 健康检查（终端 2）

```powershell
curl.exe http://127.0.0.1:8000/api/v1/heartbeat
```

期望输出 `Server is running.`（`skyvern/forge/sdk/routes/agent_protocol.py:4523-4535`）。这个接口不需要 API key。在 PowerShell 5.1 里要写 `curl.exe`，因为 `curl` 是 `Invoke-WebRequest` 的别名。

### 6.3 启动 UI（终端 2 和终端 3）

两个终端都要先进入前端目录，`localServer.js` 按**当前目录**找 `dist`（`skyvern-frontend/localServer.js:490`）。

```powershell
cd D:\dev\git\z_jordon\fork\reading\skyvern\skyvern-frontend
node artifactServer.js
```

```powershell
cd D:\dev\git\z_jordon\fork\reading\skyvern\skyvern-frontend
node localServer.js
```

期望第二个终端依次出现 `UI session minting is configured` 和 `Running at http://localhost:8080`，并自动打开浏览器（`skyvern-frontend/localServer.js:504-518`）。这两行输出和自动打开浏览器是按代码写的期望，本机没有直接运行 `localServer.js` 来核对：验证时用一段临时脚本加载同一个模块，让它监听 `127.0.0.1` 的另一个端口，确认了首页、前端包和 `/ui-session` 都正常，见“构建记录”。

后端要先于 UI 启动过至少一次，否则前端 `.env` 里没有 key，`localServer.js` 会打印 `UI session minting is disabled: no organization key found`，页面请求全部返回 503（`skyvern-frontend/localServer.js:407-413`）。补上 key 后要重启 `node localServer.js`，它只在启动时读一次 `.env`（`skyvern-frontend/localServer.js:115-125`）。

### 6.4 日常启动与停止

以后每次使用，按顺序开三个终端：

| 终端 | 目录 | 命令 |
|------|------|------|
| 1 | 仓库根 | `.\.venv\Scripts\skyvern.exe run server` |
| 2 | `skyvern-frontend` | `node artifactServer.js` |
| 3 | `skyvern-frontend` | `node localServer.js` |

停止：在每个终端按 `Ctrl+C`。`skyvern stop all` 也可以（`skyvern/cli/stop_commands.py:92-181`），但它在 Windows 上是直接强制结束进程：它先调用 `psutil.Process.terminate()`，等待 3 秒后才升级为 `kill()`（`skyvern/cli/stop_commands.py:44-70`），而 `terminate()` 在 Windows 上等同于 `kill()`（psutil 文档原话是 “On Windows this is an alias for kill()”）。后端因此来不及走收尾逻辑，优先用 `Ctrl+C`。

## 7. 验证清单

| # | 检查项 | 命令（仓库根执行） | 通过标准 |
|---|--------|--------------------|----------|
| 1 | 命令行可用 | `.\.venv\Scripts\skyvern.exe --help` | 列出命令 |
| 2 | 浏览器已安装（仅方案 A） | `Test-Path "$env:LOCALAPPDATA\ms-playwright\chromium-1228"` | `True` |
| 3 | 后端在运行 | `curl.exe http://127.0.0.1:8000/api/v1/heartbeat` | `Server is running.` |
| 4 | API key 已生成 | `Select-String -Path .env -Pattern '^SKYVERN_API_KEY='` | 命中一行，值不是 `PLACEHOLDER` |
| 5 | 安装诊断 | `.\.venv\Scripts\skyvern.exe doctor` | 没有 `error`；与 Docker 相关的警告可以忽略 |
| 6 | 服务状态 | `.\.venv\Scripts\skyvern.exe status` | API 和 UI 显示运行中。PostgreSQL 一行显示未运行属正常，本方案用的是 SQLite（`skyvern/cli/status.py:22-35`） |
| 7 | UI 可用 | 浏览器打开 http://localhost:8080 | 能进入任务创建页，没有 API key 相关的提示条。构建验证只测到 HTTP 层（页面和资源能取到），没有在浏览器里实际操作 |
| 8 | 端到端 | 见下方脚本 | 任务状态最终为 `completed`，UI 里能看到浏览器操作和截图。模型调用已单独验证；这一项本身尚未执行 |
| 9 | 仅方案 B：Chrome 可接管 | `curl http://127.0.0.1:9222/json/version` | 返回带 `webSocketDebuggerUrl` 的 JSON |

端到端脚本（后端和 UI 都在运行时，在仓库根执行）：

```powershell
# 后端写入的 key 两端带单引号，这里把两种引号一并去掉
$key = ((Select-String -Path .env -Pattern '^SKYVERN_API_KEY=' | Select-Object -Last 1).Line -split '=', 2)[1].Trim('"', "'")
$headers = @{ "x-api-key" = $key }
$body = '{"prompt": "What is the main heading on this page?", "url": "https://example.com"}'
$run = Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/v1/run/tasks" -Headers $headers -ContentType "application/json; charset=utf-8" -Body $body
$run.run_id
$run.status
# 等一会儿再查，status 应从 created 或 running 变为 completed
Invoke-RestMethod -Uri "http://127.0.0.1:8000/v1/runs/$($run.run_id)" -Headers $headers | Select-Object run_id, status
```

接口说明：`POST /v1/run/tasks` 接受 `prompt`、`url` 等字段（`skyvern/schemas/runs.py:221-261`），返回 `run_id` 和 `status`（`skyvern/schemas/runs.py:741-760`）；鉴权用请求头 `x-api-key`（`skyvern/forge/sdk/services/org_auth_service.py:217-224`）。状态取值见 `skyvern/schemas/run_enums.py:31-40`。`example.com` 打不开的话换一个你能访问的网页。

## 8. 备选方案

### A. 官方一键命令

```powershell
.\.venv\Scripts\skyvern.exe quickstart --non-interactive
```

非交互模式会补装缺失的服务端依赖、跳过所有提问、使用无界面 Chromium、不启动服务、不装 PostgreSQL（`skyvern/cli/quickstart.py:794-801`、`skyvern/cli/quickstart.py:839-859`）。它还会把前后端的流媒体模式都设成 `cdp`（`skyvern/cli/quickstart.py:598-616`）。之后仍要自己补模型配置，并按 §6 启动。这条路径在 Windows 上没有执行验证过。

README 的贡献者流程是 `uv sync --group dev` 加 `uv run skyvern quickstart`（`README.md:549-560`）。交互模式会询问是否立即启动服务，默认是（`skyvern/cli/quickstart.py:380-387`）；启动时它在后台执行 `run ui`（`skyvern/cli/utils.py:74-76`），在原生 Windows 上这一步会失败。`skyvern run all` 走的是同一段逻辑（`skyvern/cli/run_commands.py:574-578`）。所以本方案没有采用这条流程。

### B. 前端开发模式

改前端代码时用 Vite 开发服务器代替构建：

```powershell
cd D:\dev\git\z_jordon\fork\reading\skyvern\skyvern-frontend
npm run dev
```

它同样监听 8080（`skyvern-frontend/vite.config.ts:18-20`），并内置了 `/ui-session` 中间件（`skyvern-frontend/vite.config.ts:47-100`）。制品服务仍需另开一个终端运行 `node artifactServer.js`。

### C. 让 `skyvern run ui` 恢复可用

`run ui` 失败的原因不是你的终端，而是 npm 默认用 cmd.exe 执行 `package.json` 里的脚本。让 npm 改用 bash 就行，不需要改 Skyvern 的代码。

**只对当前终端生效**（推荐先这样试）。启动前设置一个环境变量，`skyvern` 启动的子进程会继承它。

Git Bash：

```bash
export npm_config_script_shell="D:/soft/Git/bin/bash.exe"
./.venv/Scripts/skyvern.exe run ui
```

PowerShell：

```powershell
$env:npm_config_script_shell = "D:\soft\Git\bin\bash.exe"
.\.venv\Scripts\skyvern.exe run ui
```

关掉终端就失效，不影响其他 npm 项目。想每次自动生效，可以把这行 `export` 写进 shell 的启动文件；代价是之后在这个终端里运行的所有 npm 项目都会受影响。

**全局生效**：

```powershell
npm config set script-shell "D:\soft\Git\bin\bash.exe"
```

代价是这台机器上**所有** npm 项目的脚本都改由 bash 执行。撤销用 `npm config delete script-shell`。

验证情况：npm 这一层已在本机用最小项目验证。从 Git Bash 和 PowerShell 里分别执行一个含 `if [ -d … ]` 的脚本，默认都报 `此时不应有 -d。`、退出码 1；设置 `npm_config_script_shell` 后都正常执行、退出码 0；经 Python 的 `subprocess.run(…, shell=True)` 启动时结果相同。完整的 `skyvern run ui` 仍然没有跑过，日常启动建议还是用 §12 里的三个终端写法。

启用后，`run ui` 会先执行 `npm install`，再执行 `npm run start`，后者完成构建并同时启动两个 Node 服务（`skyvern/cli/run_commands.py:454-457`、`skyvern-frontend/package.json:19`）。`run ui-dev` 和 `run all` 用的是同一种启动方式，应当同样可用（`skyvern/cli/run_commands.py:488-491`、`skyvern/cli/utils.py:74-76`）。`run dev` 仍然不行，它的失败原因不同，见 §3.4。

`run ui` 用的是 `npm install` 而不是 `npm ci`。执行后如果 `git status` 显示 `skyvern-frontend/package-lock.json` 被改动，用 `git checkout -- skyvern-frontend/package-lock.json` 还原。

### D. Docker Compose

启动 Docker Desktop，在仓库根把 `.env.example` 复制为 `.env` 并填好模型配置，然后 `docker compose up -d`。它使用预构建镜像（`docker-compose.yml:21`、`docker-compose.yml:160`）和自带的 PostgreSQL 容器（`docker-compose.yml:3`、`docker-compose.yml:62`），数据落在 `./postgres-data`（`docker-compose.yml:9`），端口同样是 8000、8080、9090（`docker-compose.yml:34`、`docker-compose.yml:167-168`）。

注意：探测时 Docker 引擎没有运行；镜像来自 `public.ecr.aws`，是否可达没有测；镜像和卷还要再占若干 GB。8080 和 9090 在这个方案下同样对局域网开放。

## 9. 风险与注意事项

### 9.1 用真实模型跑任务还没有成功过

构建、首次启动、浏览器接管都已在 2026-12-13 实际跑通（见“构建记录”）。完整任务没有跑通过：2026-12-13 的第一次尝试在第一条消息的安全预检处被拒，原因是 key 填错了（§5.3）；换成正确的 key 后，单独的模型调用已通过，但完整流程还没有重跑，页面元素抓取、提示词组装、动作解析都还没有执行到。如果出问题，排查顺序：

1. 改过 `.env` 先重启后端。然后看终端 1 里 `raw-secret safety screen` 那一行：`failure_kind=provider_error` 是模型端点拒绝了请求（key 或额度的问题，§5.3）；`failure_kind=timeout` 是预检超过了限时，按 §5.3 调大。
2. 看**终端 1** 的输出。后端日志是逐行 JSON，异常会带 `exc_info`。
3. 确认是在仓库根启动的（`.env` 从当前目录读取）。
4. 用 §7 的前 4 项逐一定位是环境、浏览器、后端还是配置的问题。

上游 CI 只在 Ubuntu 上跑（见 `out/Windows兼容性分析.md` §5.1），Windows 上的回归没有任何保障。

### 9.2 磁盘余量

两个磁盘都已用近九成。本方案本身占用不大（§11），但每个任务都会保存截图、HTML 和录屏，长期使用需要定期清理仓库根下的 `videos\`、`har\`、`temp\`、`log\` 和 `skyvern\artifacts\`。

### 9.3 UI 进程对局域网开放

事实（均为静态阅读）：

- `node localServer.js` 监听 8080 的所有网卡（`skyvern-frontend/localServer.js:515`）。任何能访问到这个端口的人都能打开 UI，并经 `/ui-session` 拿到一个短时会话令牌（`skyvern-frontend/localServer.js:255-264`）。
- `node artifactServer.js` 监听 9090 的所有网卡（`skyvern-frontend/artifactServer.js:89`），没有任何鉴权，CORS 全开（`skyvern-frontend/artifactServer.js:7`）。它的四个接口把查询参数 `path` 直接当作本机文件路径读取（`skyvern-frontend/artifactServer.js:29-74`），也就是能读当前用户有权读取的任何文件，包括 `.env` 里的 API key。
- 后端的 8000 端口只绑定 `127.0.0.1`，局域网无法直接访问，所以拿到会话令牌的外部主机并不能直接驱动后端。真正需要担心的是 9090 的文件读取。

Docker 方案里这两个端口同样对外发布，但容器内只能看到挂载进去的目录；原生运行时看到的是整块磁盘，影响更大。

处理办法，按侵入性从低到高：

1. 只在可信网络下运行，用完就停掉两个 Node 进程。
2. 确认 Windows 防火墙没有放行 Node.js：控制面板 → Windows Defender 防火墙 → 允许应用通过防火墙。验证方法是用同一局域网里的另一台设备访问 `http://<本机局域网 IP>:9090/artifact/text?path=C:/Windows/win.ini`，能读出文件内容就说明是开放的。
3. 改两行源码，让两个服务只监听本机：把 `skyvern-frontend/localServer.js:515` 改成 `server.listen(8080, "127.0.0.1", …)`，把 `skyvern-frontend/artifactServer.js:89` 改成 `app.listen(9090, "127.0.0.1", …)`。这会改动仓库里的已跟踪文件，本文没有替你改。

### 9.4 长路径未开启

`LongPathsEnabled = 0`，路径上限仍是 260 字符。仓库内最长的已跟踪路径是 166 字符，检出不受影响。仓库根路径连盘符共 41 个字符，加上 `.venv\Lib\site-packages\` 的 25 个，留给包名和文件名的空间还有 190 个字符左右，一般够用。2026-12-13 安装后逐个文件核对过：`.venv` 的 40737 个文件里最长 231 字符，`node_modules` 的 28933 个文件里最长 220 字符，都没有达到 260。如果安装时报 `ENOENT`、`ENAMETOOLONG` 或路径过长错误，按管理员权限执行：

```powershell
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" -Name LongPathsEnabled -Value 1 -PropertyType DWORD -Force
```

然后重开终端再试。该操作需要管理员权限，本文没有执行。

### 9.5 依赖外部网络

- Chromium 从 `storage.googleapis.com` 下载。这个地址不可达时，`playwright install` 会失败。可以用 `PLAYWRIGHT_DOWNLOAD_CONNECTION_TIMEOUT` 放宽超时，或用 `PLAYWRIGHT_DOWNLOAD_HOST`、`PLAYWRIGHT_CHROMIUM_DOWNLOAD_HOST` 指向镜像（`packages/playwright-core/src/server/registry/index.ts:1245-1257`）。镜像地址是否可用本文没有验证。
- PyPI 和 npm 都是直连。uv 不读取 `pip.ini` 里的镜像设置。
- 首次使用时会下载 tiktoken 词表。下载失败不会中断任务，只是退回到近似计数并打一条警告（`skyvern/utils/token_counter.py:14-26`）。

### 9.6 Windows 上的功能降级

以下两项来自 `out/Windows兼容性分析.md`：

- Skyvern 浏览器扩展的配对流程在 Windows 不可用（`skyvern/browser_extension/auth.py:59`、`skyvern/browser_extension/auth.py:76`）。本方案不用浏览器扩展。
- `cdp-connect` 模式（接管本机已装的 Chrome）下，任务里的文件下载不可用（`skyvern/webeye/cdp_download_interceptor.py:2905-2912`）。§5.2 的方案 B 用的就是这个模式，而本次构建采用的就是方案 B，所以**本机现在这套配置不能在任务里下载文件**，需要下载时改用方案 A。

### 9.7 配置陷阱

- **`.env.example` 不能照抄**，原因见 §5.3。
- **本地组织的步数上限默认是 10。** 首次启动创建的本地组织 `max_steps_per_run=10`（`skyvern/forge/sdk/services/local_org_auth_token_service.py:42-47`），它的优先级高于 `.env` 里的 `MAX_STEPS_PER_RUN`（`skyvern/forge/agent.py:5608-5613`），所以在 `.env` 里调大这个值没有用。要调就改组织设置：后端运行时执行 `skyvern config set max_steps_per_run 50`，用 `skyvern config show` 查看。也可以只在单个请求里加 `max_steps`（`skyvern/schemas/runs.py:252-256`）。
- **不要用不带参数的 `uv run skyvern …` 启动。** `uv run` 每次都会按默认配置同步环境，会把 dev 组补装回来。
- **`VITE_` 变量是构建时写入的。** 改了 `skyvern-frontend\.env` 要重新 `npm run build`。
- **API key 会轮换。** key 有效期 2 年；过期后下次启动后端会自动换新并写回两个 `.env`（`skyvern/forge/sdk/services/local_org_auth_token_service.py:94-96`），此时要重启 `node localServer.js`。

## 10. 常见问题

**Q: `uv sync` 报锁文件不一致（`--locked` 失败）**
A: 确认当前在仓库根、`uv.lock` 没被改动。如果环境里设置了 `UV_DEFAULT_INDEX`、`UV_INDEX_URL` 之类的镜像变量，uv 会因为索引地址和锁文件不同而重新解析；临时去掉这些变量再试。本机探测时没有这类变量。

**Q: `uv sync` 的输出里出现 `Building` 或 `Compiling`**
A: 只有 `Building skyvern @ file:///…` 一行属正常，那是项目自身。出现 `Building <第三方包名>`、`Compiling` 或 `error: Failed to build …` 才说明装到了 `server` 之外的东西：检查是否漏了 `--no-dev`，或者误用了 `uv run`。

**Q: 后端启动报端口被占用**
A: `skyvern stop all` 清掉残留进程，或改 `.env` 里的 `PORT`。

**Q: 后端启动报数据库连接错误**
A: `.env` 里残留了 `DATABASE_STRING`。删掉这一行就用 SQLite。

**Q: `skyvern run ui` 报 `此时不应有 -d。`，或提示找不到 `npm`**
A: 第一种报错是 npm 用 cmd.exe 执行了 bash 语法的脚本，在 Git Bash 里启动命令也会这样。按 §8.C 让 npm 改用 bash，或按 §6.3 直接运行两个 Node 脚本。第二种来自 `run dev`，它在 Windows 上没有直接可用的写法，等价做法是 §8.B（`npm run dev` 加 `node artifactServer.js`）。

**Q: UI 能打开，但所有请求失败**
A: 看 `node localServer.js` 的终端。打印 `UI session minting is disabled` 说明前端 `.env` 里没有 key，先按 §6.1 启动一次后端，再重启 `localServer.js`。

**Q: UI 能打开，但连不上后端（浏览器控制台里 `localhost:8000` 失败）**
A: 先确认后端在运行（§6.2）。如果改过 `VITE_API_BASE_URL`，需要重新 `npm run build`。个别环境下 `localhost` 会先解析成 IPv6 的 `::1`，而后端只监听 IPv4，这时把前端 `.env` 里的 `localhost` 换成 `127.0.0.1` 并重新构建。

**Q: 任务跑到第 10 步被终止**
A: 本地组织默认每个任务最多 10 步。后端运行时执行 `skyvern config set max_steps_per_run <数值>` 可以调大，或者只在单个请求里加 `max_steps`，见 §9.7。

**Q: 调用接口返回 403 `Could not validate credentials`，但 key 明明是对的**
A: 后端写进 `.env` 的 key 两端带单引号。自己从文件里取 key 时要把引号去掉，§7 和 §12 的脚本已经处理了这一点。

**Q: 界面提示 `I couldn't finish safety screening on that message, so I never read it…`，让重新发送**
A: 这是 Skyvern 自己的话，不是模型说的，和你发的内容无关。Skyvern 在把消息交给模型之前，会先调用一次模型做安全预检；预检没有完成时它不放行，这一轮直接结束，所以重新发送也一样。2026-12-13 遇到的情况是智谱对这次调用返回了 429 / 1113，原因是 `.env` 里填成了标准计费的 key，对照实验见 §5.3。另一个可能的原因是超时：预检默认只等 12 秒，GLM-5.4 一次要 10 秒左右。终端 1 的日志里，前者有 `raw-secret safety provider failed`，后者在 `raw-secret safety screen` 一行里是 `failure_kind=timeout`。

**Q: 用 GLM 时每一步很慢，或者输出像是被截断**
A: GLM-5.4 和 GLM-5.3 的思考模式都关不掉，思考内容会占用输出额度。把 `OPENAI_COMPATIBLE_MAX_TOKENS` 调大后重启后端。仍然慢就是模型本身的步速，见 §5.3。

**Q: 用 GLM 时后端日志里出现参数相关的报错**
A: 先对照智谱的接口文档，确认报错里提到的参数（例如 `temperature`、`max_tokens`）的名称和取值范围。这类问题需要看报错原文，本文没有覆盖。

**Q: 用本机 Chrome（方案 B）时，任务在启动浏览器这一步失败**
A: 确认带调试端口的那个 Chrome 窗口还开着，`curl http://127.0.0.1:9222/json/version` 有返回，并且 `.env` 里 `BROWSER_REMOTE_DEBUGGING_URL` 的端口和它一致。

**Q: 终端里中文乱码，或出现 `UnicodeEncodeError`**
A: 本机已设置用户级 `PYTHONUTF8=1`，换到别的机器要先设置：`setx PYTHONUTF8 1`，然后重开终端。控制台乱码可以执行 `chcp 65001`。

## 11. 磁盘占用与清理

| 位置 | 内容 | 占用 | 依据 |
|------|------|------|----------|
| C: `%LOCALAPPDATA%\uv\cache` | 下载并解压的 wheel | 约 1 GB | 实测：构建后该目录共 991 MB |
| C: `%LOCALAPPDATA%\ms-playwright` | chromium-1228 与 chromium_headless_shell-1228（仅方案 A 需要） | 约 0.75 GB | 下载量实测 311.6 MB；解压后参照本机已有的 1255 版（453 MB + 288 MB，实测） |
| C: `%LOCALAPPDATA%\npm-cache` | npm 缓存 | 没有单独测量 | 构建后 C 盘可用空间总共少了约 2 GB |
| C: `%USERPROFILE%\.skyvern` | 数据库、凭据保险库 | 5.5 MB | 实测 |
| D: `.venv` | Python 环境 | 949 MB | 实测 |
| D: `skyvern-frontend\node_modules` | npm 依赖，装了 790 个包 | 356 MB | 实测 |
| D: `skyvern-frontend\dist` | 前端产物 | 15 MB | 实测 |
| D: 仓库根下的运行数据目录 | 录屏、截图、日志 | 随使用增长 | — |

实测合计：D 盘新增约 1.3 GB，C 盘可用空间少了约 2 GB（其中 uv 缓存 991 MB 是实测，其余没有单独测量，主要是 npm 缓存，属推断）。uv 的缓存在 C 盘而 `.venv` 在 D 盘，跨盘无法用硬链接共享，所以两边各存一份，`uv sync` 因此会提示 `Failed to hardlink files`。本次构建用的是本机已有的 Chrome（§5.2 方案 B），没有产生浏览器那一行；改用方案 A 时 C 盘会多占约 0.75 GB。

构建前后的可用空间（2026-12-13）：C 盘约 27 GB → 25.1 GB，D 盘约 49 GB → 47.2 GB。D 盘少的 1.8 GB 里，构建产物占 1.3 GB，其余没有逐一核对。

卸载时删除以下内容（**会删除数据库和 API key，不可恢复**）：

```powershell
# 仓库内
Remove-Item -Recurse -Force .venv, skyvern-frontend\node_modules, skyvern-frontend\dist
Remove-Item .env, skyvern-frontend\.env
# 仓库外
Remove-Item -Recurse -Force "$env:USERPROFILE\.skyvern"
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\ms-playwright\chromium-1228", "$env:LOCALAPPDATA\ms-playwright\chromium_headless_shell-1228"   # 仅方案 A 装过
Remove-Item -Recurse -Force -ErrorAction SilentlyContinue "$env:LOCALAPPDATA\skyvern-chrome"   # 仅方案 B：Skyvern 专用的 Chrome 配置目录，先关掉这个 Chrome
```

不要删 `%LOCALAPPDATA%\ms-playwright` 里的 1255 版，那是别的工具在用。uv 缓存里的内容其他项目可能也在用，不建议用 `uv cache clean` 整体清空。

## 12. 命令速查

### 12.1 PowerShell

```powershell
# 构建（仓库根）
uv sync --python 3.11 --extra server --no-dev --locked
.\.venv\Scripts\python.exe -m playwright install chromium   # 仅方案 A 需要
cd skyvern-frontend; npm ci; npm run build; cd ..

# 运行（三个终端）。方案 B 先按 §5.2 启动带调试端口的 Chrome，保持窗口开着
.\.venv\Scripts\skyvern.exe run server                              # 仓库根
node artifactServer.js                                              # skyvern-frontend
node localServer.js                                                 # skyvern-frontend

# 检查（仓库根）
curl.exe http://127.0.0.1:8000/api/v1/heartbeat
.\.venv\Scripts\skyvern.exe doctor
.\.venv\Scripts\skyvern.exe status
```

### 12.2 Git Bash

覆盖全部步骤，工作目录都是仓库根。

```bash
# ---- 预检 ----
git status --short
uv --version; uv python find 3.11; node --version; npm --version
netstat -ano | grep -E ':(8000|8080|9090)[^0-9]'      # 没有输出 = 端口空闲

# ---- 构建 ----
uv sync --python 3.11 --extra server --no-dev --locked
.venv/Scripts/python.exe -m playwright install chromium   # 仅方案 A 需要
ls "$LOCALAPPDATA/ms-playwright/"   # 仅方案 A：应出现 chromium-1228；原有的 chromium-1255 是别的工具在用

# 两个 .env 已在 2026-12-13 创建好，里面有后端自动生成的 API key，已有文件不要覆盖。
# 下面两段只在重新安装时使用，内容按方案 A 和 OpenAI 写；
# 改用本机 Chrome 或 GLM 时见 §5.2 方案 B、§5.3。
cat > .env <<'EOF'
PORT=8000
SKYVERN_BASE_URL=http://localhost:8000
BROWSER_TYPE=chromium-headful
BROWSER_STREAMING_MODE=cdp
VIDEO_PATH=./videos
SKYVERN_TELEMETRY=false
ENABLE_OPENAI=true
OPENAI_API_KEY=sk-replace-with-your-key
LLM_KEY=OPENAI_GPT5_5
EOF

cat > skyvern-frontend/.env <<'EOF'
VITE_BROWSER_STREAMING_MODE=cdp
VITE_API_BASE_URL=http://localhost:8000/api/v1
VITE_ARTIFACT_API_BASE_URL=http://localhost:9090
VITE_WSS_BASE_URL=ws://localhost:8000/api/v1
VITE_ENABLE_LOG_ARTIFACTS=false
VITE_ENABLE_CODE_BLOCK=true
VITE_ENABLE_2FA_NOTIFICATIONS=true
EOF

(cd skyvern-frontend && npm ci && npm run build)
ls skyvern-frontend/dist/index.html

# ---- 运行（方案 B 先启动 Chrome，再开下面三个终端）----

# 用本机 Chrome（方案 B）：保持这个窗口开着
"/c/Program Files/Google/Chrome/Application/chrome.exe" \
  --remote-debugging-port=9222 --user-data-dir="$LOCALAPPDATA/skyvern-chrome" \
  --no-first-run --no-default-browser-check &
.venv/Scripts/skyvern.exe run server                                # 仓库根
(cd skyvern-frontend && node artifactServer.js)
(cd skyvern-frontend && node localServer.js)

# 或者用一个终端启动整个 UI（§8.C）；后端照常在另一个终端运行
export npm_config_script_shell="D:/soft/Git/bin/bash.exe"
./.venv/Scripts/skyvern.exe run ui

# ---- 检查 ----
curl http://127.0.0.1:8000/api/v1/heartbeat
curl -s http://127.0.0.1:9222/json/version   # 仅方案 B：应返回带 webSocketDebuggerUrl 的 JSON
grep -c -E '^SKYVERN_API_KEY=' .env         # 输出 1 = 已有 key；不要把 key 打印到终端
.venv/Scripts/skyvern.exe doctor
.venv/Scripts/skyvern.exe status
KEY=$(grep -E '^SKYVERN_API_KEY=' .env | tail -n 1 | sed -E "s/^[^=]+=//; s/^['\"]//; s/['\"]?\r?$//")
curl -X POST http://127.0.0.1:8000/v1/run/tasks -H "x-api-key: $KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What is the main heading on this page?", "url": "https://example.com"}'

# ---- 卸载（会删除数据库和 API key，不可恢复）----
rm -rf .venv skyvern-frontend/node_modules skyvern-frontend/dist
rm -f .env skyvern-frontend/.env
rm -rf "$HOME/.skyvern"
rm -rf "$LOCALAPPDATA/ms-playwright/chromium-1228" "$LOCALAPPDATA/ms-playwright/chromium_headless_shell-1228"   # 仅方案 A 装过
rm -rf "$LOCALAPPDATA/skyvern-chrome"   # 仅方案 B：Skyvern 专用的 Chrome 配置目录，先关掉这个 Chrome
```

Git Bash 下的三处差异：`curl` 就是真正的 curl，不用写成 `curl.exe`；构建内存不足时用 `export NODE_OPTIONS=--max-old-space-size=4096`；§9.4 那条注册表命令需要管理员权限，请另开一个管理员 PowerShell 窗口执行。

---

**说明**：本文的评估结论来自静态代码阅读、只读的环境与网络探测、一次依赖试解析（`uv sync --dry-run`）、一次 PyPI 文件信息查询、两次最小实验（npm 脚本的执行 shell、本机 Chrome 的调试协议）和对智谱官方文档的查阅。2026-12-13 又在本机实际执行了构建、首次启动、浏览器接管和 UI 服务验证，结果见“构建记录”。模型 key 填错导致第一次真实调用被拒；换成正确的 key 后，单独的模型调用（安全预检、截图输入）已验证通过，界面里的完整任务还没有重跑。标注“期望”的输出是根据代码和工具行为推导的，实际执行时以真实输出为准。
