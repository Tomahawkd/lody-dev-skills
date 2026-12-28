# Lody 多会话编排与结果返回协议

适用于编排角色（`orchestrator` 与 `planner`）。叶子角色的通信边界已收录于 `expression-and-handoff.md`。

## 一、工具与核心机制

- **先读文档再用工具**：首次调用任一 Lody 工具前必须先执行 `lody_help`。常用工具包括：`lody_session_create_options`（上下文与项目）、`lody_catalog`（通过 `action: "agent_roles"` 查询角色与机器）、`lody_session_create`（单条或通过 `items` 批量创建）、`lody_session_chat`（单条或通过 `items` 批量复用）、`lody_operation`（仅用于排障，禁止轮询）、`lody_operation_cancel` 与 `lody_session_cancel`（取消操作或会话）。
- **禁止覆盖角色配置**：派发时必须显式传入 `agentRoleId`（多机器角色同时传入 `agentRoleMachineId`），不覆盖模型或运行参数，不用通用代理替代。
- **单轮异步绑定**：`lody_session_create` 和 `lody_session_chat` 仅追踪目标会话的**单次回复回合**，该回合结束即自动返回发起方并完结本次异步操作。
  - 叶子角色单回合完成，结束即自动返回结果；
  - 中继角色 `planner` 首回合异步派发子页签后结束回合，`orchestrator` 仅收到**派发确认**且该异步操作已完结；后续子页签唤醒 `planner` 的回合**不会**自动通知 `orchestrator`，因此 `planner` 达成组级验收或需要升级裁定时，必须主动调用一次 `lody_session_chat` 通知 `orchestrator`。
- **`REVERSE_CHAT_FORBIDDEN` 与唤醒来源区分**：
  - **对方主动通过 `lody_session_chat` 唤醒的回合**（如 `planner` 上报升级或验收）：你在本回合直接输出即自动回传给对方，**严禁**在本回合反向调用 `lody_session_chat` 给该发起方（会触发 `REVERSE_CHAT_FORBIDDEN`，不可重试）；后续由子页签唤醒的新回合主动汇报不属于同回合反向调用。
  - **己方派发子会话的完成回执回合**（`lody_session_create` 或 `lody_session_chat` 的异步完成通知，**包含 `planner` 首回合未派子页签直接受阻或动工前升级的返回**）：该次异步操作已经完结，你在本回合直接输出的文本**仅留在当前会话，不会自动回传给已完成的子会话**；如需向该子会话下达后续裁定、澄清或追加指令，**必须显式调用 `lody_session_chat`**（不属于同回合反向调用）。
- **16 跳调用链上限**：该上限约束的是跨会话因果派发链深度，无论使用 `lody_session_create` 还是 `lody_session_chat` 均受同一限制约束，不要以“节省跳数”为由把本应新建会话的正式返工改为复用旧 `coder` 会话。无冲突的只读审查尽量用 `items` 批量并行，同批问题合并一次下发；一旦触发 `CHAIN_DEPTH_EXCEEDED` 立即停止派发或重试，未经用户接管严禁新建会话绕过，在本回合输出完整状态与人工转交信息交由用户接管。**用户明确回复恢复后**，切勿继续向已触顶的旧深链 `planner` 或旧深链子页签发起多步接力（其后续完成回执仍可能继承旧链深再次触发上限）；应由 `orchestrator` 在用户重置后的浅链回合新建浅链承接会话并继承原有任务状态与返工计数（严禁借新建会话重置返工次数），或由用户在受阻会话中直接回复以重置该会话链深；跨仓多 `orchestrator` 协同中，若下游 `orchestrator` 已触及或逼近 `CHAIN_DEPTH_EXCEEDED`，上游 `orchestrator` 严禁代为转发用户的“继续”回复（转发不能重置下游会话的完成回执链深，易在 1–2 步内再次触顶），须引导用户直接在该受阻下游 `orchestrator` 会话内回复以重置链深，或另开新的浅链下游 `orchestrator` 承接。

## 二、会话位置、目录隔离与复用

| 发起方 | 目标角色 | `useCurrentSessionAsParent` | `workContext` | 说明 |
|---|---|---|---|---|
| `orchestrator` | `planner` | **必须为 `false`** | **必须显式传入**（省略会退化为无代码的 `chat`） | 创建侧边列表根会话，以便在其下再创建子页签。同机串行或写入无交集时传 `{ kind: "local", projectId, worktree: false }`；同机并行且存在写入或构建干扰时传 `worktree: true, branch`；GitHub 或跨机器场景传对应配置 |
| `orchestrator` | 直属 `architecture`、`explorer`、`tester`、`reviewer`，以及验收后合入前直属 `coder`、`documentor`（或用户明确授权做纯 Git 交付的直属 `coder`） | 同机共享目录时传入 **`true`** | **禁止传入** | 作为子页签，自动共享当前目录与未提交改动；`documentor` 仅在整体验收通过后、合入前派发，其他阶段不调用 |
| `planner` | 组内 `coder`、`tester`、`reviewer`、`architecture`、`explorer` | 同机必须为 **`true`** | **禁止传入** | `planner` 须确认自身是侧边根会话；如果误建为子页签，立即报错并停止，不得绕过 |

