# Engineering Research Areas

## 技术栈

- 后端：Python 3.13+、FastAPI、Uvicorn、async psycopg3、LangChain、LangGraph。
- 前端：React 19、Vite、TypeScript、Vitest、Playwright。
- 桌面：Electron。
- CLI：TypeScript 包和终端命令。
- 数据库：Postgres、Raw SQL、Alembic 和独立 pack migration chain。
- 协调：Redis Stream、lease、pub/sub 和 outbox。
- 沙箱：Docker、Daytona、E2B、SSH 和 LiveFS。
- MCP：内置和第三方 MCP、stdio、HTTP、tool pin 和 direct/egress 路径。
- 部署：Docker Compose、Docker 镜像、Kubernetes 和 SSH tunnel gateway。

## 需要追踪的工程主题

- `create_agent()` 如何组装 middleware。
- LangGraph 状态通道、checkpoint saver 和 Store 的真实类型。
- PTC wrapper generator 的输入、缓存和版本锁。
- MCP 服务器 discovery、启动诊断、pin 和共享环境隔离。
- 计算机资产同步、manifest、AssetGate 和跨 worker lease。
- LiveFS 的挂载、版本冲突、断链恢复和备份。
- run outbox、drainer、advisory lock 和恢复扫描。
- SSE 事件分类、重放注册表和历史投影。
- 受治理下单的审批卡片、幂等、对账和 broker adapter。
- 前端状态和 SSE/mutation 的重连一致性。

## 运维入口

- [Operations SOP](Operations-SOP.md)：首次启动、日常运行、观察验证、停止重启、故障恢复和交接格式。

## 测试策略

仓库明确区分：

- unit：默认后端主测试。
- integration：真实数据库、Redis、API 和第三方依赖。
- regression：运行中的 server 和 live market data。
- Vitest/Playwright：前端和端到端行为。
- chartkit：独立环境。
- multiworker gate：多 worker 一致性。

研究时应优先写最小探针证明假设，再写稳定回归测试。

## 工程风险清单

- 两个 Postgres pool 混用。
- checkpoint 在多 worker 中跨连接写入。
- 模块级状态被当作共享真相。
- SSE 新事件没有 replay home。
- checkpoint 中塞入可重导出的 bulk 数据。
- pack 导入绕过公共 seam。
- 下单绕过 governed path。
- 沙箱资产同步与工具调用竞态。
- Redis 信号没有数据库回退。
