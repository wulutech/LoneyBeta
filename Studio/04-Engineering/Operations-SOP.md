# LangAlpha 运行 SOP

## 1. 文档状态

- 状态：已在本机 Windows + Docker Desktop 环境验证过首次启动；macOS 部分按仓库桌面端、Docker Compose 和 SSH 设计结合当前静态事实整理，尚待 macOS 实机回填。
- 适用对象：人工操作人员、VS Code Agent 和仓库维护者。
- 使用范围：源码自托管、日常开发、运行观察、故障恢复和交接。
- 不包含：真实券商账户登录、实盘下单授权和生产部署安全加固。
- 证据等级：启动地址、端口、迁移、容器状态来自本轮运行；部分初始化行为来自 Compose 和日志。

## 2. 环境与端口

运行前确认：

- Windows 10/11：启用 WSL2，使用 Docker Desktop。
- macOS：使用 macOS 13+ 建议环境并安装 Docker Desktop；Apple Silicon 上确认 Docker Desktop 的 Rosetta/AMD64 兼容设置满足容器镜像需求。
- 仓库源码运行必须在仓库根目录执行。
- Docker Desktop 已启动且 `docker version` 能同时看到 Client 与 Server。
- 可访问 Docker Hub、NPM、GitHub 和其他依赖源。

默认端口：

| 服务 | 地址 | 用途 |
|---|---|---|
| 前端 | http://localhost:5173 | 用户界面和首次设置 |
| 后端 | http://localhost:8000 | API |
| API 文档 | http://localhost:8000/docs | 接口自检 |
| 后端健康检查 | http://localhost:8000/health | 服务状态 |
| PostgreSQL | 127.0.0.1:5432 | 数据库 |
| Redis | 127.0.0.1:6379 | 缓存与协调 |

## 3. 首次启动 SOP

先识别当前运行平台；macOS 和 Windows 是并列分支，不是先后步骤。

| 平台 | 推荐入口 | 完成位置 |
|---|---|---|
| macOS | 桌面端自托管，或源码 Docker Compose | `3A` |
| Windows | Docker Desktop + Git Bash/PowerShell 源码栈 | `3B` |
| 两个平台共用 | 健康检查、首次设置、观察和交接 | `3C` |

选择当前平台后只执行对应分支，不执行另一平台分支。

### 3A. macOS 分支

#### 运行方式选择

Mac 有两条受支持入口：

1. **桌面端自托管**：下载 macOS 桌面应用，选择“在这台电脑上运行”。桌面端自带服务端和数据库，不需要额外运行 Docker Compose。
2. **源码全栈**：安装 Docker Desktop，克隆或进入仓库，在源码根目录运行 `make up` 或 `docker compose up --build`。

桌面端适合观察完整产品、首次体验和不改源码的使用；源码模式适合修改后端、前端、Agent、Pack、沙箱和部署配置。

#### macOS 环境准备

确认架构和工具：

```bash
uname -m
sw_vers
docker version
docker compose version
make --version
git --version
```

若未安装依赖，可使用 Homebrew：

```bash
brew install --cask docker
brew install make git uv
```

Docker Desktop 安装后手动启动一次，并在终端重新确认：

```bash
docker info
```

Mac 默认源码栈使用 `/var/run/docker.sock`，Docker Desktop 会代理或挂载宿主机的 Docker socket。不要在 `.env` 中随意覆盖 `DOCKER_HOST_SOCKET`，除非使用 rootless Docker 或其他非标准环境。

进入仓库根目录：

```bash
cd /path/to/LoneyBeta
```

首次生成环境文件：

```bash
./scripts/ensure_env.sh
```

预期：仓库根目录生成 `.env`，并生成本地加密密钥。

启动源码全栈：

```bash
make up PROVIDER=docker
```

等价手动启动：

```bash
docker compose up --build
```

首次启动通常会经历：基础镜像拉取、Python 与 Node 依赖安装、PostgreSQL 初始化、数据库迁移、后端启动、前端 pnpm 安装。

