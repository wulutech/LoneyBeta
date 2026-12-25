# `.env.example` 中文逐句说明

## 文档状态

- 状态：已根据仓库根目录 `.env.example` 逐段整理。
- 证据等级：变量含义优先以当前注释、Docker Compose 和启动脚本交叉确认。
- 与 [服务依赖地图](Service-Dependencies.md) 的关系：本文解释变量本身；依赖地图解释变量形成的运行链路。

## 基础说明

```text
# LangAlpha Environment Configuration
#  LangAlpha 环境配置
```

- `make up` 会在首次启动时创建 `.env`，并生成加密密钥。
- `.env.example` 是模板；`.env` 是实际由 Compose 读取的本地环境文件。
- 模板中的密钥也可在应用 Setup 页面保存。来自 `.env` 的值优先级更高，并在页面中只读显示。

## 沙箱与市场数据

```text
DAYTONA_API_KEY=
```

Daytona 云沙箱的 API 密钥。设置后，未显式指定沙箱提供者时，系统优先选择 Daytona。

```text
DAYTONA_SECRET_NAMESPACE=
```

仅用于 `HOST_MODE=platform`。它给 Daytona 平台 Secret 使用独立部署命名空间，避免多个部署或环境彼此覆盖组织 Secret。

```text
E2B_API_KEY=
```

E2B 云沙箱的 API 密钥。只有在未设置 Daytona 密钥时，E2B 才可能成为自动选择结果。

```text
E2B_SECRET_NAMESPACE=
```

仅用于 `HOST_MODE=platform`。它给 E2B 平台 Secret 使用部署隔离命名空间。

```text
E2B_DOMAIN=
```

自托管 E2B 部署的域名。

```text
E2B_API_URL=
```

自托管 E2B 的 API 地址。通常和 `E2B_SANDBOX_URL` 配合使用。

```text
E2B_SANDBOX_URL=
```

自托管 E2B 创建出的沙箱可访问地址。

```text
SANDBOX_PROVIDER=
```

强制指定沙箱提供者：

- `daytona`：使用 Daytona。
- `e2b`：使用 E2B。
- `docker`：使用宿主机 Docker daemon。

留空时按 Daytona、E2B、Docker 的顺序自动检测。

```text
DOCKER_HOST_SOCKET=/var/run/docker.sock
```

后端访问 Docker daemon 的 socket 路径。Docker 沙箱模式需要该 socket。

Windows 或 macOS 使用 Docker Desktop 时，默认代理通常已经能工作；Rootless Docker 环境需要改成对应用户 socket，例如 `/run/user/<uid>/docker.sock`。

```text
FMP_API_KEY=
```

Financial Modeling Prep 的金融市场数据密钥。

未设置时，可以启用 Yahoo Finance MCP，使用免费数据作为替代。平台模式下，沙箱不能随意继承主机环境变量；密钥必须经过平台 Secret 目录授权。

```text
EDGAR_IDENTITY="Jane Doe jane@example.com"
```

SEC EDGAR 请求使用的用户身份，包括姓名和电子邮箱。SEC 要求客户端在请求中声明可联系的身份。

示例地址只是占位身份。未设置时，不发送 EDGAR 请求；相关文件读取可能失败，产品概览可能省略 filings 列表。

```text
EDGAR_SANDBOX_IDENTITY="Jane Doe agents@example.com"
```

沙箱中访问 SEC 时使用的独立联系方式。

未设置时，沙箱沿用 `EDGAR_IDENTITY`。设置后，代理沙箱不会把主机或操作员身份直接暴露给 SEC。

## LLM API 密钥

```text
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
GEMINI_API_KEY=
MINIMAX_API_KEY=
ZAI_API_KEY=
```

分别为 Anthropic、OpenAI、Gemini、MiniMax 和 Z.ai 提供模型 API 凭证。

