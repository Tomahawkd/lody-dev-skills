# Lody 多会话编排与回传协议

适用于 Lody 研发闭环全部角色。请按自身角色对应阅读「编排角色协议」或「叶子节点协议」。

---

## 一、核心机制与工具口径

- **常用工具名**（执行任何 Lody 工具前须按规范先读 `lody_help`）：
  - 查询当前会话上下文与可用项目：`lody_session_create_options`
  - 查询可用 Role 与机器配置：`lody_catalog`（`action: "agent_roles"`，查单个传 `arguments.id`）
  - 创建子会话（单次或批量）：`lody_session_create`（批量并发传 `items` 与可选 `defaults`）
  - 向已有会话发消息（单次或批量）：`lody_session_chat`（批量传 `items` 与可选 `defaults`）
  - 检查异步 Operation 状态（仅诊断，不轮询）：`lody_operation`（`action: "get"` / `"list"` / `"batch"`）
  - 取消运行中任务：`lody_operation_cancel` / `lody_session_cancel`
- **严禁覆盖角色配置**：派发角色时必须显式传 `agentRoleId`（多机器 Role 必传 `agentRoleMachineId`），不覆盖角色固有模型/运行配置，不用通用代理替代。
- **单轮 Operation 绑定原理（关键）**：
  - `lody_session_create` / `lody_session_chat` 建立的异步 Operation 只追踪目标会话的**单个回合**；目标会话结束该轮后，Operation 立即置为 `finished` 并将该轮回复自动回传给发起方。
  - **叶子角色**在单轮内完成任务，因此结束本轮即自动回传最终结果。
  - **中继编排角色（`planner`）**在首轮派发子页签后即结束本轮，此时 `orchestrator` 收到的仅是**中间派发回执**且该轮 Operation 已闭合；后续由子页签唤醒的轮次结束时**不会**自动通知 `orchestrator`，因此跨轮结案或升级必须由 `planner` 主动调用一次 `lody_session_chat` 回报 `orchestrator`。
- **`REVERSE_CHAT_FORBIDDEN` 准确边界**：
  - 禁令仅针对**“启动当前这一轮的发送方会话”**——在由对方触发的**同一轮内**严禁反向调用 `lody_session_chat` 呼叫该发送方（不可重试），直接在本轮回复中输出内容即可自动回传。
  - 在后续由其他事件（如子页签完成通知）唤醒的新轮次中，向原先的上游会话发送实质新进展（如组级验收结论、升级报告或最终全局裁定）不受该限制。
- **因果调用链 16 跳硬上限**：
  - 跨会话派发与回传会累加因果调用链跳数，硬上限为 **16 跳**。
  - 优先并行派发互不冲突的只读核验（如用 `lody_session_create` 的 `items` 批处理模式），并将同批问题合并一次下发，减少零碎往返。
  - 一旦收到 `CHAIN_DEPTH_EXCEEDED`（含主动回报上游时触发），立即停止继续派发或重试，严禁新建会话绕过限制，直接在本会话回复中完整输出当前状态、结论与剩余步骤供用户接管或人工转交。

---

## 二、编排角色协议（`orchestrator` / `planner`）

### 1. 会话位置与目录隔离（严分侧边列表与页签）

| 发起方 | 目标角色 | `useCurrentSessionAsParent` | `workContext` | 说明 |
|---|---|---|---|---|
| `orchestrator` | `planner` | **必须显式 `false`** | **必须显式传入**（省略会退化为无代码 `chat` 目录） | 放入侧边列表作为根会话，使 `planner` 能再挂子页签。同机无写冲突组用 `{ kind: "local", projectId, worktree: false }`；同机多组并行有写/构建干扰用 `{ kind: "local", projectId, worktree: true, branch }`；GitHub/跨机传对应 `github` 或目标机 `local` |
| `orchestrator` | 直属 `architecture` / `explorer` / `tester` / `reviewer` / `documentor` | 同机共享目录统一 `true` | 页签模式**禁止传** | 挂为当前 `orchestrator` 子页签，自动共享当前目录与未提交改动 |
| `planner` | 组内 `coder` / `tester` / `reviewer` / `architecture` / `documentor` / `explorer` | 同机执行**必须 `true`** | 页签模式**禁止传** | `planner` 须先确认自己是侧边根会话；若发现自身被误建为页签（无法嵌套挂页签），立即报错停止，不得退回无项目目录或自行改代码绕过 |

