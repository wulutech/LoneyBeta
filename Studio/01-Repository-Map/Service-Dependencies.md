# LangAlpha 服务依赖与环境变量地图

## 1. 文档状态

- 状态：已从 `.env.example`、Docker Compose、启动脚本和后端配置读取建立初版，等待运行时交叉验证。
- 目的：回答“启动 LangAlpha 最少需要哪些服务、哪些变量是可选功能，以及各依赖在请求链路中的作用”。
- 阅读入口：先看 `.env.example` 的基础设施段，再看 Docker Compose 的 `profiles` 和 `depends_on`，最后按功能追到后端配置和工具实现。

证据等级：

- ✅ Compose、启动脚本和配置读取可直接确认。
- 🧭 依赖对功能的影响来自相邻实现与配置语义，需用启动或真实调用验证。
- ❓生产部署、私有网络和外部云服务的具体可用性需要运行环境补充证据。

## 2. 默认本地栈：最少依赖模型

```mermaid
flowchart LR
    Browser[浏览器 / 前端] --> Frontend[frontend :5173]
    Frontend -->|Vite proxy| Backend[backend :8000]
    Backend --> Postgres[(PostgreSQL :5432)]
    Backend --> Redis[(Redis :6379)]
    Backend --> Sandbox[Docker 沙箱 / E2B / Daytona]
    Backend --> Storage[可选对象存储]
    Sandbox -->|LLM / 工具调用| Backend
```

默认 `make up` 全栈包含：

| 组件 | Compose 服务或运行时 | 默认用途 | 证据 |
|---|---|---|---|
| 前端 | `frontend` | React/Vite 页面、首次设置、聊天与工作区 UI | `docker-compose.yml` |
| 后端 | `backend` | FastAPI、Agent turn、数据库、工作区、工具和沙箱编排 | `docker-compose.yml`、`server.py` |
| PostgreSQL | `postgres` | 应用数据、会话、锁、工作区、线程、迁移和检查点数据库 | `docker-compose.yml`、`src/server/database/pool.py` |
| Redis | `redis` | SSE 流协调、缓存、Pub/Sub、限流、恢复和多 worker 协作 | `docker-compose.yml`、`src/utils/cache/redis_cache.py` |
| 沙箱 | Docker、E2B 或 Daytona | 代码执行、MCP、文件、浏览器和隔离运行 | `docker-compose.yml`、`.env.example` |
| CLI bundle | `cli` | 构建每台电脑使用的 `la`，构建完成后退出 | `docker-compose.yml` |

结论：✅ 本地源码栈启动后端时，PostgreSQL 和 Redis 都属于核心基础设施。PostgreSQL 还承载应用状态和 WriterGuard；Redis 承载跨进程协调和流重连，不只是普通缓存。

## 3. `.env.example` 分组

### 3.1 基础运行与认证

| 变量或组 | 作用 | 默认/启用条件 |
|---|---|---|
| `COMPOSE_PROFILES=infra` | 启动 Compose 内置 PostgreSQL 和 Redis | 默认开启；移除后使用外部实例 |
| `DB_HOST/PORT/NAME/USER/PASSWORD` | 应用数据库连接 | Compose 默认指向 `postgres` |
| `DB_SSLMODE/DB_SSLROOTCERT` | PostgreSQL TLS 策略 | 本地默认偏向兼容，远程生产建议 `verify-full` |
| `MEMORY_DB_*` | 独立 LangGraph 检查点数据库 | 不设置时复用主数据库 |
| `REDIS_URL/REDIS_PASSWORD` | Redis 连接和认证 | Compose 使用服务名及密码 |
| `REDIS_MAX_CONNECTIONS` | Redis 客户端连接池上限 | 可覆盖 `config.yaml` 的默认值 |
| `BYOK_ENCRYPTION_KEY` | 用户密钥、OAuth token 和敏感数据的静态加密 | 首次启动由 `ensure_env.sh` 自动生成；多用户模式不能使用公开默认值 |
| `HOST_MODE=oss/platform` | OSS 单用户与平台多用户部署模式 | 默认本地为 OSS；示例中注释或覆盖 |
| `AUTH_USER_ID` | 认证关闭时的本地用户 ID | OSS 模式使用 |
| `SERVER_BASE_URL/PUBLIC_APP_URL/SERVER_SANDBOX_URL` | 后端、前端、沙箱回连和公开链接地址 | 本地 Compose 已有默认值；云沙箱通常需公开可达地址 |