这些变量可以全部留空。用户也可在界面中通过 OAuth 使用已有 Codex 或 Claude 订阅。

默认模型由 `agent_config.yaml` 和模型清列表决定，变量只提供供应商凭证，不决定具体模型。

## 网络搜索与抓取

```text
SERPER_API_KEY=
```

Serper Search API 密钥。

```text
TAVILY_API_KEY=
```

Tavily 搜索或 fetch API 密钥。

```text
EXA_API_KEY=
```

Exa 搜索 API 密钥。

```text
PARALLEL_API_KEY=
```

Parallel Search API 密钥。

```text
PERPLEXITY_API_KEY=
```

Perplexity 搜索 API 密钥。

```text
DEEPSEEK_API_KEY=
```

DeepSeek API 密钥。除模型调用外，也可作为 DeepSeek 搜索和抓取 provider 使用。

至少配置一个搜索 provider，才能获得稳定的网络搜索能力；没有 provider 时，对应工具会在调用时报告缺少凭证。

```text
FIRECRAWL_API_KEY=
```

Firecrawl 共享密钥，用于站点抓取、爬取和工具发现。

```text
FIRECRAWL_PLATFORM_KEY=
```

部署级或组织级 Firecrawl Gateway 密钥。平台模式下可按用户计费。未设置时，插件可能回退使用 `FIRECRAWL_API_KEY`。

```text
FIRECRAWL_ACCOUNT_EMAIL_DOMAIN=
```

控制新 Firecrawl 账户使用域名邮箱还是外部账户 ID。

留空时使用外部 ID；设置域名时使用该域名生成或匹配邮箱别名。已有账户不会自动迁移。更改设置时需要先升级全部 worker，并等待旧请求和账户创建流程结束，再校验账户身份。

```text
FIRECRAWL_PARTNER_BASE_URL=
```

Firecrawl 合作伙伴或自托管 Gateway 的 API 基地址。

```text
MONID_API_KEY=
```

Monid 社交、情绪和另类数据渠道密钥。调用按账户或运行计费。

使用时还需要：

- `EGRESS_RELAY_SECRET`。
- Compose 中的 `monid-adapter` 服务。
- 后端通过 relay 调用适配器，密钥不会直接进入沙箱。

```text
MONID_API_BASE_URL=
```

Monid adapter 实际访问的 API 地址。

## 可选服务

```text
ALPHA_VANTAGE_API_KEY=
```

Alpha Vantage MCP 密钥。该 MCP 默认禁用，只有启用后才需要密钥。

```text
LANGSMITH_TRACING=false
```

是否启用 LangSmith 追踪。设为 `true` 后收集模型运行数据。

```text
LANGSMITH_ENDPOINT=https://api.smith.langchain.com
```

LangSmith 服务地址。

```text
LANGSMITH_API_KEY=
```

LangSmith 写入密钥。

```text
LANGSMITH_PROJECT=langalpha
```

LangSmith 中用于分组 trace 和运行记录的项目名称。

## 对象存储

对象存储用于保存和分发：

- 图表、头像、附件和预览资源。
- 工作区文件、thread transcript 和 memo 原件。
- skill、工具结果 provenance 和浏览器上传文件。

### AWS S3

```text
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
```

AWS 或兼容 S3 服务的访问凭证。

```text
S3_BUCKET_NAME=
```

存储桶名称。

```text
S3_REGION=us-east-1
```

存储桶区域。

```text
S3_PUBLIC_URL_BASE=https://d1234.cloudfront.net
```

公开资源的 CDN 或 bucket 公开域名。

公开地址只能用于头像、附件、图表和公开 widget。工作区文件、transcript、memo、skill、provenance 和未完成上传必须保持私有，只能通过后端或短期预签名 URL 访问。

```text
STORAGE_ADDRESSING_STYLE=virtual
```

存储桶寻址方式：

