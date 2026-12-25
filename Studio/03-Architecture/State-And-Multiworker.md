# State and Multi-worker Architecture

## 状态承载

| 系统 | 职责 | 不应承担 |
|---|---|---|
| Postgres app pool | 用户、workspace、thread、run ledger、outbox、审批、工作区文件元数据等业务真相 | 实时 SSE 长连接的内存状态 |
| Postgres checkpointer pool | LangGraph checkpoint 和 BaseStore 状态 | 业务数据库和工作流之外的业务查询 |
| Redis | 流缓冲、协调、lease、pub/sub、预览 capability、低延迟去重和任务进度 | 失去 Redis 后仍可直接认定为最终真相的状态 |
| process memory | 当前 worker 的 session、执行上下文、缓存和 follower | 跨 worker 的权威业务状态 |
| object storage | Drive、快照、附件和可发布 artifact 的二进制内容 | checkpoint 和业务真相本身 |

## 实时流与持久状态

- Redis Stream 是断线重连缓冲，不是历史的唯一真相。
- checkpoint 的 `messages` 和 `ui` channel 是历史 replay 的持久投影来源。
- completed turn 的 reconnect 在 task-info/stream 生命周期结束后可能返回 410。
- 一个 abandoned running workflow 会由恢复机制在约数小时后处理。

## 多 worker 不变量

来自 `src/server/AGENTS.md`：

1. 不使用模块级 dict/set/registry 作为 request path 的共享真相。
2. 不把本进程的 executor registry 或任务句柄当作 liveness。
3. Redis pub/sub 必须有 Postgres 或 rescan 的持久回退。
4. shared rows 的 read-modify-write 要有 CAS、ledger finalize 或 advisory lock。
5. LangGraph checkpoint 写入必须位于 WriterGuard 的 guarded session 中。

## WriterGuard

启动多 worker 时，server 会检查 checkpoint 是否能跨物理连接和数据库承担 guard；不满足时会拒绝启动。原因是运行事实不能由进程内状态或不一致的 checkpoint 连接关系决定。

## 多 worker 测试要求

- `scripts/multiworker_gate/` 是最小故障注入门禁。
- 至少用 2 worker 验证 send、stream、reconnect、cancel、subagent report-back。
- 同一 happy path 多次运行不足以证明跨进程安全。

## 关键结论

- Redis 提供速度和协调，Postgres 提供最终一致语义。
- checkpoint 既负责 Agent 状态恢复，也定义聊天历史投影契约。
- process memory 只能是执行上下文，不能成为用户可见状态的裁决来源。
