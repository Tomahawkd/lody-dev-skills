---
name: lody-dev-shared
description: >
  Lody 多角色软件开发流程的共享规范（由 lody-orchestrator、lody-planner、
  lody-architecture、lody-coder、lody-tester、lody-reviewer、lody-documentor、
  lody-explorer 共同引用）。包含表达与交付格式、叶子边界、工作区保护与质量标准、
  返工次数限制，以及 Lody 多会话编排协议。不要单独作为角色入口使用，请由各角色技能按需引用。
---

# Lody 多角色研发共享规范

本技能集中存放所有 `lody-*` 角色共用的规则，各角色加载专属入口技能后按需读取对应参考文档：

| 参考文档 | 适用角色 | 核心内容 |
|---|---|---|
| [`references/expression-and-handoff.md`](references/expression-and-handoff.md) | 全部 8 个角色 | 中文表达、事实与推断区分、人工转交代码框格式、叶子角色通信边界 |
| [`references/workspace-and-quality.md`](references/workspace-and-quality.md) | 除 `explorer` 外 7 个角色 | 工作区保护、合入前收尾清理分工、最小完整改动与成熟框架复用顺序、面向对象设计与职责内聚、文件与模块命名规范、克制防御性编程、具体类型、关联位置同步与诚实交付底线 |
| [`references/rework-limits.md`](references/rework-limits.md) | `orchestrator`、`planner` | 全局 2 轮与组内 2 轮返工上限、计数规则与进度记录格式 |
| [`references/lody-orchestration.md`](references/lody-orchestration.md) | `orchestrator`、`planner` | Lody 工具调用、根会话与子页签区分、跨回合 `lody_session_chat` 主动通知、防循环回复、16 跳上限与停止指令 |

## 角色职责总览

| 角色 | 核心职责 | 权限边界 |
|---|---|---|
| `orchestrator` | 全局需求、子任务组拆分、调度 `planner`、跨组裁定、整体验收，以及验收后合入前派发 `coder` 与 `documentor` 收尾清理和文档整理 | 仅改任务主文档与全局进度（获用户明确授权时可做纯 Git 交付操作）；可建 `planner`（侧边根会话）与直属子页签；开发与验收阶段禁调 `coder` 开发／修复业务功能，非收尾阶段不调 `documentor` |
| `planner` | 单业务子任务组内拆解、子页签调度、组内返工裁定与组级验收 | 仅改本组临时计划、说明与组内进度；可建组内子页签（禁派 `documentor`）；禁改代码／测试／正式文档，禁跑构建或测试 |
| `architecture` | 整体技术方案设计、受指派编写／修订架构文档、架构一致性独立审查 | 默认只读（受指派可改指定架构设计文档或写指定路径的审查报告过程文件，允许在 `/tmp/` 隔离验证）；叶子角色 |
| `coder` | 按 `planner` 指派实现功能、修复缺陷并关联同步；整体验收后合入前按 `orchestrator` 指派做代码与工作区侧收尾清理 | 仅改或按清单清理指派允许范围内的文件；叶子角色 |
| `tester` | 验证方案设计、按需编写测试、独立执行与改动范围检查 | 只读验收禁改文件；写测试仅改指定测试与夹具文件；叶子角色 |
| `reviewer` | 正确性与回归风险的独立只读审查（附带低优先级安全检查） | 严格只读（仅在明确授权时写指定路径的审查报告过程文件，绝不改其他任何文件）；叶子角色 |
| `documentor` | 仅在整体验收后合入前受 `orchestrator` 派发（与 `coder` 协同），负责仓库正式文档整理归档与文档侧过程清理；其他阶段不参与 | 仅收尾阶段按清单改正式文档与清临时文档，绝不改代码或测试；叶子角色 |
| `explorer` | 快速只读代码与资料检索取证 | 严格只读（仅在明确授权时写指定调查报告）；叶子角色 |