- `virtual`：虚拟主机方式，使用常见云对象存储。
- `path`：路径方式，适合不支持子域名的 MinIO 或自托管 S3。
- `auto`：自动判断。

```text
STORAGE_ENDPOINT_URL=https://{bare-host}
```

自托管或兼容 S3 服务的裸主机地址。

不要在地址中嵌入 bucket 名称，否则部分 SDK 会重复拼接 bucket。

```text
STORAGE_BROWSER_ENDPOINT_URL=http://localhost:9000
```

浏览器直接访问对象存储时使用的地址。

后端可以通过内部服务名访问，而浏览器只能通过公网地址或本机地址访问时，需要分别配置后端和浏览器端点。

```text
STORAGE_KEY_PREFIX=staging/
```

整个部署的对象键前缀，用于多个部署共用同一个桶。

应在第一次写入前确定。修改前缀不会移动旧对象，应用看不到旧前缀中的内容；对象也可能被旧部署的清理逻辑误处理。

```text
STORAGE_BLOB_TRANSFER=auto
```

控制沙箱和对象存储之间的文件传输：

- `auto`：系统按沙箱类型和存储兼容性自动选择。
- `direct`：沙箱使用短期预签名 URL直接上传下载，字节不经过后端。
- `relay`：所有字节经过后端中继。

预签名 URL 绑定到文件的 SHA-256，防止 URL 被用于任意对象。

```text
STORAGE_BROWSER_UPLOADS=false
```

是否启用浏览器大文件分片上传。

开启后支持最多 2 GB 文件，但必须满足：

- bucket 允许浏览器通过 `PUT` 上传分片。
- 沙箱传输模式解析为 `direct`。
- 使用支持该方式的 S3 兼容存储。
- Docker 沙箱需显式设置 `STORAGE_BLOB_TRANSFER=direct`。
- SSH computer 不使用浏览器分片上传。

未启用或不满足条件时，浏览器上传经过后端，容量限制通常降为 256 MB。应配置生命周期规则清理未完成分片和过期的 `uploads/` 对象。

### Cloudflare R2

```text
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=
R2_PUBLIC_URL_BASE=
```

分别是 R2 账户、凭证、桶名称和公开访问地址。

### 阿里云 OSS

```text
OSS_ACCESS_KEY_ID=
OSS_ACCESS_KEY_SECRET=
OSS_BUCKET_NAME=
OSS_REGION=oss-cn-hangzhou
OSS_ENDPOINT=oss-cn-hangzhou.aliyuncs.com
```

分别是 OSS 凭证、桶名称、区域和 endpoint。

## 认证与部署模式

```text
SUPABASE_URL=
```

设置后启用 Supabase 平台认证。留空表示不启用认证，适合本地 OSS 开发。

```text
HOST_MODE=oss
```

部署模式：

- `oss`：不启用多用户认证，适合本机自托管。
- `platform`：启用完整认证、组织、配额和平台能力。

该行是注释形式；要启用时取消注释并赋值。

```text
AUTH_USER_ID=local-dev-user
```

认证关闭时使用的本地用户 ID。所有请求都映射到该用户。

```text
BYOK_ENCRYPTION_KEY=
```

用于加密保存的 API key、OAuth token 和 vault secret。

首次执行 `make up` 时由 `scripts/ensure_env.sh` 自动生成随机密钥。不要随意替换已有密钥，否则已加密数据可能无法解密。

平台模式不能使用公开默认密钥。更换密钥前应停止应用，并使用仓库提供的脚本重新加密已有数据。

```text
SERVER_BASE_URL=http://localhost:8000
```

后端公开基础地址，用于生成 Agent 返回的预览、链接和回调地址。

生产环境应改成真实 HTTPS 域名。

```text
SERVER_LOOPBACK_URL=http://127.0.0.1:8000
```

后端服务调用自身时使用的回环地址，用于 report-back、PDF 渲染和直接绑定 MCP。

通常无需设置；服务监听端口改变时，才需要显式覆盖。

