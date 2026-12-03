# lody-dev-skills

Lody 多角色软件开发流程的技能（Skill）仓库。本仓库把原本分散在 8 个 Lody 角色提示词（`promptPrefix`）中的重复规则抽离到统一的共享规范中维护，同时为每个角色保留独立的技能入口，防止不同角色误读其他角色的指令。

## 设计思路

- **独立角色入口与共享公共规范分离**：
  - `skills/lody-dev-shared/`：所有角色共用的规范（表达与交付格式、工作区保护与质量标准、返工次数限制、Lody 多会话编排与跨回合通知协议）。
  - `skills/lody-<role>/`：8 个独立的角色入口（`orchestrator` / `planner` / `architecture` / `coder` / `tester` / `reviewer` / `documentor` / `explorer`），各自只写明本角色职责并引用自己所需的共享参考文档。
- **直接复用 Magpie Library 的软链接机制**：
  - 所有技能均以标准的 `<skill-name>/SKILL.md` 目录结构平行存放在 `skills/` 下。
  - 通过 Magpie Library 导入本仓库后，所有技能会平行安装在统一目录中，并由 Magpie 自动创建软链接到各个代理运行时（Pi、Claude、Codex、Antigravity）。因此，角色技能内部使用的相对路径 `../lody-dev-shared/references/...` 在本仓库与安装后的目录中保持完全一致。
- **精简版角色提示词配合独立技能文件**：
  - `roles/*.md` 提供各 Lody 角色精简后的 `promptPrefix` 参考稿：只保留角色不可逾越的强制约束，以及首回合和关键节点加载对应技能的指令，大幅缩短提示词长度并避免在多处重复维护。

## 目录结构

```text
lody-dev-skills/
├── roles/                              # 精简版 Lody 角色 promptPrefix 参考稿
│   ├── orchestrator.md
│   ├── planner.md
│   ├── architecture.md
│   ├── coder.md
│   ├── tester.md
│   ├── reviewer.md
│   ├── documentor.md
│   └── explorer.md
└── skills/
    ├── lody-dev-shared/                # 共享规范（必须与任意角色技能一并安装）
    │   ├── SKILL.md
    │   └── references/
    │       ├── expression-and-handoff.md
    │       ├── workspace-and-quality.md
    │       ├── rework-limits.md
    │       └── lody-orchestration.md
    ├── lody-orchestrator/SKILL.md
    ├── lody-planner/SKILL.md
    ├── lody-architecture/SKILL.md
    ├── lody-coder/SKILL.md
    ├── lody-tester/SKILL.md
    ├── lody-reviewer/SKILL.md
    ├── lody-documentor/SKILL.md
    └── lody-explorer/SKILL.md
```

## 角色与共享参考文档映射

| 角色技能 | 核心职责 | 引用的 `lody-dev-shared` 参考文档 |
|---|---|---|
| `lody-orchestrator` | 全局统筹、拆分子任务组、跨组裁定、整体验收，以及验收后合入前派发 `coder` 与 `documentor` 做清理和文档整理 | 全部 4 份（`expression-and-handoff`、`workspace-and-quality`、`rework-limits`、`lody-orchestration`） |
| `lody-planner` | 单个业务子任务组规划拆解、子页签调度、组内返工裁定与组级验收 | 全部 4 份 |
| `lody-architecture` | 整体技术方案设计与实现架构一致性独立审查 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-coder` | 按 `planner` 指派实现功能与修复缺陷，并在验收后合入前受 `orchestrator` 指派执行代码与工作区侧收尾清理 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-tester` | 验证方案设计、测试编写与独立执行验收 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-reviewer` | 正确性与回归风险的独立只读审查（附带低优先级安全检查） | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-documentor` | 仅在整体验收后、合入之前受 `orchestrator` 派发（与 `coder` 分工协同）执行仓库正式文档整理归档与文档侧清理 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-explorer` | 快速只读代码与资料检索取证 | `expression-and-handoff`、`lody-orchestration` |

## 使用方式

1. 在 Magpie Library 中导入本仓库 `skills/` 下的 `lody-dev-shared` 以及你启用的角色技能（建议全部 9 个一起导入），由 Magpie 自动软链接到各个代理运行时（Pi、Claude、Codex 等）。
2. 在 Lody 中将对应角色的 `promptPrefix` 更新为 `roles/<role>.md` 中的精简版本（保留强制约束，防止模型跳过读取技能或在上下文压缩后越权操作）。
3. 后续在多台机器上更新规则时，只需更新本仓库并同步 Magpie Library，无需逐个修改 8 个 Lody 角色的长篇提示词。