Mac 上常见资源建议：为 Docker Desktop 分配至少 4 CPU、8 GB 内存和 30 GB 可用磁盘；首次构建复杂依赖时可提高到 6 CPU/12 GB。

验收：

```bash
docker compose ps
curl -fsS http://localhost:8000/health
curl -I -s http://localhost:5173
```

预期：Postgres、Redis 和 Backend 为 healthy；前端与健康端点可访问；浏览器进入 http://localhost:5173/setup/method。

若使用桌面端：

```text
安装 macOS 应用
→ 选择 Run on this computer
→ 等待内置服务和数据库就绪
→ 完成首次设置
```

桌面端已包含服务端和数据库，不能同时启动源码 Compose 栈占用相同端口。

#### macOS 首次启动故障

**Docker daemon 未启动**：

```bash
open -a Docker
docker info
```

**端口被占用**：

```bash
lsof -nP -iTCP:5173 -sTCP:LISTEN
lsof -nP -iTCP:8000 -sTCP:LISTEN
lsof -nP -iTCP:5432 -sTCP:LISTEN
lsof -nP -iTCP:6379 -sTCP:LISTEN
```

确认进程后停止占用端口的应用，或在 `.env` 设置 `FRONTEND_PORT`、`BACKEND_PORT`、`PG_HOST_PORT`、`REDIS_HOST_PORT`。

**Apple Silicon 镜像平台不匹配**：

```bash
docker pull --platform linux/amd64 python:3.13-slim-trixie
docker pull --platform linux/amd64 node:24-alpine
```

除非镜像明确不支持 ARM64，否则优先让 Docker 自动选择当前平台，不要长期强制 `linux/amd64`。

**Make 命令不可用**：

```bash
brew install make
```

或直接使用本节的 `docker compose` 命令。

### 3B. Windows 分支

#### Windows Shell 准备

在仓库根目录打开 PowerShell。为了让 Docker Compose 可直接调用：

```powershell
$env:Path = 'C:\Program Files\Docker\Docker\resources\bin;' + $env:Path
```

确认 Docker：

```powershell
docker version
docker compose version
```

预期：`docker version` 同时显示 Client 和 Server；`docker compose version` 有正常版本号。

#### Windows 环境文件与源码启动

首次运行且 `.env` 不存在时：

```powershell
& 'C:\Program Files\Git\bin\bash.exe' scripts/ensure_env.sh
```

预期：仓库根目录生成 `.env`，其中包含随机/固定本地加密密钥占位值。

若使用仓库支持的 Make 路径，可在 Git Bash 中运行：

```bash
make up PROVIDER=docker
```

若 Make 不可用，使用等价 Compose 命令：

```powershell
docker compose up --build
```

首次启动会同时拉取和构建：PostgreSQL、Redis、CLI、前端、后端、Monid adapter 和本地 Docker 沙箱依赖。

### 3C. 平台共用验收

Docker Compose 启动完成后逐项检查：

```powershell
docker compose ps
docker compose logs --tail=80 backend
docker compose logs --tail=80 frontend
```

验收：

- `postgres` 和 `redis` 为 `healthy`。
- `backend` 最终为 `healthy`。
- `frontend` 监听 `127.0.0.1:5173`。
- 后端日志出现 `Application startup complete` 和 `Database ready`。
- 浏览器打开 http://localhost:5173 并进入 `/setup/method`。

补充健康检查：

macOS：

```bash
curl -fsS http://localhost:8000/health
curl -I -s http://localhost:5173
curl -I -s http://localhost:8000/docs
```

Windows：

```powershell
Invoke-RestMethod http://localhost:8000/health
Invoke-WebRequest http://localhost:5173
Invoke-WebRequest http://localhost:8000/docs
```

### 3D. 平台共用首次设置

在前端 Setup 页面选择一种模型连接方式：

- 使用订阅：Claude Code、ChatGPT、Grok 或 coding plan。
- 使用 API Key：选择支持的供应商并保存。
- 本地模型：Ollama、LM Studio、vLLM 或兼容服务。

如需在终端配置，可运行：