```text
LANGALPHA_RENDER_BROWSER_SANDBOX=1
```

控制 Chromium 无用户命名空间下是否允许 sandbox：

- `1`：强制启用，主机不支持时拒绝渲染。
- `0`：不尝试 sandbox，跳过浏览器沙箱模式。
- 留空：尝试启动；失败时记录警告并可能降级运行。

```text
PUBLIC_APP_URL=
```

浏览器实际打开的前端地址。

Docker Compose 默认使用 `http://localhost:<FRONTEND_PORT>`；跨机器访问时应改成浏览器可解析的地址。

```text
SERVER_ALLOWED_HOSTS=
```

开放源码服务器允许访问的额外 Host 名称。

服务器默认接受 localhost、IP 地址，以及 `SERVER_BASE_URL`、`PUBLIC_APP_URL`、`SERVER_SANDBOX_URL` 和 `SERVER_LOOPBACK_URL` 中的主机。反向代理域名如果不在此列表中，可能被拒绝。

## Preview Proxy

```text
PREVIEW_PROXY_BASE_URL=
```

私有 E2B 沙箱 preview 和发布 Artifact 使用的独立 HTTPS 通配符域名。

部署它需要：

- 通配符 DNS 和证书。
- 保留原始 Host。
- 支持 WebSocket。
- 该域名不能与后端、前端或 CORS 来源共享可接受 cookie 的注册域。
- 本地可使用 `*.localhost`。

未配置时，私有沙箱可能无法安全展示 preview；Artifact 可能回退到后端来源。

```text
PREVIEW_PROXY_FRAME_ANCESTORS=
```

指定允许通过 iframe 加载 preview 或 Artifact 的来源。例如后端或前端应用域名。

留空表示不发送额外 frame-ancestors 规则。

## SSH Tunnel Gateway

```text
SSH_GATEWAY_ADDRESS=
```

后端连接 SSH gateway 的内部地址，例如 Compose 中的 `ssh-gateway:2023`。

```text
SSH_GATEWAY_PUBLIC_ADDRESS=
```

用户机器或 NAT 后机器连接 gateway 的公网 TCP 地址。

```text
SSH_GATEWAY_WSS_LISTEN=1
```

启用 gateway 的回环 WebSocket listener。

```text
SSH_GATEWAY_WSS=1
```

向用户机器提供 WebSocket SSH 连接能力。

```text
SSH_GATEWAY_WSS_HOST=
```

WSS 客户端使用的可选 HTTPS 主机名。

```text
SSH_GATEWAY_LISTEN=0.0.0.0:2022
```

原生模式下 gateway 的监听地址。Compose 模式固定监听容器内端口。

```text
SSH_GATEWAY_DIAL_LISTEN=
```

后端专用登录监听地址。

未设置时，后端使用公共 gateway 地址登录。设置后，该地址应只接受后端连接。

```text
SSH_GATEWAY_PORT=2022
```

Compose 下发布到宿主机的 gateway TCP 端口。

```text
SSH_GATEWAY_DB_POOL_MAX=15
```

gateway 数据库连接池上限。

gateway 重启会同时断开大量隧道，所以连接池上限应能承受并发重连。

```text
SSH_GATEWAY_MEM_LIMIT=1g
```

gateway 容量上限，防止公网连接洪水耗尽宿主机资源。

## Egress Relay 与内部通信

```text
EGRESS_RELAY_SECRET=
```

沙箱调用 OAuth MCP 或组织连接器时使用的中继密钥。

未设置时 relay 不启用。密钥至少为 32 字节；长度不足会导致服务器启动失败。

```text
EGRESS_RELAY_JWT_SIGNING=secret
```

relay token 签名方式：

- `secret`：使用原始密钥，兼容旧版本。
- `derived`：使用为 relay 单独派生的密钥。

切换到 `derived` 前，不能保留旧服务进程或计划回滚到旧版本。

