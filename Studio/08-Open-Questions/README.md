# Open Questions

## 架构

- 一次 turn 从 HTTP admission 到 executor、LangGraph 和 SSE 的精确序列是什么？
- run ledger、checkpoint、Redis stream 和 ui channel 各保存了哪些字段，边界如何冻结？
- compaction 如何裁剪 checkpoint，同时保持来源和 replay 不受影响？
- Claude Code turn 与 LangGraph turn 在状态恢复和 middleware 上有哪些差异？

## Harness

- PTC wrapper 的生成、缓存、pin 和失效机制是什么？
- 哪些工具允许 direct path，哪些工具必须走 PTC？
- middleware 的真实执行顺序与不同 role/tool ceiling 是否一致？
- subagent 的 context、工具、source、report-back 如何隔离？

## 工作区和记忆

- LangGraph BaseStore 的 memory 分层与 Thread/Workspace/User 三层如何映射？
- scratchpad、transcript 和 member context 各自何时写入、何时读取和何时重建？
- LiveFS 在 FUSE、Docker、SSH 等环境上的失效策略是否一致？

## 金融与交易

- thesis、evidence、conviction 和 position 是否有结构化持久化模型？
- 券商适配器如何抽象预览、批准、提交、成交和未知状态？
- 同一个审批卡片如何保证跨 worker、跨重试恰好一次执行？
- 市场触发器如何处理快照延迟、时区、交易日和坏数据？
- 期权和市场结构数据在平台与自托管模式中的差异由哪层控制？

## 前端与交付物

- SSE 事件与 checkpoint replay 的字段白名单如何同步？
- 各种 tool card 的稳定 id 和 data_ref 规则如何实施？
- dashboard、report、spreadsheet、artifact 的共享与权限如何继承 workspace？
- 桌面端与浏览器端的本地存储、会话和代理差异在哪里？

## 工程与运维

- 当前从源码启动需要哪些最小外部依赖？
- 单元测试、集成测试和多 worker 门禁的实际覆盖面如何？
- 部署中的迁移、升级和回滚是否保留 pack migration 的一致性？
- R2/S3/OSS 在无 bucket 时如何降级，以及哪些功能因此不可用？
