# Pipeline 流水线 — v2

`agentscope.pipeline` 模块（v2.0.8）：把多个 agent 按固定逻辑编排成一个整体，对外暴露
与 `Agent` 相同的事件流接口（`reply_stream`），可以传给 `launch_console` 等任何接受 agent 的地方。

```python
from agentscope.pipeline import GoalPipeline, PipelineProtocol, TeamPipeline, TeamMember
```

## PipelineProtocol

协议很简单：实现 `reply_stream(inputs) -> AsyncGenerator[AgentEvent | Msg, None]` 即可
（声明为普通 `def` 返回异步生成器，与 `Agent.reply_stream` 的形态一致）。满足该协议的对象
（Agent 或任意 pipeline）可以互换使用——`launch_console(agent=...)` 等接口接受的类型是
`Agent | PipelineProtocol`（v2.0.8）。

## GoalPipeline — 执行者-校验者循环

让一个 **executor**（执行者）完成目标、一个 **verifier**（校验者）验收，不通过则带着反馈
重试，直到验收通过 / 判定不可达成 / 达到尝试上限：

```python
from agentscope.pipeline import GoalPipeline

pipe = GoalPipeline(
    executor=executor,        # Agent：执行任务的智能体
    verifier=verifier,        # Agent：验收目标的智能体
    max_iters=10,             # 目标达成的最大尝试轮数（默认 10）
)

# 首次输入即目标（goal）：单条 Msg 或 list[Msg]
async for event in pipe.reply_stream(UserMsg("user", "实现并跑通 parser 模块的单元测试")):
    ...   # 透传 executor / verifier 产生的事件（含流式文本、工具调用、HITL 等）

# 也可直接交给终端控制台交互调试
from agentscope.console import launch_console
await launch_console(pipe)
```

工作流程：

1. **执行**：目标附加一条 system-reminder（要求完成后总结产出：文件路径、入口、运行方式等）
   后交给 executor，executor 以结构化输出（内置 `report` 字段）产出执行报告。
2. **验收**：verifier 收到「目标 + 执行报告」，以结构化输出产出验收结果：
   - `pass`：循环结束（正常完成）；
   - `impossible`：判定目标不可达成，记录日志后结束；
   - `fail`：`message` 字段的失败原因（含具体位置，如文件路径/行号）作为 system-reminder
     反馈给 executor 修正重试；已用轮数达到 `max_iters` 后强制结束。
3. **HITL 暂停恢复**：executor / verifier 内部发出 `RequireUserConfirmEvent` /
   `ExternalExecutionResultEvent` 相关事件时循环暂停；把确认/执行结果事件再传入
   `pipe.reply_stream(...)` 即可从暂停处继续（按 `reply_id` 路由到对应 agent）。
   `UserInterruptEvent` 中止的是正在等待的那个 agent 的 reply。迭代轮数记在实例上，
   HITL 恢复不会重置预算。

要点：
- 首次调用 `reply_stream` 传入 `Msg | list[Msg]` 视为新任务，目标就是这次输入，迭代轮数归零。
- executor / verifier 通常**共享同一个 Workspace**（`offloader=workspace` + `Toolkit(tools=await workspace.list_tools())`），
  verifier 才能读到 executor 写下的产物。
- 构造签名还有 `verifier_reset_context=True` / `max_retries=3` 两个参数。`verifier_reset_context`
  已生效（v2.0.8+ 主干）：每轮迭代结束后清空 verifier 的 `context` 与 `summary`（工具缓存、任务状态保留），
  让每轮验收从干净上下文开始，避免上一轮验收历史污染判断；`max_retries` 为 executor/verifier
  生成合法结构化输出的重试次数（默认 3）。⚠️ `max_retries` 自 v2.0.11+ 起才真正生效——此前参数
  仅被存储、结构化输出不合法会无限重试；现在 executor 与 verifier **各自独立计数**，超过上限抛
  `RuntimeError`（如 `The executor failed to generate a valid execution report after 3 retries.`），
  HITL 暂停恢复不会重置，新任务（首次输入）归零。v2.0.12+ 预算按**单次产出**计：executor 每产出
  一份合法执行报告、verifier 每产出一次合法裁决（pass / fail / impossible 均算）后各自归零——
  `max_retries` 限制的是单次结构化输出的连续失败次数，不再跨多轮迭代累计（此前多轮 fail 重试中
  零星的格式错误会累加，长任务可能被误判超限）。
- 结构化输出不合法时，pipeline 会以 system-reminder 提示对应 agent 重新调用
  `GenerateStructuredOutput`（计入上述 `max_retries` 预算）。
- v2.0.9+：verifier 拒绝后的重试提示以内容块形式携带**多模态目标**（goal 含图片等
  DataBlock 时不再被压成纯文本）。

