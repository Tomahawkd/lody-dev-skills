# Lody 多会话编排与结果返回协议

适用于编排角色（`orchestrator` 与 `planner`）。叶子角色的通信边界已收录于 `expression-and-handoff.md`。

## 一、工具与核心机制

- **先读文档再用工具**：首次调用任一 Lody 工具前须先执行 `lody_help`。常用工具：`lody_session_create_options`（上下文与项目）、`lody_catalog`（`action: "agent_roles"` 查角色与机器）、`lody_session_create`（单／批量 `items` 创建）、`lody_session_chat`（单／批量 `items` 复用）、`lody_operation`（仅排障，禁止轮询）、`lody_operation_cancel` / `lody_session_cancel`（取消）。
- **禁止覆盖角色配置**：派发必须显式传 `agentRoleId`（多机器角色同传 `agentRoleMachineId`），不覆盖模型／运行参数，不用通用代理替代。
- **单轮异步绑定**：`lody_session_create` / `lody_session_chat` 仅追踪目标会话的**单次回复回合**，该回合结束即自动返回发起方并完结本次异步操作。
  - 叶子角色单回合完成，结束即自动返回结果；
  - 中继角色 `planner` 首回合异步派发子页签后结束回合，`orchestrator` 仅收到**派发确认**且该异步操作已完结；后续子页签唤醒 `planner` 的回合**不会**自动通知 `orchestrator`，因此 `planner` 达成组级验收或需升级裁定时，必须主动调一次 `lody_session_chat` 通知 `orchestrator`。
- **`REVERSE_CHAT_FORBIDDEN` 与唤醒来源区分**：
  - **对方主动 `lody_session_chat` 唤醒的回合**（如 `planner` 上报升级或验收）：你在本回合直接输出即自动回传给对方，**严禁**在本回合反向 `lody_session_chat` 给该发起方（会触发 `REVERSE_CHAT_FORBIDDEN`，不可重试）；后续由子页签唤醒的新回合主动汇报不属于同回合反向调用。
  - **己方派发子会话的完成回执回合**（`lody_session_create`／`lody_session_chat` 的异步完成通知，**含 `planner` 首回合未派子页签直接受阻／动工前升级的返回**）：该次异步操作已经完结，你在本回合直接输出的文本**仅留在当前会话，不会自动回传给已完成的子会话**；若需向该子会话下达后续裁定、澄清或追加指令，**必须显式调用 `lody_session_chat`**（不属于同回合反向调用）。
- **16 跳调用链上限**：无冲突的只读审查尽量用 `items` 批量并行，同批问题合并一次下发；一旦触发 `CHAIN_DEPTH_EXCEEDED` 立即停止派发或重试，严禁新建会话绕过，在本回合输出完整状态与人工转交信息交用户接管。

## 二、会话位置、目录隔离与复用

| 发起方 | 目标角色 | `useCurrentSessionAsParent` | `workContext` | 说明 |
|---|---|---|---|---|
| `orchestrator` | `planner` | **必须 `false`** | **必须显式传入**（省略会退化为无代码的 `chat`） | 建侧边列表根会话以便其下再建子页签。同机串行或写入无交集传 `{ kind: "local", projectId, worktree: false }`；同机并行有写入／构建干扰传 `worktree: true, branch`；GitHub 或跨机器传对应配置 |
| `orchestrator` | 直属 `architecture`／`explorer`／`tester`／`reviewer`，以及验收后合入前直属 `coder`／`documentor`（或用户明确授权的纯 Git 交付直属 `coder`） | 同机共享目录传 **`true`** | **禁止传入** | 子页签，自动共享当前目录与未提交改动；`documentor` 仅整体验收后合入前派发，其他阶段不调用 |
| `planner` | 组内 `coder`／`tester`／`reviewer`／`architecture`／`explorer` | 同机必须 **`true`** | **禁止传入** | `planner` 须确认自身是侧边根会话；若误建为子页签立即报错停止，不绕过 |

- **角色禁区**：`orchestrator` 在开发与验收阶段严禁直调 `coder` 开发／修复业务功能或绕过 `planner` 与独立审查修改代码／测试（仅整体验收后合入前可直派 `coder` 与 `documentor` 收尾清理和文档整理，或在用户明确授权时直派 `coder` 仅做无代码语义改动的纯 Git 分支拆分／集成），非收尾阶段不调 `documentor`，严禁递归建 `orchestrator`；`planner` 严禁建 `planner`、`orchestrator` 或 `documentor`。
- **新建 vs 复用**：新子任务组、新实现批次、新一轮正式返工、首次独立审查、新范围调查或合入前 `coder`／`documentor` 收尾会话用 `lody_session_create`；向已有 `planner` 下达全局裁定／恢复／澄清，或在同指派内对已有子页签澄清／行级微调／定向复查用 `lody_session_chat`。持续维护任务与 `sessionId` 映射避免重复派发。

## 三、跨回合通知、防循环回复与等待规则

1. **登记 `orchestrator` 的 `sessionId`**：`orchestrator` 派发 `planner` 时在自包含说明中写出自身 `sessionId`；`planner` 首回合立即写入组内进度记录防压缩丢失。
2. **`planner` 何时自动返回 vs 主动 `lody_session_chat`**：
   - 当回合直接完成或受阻（未派子页签）：直接输出并结束回合自动返回，严禁本回合反向 `lody_session_chat`；
   - 当回合异步派发子页签：简明确认已派发并结束回合；
   - 后续子页签唤醒并达成组级验收或需升级裁定：调**一次 `lody_session_chat`** 发完整结论或升级报告给记录的 `orchestrator` `sessionId`（中间步骤不发进度消息）。
3. **`orchestrator` 收到后的处理**：
   - 收到派发确认：记下 `planner` `sessionId` 后结束回合等待，不误判为完成／失联，不催促或重派；
   - 收到组级验收通过：核对交付与证据登记主文档并推进后续；若由 `planner` 主动 `lody_session_chat` 触发，处理完直接结束回合，不发纯确认消息；
   - 收到升级报告时**先区分到达渠道**：
     - 由 `planner` **主动 `lody_session_chat` 触发**：当回合可直接裁定则直接回复自动返回（**严禁本回合反向 `lody_session_chat`**）；若需先异步派 `architecture` 评审，先派评审说明待裁定并结束回合，评审返回后再 `lody_session_chat` 下发裁定；
     - 由 `planner` **首回合直接受阻／动工前升级经己方 `lody_session_create`（或 `lody_session_chat`）完成回执到达**：原派发操作已完结，直接回复文本**不会回传给 `planner`**，必须在裁定后**显式调用 `lody_session_chat`** 送达裁定以唤醒继续实施；
   - 收到其他己方派发子会话（如 `coder`／`tester`／`reviewer`／`architecture`）的**完成回执**：同理，该次操作已完结，直接输出文本**不会回传给该子会话**；若需向其追加裁定或继续执行，必须显式调 `lody_session_chat`（或新建子页签）。
4. **防循环回复**：`planner` 主动上报后，若系统自动返回的 `orchestrator` 回复不含针对本组的新裁定或新返工指令，立即停止本回合，**严禁再回复或重复上报**。
5. **禁止轮询与停止指令**：派发后结束回合等自动通知，严禁 `wait: true`、轮询 `lody_operation`／`lody_session_status_many` 或读他人正在写的文件，不发致谢／收到等空消息；收到停止指令立即取消运行中的异步操作和子会话活动回合，如实报告范围，迟到通知不恢复任务；归档主会话不会自动归档侧边 `planner` 会话，仅在用户要求时显式归档。
