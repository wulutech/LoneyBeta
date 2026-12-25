# Turn Request Flow

## 已验证入口

- 进程入口：`server.py` 启动 Uvicorn，加载 `src.server.app:app`。
- 新线程入口：`POST /api/v1/threads/messages`。
- 既有线程入口：`POST /api/v1/threads/{thread_id}/messages`。
- SSE 流：`GET /api/v1/threads/{thread_id}/messages/stream`。
- 历史重放：`GET /api/v1/threads/{thread_id}/messages/replay`。
- 路由实现位于 `src/server/app/threads/messaging.py`。

## 请求阶段

```mermaid
sequenceDiagram
    actor C as Client
    participant API as FastAPI Route
    participant AD as Admission
    participant RT as TurnRuntime
    participant RR as RunRegistry
    participant CP as ComputerAcquire
    participant AB as AgentBuilder
    participant LG as LangGraph Agent
    participant PG as Postgres
    participant RD as Redis

    C->>API: POST /threads/{id}/messages
    API->>AD: admit + strip server-only fields
    AD->>PG: workspace/thread/access/limits check
    AD->>RT: resolve role and workspace route
    RT-->>AD: analyst or chief_of_staff
    AD-->>API: admitted turn
    API->>RR: generate run_id and deduplicate request_key
    API->>CP: acquire session and sandbox for workspace
    CP->>PG: read placement/mount/computer state
    CP-->>AB: session, sandbox, MCP registry, project
    AB->>PG: workspace name, profile, vault, computers, tool reach
    AB->>LG: create_agent + middleware + tools
    LG->>RD: XADD SSE stream events
    LG->>PG: ledger/checkpoint/store state
    LG-->>C: metadata/content/tool/artifact/error SSE
    C->>API: reconnect stream as needed
    API->>RD: XREAD cursor, replay live tail
```

## role 路由

由 `src/server/services/turn_runtime.py` 决定：

- 普通 workspace：`analyst`。
- Home：`chief_of_staff`。
- Chief of Staff 可把实际运行放到 Home 的 stand-in/可达电脑上，但其逻辑工作区仍由 Home account 管理。
- `turn_route()` 从 workspace row 做路由，不从发送者或会话猜测。
- 新线程没有 workspace 时应在运行前拒绝。

## server 到 harness 的构建边界

`src/server/services/agent_build.py` 的职责是读取 harness 自己无法持有的平台事实：

- 用户的 computers 和可达范围。
- workspace 名称、computer、folder 和 machine。
- Chief of Staff 的 activity。
- workspace owner 的 vault。
- profile、turn context、thread history 和 member context。

随后通过参数传给 `AgentBuilder.build()`。Harness 不自己读取这些 server 领域数据。

## Agent 装配

证据入口：`src/harness/agent/agent.py`。

- 使用 LangChain `create_agent()`，不是手写 `StateGraph`。
- 注入 sandbox backend 和 MCP registry。
- 注入工具：ExecuteCode、Bash、filesystem、plan 和各 part/packs 提供的工具。
- 注入中间件：资产门、权限、来源、文件、记忆、compaction、steering、subagent、错误恢复、心跳等。
- 支持主 Agent 和 Claude Code 子运行时。
- `create_agent()` 返回的 graph 使用 checkpoint、store 和 run metadata 延续 turn 状态。

## SSE 和重放的双轨制

来自 `src/server/AGENTS.md` 的已验证设计：

- **实时流**：Redis Stream 保存 `workflow:stream:{thread_id}:{run_id}`，支持断线重连和游标恢复。
- **历史重放**：从 LangGraph checkpoint 的 `messages` 与 `ui` channel 投影为历史 transcript。
- **断线与取消是两件事**：断线不等于取消，客户端重连时工作可能继续；显式取消才停止。
- **持久运行账本**：Postgres run ledger 记录运行状态和恢复语义。
- **live-only、checkpoint、table-sourced**：每种 SSE 类型必须登记重放来源。

## 首版架构结论

- 一次 turn 的身份由 `run_id`贯穿 HTTP、ledger、Redis、checkpoint 和 SSE。
- 请求接受和 Agent 执行是分离的，setup keepalive 能在电脑启动或准入等待时保持连接可见。
- server 是事实协调者，harness 是模型和工具执行者，checkpoint 负责会话状态投影。