```powershell
& 'C:\Program Files\Git\bin\bash.exe' scripts/configure.sh
```

设置完成前不要进行实盘交易测试。先验证聊天、工作区、工具调用和来源面板。

## 4. 日常启动与停止

### 4.1 日常启动

镜像已构建时：

```bash
docker compose up -d
```

Windows PowerShell 可使用相同 Docker 命令，无需额外 shell 前缀。

源码修改后重建：

```bash
docker compose up --build -d
```

不要在已有 Compose 栈运行时重复启动桌面端或第二份全栈进程。

### 4.2 查看状态

```powershell
docker compose ps
docker compose ps -a
docker compose logs --tail=100 backend
docker compose logs --tail=100 frontend
docker compose logs --tail=100 postgres redis
```

持续跟踪日志：

```powershell
docker compose logs -f backend
```

只跟踪前端或数据库：

```powershell
docker compose logs -f frontend
docker compose logs -f postgres redis
```

### 4.3 停止但保留数据

```powershell
docker compose stop
```

保留容器和数据库卷，适合短暂停机。

### 4.4 完全停止并保留数据

```powershell
docker compose down
```

这会删除容器和网络，但保留命名卷中的 PostgreSQL、Redis 和前端缓存数据。

### 4.5 清理沙箱和停止

```powershell
docker compose down
docker rm -f $(docker ps -aq --filter 'name=langalpha-sandbox')
```

PowerShell 下不要使用未验证的 Unix 管道；清理沙箱前先确认容器名称，避免删除无关容器。

## 5. 验证观察 SOP

每轮运行至少执行以下观察：

### 5.1 基础连通性

- 前端 HTTP 200。
- 后端 `/health` 返回 JSON 且 `status=healthy`。
- API 文档可打开。
- Docker 中 PostgreSQL、Redis 和 Backend 为健康状态。

### 5.2 工作区与线程

打开一个新工作区，创建线程后观察：

- 工作区创建是否成功。
- Agent 是否能读取工作区文件。
- 消息发送后 SSE 是否持续更新。
- 断线或刷新后是否能恢复线程状态。
- 来源面板是否显示实际模型、工具、网页和市场数据来源。

### 5.3 沙箱与工具

先选择 Docker 沙箱并执行无高风险副作用任务：

- 让 Agent 列出沙箱目录。
- 执行简单 Python 计算。
- 读写一个工作区内文本文件。
- 查询自由数据源或公开市场数据。
- 让 Agent 写一个纯文本交付物。

观察：

- PTC 是否在沙箱中执行。
- 原始数据是否停留在沙箱而未进入对话上下文。
- 来源面板是否记录工具调用参数。
- 工作区文件是否持久化到下一轮。

### 5.4 交付物

尝试创建最小交付物：

- Markdown 或 HTML 报告。
- 简单图表。
- CSV 或文本数据文件。
- 图片、表格或交互页面（如用户明确要求）。

验收：交付物能打开、能下载，并能被后续对话引用。

### 5.5 模型切换

在 Setup 或设置页切换模型后验证：

- 新模型能发送并接收消息。
- 原工作区和线程仍可读取。
- 模型切换没有改变工作区权限。
- 来源面板和工具计数没有丢失。

### 5.6 禁止的观察项

以下项不能作为“烟雾测试”：

- 不用真实资金下单。
- 不连接生产券商账户。
- 不使用真实持仓做实盘验证。
- 不在未理解审批和幂等链路前启用实盘能力。
- 不在 `.env` 中提交 API Key 或证书。

## 6. 代码开发 SOP

修改前先阅读：

- 根目录 `AGENTS.md`。
- 涉及目录自己的 `AGENTS.md`。
- 后端修改前读 `src/server/AGENTS.md`。
- 前端修改前读 `web/AGENTS.md`。
- Harness 修改前读 `src/harness/AGENTS.md`。
- Pack 修改前读 `src/packs/AGENTS.md` 和 `src/packs/REVIEW.md`。

标准流程：

