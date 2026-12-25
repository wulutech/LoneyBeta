# Investment Research and Trading Domain

## 产品领域模型

LangAlpha 的核心产品不是“市场问答”，而是“持续投资研究运行时”。其闭环包括：

```mermaid
flowchart LR
    H[Hunch / Thesis] --> R[Research]
    R --> M[Market and Fundamental Evidence]
    M --> C[Conviction and Scenarios]
    C --> S[Sizing and Risk]
    S --> O[Approved Order]
    O --> W[Watch and Reconciliation]
    W --> E[New Evidence]
    E --> C
```

## Thesis 与证据

README 明确表达的领域思想是 Bayesian：先写下 thesis 和可证伪条件，然后让 earnings、filings 和 price move 更新 conviction。

需要进一步验证并落地到代码的问题：

- thesis 是否有明确结构化状态，还是主要由 workspace 文件承载？
- conviction 是自由文本、数值、场景权重还是研究人员自行维护？
- evidence 来源面板如何和具体 claim 建立关系？
- 反证条件是否有计算或提醒机制？

## 投资研究能力

仓库中应继续追踪的领域模块：

- DCF 和 reverse DCF。
- comps 和 valuation multiples。
- earnings previews 和 initiation coverage。
- trading pitch 和 morning note。
- financial statements、SEC filings 和 market data。
- options、float、short interest、top movers 等结构化市场数据。
- charts、event markers、support/resistance 和 trend analysis。

## 交易控制域

系统把下单能力视为受治理的敏感操作：

- 连接级 capability：只读、preview、paper、live。
- 下单前预览和用户审批。
- 下单只允许经过唯一 governed path。
- 已批准订单应执行恰好一次。
- 模型、prompt、脚本和 MCP 不可绕过主机限制。

必须继续追踪：broker adapter、订单状态机、幂等键、审批中断、对账和失败恢复。

## 市场领域知识

需要建立概念索引：

- 符号、MIC、venue、exchange calendar 和 instrument identity。
- quote、trade、OHLCV、option chain、market structure 和 corporate action。
- extended hours、delayed quote、refresh cadence 和 live tick。
- 货币、时区、交易时段、节假日和市场状态。
- account、position、cash、history、buying power 和 order lifecycle。

## 风险边界

完整理解不能只看功能表面，还要回答：

- 机器故障时，已批准但未确认的订单如何处理？
- broker 断线时，系统能否区分未提交、提交中、已接受和未知状态？
- 市场数据延迟时，触发器是否可能基于过期事实行动？
- 共享工作区是否允许 bot 或成员触发敏感订单？
- 同一请求是否能跨多个 worker 产生重复下单？

## 证据等级

- README 对产品闭环的描述：L3。
- server 对受治理下单、能力和 broker 适配的存在：L2，需继续追踪具体实现。
- thesis 的具体持久化结构：目前未知，标记为 ❓。
