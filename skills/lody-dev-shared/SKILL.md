---
name: lody-dev-shared
description: >
  Lody 多角色研发闭环的共享规约底座（被 lody-orchestrator、lody-planner、
  lody-architecture、lody-coder、lody-tester、lody-reviewer、lody-documentor、
  lody-explorer 共同引用）。包含表达与依据、工作区保护与质量纪律、双 2 轮额度体系、
  以及 Lody 编排与跨轮回传协议。不要单独作为角色入口触发，请由各角色 Skill 按需引用。
---

# Lody 研发闭环共享规约

本技能为 `lody-*` 系列角色技能的单一真源底座。各角色应从自己的专属入口技能（如 `lody-planner`、`lody-coder`）启动，并按该入口的指引阅读下列对应的参考文档：

| 参考文档 | 适用角色 | 核心内容 |
|---|---|---|
| [`references/expression-and-handoff.md`](references/expression-and-handoff.md) | 全部 8 个角色 | 中文表达、事实与推断分级、上游自动回传与人工中转代码框规范 |
| [`references/workspace-and-quality.md`](references/workspace-and-quality.md) | 除 `explorer` 外 7 个角色 | 工作区与并行成果保护、具体类型纪律、同源多处一致性穿透、反放水铁律、过程资料保留与归档清理分工 |
| [`references/quota-and-ledger.md`](references/quota-and-ledger.md) | `orchestrator`、`planner` | 全局 2 轮 + 组内局部 2 轮额度判定规则、累计边界与台账记录规范 |
| [`references/lody-orchestration.md`](references/lody-orchestration.md) | 全部 8 个角色 | Lody 工具调用规范、侧边列表 vs 页签、单轮自动回传 vs 跨轮 `lody_session_chat` 主动回报、防乒乓纪律、16 跳链深预算、停止指令与叶子节点边界 |

## 角色分工总览

| 角色 | 职责 | 写入/调度权限 |
|---|---|---|
| `orchestrator` | 全局需求、业务拆组、`planner` 编排、跨组裁定、整体验收与收尾调度 | 只写长期主文档与全局台账；可派发 `planner`（侧边根会话）及直属辅助页签；禁直接调 `coder` |
| `planner` | 单业务组拆解、子页签调度、局部返工裁定与组级验收 | 只写本组临时计划/任务书/组内台账；可派发组内子页签；禁改生产/测试/落库文档或跑构建测试 |
| `architecture` | 整体技术方案设计、方案修订落文、实现架构一致性审查 | 默认只读（受指派可改指定架构/设计文档，允许 `/tmp/` 隔离探针）；叶子节点 |
| `coder` | 按指派实现/修复代码（含常规局部说明）与同步自查 | 仅改指派允许范围；叶子节点 |
| `tester` | 验证设计、测试编写与独立执行，核查范围净洁度 | 只读验收或仅改指定测试/夹具；叶子节点 |
| `reviewer` | 正确性、安全性与回归风险独立审查 | 严格只读；叶子节点 |
| `documentor` | 落库文档编写维护、独立只读审阅、最终验收后归档与过程清理 | 严格按当次指派模式切换（只读审阅 / 受控文档写入 / 验收后清理）；叶子节点 |
| `explorer` | 快速只读代码与资料取证 | 严格只读（仅在明确授权时写指定调查报告）；叶子节点 |