```text
SERVER_SANDBOX_URL=
```

沙箱访问后端 relay 和 livefs 文件挂载的地址。

沙箱使用该地址访问：

- `/v1/egress/<grant_id>`：OAuth 工具中继。
- `/api/v1/livefs/`：代码、记忆、自动化和只读 transcript。

Docker 沙箱通常会自动重写 localhost；Daytona 等云沙箱必须使用公网可达地址。

```text
INTERNAL_SERVICE_TOKEN=
```

后端内部调用自身时使用的共享密钥，包括 handoff、report-back 和 background dispatch。

`HOST_MODE=platform` 时必须设置；OSS 模式可在本机内部调度时省略。

```text
INTERNAL_SERVICE_ROLLOVER_TOKEN=
```

密钥轮换期保留的旧密钥。这样 worker 可以先接受旧密钥，再统一切换到新密钥。

```text
ORG_CONNECTOR_CREDENTIAL_TOKEN=
```

请求组织级共享 Connector 凭证时使用的密钥。未设置时组织共享凭证被拒绝。

```text
CHANNEL_GATEWAY_URL=
```

聊天应用渠道网关地址。

同时设置 `INTERNAL_SERVICE_TOKEN` 后，Agent 可向 Slack 等已连接渠道发送消息，并执行 `la message targets` 等能力。

## 推送与自动化

```text
APNS_KEY_ID=
APNS_TEAM_ID=
APNS_PRIVATE_KEY=
APNS_PRIVATE_KEY_PATH=
APNS_BUNDLE_IDS=
```

Apple 推送通知配置：

- key ID：APNs 密钥标识。
- team ID：Apple 开发者团队。
- private key：APNs `.p8` 私钥内容。
- private key path：私钥文件路径。
- bundle IDs：允许注册推送的 iOS 应用包名。

私钥不得提交到仓库。只有所有必要字段齐全，iOS 推送才会启用。

```text
AUTOMATION_WEBHOOK_URL=
```

接收自动化开始、成功和失败结果的回调地址。

```text
AUTOMATION_WEBHOOK_SECRET=
```

Webhook 签名密钥。

旧版回调使用 `X-Webhook-Signature: sha256=<hex>`。新版回调使用时间戳和 `X-Webhook-Signature-V2`；接收方应校验最近几分钟内的时间戳并拒绝重放。

## Outside app OAuth

```text
OAUTH_RESOURCE_ISSUER=
```

外部应用令牌发行者地址。

令牌中的 `iss` 必须与该值相同。

```text
OAUTH_RESOURCE_JWKS_URL=
```

发行者公开密钥地址。LangAlpha 使用其中的 RS256 公钥验证令牌。

```text
OAUTH_RESOURCE_AUDIENCE=
```

允许接受的 token audience 列表。令牌的 `aud` 至少包含其中一个值。

```text
OAUTH_CLI_CLIENT_ID=
```

`la` CLI 使用的公开 OAuth 客户端 ID。

未设置时，CLI 使用个人访问令牌登录；不再通过 OAuth client 登录。

## 插件市场

```text
PLUGIN_MARKETPLACE_URL=
```

Discover 页面读取的插件 catalog 仓库。

支持 GitHub、GitLab、Codeberg 和 Bitbucket 仓库；可用 `/tree/<branch>` 固定分支。

留空时关闭 Discover，但已安装插件仍可使用。

```text
PLUGIN_MARKETPLACE_TOKEN=
```

私有 catalog 仓库的只读令牌。

令牌只发送给 catalog 仓库，用于读取 listing、安装和更新，不应该跟随重定向发送到其他仓库。

## 配置覆盖

```text
APP_ENV=dev
```

指定 YAML 配置覆盖环境。

例如 `APP_ENV=production` 会加载：

- `agent_config.production.yaml`
- `config.production.yaml`

覆盖规则：