验证点：

- `scripts/ensure_env.sh` 首次创建 `.env` 时会生成随机加密密钥，不会在已有 `.env` 上替换密钥。
- Docker Compose 中 `BYOK_ENCRYPTION_KEY` 在容器中有公开本地默认值兜底，但生产多用户启动会拒绝该默认值。
- PostgreSQL 也被 LangGraph 棘查点和 WriterGuard 使用；单纯把数据库改成另一实例时需同时确认迁移与检查点配置。

### 3.2 LLM 模型

变量：`ANTHROPIC_API_KEY`、`OPENAI_API_KEY`、`GEMINI_API_KEY`、`MINIMAX_API_KEY`、`ZAI_API_KEY`。

这些键是模型供应商凭证；也可通过 UI 使用 Codex、Claude 等 OAuth/BYOK 连接方式。没有配置供应商或订阅时，Agent 主回合无法实际生成模型回复，但后端和部分只读界面仍可能启动。

默认模型、允许列表和回退由 `agent_config.yaml` 与模型清单共同决定，环境变量只提供可用凭证，不直接等于“启用某个供应商”。

### 3.3 沙箱

变量：`DAYTONA_API_KEY`、`E2B_API_KEY`、`SANDBOX_PROVIDER`、`DOCKER_HOST_SOCKET`，以及可选的 Daytona/E2B secret namespace。

选择优先级和容器语义：

1. `make up PROVIDER=docker|daytona|e2b` 可覆盖本轮沙箱提供者。
2. 未显式设置时，Compose 中变量可以由 `.env` 和环境覆盖决定。
3. `docker` 使用宿主机 Docker socket；Windows/macOS/Linux 均需 Docker Desktop 或兼容 daemon。
4. Daytona/E2B 是云沙箱；配置公开沙箱回连地址和密钥分发时更复杂。
5. SSH computer 是另一条机器接入路径，需要 SSH gateway；它不等于默认 Compose 的 Docker 沙箱。

结论：🧭 对“Agent 能在隔离环境执行代码和工具”的完整体验，沙箱是核心依赖；只验证后端健康可在沙箱不可用时仍返回短暂绿灯。

### 3.4 网络搜索与抓取

变量：`SERPER_API_KEY`、`TAVILY_API_KEY`、`EXA_API_KEY`、`PARALLEL_API_KEY`、`PERPLEXITY_API_KEY`、`DEEPSEEK_API_KEY`、`FIRECRAWL_API_KEY`、`FIRECRAWL_PLATFORM_KEY`。

它们分别启用或提供搜索、fetch 和 Firecrawl 平台能力。缺少所选 provider 的 key 时，对应工具按调用时缺失凭证处理，不应把“后端启动成功”理解为所有搜索能力可用。

`FIRECRAWL_ACCOUNT_EMAIL_DOMAIN`、partner base URL 和 platform key 主要属于部署级 Firecrawl Gateway，不是默认本地栈的启动门槛。

### 3.5 金融市场数据

变量：`FMP_API_KEY`、`ALPHA_VANTAGE_API_KEY`、`EDGAR_IDENTITY`、`EDGAR_SANDBOX_IDENTITY`。

- FMP 是付费或高覆盖市场数据 provider 的凭证；缺失时可使用启用中的 Yahoo Finance MCP 等免费数据源。
- EDGAR identity 是 SEC 请求的联系方式。缺失时相关 SEC 获取不会发送请求或会因数据概览策略缺少 filings。
- Alpha Vantage 是默认禁用的可选 MCP 数据源。
- `MONID_API_KEY` 是另类数据渠道凭证；启用后还需要 egress relay 和 Monid adapter 服务。

金融 pack 默认在 `config.yaml` 中启用，因此市场数据相关是完整产品体验的重要依赖，但不是最小后端进程启动的硬依赖。

### 3.6 对象存储

变量覆盖 AWS S3、Cloudflare R2、Alibaba OSS 和公共链接、命名空间、传输方式。

对象存储用于：

- 图表、头像、附件和公开产物上传；
- 工作区文件、线程 transcript、memo 原件、skill、provenance 和上传组装；
- 沙箱与后端之间的大文件直传或中继。

缺少对象存储时，部署可使用未配置 provider 对应的本地或降级存储路径，但工作区文件、浏览器上传和生产部署能力不能视为与 S3 配置相同。