- **角色禁区**：`orchestrator` 在开发与验收阶段严禁直接调用 `coder` 开发或修复业务功能，也不得绕过 `planner` 与独立审查去修改代码或测试（仅在整体验收通过后、合入前可直接派发 `coder` 与 `documentor` 做收尾清理和文档整理，或在用户明确授权时直接派发 `coder` 仅做无代码语义改动的纯 Git 分支拆分或集成）；非收尾阶段禁止调用 `documentor`，严禁递归创建 `orchestrator`；`planner` 严禁创建 `planner`、`orchestrator` 或 `documentor`。
- **新建与复用的区别与复用上限**：新的子任务组、新的实现批次、新一轮正式返工（包括独立审查给出“需要修改”后的阻塞项修复）、首次独立审查、新范围调查，以及合入前 `coder` 和 `documentor` 收尾会话，使用 `lody_session_create` 新建；向已有 `planner` 下达全局裁定、恢复执行或澄清，在同一指派提交独立审查前对已有轻量子页签澄清或做行级微调，以及对已有 `tester`、`reviewer`、`architecture` 子页签做定向复查，使用 `lody_session_chat` 复用。**为防长会话上下文膨胀导致词元消耗呈二次方飙升**：若既有 `coder` 子页签已执行重型长回合（如单回合超过约 60–80 步或上下文已显著膨胀），哪怕处于同一实施／返工轮次内的中途扩权、方向调整收尾或提交审查前行级微调，均**严禁**继续通过 `lody_session_chat` 复用该膨胀 `coder`，必须改用 `lody_session_create` 新建短 `coder` 子页签并附精简的当前落盘状态与剩余增量指令承接（同一裁定内换新短会话不额外增加返工计数）；同一审验（`tester`、`reviewer`、`architecture`）或调查（`explorer`）子页签的定向复用**硬性上限为最多 2 轮（含创建共 3 回合）**，第 3 轮复查起或对方上下文已显著膨胀、经历多轮长输出时必须停止复用，改用 `lody_session_create` 新建短会话并附上精简的改动摘要、代码状态基准与待复查清单；单个 `planner` 仅承接单个有界交付批次，前一批次已检查点交付或已耗尽局部返工额度，或新 `orchestrator` 接管长线任务且旧 `planner` 上下文已显著膨胀时，必须基于最新工作区与精简交接摘要新建 `planner` 会话，严禁跨多个独立实施批次长期复用同一旧 `planner`；前序交付周期已结案且 `orchestrator` 会话历史已较长时，建议向用户提示另开新的 `orchestrator` 会话承接下一期独立需求，避免在同一超长会话中无限滚动。持续维护任务与 `sessionId` 映射，避免重复派发。

## 三、跨回合通知、防止循环回复与等待规则

1. **登记 `orchestrator` 的 `sessionId`**：`orchestrator` 派发 `planner` 时，在自包含说明中写出自身的 **Lody `sessionId`**（若当前上下文未显式给出，须通过 `lody_session_history(sessionId="current", limit=1)` 获取，严禁误填底层代理运行时的本地会话 UUID）；`planner` 首回合立即写入组内进度记录，防止上下文压缩丢失。
2. **`planner` 何时自动返回、何时主动调用 `lody_session_chat`**：
   - 当回合直接完成或受阻（未派子页签）：直接输出并结束回合自动返回，严禁在同回合反向调用 `lody_session_chat`；
   - 当回合异步派发子页签：简明确认已派发后结束回合；
   - 后续子页签唤醒并达成组级验收或需要升级裁定：主动调用**一次 `lody_session_chat`**，将完整结论或升级报告发送给已记录的 `orchestrator` `sessionId`（中间步骤不发进度消息）。
3. **`orchestrator` 收到消息后的处理**：
   - 收到派发确认：记下 `planner` 的 `sessionId` 后结束回合等待，不要误判为完成或失联，也不要催促或重派；
   - 收到组级验收通过：核对交付与证据，登记到主文档并推进后续工作；如果由 `planner` 主动 `lody_session_chat` 触发，处理完直接结束回合，不发纯确认消息；
   - 收到升级报告时**先区分到达渠道**：
     - 由 `planner` **主动通过 `lody_session_chat` 触发**：当回合可直接裁定则直接回复自动返回（**严禁本回合反向调用 `lody_session_chat`**）；若需先异步派发 `architecture` 评审，先派发评审说明待裁定并结束回合，评审返回后再调用 `lody_session_chat` 下发裁定；
     - 由 `planner` **首回合直接受阻或动工前升级，经己方 `lody_session_create`（或 `lody_session_chat`）完成回执到达**：原派发操作已完结，直接回复的文本**不会回传给 `planner`**，必须在裁定后**显式调用 `lody_session_chat`** 送达裁定，以唤醒对方继续实施；
   - 收到其他己方派发子会话（如 `coder`、`tester`、`reviewer`、`architecture`）的**完成回执**：同理，该次操作已完结，直接输出的文本**不会回传给该子会话**；如需向其追加裁定或继续执行，必须显式调用 `lody_session_chat`（或新建子页签）。
4. **防止循环回复**：`planner` 主动上报后，若系统自动返回的 `orchestrator` 回复中不含针对本组的新裁定或新返工指令，立即停止本回合，**严禁再回复或重复上报**。
5. **禁止轮询与停止指令**：派发后结束回合等待自动通知，严禁使用 `wait: true`、轮询 `lody_operation` 或 `lody_session_status_many`，也不要读取他人正在写入的文件，不发送“收到”“谢谢”等空消息；收到停止指令后立即取消运行中的异步操作和子会话活动回合，如实报告范围，迟到通知不恢复任务；归档主会话不会自动归档侧边 `planner` 会话，仅在用户要求时显式归档。
