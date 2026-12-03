# Lody 多会话编排与结果返回协议

适用于 Lody 多角色研发流程中的全部角色。请按自身角色对应阅读「二、编排角色协议」或「三、叶子角色协议」。

---

## 一、核心机制与工具规范

- **标准工具名称**（调用任何 Lody 工具前，必须先执行 `lody_help` 阅读完整文档）：
  - 查看当前会话上下文与可用项目：`lody_session_create_options`
  - 查看可用角色与目标机器配置：`lody_catalog`（`action: "agent_roles"`，读取单个角色时传 `arguments.id`）
  - 创建新会话（单个或批量并发）：`lody_session_create`（批量并发时传 `items` 与可选 `defaults`）
  - 向已有会话发送任务或信息（单个或批量）：`lody_session_chat`（批量时传 `items` 与可选 `defaults`）
  - 读取异步操作快照（仅用于必要排障，禁止轮询）：`lody_operation`（`action: "get"` / `"list"` / `"batch"`）
  - 取消运行中的异步操作或目标会话当前轮次：`lody_operation_cancel` / `lody_session_cancel`
- **禁止覆盖角色配置**：派发角色会话时必须显式传入 `agentRoleId`（配置在多台机器上的角色必须同时传入 `agentRoleMachineId`），不得覆盖角色固定的模型与运行参数，不得用通用代理替代指定角色。
- **异步操作的单轮绑定机制（关键）**：
  - `lody_session_create` 与 `lody_session_chat` 创建的异步操作（Operation）只追踪目标会话的**单个回复回合**；一旦目标会话结束该回合，该异步操作即标记为完成（`finished`），系统会将该回合的回复自动返回给发起方。
  - **叶子角色**在单回合内完成指派工作，因此结束本回合即可自动把最终结果返回给调用方。
  - **中继编排角色（`planner`）**在第一回合拆解并异步派发子页签后即结束本回合，此时 `orchestrator` 收到的只是**派发确认回复**，且第一回合对应的异步操作已经结束；之后当子页签完成并唤醒 `planner` 进入后续回合时，结束那些回合**不会**再自动通知 `orchestrator`。因此，`planner` 在后续回合完成组级验收或需要升级裁定时，必须主动调用一次 `lody_session_chat` 通知 `orchestrator`。
- **`REVERSE_CHAT_FORBIDDEN` 的准确范围**：
  - 该限制仅适用于**“启动当前这一回合的发起方会话”**——在由对方会话触发的**同一个回合内**，严禁反向调用 `lody_session_chat` 给该发起方发消息（该错误不可重试），直接在本回合回复中输出内容即可自动返回给对方。
  - 在后续由其他事件（例如子页签完成通知）唤醒的新回合中，向先前的主调用方发送实质性的最终结论或升级报告，不属于同回合反向调用，可以正常发送。
- **因果调用链 16 跳限制**：
  - 跨会话的派发与返回会累加因果调用链跳数，平台限制上限为 **16 跳**。
  - 尽量将互不冲突的只读核查并行派发（使用 `lody_session_create` 的 `items` 批量模式），并将同批问题合并后一次下发，减少零碎往返。
  - 一旦收到 `CHAIN_DEPTH_EXCEEDED` 错误（包括主动通知主调用方时触发），必须立即停止继续派发或重试，严禁通过新建会话规避限制，直接在本会话回复中完整列出当前结论、状态与剩余步骤，交由用户接管或手动转交。

---

## 二、编排角色协议（`orchestrator` / `planner`）

### 1. 会话位置与目录隔离（严格区分侧边列表根会话与子页签会话）

| 发起方 | 目标角色 | `useCurrentSessionAsParent` | `workContext` | 规则说明 |
|---|---|---|---|---|
| `orchestrator` | `planner` | **必须显式传入 `false`** | **必须显式传入**（省略会退化为无项目代码的 `chat` 目录） | 作为侧边列表根会话创建，使 `planner` 可以在其下创建子页签。同一台机器上串行或写入范围完全无交集的子任务组传 `{ kind: "local", projectId, worktree: false }`；同一台机器上多组并行且可能存在写入或构建干扰时传 `{ kind: "local", projectId, worktree: true, branch }`；GitHub 仓库或跨机器项目传对应的 `github` 或目标机器的 `local` 配置 |
| `orchestrator` | 直属 `architecture` / `explorer` / `tester` / `reviewer`，以及整体验收通过后合入前直属 `coder` / `documentor` | 同一台机器共享当前目录时统一传入 `true` | 子页签模式下**禁止传入** | 作为当前 `orchestrator` 的子页签创建，自动共享当前项目目录与未提交改动；`documentor` 仅在整体验收后合入前派发，其他阶段不调用 |
| `planner` | 组内 `coder` / `tester` / `reviewer` / `architecture` / `explorer` | 同一台机器执行时**必须传入 `true`** | 子页签模式下**禁止传入** | `planner` 必须先确认自身是侧边列表根会话；如果发现自身被错误创建为子页签（无法再嵌套创建子页签），必须立即报错说明限制并停止派发，不得退回到无项目上下文的会话或自行修改代码绕过 |