## TeamPipeline — 领导者-成员委派（v2.0.9+）

一个 **leader**（领导者）agent 通过工具调用把任务**委派**给一组 **members**（成员）。
leader 的 toolkit 被自动注入一个外部工具 `TeamAssign(member, prompt)`：leader 调用它即
运行对应成员（在其自己的上下文中），成员的最终回复作为工具结果回传——leader 只看到
摘要，永远看不到成员的中间步骤：

```python
from agentscope.pipeline import TeamPipeline, TeamMember

team = TeamPipeline(
    leader=leader,                                  # Agent：分配任务
    members=[                                       # TeamMember(agent, description)
        TeamMember(agent=coder, description="写代码、跑测试，返回改动清单"),
        TeamMember(agent=writer, description="写文档，返回成稿"),
    ],
    reset_members=True,   # leader 的 reply 结束后清空各成员 context/summary（默认 True）
)

async for event in team.reply_stream(UserMsg("user", "给 parser 加缓存并更新文档")):
    ...   # leader 与所有被委派成员的全部事件

await launch_console(team)   # 交互式驱动整个团队
```

构造与调度规则：

- `TeamMember(agent, description)`——description 告诉 leader 该成员擅长什么、何时委派、
  返回什么（拼进工具描述）；成员以其 `agent.name` 标识，**必须彼此唯一且不同于 leader 名**，
  否则构造抛 `ValueError`。
- `TeamAssign` 是外部工具（`is_external_tool=True`），由 pipeline 自己执行；委派本身
  恒为 ALLOW（成员自己的工具仍走各自的权限检查）。`prompt` 要求写全——成员看不到
  leader 的上下文。
- **并发与串行**：同一轮被委派的多个成员并发执行；但对**同一成员**的多个委派按调用
  顺序串行（后一个等前一个结束，即使中间隔着 HITL 暂停）。成员之间不互相通信，
  结果总是回给 leader；工具结果按 leader 的调用顺序落回其上下文。v2.0.10+ 某成员组
  抛异常时先 join/取消同轮兄弟任务再结束该轮（异常保留向外抛，任务不泄漏）；v2.0.12+
  成员执行失败（如成员模型调用抛错）时，先向 leader 补发一次 `UserInterruptEvent` 清掉其
  挂起的 `TeamAssign` 调用再向外抛异常（leader 不再永久停在等待委派结果上）。
- **结果映射**：成员最终回复的 `finished_reason` 映射为工具结果状态——
  `COMPLETED`/`EXCEED_MAX_ITERS` → SUCCESS（回复内容取 TextBlock/DataBlock，无内容时
  给占位提示）、`INTERRUPTED` → INTERRUPTED、`ERROR` → ERROR。
- **HITL**：按参与者逐个生效——成员挂起在确认请求上时其请求事件原样流出，
  确认/外部执行结果事件按 `reply_id` 路由回对应成员；此时 leader 也保持挂起在
  委派上，等成员结束后才继续。`UserInterruptEvent` 中断**所有**挂起的参与者。
- **取消**：事件流消费方取消时，若 leader 挂起在委派上会先补一次中断，再按
  `react_config.interruption_raise_cancelled_error` 决定是否向外抛 `CancelledError`。
- `reset_members=True`（默认）：leader 一条 reply 结束后清空每个成员的
  `state.context` 与 `state.summary`——同一条 reply 内 leader 可对成员追问，
  跨 reply 每个成员从头开始；设 `False` 则成员保留跨 reply 的对话记忆。

## SOP 标准作业程序（v2.0.8+ 主干）

`agentscope.sop` 模块：**固定顺序的里程碑序列**，每一步完成并验证通过后才进入下一步。与
`GoalPipeline` 的"单目标循环重试"不同，SOP 表达的是"一份可复用的流程定义"——定义本身
不携带任何运行状态，同一个 `SOP` 对象可以驱动任意多次运行，每次运行的进度记录在
`SOPRunState`（纯 Pydantic 数据，可持久化、跨进程存活）。

```python
from agentscope.sop import SOP, SOPStep, SOPEngine, SOPRunState
from agentscope.message import UserMsg

sop = SOP(
    name="需求交付",
    description="从需求到交付的三步流程",
    steps=[
        SOPStep(subject="写方案", description="给出技术方案与改动点", executor=writer),
        SOPStep(subject="实现", description="按方案完成编码与自测", executor=coder,
                verifier=reviewer, max_attempts=3),
        SOPStep(subject="验收", description="端到端验证交付目标", executor=tester,
                verifier=acceptor),
    ],
)

engine = SOPEngine(sop)                    # 第二个参数 state=SOPRunState(...) 可续接已有运行
async for event in engine.reply_stream(UserMsg("user", "给 parser 模块加上缓存")):
    ...    # 透传各步骤 executor/verifier 的全部事件（含 HITL）
```