1. 找到具体失败行为、测试或入口。
2. 读取最小控制路径。
3. 写出可证伪假设。
4. 做最小编辑。
5. 立即运行最窄测试或健康检查。
6. 再扩展到邻近回归测试。
7. 在 `Studio/99-Log/` 记录结论、证据和未验证项。

常用验证（macOS）：

```bash
uv run pytest tests/unit/ -v --tb=short
make lint
cd web && pnpm test
cd web && pnpm typecheck
make test-sandbox PROVIDER=memory
```

常用验证（Windows）：

```powershell
uv run pytest tests/unit/ -v --tb=short
make lint
cd web
pnpm test
pnpm typecheck
cd ..
make test-sandbox PROVIDER=memory
```

若只改前端，可以先运行：

macOS：

```bash
cd web
pnpm typecheck
pnpm vitest run
```

Windows：

```powershell
cd web
pnpm typecheck
pnpm vitest run
```

若只改单一 Python 文件，可先运行对应单测，再运行整个 unit suite。

## 7. 更新与重建 SOP

拉取新代码后：

```powershell
git pull
```

先检查状态：

```powershell
git status --short
docker compose ps
```

有依赖或 Dockerfile 变更时：

```powershell
docker compose up --build -d
```

不确定数据库迁移是否已执行时，先检查后端启动日志中是否存在迁移或 `Database ready`。

如迁移失败：

```powershell
docker compose logs --tail=200 backend
docker compose restart backend
```

只有确认数据库迁移没有兼容风险时才重建数据库卷。

## 8. 数据与备份 SOP

Compose 当前使用命名卷：

- `loneybeta_langalpha-postgresql-data`
- `loneybeta_langalpha-redis-data`
- 前端 Node 模块与 pnpm store 卷。

停止应用后可备份业务数据库：

```bash
docker compose exec postgres pg_dump -U postgres postgres > langalpha-backup.sql
```

macOS 可同时计算备份校验：

```bash
shasum -a 256 langalpha-backup.sql
```

恢复前先确认目标数据库为空或可接受覆盖。

不要在不记录版本和时间的情况下删除或重建卷。

## 9. 常见故障 SOP

### 9.1 端口已占用

macOS 检查：

```bash
lsof -nP -iTCP:5173 -sTCP:LISTEN
lsof -nP -iTCP:8000 -sTCP:LISTEN
lsof -nP -iTCP:5432 -sTCP:LISTEN
lsof -nP -iTCP:6379 -sTCP:LISTEN
```

Windows 检查：

检查：

```powershell
Get-NetTCPConnection -State Listen | Where-Object { $_.LocalPort -in 5173,8000,5432,6379 }
```

处理：停止占用进程，或修改 `.env` 的端口映射。

相关变量通常包括：

- `FRONTEND_PORT`
- `BACKEND_PORT`
- `PG_HOST_PORT`
- `REDIS_HOST_PORT`

### 9.2 前端 502

检查后端：

```powershell
docker compose ps backend
docker compose logs --tail=120 backend
Invoke-RestMethod http://localhost:8000/health
```

常见原因：迁移仍在运行、后端启动未完成、健康检查超时或后端进程重载。

### 9.3 后端只有 internal health 200 但 Docker unhealthy

这通常是健康检查在冷启动时超过 5 秒。先确认容器日志：

```powershell
docker compose logs --tail=80 backend
docker inspect loneybeta-backend-1 --format '{{json .State.Health}}'
```

若日志已出现 `Application startup complete` 且容器内 `/health` 返回 200，一般等待下一轮健康检查即可。

### 9.4 镜像拉取遇到 IPv6、代理或 registry 失败

macOS：先确认 Docker Desktop 的网络代理和 VPN 状态，再直接预拉镜像：

```bash
docker pull python:3.13-slim-trixie
docker pull node:24-alpine
docker pull node:24-slim
docker pull ghcr.io/astral-sh/uv:latest
```

然后重试：

```bash
docker compose up --build
```

Apple Silicon 可通过 `uname -m` 确认架构；默认不强制 AMD64。

Windows：