- `orchestrator` 在开发与验收阶段禁止直接调用 `coder` 开发或修复业务功能（仅允许在整体验收通过后、合入之前的收尾阶段直接派发 `coder` 与 `documentor` 做清理和文档整理），其他阶段不调用 `documentor`，禁止递归创建 `orchestrator`。
- `planner` 禁止创建 `planner`、`orchestrator` 或 `documentor`。

### 2. 新建会话与复用会话

- **新建会话（`lody_session_create`）**：新的独立业务子任务组、新的独立实现批次、新一轮正式返工、首次独立审查、新范围的代码调查，或整体验收后合入前的 `coder` / `documentor` 收尾清理与文档整理会话。
- **复用会话（`lody_session_chat`）**：向已有 `planner` 下达全局裁定、恢复执行或补充澄清；在同一指派内对已有子页签做澄清、行级小幅修改或针对本轮修复的复查。
- 编排角色必须持续维护“子任务组或任务项与 `sessionId` 的对应记录”，避免重复创建或重复派发。

### 3. `orchestrator` 与 `planner` 跨回合通知及避免循环回复协议

1. **来源会话标识登记**：
   - `orchestrator` 派发 `planner` 时，在自包含任务说明中明确写出当前 `orchestrator` 的 `sessionId`。
   - `planner` 在第一回合由 `orchestrator` 启动时，立即将来源 `orchestrator` 的 `sessionId` 写入组内进度记录，防止多回合或上下文压缩后丢失。
2. **`planner` 自动返回与主动调用 `lody_session_chat` 的区分**：
   - **当回合直接完成或直接受阻**（未异步派发子页签）：直接输出结论并结束本回合，系统会自动返回给 `orchestrator`；本回合内严禁反向调用 `lody_session_chat`。
   - **当回合异步派发子页签**：简明说明已派发的任务并正常结束本回合；该派发确认回复会自动返回给 `orchestrator`，并结束这一回合对应的异步操作。
   - **后续由子页签完成通知唤醒，达成组级验收或需要升级裁定**：结束本回合不会通知 `orchestrator`，必须通过**一次 `lody_session_chat`** 将完整的组级验收结论或升级报告主动发送给组内进度记录中的 `orchestrator` `sessionId`（仅在组级验收完成或需要升级裁定时发送，不在中间步骤发送进度消息）。
3. **`orchestrator` 收到消息后的处理**：
   - **收到中间派发确认回复**：记录对应的 `planner` `sessionId` 后正常结束本回合，等待 `planner` 在组级验收完成或需要升级时主动通过 `lody_session_chat` 通知，不得误判为任务已完成或失联，不得催促或重复派发。
   - **收到组级验收通过**：核对交付范围与关键证据、登记到任务主文档，并按依赖推进后续子任务组或进入整体验收；若当前回合是由 `planner` 主动 `lody_session_chat` 触发，处理完毕后正常结束本回合即可，不再向该 `planner` 发送纯确认消息。
   - **收到升级报告（由 `planner` 主动 `lody_session_chat` 触发）**：
     - 如果当前回合内即可直接作出全局裁定：直接在本回合回复中输出裁定结论与任务主文档更新说明，系统会自动将其返回给 `planner`，**严禁在当前回合内反向调用 `lody_session_chat`**；
     - 如果需要先异步派发 `architecture` 评审：先派发评审并简明说明“待评审后裁定”后结束本回合，等评审结果返回唤醒新回合后，再调用 `lody_session_chat` 将最终裁定发送给对应的 `planner`。
4. **避免循环回复**：
   - `planner` 主动调用 `lody_session_chat` 向 `orchestrator` 上报验收结论或升级报告后，系统会将 `orchestrator` 该回合的回复自动返回给 `planner`。如果其中**不包含针对本组的新裁定或新返工指令**（例如仅确认已收到、正在等待其他角色评审，或正在推进后续子任务组），`planner` 必须立即停止本回合，**严禁再次回复或重复上报**。

### 4. 异步等待与停止指令

- 派发子会话后正常结束本回合等待系统自动通知，严禁传入 `wait: true`，严禁轮询 `lody_operation`（`action: "get"`）或 `lody_session_status_many`，也不得通过读取正在写入的文件催促进度；禁止发送致谢、收到确认等没有实质进展的消息。
- 收到停止指令时，立即取消已知运行中的异步操作以及相关子会话的活动回合，如实报告已停止和未确认停止的范围；停止之后才迟到的返回通知不得自动恢复已停止的任务。
- `orchestrator` 注意：归档当前会话不会自动归档侧边列表中的 `planner` 会话，仅在用户明确要求归档时再显式归档对应会话。

---

## 三、叶子角色协议（`architecture` / `coder` / `tester` / `reviewer` / `documentor` / `explorer`）

- **禁止创建或驱动其他会话**：严禁调用 `lody_session_create`、`lody_session_chat`（包括单次和批量模式），不得使用子代理或任何变通方式绕过，也不得直接联系其他平级角色。需要跨模块调查或由其他角色核对时，将具体问题、范围与所需证据返回给当前调用方统一调度。
- **单向自动返回**：结果随本回合正常结束自动返回给当前调用方，严禁反向发送消息联系调用方，不得轮询其他会话或读取其他角色正在写入的文件。
- **聚焦当前指派**：仅完成当前指派范围内的工作，同一指派内可继续澄清、接收补充调查结论、执行行级小幅修改或针对修复项做复查；收到停止指令后立即停止，迟到消息不恢复任务。