### 核心概念：handover 隔离

步骤之间**只通过 handover（交接物）传递信息**：executor 以结构化输出（内置 `handover` 字段）
交出"给后续步骤看的东西"——下一步看不到上一步的文件、工具输出或对话，只有这份交接说明。
每步只判 handover 是否兑现了该步 `description` 承诺的目标，不管它是怎么做到的。

### SOPStep — 常规步骤

`SOPStep(subject, description, executor, verifier=None, max_attempts=3)`：

- **executor**（`AgentLike`，即任意满足 `reply_stream(..., structured_schema=...)` 协议的
  Agent / pipeline）：干活的智能体。一次调用即一次尝试：干活 → 产出 handover 结构化输出。
  复用同一个 executor 则各步共享其上下文；每步各给一个则互不可见。
- **verifier**（可选）：裁决者，收到「该步的目标 + 上一步的 handover 提交物」，以结构化输出
  产出裁决 `{passed, message}`。`None` 表示直接通过（适用于"只需要发生"的步骤）。
- **max_attempts**：被拒绝多少次后放弃（由 engine 执行预算控制，默认 3）。拒绝时
  `message`（要求写明具体哪里不对、怎么办）原样回传给 executor 重试。

### SOPEngine — 运行与挂起恢复

`SOPEngine` 形如一个 agent（`reply_stream`），可直接传给 `launch_console` 等接口：

- 遇到 `RequireUserConfirmEvent` / `RequireExternalExecutionEvent` 时**释放事件流并挂起**
  （步骤进入 `AWAITING`，不持有协程）；把确认/执行结果事件再传入 `engine.reply_stream(...)`
  即可从挂起处继续——答案会路由到当时挂起的那个步骤。
- `UserInterruptEvent` 放弃当前尝试（不计入尝试预算），步骤回到 `PENDING` 等待全新开始。
- v2.0.10+ 步骤在运行中把自身标为 FAILED（如自定义步骤判定不可恢复）时，
  恢复运行不再重试该步而是结束整个运行（与 AWAITING 一样直接返回）。
- 每步开始/结束时发 `CustomEvent`：`SOP_STEP_STARTED`（value 含 step / attempt）与
  `SOP_STEP_ENDED`（value 含 step / phase；v2.0.13+ 尝试耗尽的步骤在事件发出**之前**即置
  FAILED——消费者 checkpoint 到的结束事件携带结算后状态）。
- 步骤定义与运行状态可各自演化：`SOPEngine(sop, state)` 续接时若 state 的步数与 sop 不符
  抛 `ValueError`（说明流程定义被改过）。

### 状态模型（可持久化）

- `SOPRunState`：一次运行的全部可存档内容——`id` / `inputs`（首次输入）/ `steps` / `created_at`；
  `phase` 由各步推导（任一 FAILED 即 FAILED；任一 AWAITING 即 AWAITING；全部 COMPLETED
  才算 COMPLETED），且作为 computed field 随 `model_dump()` 一并写出（免重放步骤即可排序）。
  `steps` 按实际子类序列化（`SerializeAsAny`）：自定义 `state_type` 步骤多出的字段完整保留，
  不会被裁回基类形状。
- `SOPStepRunState`：单步记录——`phase` / `given`（本次尝试拿到的输入）/ `submission`
  （handover 提交物，`list[TextBlock|DataBlock]`）/ `verifications`（已落定的裁决列表，
  其长度即已用尝试次数）。
- `SOPPhase`：`PENDING / RUNNING / AWAITING / COMPLETED / FAILED`。
- `VerificationResult`：一条裁决——`passed` / `message`（为何被拒）/ `verifier`（谁裁的）/
  `created_at`。

### 自定义步骤

继承 `SOPStepBase`（`SOPStep` 的父类）自定义任意步骤形态，约定只有两条：**一次
`reply_stream` 调用是一次尝试**；在传入的 `state` 上记录进度（`phase` / `submission` /
`verifications`）。步骤需要记住更多东西时，子类化 `SOPStepRunState` 并在类属性
`state_type` 上声明——额外字段在持久化往返后仍保留（`model_config` 允许 extra 字段）。

> ℹ️ 除本地 `SOPEngine` 外，v2.0.9+ 的服务层还提供了 **SOP 的服务化管理**（`/sops`
> REST API：过程定义存储、按定义启动运行、人工裁决端点、`SubmitHandover`/`SubmitVerdict`
> 提交工具），见 [middleware-workspace.md](middleware-workspace.md) 的「SOP 服务层」章节。
