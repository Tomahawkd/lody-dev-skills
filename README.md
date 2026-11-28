# lody-dev-skills

Lody 多角色研发闭环的 Agent Skills 仓库，将原先分散在 8 个 Lody Agent Role `promptPrefix` 中的重复规约抽离为单一真源，同时为每个角色保留独立 Skill 入口，避免不同角色误读他人指令。

## 设计思路

- **独立角色入口 + 共享公共底座**：
  - `skills/lody-dev-shared/`：所有角色共享的公共规约（表达口径、工作区与质量纪律、双 2 轮额度、Lody 编排与跨轮回传协议）。
  - `skills/lody-<role>/`：8 个独立角色入口（`orchestrator` / `planner` / `architecture` / `coder` / `tester` / `reviewer` / `documentor` / `explorer`），各自只声明本角色职责并指向所需的共享参考文档。
- **复用 Magpie Library 软链机制**：
  - 所有 Skill 均以标准 `<skill-name>/SKILL.md` 平行存放在 `skills/` 下。
  - 通过 Magpie Library 导入本仓库后，所有 Skill 会平行安装在同一目录并自动软链到各 Agent 运行时（Pi / Claude / Codex / Antigravity），角色 Skill 内部的 `../lody-dev-shared/references/...` 相对路径在仓库内与安装后均保持一致。
- **薄 Role Prompt + 胖 Skill**：
  - `roles/*.md` 提供各 Lody Agent Role 瘦身后的 `promptPrefix` 参考稿：只保留角色不可逾越的硬红线 + 首轮/关键节点加载对应 Skill 的指令，大幅缩短 Role Prompt 并消除多处同步漂移。

## 目录结构

```text
lody-dev-skills/
├── roles/                              # 瘦身版 Lody Agent Role promptPrefix 参考稿
│   ├── orchestrator.md
│   ├── planner.md
│   ├── architecture.md
│   ├── coder.md
│   ├── tester.md
│   ├── reviewer.md
│   ├── documentor.md
│   └── explorer.md
└── skills/
    ├── lody-dev-shared/                # 公共规约底座（必须与任意角色 Skill 一并安装）
    │   ├── SKILL.md
    │   └── references/
    │       ├── expression-and-handoff.md
    │       ├── workspace-and-quality.md
    │       ├── quota-and-ledger.md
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

## 角色与共享参考映射

| 角色 Skill | 定位 | 依赖的 `lody-dev-shared` 参考文档 |
|---|---|---|
| `lody-orchestrator` | 全局统筹、拆组、跨组裁定、整体验收与收尾调度 | 全部 4 份（`expression-and-handoff` / `workspace-and-quality` / `quota-and-ledger` / `lody-orchestration`） |
| `lody-planner` | 单业务组规划拆解、子页签调度、局部返工与组级验收 | 全部 4 份 |
| `lody-architecture` | 整体技术方案设计与实现架构一致性审查 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-coder` | 按指派实现代码、修复缺陷与同步自查 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-tester` | 验证设计、测试编写与独立执行验收 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-reviewer` | 正确性、安全性与回归风险独立只读审查 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-documentor` | 落库文档编写维护、独立只读审阅与验收后归档清理 | `expression-and-handoff`、`workspace-and-quality`、`lody-orchestration` |
| `lody-explorer` | 快速只读代码与资料取证 | `expression-and-handoff`、`lody-orchestration` |

## 使用方式

1. 在 Magpie Library 中导入本仓库下的 `skills/lody-dev-shared` 以及你启用的角色 Skill（建议全部 9 个一起导入），由 Magpie 自动软链到各 Agent 运行时（Pi / Claude / Codex 等）。
2. 在 Lody 中将对应 Agent Role 的 `promptPrefix` 更新为 `roles/<role>.md` 中的瘦身版本（注意保留硬红线，避免模型跳过 Skill 或上下文压缩后越界）。
3. 多机环境同步更新时，只需更新本仓库并同步 Magpie Library，无需逐个修改 8 个 Lody Role 的大段正文。