关键变量：`STORAGE_PROVIDER`、`STORAGE_KEY_PREFIX`、`STORAGE_BLOB_TRANSFER`、`STORAGE_BROWSER_UPLOADS`及各云厂商的凭证和 bucket 配置。

### 3.7 部署、安全和增强服务

以下变量不属于默认本地最小启动集合，但会改变部署边界：

| 能力 | 变量 | 依赖或影响 |
|---|---|---|
| 平台部署鉴权 | `SUPABASE_URL`、`HOST_MODE`、OAuth 资源变量 | 多用户认证、JWKS、audience 与 CLI 登录 |
| 后端内部调用 | `INTERNAL_SERVICE_TOKEN`、rollover token | report-back、handoff 和服务间调度 |
| MCP egress relay | `EGRESS_RELAY_SECRET`、signing mode | 沙箱不接收 vendor token，工具经后端代理 |
| SSH gateway | `SSH_GATEWAY_*` | NAT 后机器接入、隧道和锁管理 |
| Preview/Artifact | `PREVIEW_PROXY_*` | 私有沙箱预览和发布产物的独立来源 |
| 火信/渠道推送 | `CHANNEL_GATEWAY_URL` | 聊天应用送达和 `la` 目标 |
| iOS 推送 | `APNS_*` | turn、wakeup、自动化通知 |
| 自动化 Webhook | `AUTOMATION_WEBHOOK_*` | 自动化结果交付和签名校验 |
| 观察性 | `LANGSMITH_*`、OTel、Sentry、Event Log | tracing、错误和运维日志 |
| 插件市场 | `PLUGIN_MARKETPLACE_URL/TOKEN` | Discover 列表与私有 catalog |
| 外部渠道认证 | OAuth 资源、issuer、JWKS、audience | Outside app token 验证 |

## 4. Compose 的服务启用方式

- `COMPOSE_PROFILES=infra` 控制 `postgres` 和 `redis` 是否由 Compose 启动。
- `ssh-gateway` 使用独立 profile，只有显式启用才启动。
- `monid-adapter` 没有独立 profile，默认随 Compose 启动，但它不持有 `MONID_API_KEY`，由后端 egress relay 每次调用传入。
- 后端依赖 CLI 完成构建；数据库迁移是否作为启动门槛需要以运行日志和 `/health` 为准。
- 前端只依赖后端代理地址，不直接持有数据库或 LLM 凭证。

## 5. 最小启动与功能完整度

### 最小本地启动依赖

- Docker Desktop 或兼容 Docker daemon
- PostgreSQL
- Redis
- 后端
- 前端
- 可用沙箱提供者
- 一套可用的模型凭证或 OAuth/BYOK
- 由启动脚本生成的 `BYOK_ENCRYPTION_KEY`

### 完整投资研究体验

除最小依赖外，按需增加：

- 至少一个搜索 provider
- FMP、Yahoo Finance MCP 或其它启用的市场数据 provider
- EDGAR identity
- 对象存储
- 沙箱公开回连地址
- 可选的 Firecrawl、Monid、Alpha Vantage 等数据能力

## 6. 下一轮验证清单

1. 在干净环境执行 `make up PROVIDER=docker`，记录首次启动的容器、迁移、健康和前端入口。
2. 验证不配置 LLM key 时 UI 能否启动，以及是否只有发起 turn 时失败。
3. 验证移除 Redis 或 PostgreSQL 后后端健康端点、迁移和聊天请求分别如何失败。
4. 分别验证 Docker、E2B、Daytona 三种沙箱的回连和工具调用。
5. 按 provider 缺 key 的工具调用做真实探针，而不是仅看启动状态。
6. 区分“代码层可启动”和“产品链路可用”：后端健康不等于市场数据、LLM、沙箱或搜索可用。

## 7. 当前结论

✅ 从 `.env.example` 入手时，最先应建立四条依赖链：

1. `PostgreSQL -> 应用状态与检查点 -> turn 与工作区持久化`
2. `Redis -> 流、缓存、Pub/Sub -> SSE 重连与多 worker 协作`
3. `沙箱 -> MCP/代码/文件 -> Agent 工具执行环境`
4. `LLM 或 OAuth 凭证 -> 模型调用 -> 主 Agent 回合`

外部数据、搜索、对象存储、推送、渠道、SSH 和云沙箱是按部署和功能叠加的依赖，不应全部等同于启动必需项。