先直接预拉基础镜像：

```powershell
docker pull python:3.13-slim-trixie
docker pull node:24-alpine
docker pull node:24-slim
docker pull ghcr.io/astral-sh/uv:latest
```

然后重试：

```powershell
docker compose up --build
```

若持续失败，检查 Docker Desktop 网络、代理和 DNS，不要修改应用代码绕过该问题。

### 9.5 OpenSSL 检查脚本报 Illegal option

症状：构建日志出现 `/tmp/check_openssl: set: Illegal option -`。

根因：脚本在 Windows 下使用 CRLF 后被 `/bin/sh` 按 CRLF 解析。

修复：脚本保持 LF：

```powershell
$p=(Resolve-Path 'deploy/check_openssl').Path
$text=[IO.File]::ReadAllText($p)
[IO.File]::WriteAllText($p,$text.Replace("`r`n","`n"),[Text.UTF8Encoding]::new($false))
```

再重建：

```powershell
docker compose up --build
```

不要把修复改成移除 `set -eu` 或删除 OpenSSL 校验。

### 9.6 前端依赖首次安装缓慢

症状：frontend 日志停在 pnpm 下载或解析阶段。

处理：允许首次构建完成；不要反复重建整个栈。使用现有日志确认进度。网络恢复后重试一次即可。

### 9.7 Compose `No such service` 或镜像找不到

确认工作目录和 Compose 文件：

```powershell
Get-Location
docker compose config --services
docker compose config
```

必须在仓库根目录运行，否则 Compose 可能读取错误文件或找不到卷和构建上下文。

### 9.8 数据库或迁移异常

先只重启后端：

```powershell
docker compose restart backend
docker compose logs --tail=200 backend
```

确认 Postgres 和 Redis 都 healthy 后再重试。

不要在迁移失败时直接删除卷；先保存日志、数据库备份和迁移版本。

## 10. Agent 执行指令模板

当让 Agent 完成本 SOP 的运行工作时，使用以下指令：

```text
在 macOS 或 Windows 仓库根目录执行 LangAlpha 运维 SOP。

平台：并列选择 macOS 或 Windows，不要同时或按顺序执行两套平台步骤。

macOS 分支：Docker Desktop、.env、make up 或 docker compose up --build。
Windows 分支：PowerShell、Docker Desktop、Git Bash 的 ensure_env.sh 和脚本。

目标：启动全栈并验证可访问性。
限制：不修改业务代码，不删除数据卷，不连接实盘券商，不提交或打印密钥。

执行步骤：
1. 检查 Docker Desktop、Docker CLI 和 Compose。
2. 确认 .env 存在；缺失时运行 ensure_env.sh。
3. 启动 docker compose。
4. 检查 postgres、redis、backend、frontend 状态。
5. 检查 /health、/docs、5173。
6. 记录所有异常、日志片段和实际验收结果。
7. 将运行结论追加到 Studio/99-Log/。

遇到阻塞时先做最小诊断，不进行破坏性清理。
如需删除卷、重置数据库或切换到真实券商账户，必须停止并向用户确认。
```

## 11. 一轮运行的交接格式

每轮运行结束后记录：

- 日期和操作人员。
- 启动命令。
- Docker/Compose 版本。
- `.env` 是否存在或新建。
- 所有容器最终状态。
- 前端、后端、健康检查和 API 文档验收结果。
- 使用的模型连接方式，不记录密钥。
- 使用的沙箱类型。
- 验证过的工作区、线程和交付物。
- 观察到的异常、日志位置和处理方式。
- 未完成项与下一轮假设。

## 12. 完成标准

一次完整运行可视为已完成，当且仅当：

- 所有基础设施和后端容器健康。
- 前端可打开并进入 Setup 或已登录应用。
- `/health` 和 `/docs` 可访问。
- 至少完成一个工作区、一个线程和一个只读或沙箱内只写任务。
- 来源面板或日志能证明工具调用和来源。
- 停止与重启流程已验证。
- 本轮结论已记录在 `Studio/99-Log/`。
