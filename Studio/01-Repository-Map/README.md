# Repository Map

## 项目主张

LangAlpha 将长期投资研究和 agentic trading 放入一个持续工作的工作区：

- thesis 和 conviction 随证据更新；
- 并行研究、市场数据、代码执行和交付物共享上下文；
- 自动化负责持续监控；
- 下单是受治理的控制路径，而不是普通工具调用。

## 顶层模块

| 区域 | 责任 | 进入前需读 |
|---|---|---|
| `src/harness/` | Agent 装配、中间件、子 Agent、提示、沙箱和 MCP | `src/harness/AGENTS.md` |
| `src/server/` | FastAPI、数据库、工作区、线程、turn、运行时和平台服务 | `src/server/AGENTS.md` |
| `src/packs/` | 产品域扩展、路由、工具、迁移和前端槽位 | `src/packs/AGENTS.md`，并遵循 `src/packs/REVIEW.md` |
| `src/tools/` | LangChain 工具：网络、市场、SEC 等 | `src/tools/AGENTS.md` |
| `src/llms/` | 模型封装、计费、token 计数和模型清单 | 模块说明；改动前确认使用边界 |
| `src/data_client/` | 金融数据协议抽象 | 市场协议文档 |
| `web/` | React 19 前端 | `web/AGENTS.md` |
| `desktop/` | Electron 桌面壳 | `desktop/AGENTS.md` |
| `cli/` | `la` 命令行 | `cli/README.md` |
| `libs/market-protocol/` | 通用市场数据协议和数据契约 | `libs/market-protocol/README.md` |
| `libs/chartkit/` | Agent 沙箱内使用的图表组件 | `libs/chartkit/README.md` |
| `plugins/` | Agent 插件包、技能和 MCP 配置 | `plugins/README.md` |
| `mcp_servers/` | 内置 MCP 服务器 | `mcp_servers/AGENT_CONTRACT.md` |
| `deploy/` | Docker、Kubernetes 和生产部署 | `deploy/AGENTS.md` |
| `helper/` | SSH 无服务端机器支持 | `helper/AGENTS.md` |
| `tests/` | 单元、集成、回归和多 worker 门禁 | 测试约定 |

## 三层关系

- Harness 不依赖 server、tools、packs 或 data clients；外部能力通过 agent part、host 或 caller 注入。
- Server 安装 harness runtime，并从数据库和平台基础设施为每一轮解析电脑、工作区、vault 等上下文。
- Packs 向系统增加产品区域的路由、工具、子 Agent、技能、wakeups、迁移和前端槽位。

## 初始入口清单

- [服务依赖与环境变量地图](Service-Dependencies.md)：从 `.env.example` 和 Docker Compose 建立基础设施、可选功能与部署增强依赖。
- [`.env.example` 中文逐句说明](Env-Example-Chinese.md)：按变量逐项解释环境模板、默认行为和启用条件。
- [`.env.example` 中文注释原样副本](Env-Example-Chinese-Literal.md)：只把英文注释译为中文，保留变量名、赋值、空行和分隔结构。

待逐项追踪并补充证据和调用图：

- `server.py`
- `src/server/agent_runtime/`
- `src/server/services/agent_build.py`
- `src/server/services/turn_runtime.py`
- `src/harness/agent/roles.py`
- `src/harness/agent/parts.py`
- `src/harness/agent/host.py`
- `src/harness/agent/middleware/`
- `src/harness/core/sandbox/`
- `src/harness/core/mcp_registry.py`
- `src/tools/market_data/tool.py`
- `web/src/pages/ChatAgent/`
- `web/src/lib/cardStyle.ts`
- `deploy/k8s/`

## 首轮地图假设

🧭 核心设计是一条三层依赖链：产品与平台能力在 server/packs 按 turn 注入，harness 只负责 agentic 运行，工具和数据能力通过边界对象提供。

待验证：公共模块边界、深层依赖计数和 `ptc_agent` 排除是否仍被测试严格锁定。
