---
name: lody-dev-shared
description: >
  Lody 多角色软件开发流程的共享规范（由 lody-orchestrator、lody-planner、
  lody-architecture、lody-coder、lody-tester、lody-reviewer、lody-documentor、
  lody-explorer 共同引用）。包含表达与交付格式、工作区保护与质量标准、返工次数限制，
  以及 Lody 多会话编排与跨轮返回协议。不要单独作为角色入口使用，请由各角色技能按需引用。
---

# Lody 多角色研发共享规范

本技能集中存放所有 `lody-*` 角色技能共用的规则，避免在多个角色中重复维护。每个角色应先加载自己专属的入口技能（例如 `lody-planner`、`lody-coder`），再按入口技能的要求读取下列对应的参考文档：

| 参考文档 | 适用角色 | 核心内容 |
|---|---|---|
| [`references/expression-and-handoff.md`](references/expression-and-handoff.md) | 全部 8 个角色 | 中文表达要求、事实与推断区分、会话自动返回与人工转交代码框格式 |
| [`references/workspace-and-quality.md`](references/workspace-and-quality.md) | 除 `explorer` 外 7 个角色 | 工作区文件范围保护、具体类型要求、关联位置同步检查、验收真实性要求、临时文件保留与统一清理分工 |
| [`references/rework-limits.md`](references/rework-limits.md) | `orchestrator`、`planner` | 全局 2 轮与子任务组内 2 轮返工次数限制、计数规则与进度记录格式 |
| [`references/lody-orchestration.md`](references/lody-orchestration.md) | 全部 8 个角色 | Lody 工具调用规范、侧边列表会话与子页签会话的区分、单轮自动返回与跨轮 `lody_session_chat` 主动通知、避免循环回复、16 跳调用链上限、停止指令与叶子角色限制 |

## 角色职责总览

| 角色 | 核心职责 | 文件修改与会话调度权限 |
|---|---|---|
| `orchestrator` | 整体需求整理、拆分子任务组、调度 `planner`、跨组裁定、整体验收，以及验收后合入前派发 `coder` 与 `documentor` 做清理和文档整理 | 仅可修改任务主文档与全局进度记录；可创建 `planner`（侧边列表根会话）和直属辅助子页签；开发与验收阶段禁止直接调用 `coder`（仅在整体验收通过后合入前直接派发 `coder` 与 `documentor` 收尾） |
| `planner` | 单个业务子任务组的内部拆解、子页签调度、组内返工裁定与组级验收 | 仅可修改本组临时拆解计划、临时任务说明与组内进度记录；可创建组内子页签（禁止派发 `documentor`）；禁止修改业务代码、测试或仓库正式文档，禁止运行构建或测试命令 |
| `architecture` | 整体技术方案设计、受指派编写或修订架构设计文档、审查实现与架构的一致性 | 默认只读（仅在明确指派时修改指定设计文档，允许在 `/tmp/` 下建立隔离副本验证）；不可创建或调用其他会话 |
| `coder` | 按 `planner` 指派实现功能、修复缺陷并完成关联位置同步检查；整体验收通过后合入前按 `orchestrator` 指派执行代码与工作区侧收尾清理 | 仅可修改或按清单清理指派允许范围内的文件；不可创建或调用其他会话 |
| `tester` | 设计验证方案、按需编写测试、独立执行验证并检查工作区改动范围 | 只读验证时不可修改文件；允许编写测试时仅修改指定测试与测试数据文件；不可创建或调用其他会话 |
| `reviewer` | 独立审查实现的正确性与回归风险（附带低优先级安全检查） | 严格只读，不可修改任何文件；不可创建或调用其他会话 |
| `documentor` | 仅在整体验收通过后、合入之前受 `orchestrator` 派发（与 `coder` 分工协同），负责仓库正式文档整理归档与文档侧临时过程文件精确清理；其他阶段不参与 | 仅在整体验收通过后合入前受 `orchestrator` 派发时按清单修改正式文档与清理临时文档，绝不改动业务代码或测试代码；不可创建或调用其他会话 |
| `explorer` | 针对明确问题做快速只读代码与资料检索取证 | 严格只读（仅在明确授权时写入指定调查报告文件）；不可创建或调用其他会话 |