- `orchestrator` 禁止直接调用 `coder` 开发或修复业务功能，禁止递归创建 `orchestrator`。
- `planner` 禁止创建 `planner` 或 `orchestrator`。

### 2. 新建 vs 复用会话

- **新建（`lody_session_create`）**：新的独立业务组、新的独立实现批次、新一轮正式返工、独立首审（含 `documentor` 独立只读审阅）或新范围探索。
- **复用（`lody_session_chat`）**：对已有 `planner` 下达全局裁定/恢复执行/补充澄清；同一指派内的澄清、行级完成性微修或定点复核。
- 编排者必须维护好“任务项/组编号 ↔ `sessionId`”映射，避免重复创建或重复派发。

### 3. `orchestrator` ↔ `planner` 跨轮回报与防乒乓协议

1. **来源登记**：
   - `orchestrator` 派发 `planner` 时，在自包含指派中附上自身 `sessionId`。
   - `planner` 首轮由 `orchestrator` 派发启动时，立即将来源 `orchestrator` 的 `sessionId` 记入组内台账（防多轮或上下文压缩后丢失）。
2. **`planner` 何时自动回传 vs 何时主动 `lody_session_chat`**：
   - **当轮直接结案或受阻**（未异步派发子页签）：直接输出结论结束本轮即可自动回传，当轮严禁反向 `lody_session_chat`。
   - **当轮异步派发子页签**：简明交代已派发内容并正常结束本轮；该回执会自动回传给 `orchestrator` 并结束该轮 Operation。
   - **后续由子页签回传唤醒，达成组级验收或需升级裁定**：结束本轮不会通知 `orchestrator`，须通过**一次 `lody_session_chat`** 将完整的结构化组级验收结论或升级报告主动发送给台账中记录的 `orchestrator` `sessionId`（仅在终态验收或升级时发，不在中间步骤刷进度）。
3. **`orchestrator` 收到后的处理**：
   - **收到中间派发回执**：记录 `planner` `sessionId` 后正常结束本轮，等待 `planner` 终态/升级时主动回报，勿误判为完成或失联，勿催促或重派。
   - **收到组级验收通过**：核对证据、登记主文档并推进后续组或整体验收；若本轮由 `planner` 主动 `lody_session_chat` 触发，处理完正常结束本轮即可，无需再发纯确认消息。
   - **收到升级报告（由 `planner` 主动 `lody_session_chat` 触发）**：
     - 若本轮即可直接裁定：直接在本轮回复中输出裁定与主文档更新说明，由 Lody 自动回传给 `planner`，**严禁在本轮内反向 `lody_session_chat`**；
     - 若需先异步请 `architecture` / `documentor` 评审：先派发评审并简明说明“待评审后裁定”结束本轮，待评审回传唤醒新轮次后再用 `lody_session_chat` 恢复该 `planner`。
4. **防乒乓纪律**：
   - `planner` 主动向 `orchestrator` 上报验收或升级后，Lody 会将 `orchestrator` 的该轮回复自动回传给 `planner`。若其中**不含针对本组的新裁定或新返工指令**（如仅确认收悉、正在请他方评审或推进后续组），`planner` 必须立即停止本轮，**严禁再次回复或重复上报**。

### 4. 异步等待与停止指令

- 派发后正常结束本轮等待自动回传通知，严禁传 `wait: true`、严禁轮询 `lody_operation`（`action: "get"`）/`lody_session_status_many` 或读取在写文件催进度；不发致谢、收到确认等无实质内容的消息。
- 收到停止指令时，立即取消已知运行中的 operation 及相关子会话活动轮次，如实报告已停止与未确认停止的范围；迟到回传不自动恢复已停任务。
- `orchestrator` 注意：归档当前会话不会自动归档侧边列表中的 `planner`，仅在用户明确要求归档时再显式归档对应会话。

---

## 三、叶子节点协议（`architecture` / `coder` / `tester` / `reviewer` / `documentor` / `explorer`）

- **严禁创建或驱动任何其他会话**：不得调用 `lody_session_create`、`lody_session_chat`（含其批处理模式），不得用子代理或任何变通手段绕过，也不得横向联系其他平级角色。需要跨模块探索或他方核对时，向当前调用方返回具体问题、范围与证据要求。
- **单向自动回传**：结果随本轮正常结束自动回传给调用方，严禁反向发消息联系调用方，不轮询其他会话或读取他方在写文件。
- **指派收敛**：仅完成当前指派，同一指派内可继续澄清、接收补充探索结果、执行行级完成性微修或定点复审；收到用户停止指令即刻停止，迟到消息不恢复任务。
