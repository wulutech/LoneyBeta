# Glossary

## 核心产品概念

- **Thesis**：投资判断及其证据、反证和情景假设。
- **Conviction**：对 thesis 的置信程度，具体持久化形式待验证。
- **Workspace**：一个用户长期保存研究、文件、聊天、记忆和交付物的执行边界。
- **Thread**：对话线程；可包含主 turn、steer、fork、subagent 和 report-back。
- **Turn**：一次从请求到最终事件的 Agent 执行轮次。
- **Run**：turn 在运行账本中的实例，由 `run_id` 标识。

## Agent 和工具概念

- **Harness**：Agent 装配、middleware、工具、沙箱和 MCP 的运行层。
- **Server**：平台、工作区、数据库、准入、流和部署管理层。
- **Pack**：为某一产品领域增加路由、工具、迁移和前端槽位的扩展。
- **PTC**：Programmatic Tool Calling。模型通过 `ExecuteCode` 调用由 wrapper 构建的工具，使结果留在沙箱中。
- **Direct tool call**：模型直接发起一次 JSON 工具调用，不经过 PTC sandbox 路径。
- **Middleware**：Agent graph 中按模型、工具或状态执行横切逻辑的组件。
- **Subagent**：由主 Agent 编排的并行或专门化分析任务。
- **Steer**：在运行中的工作流里注入新指令。
- **Report-back**：子任务、后台命令或自动化完成后回传主线程的通知。

## 状态概念

- **Checkpoint**：LangGraph 持久化的 workflow 状态，用于恢复和历史投影。
- **BaseStore**：持久 memory/store 事实，和 checkpoint 共用 checkpointer 数据库连接池，但用途分离。
- **Run ledger**：Postgres 中记录 run 生命周期、状态和 outbox 的账本。
- **SSE**：浏览器接收实时 Agent事件的 HTTP stream 协议。
- **Reconnect cursor**：`last_event_id`，用于从 Redis Stream 恢复后续事件，不是业务去重键。
- **Replay**：从 checkpoint、表记录和关闭事实重建 thread transcript。

## 工作区和执行概念

- **Analyst**：在普通 workspace 中工作的角色。
- **Chief of Staff**：在用户 Home 中工作并可把任务交给 workspace analyst 的角色。
- **Computer**：Agent 实际运行所在的 Daytona/E2B/Docker/SSH 计算环境。
- **Sandbox**：隔离代码和工具执行的运行容器或远程环境。
- **LiveFS**：把工作区记忆、自动化和 transcript 等作为文件暴露给 Agent 的挂载机制。
- **AssetGate**：在工具资产、技能和包同步完成前阻止工作区工具执行的门禁。

## 金融和交易概念

- **MIC**：市场识别码，用于区分 instrument 的交易 venue。
- **OHLCV**：Open、High、Low、Close、Volume 的市场序列。
- **DCF**：Discounted Cash Flow，折现现金流估值。
- **WACC**：加权平均资本成本。
- **Comps**：可比公司估值方法。
- **Reverse DCF**：根据当前股价反推出市场隐含的增长和现金流假设。
- **Order lifecycle**：订单从预览、审批、提交、接受、成交到取消或拒绝的生命周期。
- **Position**：账户持有的证券、数量和成本等状态。