- 嵌套字段递归合并。
- 列表整体替换，不是追加。
- `null` 表示保留基础配置中的值。

留空时只读取提交的基础配置，不读取覆盖文件。

## Compose 基础设施

```text
COMPOSE_PROFILES=infra
```

设为 `infra` 时，Docker Compose 启动 PostgreSQL 和 Redis。

移除或留空后，Compose 不启动本地基础设施，需要手动连接外部 PostgreSQL 和 Redis。

## PostgreSQL

```text
DB_HOST=localhost
```

数据库主机。

Compose 默认使用 `postgres` 服务名。使用宿主机直接运行后端时，需要改成 `localhost`。

```text
DB_TYPE=postgres
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=postgres
```

数据库类型、端口、用户名、密码和数据库名。

```text
DB_SSLMODE=prefer
```

PostgreSQL TLS 策略：

- `prefer`：优先 TLS；服务器不支持时允许明文。
- `verify-full`：要求 TLS，并完整校验服务端证书。

```text
DB_SSLROOTCERT=/etc/ssl/certs/db-ca.pem
```

验证数据库证书所需的 CA 证书文件。

`system` 表示使用操作系统证书库。设置此变量后通常自动进入 `verify-full` 模式。平台部署应避免低于完整证书校验的模式。

数据库连接还应遵守以下限制：

- 不要使用 transaction-mode pooler。
- WriterGuard 和 presence lock 依赖会话级 advisory lock。
- 连接池或代理切断数据库 session 时，会丢失锁状态。

## Redis

```text
REDIS_URL=redis://:redis@localhost:6379/0
```

Redis 地址和数据库编号。

Compose 中通常自动使用：

```text
redis://:redis@redis:6379/0
```

宿主机直接运行后端时改为指向 localhost 的地址。

```text
REDIS_PASSWORD=redis
```

Redis 访问密码。同时用于 Compose 创建 Redis server 的认证配置。

```text
REDIS_MAX_CONNECTIONS=300
```

覆盖 `config.yaml` 中的 Redis 默认连接池上限 `150`。

允许范围是 1 到 10000。

Redis 用于缓存、SSE 重连、Pub/Sub、限流、OAuth 状态、后台任务和多 worker 协作。

## PostgreSQL 连接池

```text
POSTGRES_CHECKPOINTER_POOL_MAX=25
```

LangGraph 检查点数据库连接池最大连接数。

```text
POSTGRES_CONVERSATION_POOL_MAX=50
```

应用、会话、线程和工作区数据库连接池最大连接数。

允许范围是 1 到 500。

## 独立检查点数据库

```text
MEMORY_DB_HOST=localhost
MEMORY_DB_PORT=5432
MEMORY_DB_NAME=langalpha
MEMORY_DB_USER=postgres
MEMORY_DB_PASSWORD=postgres
```

它们用于让 LangGraph 检查点使用独立 PostgreSQL 数据库。

不设置时，检查点默认使用应用数据库。

如果检查点数据库和应用数据库不是同一个数据库，WriterGuard 不会启用。因此独立检查点部署应控制为单 worker，除非另有成熟的跨数据库并发方案。

## Computer 启停事件

```text
EVENT_LOG_DIR=/var/lib/langalpha/events
```

持久化目录，用于保存 computer 启停和 tunnel 事件的 JSON Lines 日志。

```text
EVENT_LOG_KEEP_DAYS=90
```

事件日志保留天数。

未设置时事件目录功能关闭。

可以用下面的命令读取日志：

```bash
python scripts/ops/computer_events.py <dir>
```

## OpenTelemetry

文件末尾的 `OpenTelemetry (optional)` 表示该模板预留或继续连接可选的 OpenTelemetry 配置。

部署启用 `OTEL_EXPORTER_OTLP_ENDPOINT` 等变量后，后端可安装并启用 observability group；未启用时不会作为默认完整栈依赖。
