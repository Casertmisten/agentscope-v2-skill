# 中间件与工作区 — v2

## Middleware 中间件系统

v2 新增中间件系统，允许在不修改 Agent 源码的情况下拦截和修改行为。

### MiddlewareBase

```python
from agentscope.middleware import (
    MiddlewareBase,
    TracingMiddleware,
    TTSMiddleware,
    ReplyBudgetControlMiddleware,
    ModelRouterMiddleware,
    SteeringMiddleware,         # v2.0.12+ 运行中引导（另导出 SteeringQueue / SteeringSource 等）
    Mem0Middleware,
    ReMeMiddleware,
    AgenticMemoryMiddleware,
    RAGMiddleware,
)
```

### 内置中间件

除自定义中间件外，框架提供以下内置中间件：

| 中间件 | 作用 |
|---|---|
| `TracingMiddleware` | OpenTelemetry 追踪，在 reply/model/tool 三层创建 span（见下文） |
| `TTSMiddleware` | 把 reasoning 文本转语音，注入 `DATA_BLOCK_*` 事件（见下文） |
| `ReplyBudgetControlMiddleware` | 按 token 权重限制单次 reply 的消耗（达到预算时给智能体 hint）。v2.0.8+ 计数在 `ReplyStartEvent` 时重置，不依赖 `ReplyEndEvent` 清理——结束事件被外层中间件吞掉也不会 KeyError；v2.0.10+ 预算耗尽时若该 reply 尚欠结构化输出，hint 改为专用提示且 `tool_choice` 只开放结构化输出工具（不再一刀切禁工具导致结构化输出无法完成）；v2.0.12+ 上一 reply 注入的预算收尾 hint 在下一次 `ReplyStartEvent` 时自动从 context 移除（不再泄漏进后续 reply） |
| `ModelRouterMiddleware`（v2.0.8+） | 按用户输入为每条回复选择 chat model 候选（分类器或结构化输出路由，见下文） |
| `SteeringMiddleware`（v2.0.12+） | reply 进行中追加用户输入，在下一个推理边界以 HintBlock 注入、不打断模型/工具调用（见下文） |
| `Mem0Middleware` | 基于 [mem0](https://github.com/mem0ai/mem0) 的长期记忆，跨会话记忆用户偏好 |
| `ReMeMiddleware` | 内嵌 [ReMe](https://github.com/agentscope-ai/ReMe) 应用的长期记忆，自动写回并可工具检索 |
| `AgenticMemoryMiddleware`（v2.0.4+） | 基于文件系统（Markdown）的长期记忆，由 Agent 自主读写记忆文件 |
| `RAGMiddleware` | 检索增强生成中间件，详见 [rag.md](rag.md) |

```python
from agentscope.middleware import (
    ReplyBudgetControlMiddleware,
    TracingMiddleware,
    Mem0Middleware,
    ReMeMiddleware,
    AgenticMemoryMiddleware,
)

# token 预算控制
budget = ReplyBudgetControlMiddleware(
    token_budget=10000,            # 单次 reply 最大 token 消耗
    input_token_weight=1,          # 输入 token 权重
    output_token_weight=1,         # 输出 token 权重
)

# OpenTelemetry tracing
tracing = TracingMiddleware()

# mem0 长期记忆 —— 详见下文「Mem0Middleware」小节
longterm = Mem0Middleware(
    user_id="alice",                       # 必填
    chat_model=my_chat_model,              # 方式1: 内部构建 OSS AsyncMemory
    embedding_model=my_embedding_model,
    mode="both",                           # static_control / agent_control / both
)

# ReMe 长期记忆 —— 详见下文「ReMeMiddleware」小节
reme_memory = ReMeMiddleware(
    workspace_dir=".reme",
    parameters=ReMeMiddleware.Parameters(
        chat_model=my_chat_model,
        embedding_model=my_embedding_model,
        mode="both",
    ),
)

# 文件系统长期记忆 —— 详见下文「AgenticMemoryMiddleware」小节
agentic = AgenticMemoryMiddleware(workdir="./workspace")
```

中间件支持 7 个拦截点，每个都是可选的（只需实现需要的）：

### 拦截点

| 拦截点 | 模式 | 说明 |
|---|---|---|
| `on_reply` | 洋葱模型 | 拦截整个 reply 过程（v2.0.6+ 可吞掉 `ReplyEndEvent` 续跑，见下文） |
| `on_reasoning` | 洋葱模型 | 拦截推理/模型调用阶段 |
| `on_check_permission`（v2.0.5+） | 洋葱模型 | 拦截单次工具调用的权限检查 |
| `on_acting` | 洋葱模型 | 拦截单个工具执行 |
| `on_model_call` | 洋葱模型 | 拦截原始模型 API 调用 |
| `on_compress_context` | 洋葱模型 | 拦截上下文压缩 |
| `on_system_prompt` | 变压器模型 | 转换系统提示字符串 |

### 洋葱模型（Onion Pattern）

before/after 逻辑，通过 `next_handler` 调用下一个中间件或原始方法：

```python
class LoggingMiddleware(MiddlewareBase):
    async def on_reasoning(
        self,
        agent,           # Agent 实例
        input_kwargs,    # 字典，含 tool_choice
        next_handler,    # Callable → AsyncGenerator
    ) -> AsyncGenerator:
        print(f"Before reasoning for {agent.name}")
        async for event in next_handler():
            yield event
        print(f"After reasoning for {agent.name}")
```

### 变压器模型（Transformer Pattern）

顺序管道，每个中间件接收上一个的输出：

```python
class PromptMiddleware(MiddlewareBase):
    async def on_system_prompt(self, agent, current_prompt: str) -> str:
        return current_prompt + "\n\n额外指令：始终用中文回复。"
```

### 各拦截点的 input_kwargs

```python
# on_reply
input_kwargs = {"inputs": msg_or_event}

# on_reasoning
input_kwargs = {"tool_choice": tool_choice}

# on_check_permission（v2.0.5+）
input_kwargs = {"tool_call": ToolCallBlock, "tool": ToolBase, "tool_input": dict}

# on_acting
input_kwargs = {"tool_call": ToolCallBlock(...)}

# on_model_call
input_kwargs = {
    "current_model": ChatModelBase,
    "messages": list[Msg],
    "tools": list[dict],
    "tool_choice": ToolChoice,
}

# on_compress_context
input_kwargs = {"context_config": ContextConfig | None, "instructions": HintBlock | None}
```

### on_reply 吞掉 ReplyEndEvent 续跑回复循环（v2.0.6+）

`on_reply` 中间件**收到 `ReplyEndEvent` 后不 yield（吞掉）**，可强制 Agent 在同一次
reply 内再跑一轮 reasoning-acting；最终的 `Msg` 只在该事件逃出整个中间件链后才产生。
典型用途：自定义「多轮追问 / 输出不合格再答一次」等收尾策略，无需改动 ReAct 循环本身：

```python
from agentscope.event import ReplyEndEvent
from agentscope.middleware import MiddlewareBase

class SwallowOnceMiddleware(MiddlewareBase):
    """吞掉第一个 ReplyEndEvent，迫使 agent 再答一轮。"""

    def __init__(self):
        self.swallowed = False

    async def on_reply(self, agent, input_kwargs, next_handler):
        async for item in next_handler():
            if isinstance(item, ReplyEndEvent) and not self.swallowed:
                self.swallowed = True
                continue    # 不 yield 即吞掉，进入下一轮 reasoning-acting
            yield item
```

约束（违反会抛 `RuntimeError` 或被忽略）：
- **连续吞掉且无进展是忙循环**：两次吞 `ReplyEndEvent` 之间必须发生过 reasoning/acting，
  否则 Agent 抛 `RuntimeError`。吞掉一个 exceed-max-iters 结束前，需先解除下一轮阻塞
  （如调整 `agent.state.cur_iter`、`ReActConfig.max_iters` 或结构化输出状态）。
- **HITL 挂起与中断的结束不可吞**：parked（等待用户确认/外部执行，无 exit_events）与
  `interrupted` 的结束不走续跑协议，吞掉无效。

### on_check_permission — 权限检查洋葱 hook（v2.0.5+）

介于 `on_reasoning` 与 `on_acting` 之间的切入点，包裹**单次工具调用的权限检查**。
`input_kwargs` 含已校验的 `tool_call`（`ToolCallBlock`）、解析后的 `tool`（`ToolBase`）、
schema 校验后的 `tool_input`（dict）。Agent 在调用链前对它们做了 `deepcopy`，中间件改副本
不会污染后续真实调用。返回 `PermissionDecision`（ALLOW/DENY/ASK/PASSTHROUGH）。

```python
from agentscope.middleware import MiddlewareBase
from agentscope.permission import PermissionDecision

class AuditPermissionMiddleware(MiddlewareBase):
    async def on_check_permission(self, agent, input_kwargs, next_handler):
        tool = input_kwargs["tool"]
        # 委派给内置权限引擎拿到默认决策
        decision = await next_handler(**input_kwargs)
        agent.logger.info(f"{tool.name} -> {decision.behavior.value}")
        return decision   # 可在此替换/拦截决策
```

> 若不调 `next_handler`，则跳过该调用的内置权限解析——可用于自定义完全独立的权限策略。
> 已被用户确认放行的调用（`tool_call.state == ALLOWED`）仍走完整中间件链，但内置引擎会短路为 ALLOW。

### TracingMiddleware — OpenTelemetry 追踪

`TracingMiddleware` 在 `on_reply` / `on_model_call` / `on_acting` 三层创建 OpenTelemetry span：
reply span 记录 agent/session/reply、HITL/外部执行等待状态和最终回复；model span 记录模型调用请求与响应；
tool span 记录工具调用与结果。未配置 OpenTelemetry SDK 时会快速透传，开销很低。
写入 span 的工具结果若为 pydantic 模型（含 `Msg`），自 v2.0.11+ 起用 `model_dump()` 序列化为
可读 JSON（此前是 Python `repr` 字符串；序列化失败时回退 repr，tracing 永不因此报错）。

```python
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry import trace
from agentscope.middleware import TracingMiddleware

trace.set_tracer_provider(TracerProvider())

agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    middlewares=[TracingMiddleware()],
)
```

需要导出到 OTLP/Jaeger/控制台时，按标准 OpenTelemetry Python SDK 给 `TracerProvider` 添加 exporter/processor。官方示例 `examples/mlflow`（v2.0.13+）演示用 OTLP/HTTP 把三层 span 导入 MLflow 实验（MLflow 3.6+，`mlflow server` 起本地服务后 `--traces-endpoint` 指向其 `/v1/traces`）。

### TTSMiddleware — 语音合成（v2.0.2+）

> ⚠️ 实验性：依赖的 `tts` 模块属于 Voice Agent 路线（roadmap）的进行中方向，行为可能调整。

内置的 `TTSMiddleware` 把 reasoning 阶段产生的文本块自动转成语音，并以 `DATA_BLOCK_*` 事件注入事件流。它拦截 `on_reply`，因此可以直接用于前端音频播放：

```python
from agentscope.middleware import TTSMiddleware
from agentscope.tts import DashScopeRealtimeTTSModel

tts_model = DashScopeRealtimeTTSModel(credential=credential)

agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    middlewares=[TTSMiddleware(tts_model=tts_model)],
)
```

行为细节：
- **非实时 TTS**（`tts_model.realtime=False`）：在每个 `TextBlockEndEvent` 时把累计文本送入 `synthesize`，整段合成后输出。
- **实时 TTS**（`tts_model.realtime=True`）：每个 `TextBlockDeltaEvent` 通过 `push` 推送，增量音频立即作为 `DataBlockDeltaEvent` 输出（每个 delta 携带增量 base64 PCM，按 `block_id` 串接得到完整音频）。
- 每个 `DataBlockDeltaEvent.data` 是增量 base64 PCM 块；完整音频 = 所有同 `block_id` 的 delta 解码后拼接。
- **容错（v2.0.12+）**：构造签名 `TTSMiddleware(tts_model, *, continue_on_error=False)`。默认 provider
  失败照常抛出；`continue_on_error=True` 时初始化（进入 `async with`）/ 合成 / 清理任一阶段出错，
  本条 reply 余下部分停用语音、文本照常输出，并产出 `CustomEvent(name="tts_error",
  value={"reply_id": ..., "stage": "initialization" | "synthesis" | "cleanup"})`（已打开的音频 DataBlock
  先补发 `DataBlockEndEvent`）。上游模型错误、消费方注入的错误与任务取消始终传播。v2.0.13+ 起
  reply 开始**前**（尚无 reply_id）的 `tts_error` 改带 `message_ids`（本次输入消息的 id 列表）与
  可空的 `reply_id`（续跑输入本就携带目标 reply，新输入不继承上一条的）。服务化
  `ChatService` 固定以 `continue_on_error=True` 挂载；session 的 TTS 配置失效时不挂 TTS，并向 session
  事件流发布 `CustomEvent(name="tts_error", value={"stage": "configuration"})`。

### ModelRouterMiddleware — 按输入路由 chat model（v2.0.8+）

`ModelRouterMiddleware` 在每条 reply 开始时对**最新的用户消息**做一次分类，从候选
chat model 中选一个换给 `agent.model`（reply 结束后恢复原模型）。适合"简单问题走小模型、
难问题走大模型"的成本优化场景：

```python
from agentscope.middleware import ModelRouterMiddleware, ChatModelCandidate

router = ModelRouterMiddleware(
    # 路由模型二选一：ClassifierModelBase（如 JevClassifierModel）或普通 ChatModelBase
    # 传 ChatModelBase 时内部改用 generate_structured_output 做选择
    classifier_model=jev_classifier,
    candidates=[
        ChatModelCandidate(
            name="fast",
            model=fast_model,          # ChatModelBase 实例
            description="简单问答、闲聊、格式转换等低复杂度请求",
        ),
        ChatModelCandidate(
            name="smart",
            model=smart_model,
            description="复杂推理、长文写作、代码调试等高难度请求",
        ),
    ],
    # instructions=...,                 # 可选：路由问题的指令（有默认值）
)

agent = Agent(name="Assistant", system_prompt="...", model=smart_model,
              middlewares=[router])
```

行为细节：
- **每条 reply 只决策一次**，决策结果记入 `state.middle_context`——reply 中途恢复
  （如用户确认工具权限后继续）保持原路由，不会重新分类；全新 reply（无论带不带新输入）
  始终重新路由，不会沿用上一条 reply 的路由结果（v2.0.12+ 修复了无输入调用
  `inputs=None` 误继承上一条路由的问题，此时回到 agent 自己的模型）。
- 候选 `name` 必须唯一（重复构造时抛 `ValueError`）。
- **失败兜底**：路由模型抛错、或选中未知候选名时记 warning 并保持 agent 自己的模型，
  不影响回复进行。
- 传普通 `ChatModelBase` 当路由模型时，中间件构造 `{choice: enum}` 的 JSON schema
  用 `generate_structured_output` 完成选择。

### SteeringMiddleware — 运行中引导（v2.0.12+）

`SteeringMiddleware` 让调用方在 reply **进行中**追加用户输入（"顺便把单测也补上"），
不打断正在进行的模型调用或工具执行：输入在下一个推理边界以 `HintBlock` 注入上下文，
agent 在同一条 reply 内吸收并继续。进程内实现 `SteeringQueue` 与 agent 同事件循环使用：

```python
from agentscope.event import ReplyStartEvent
from agentscope.message import UserMsg
from agentscope.middleware import SteeringMiddleware, SteeringQueue

queue = SteeringQueue()
agent = Agent(name="Assistant", system_prompt="...", model=model,
              middlewares=[SteeringMiddleware(queue)])

receipt = None
async for event in agent.reply_stream(UserMsg("user", "重构 parser 模块")):
    if isinstance(event, ReplyStartEvent):
        # submit 同步、不等待；须在 ReplyStartEvent 之后调用（此时输入窗口已打开）
        receipt = queue.submit(
            UserMsg("user", "顺便把单测也补上"),   # Msg 或非空 list[Msg]
            session_id=agent.state.session_id,
            reply_id=event.reply_id,
        )
print(await receipt.wait())   # "injected" / "unconsumed" / "failed"
```

- **注入时机**：每次 reasoning 前检查一次；模型给出纯文本终稿后（`cur_iter < max_iters`
  时）再查一次——有新输入则压下该终稿、注入后让 agent 正常再迭代一轮（含压缩与预算）；
  工具执行期间到达的输入等到下一次 reasoning 才注入。注入的 `HintBlock` 挂在本 reply 的
  assistant 消息尾部（`source` 默认 `"steering"`，可经 `hint_source=` 改），同时发出
  `HintBlockEvent`。
- **回执**：`SteeringReceipt.wait()` 返回终态——`injected`（已进上下文）/ `unconsumed`
  （reply 结束或挂起 HITL 时仍未消费，退还调用方，**不会**自动开启新一轮）/ `failed`
  （消息含 TextBlock/DataBlock 以外的块等无法注入）；取消 `wait()` 不影响投递。
  ⚠️ 不要在 `async for` 循环体内 `await receipt.wait()`——事件流不被消费 agent 就不会推进。
- `submit` 在 reply 未开窗（未开始/已结束）或传空列表时抛 `ValueError`；`SteeringQueue`
  非持久、非线程安全。自定义来源（如跨进程总线）继承 `SteeringSource`，实现
  `read` / `acknowledge` / `reject`（`start_reply` / `finish_reply` 有默认空实现）；
  v2.0.12+ `acknowledge` 无法确定提交结果（如仅有待处理队列快照）时须抛
  `SteeringAcknowledgementUncertainError`（自 `agentscope.middleware` 导出）——中间件据此
  **保留**已注入的 hints（不回滚）再上抛，待 reply 清理后输入可重投；普通异常则保证未提交、
  hints 回滚。`SteeringInput(id, messages)` 是一条带来源 id 的输入。v2.0.13+ 起
  `SteeringQueue.acknowledge` 先**整批校验**（id 不得重复、且全部仍在 pending）再逐个 settle——
  此前重复 id 会先 settle 第一个、在第二个 pop 处抛错，留下部分已结算的回执。
- 服务化场景由 `ChatService` 自动给每个 agent 挂上总线版 `agentscope.app.middleware.SteeringMiddleware`
  （`hint_source="chat_input_steering"`），前端经 `POST /chat/queue/{item_id}/steer` 把排队中的
  输入改投给运行中的 reply，见下文「服务化聊天输入队列」。

### Mem0Middleware — mem0 长期记忆（v2.0.3+）

> 需额外安装：`pip install agentscope[mem0]`（或 `pip install mem0`）。底层依赖
> [mem0](https://github.com/mem0ai/mem0)，兼容 OSS `mem0.AsyncMemory` 与托管版 `mem0.AsyncMemoryClient`。

`Mem0Middleware` 给 agent 加上**跨会话的长期记忆**。它在每次 reply 前检索相关记忆、reply 后写回新事实，
或/并暴露 `search_memory`/`add_memory` 工具让 agent 自主调用。三条拦截点联动：`on_reply`（自动检索/写回）+
`on_system_prompt`（注入工具说明）+ `list_tools`（暴露记忆工具）。

**三条记忆路径**，由 `mode` 参数控制：

| `mode` | 自动检索+写回 | 暴露记忆工具 | 适用 |
|---|---|---|---|
| `"static_control"` | ✅ 每次 reply 前检索、reply 后写回 | ❌ | agent 不感知 mem0，全自动 |
| `"agent_control"` | ❌ | ✅ `search_memory`/`add_memory` | agent 按需调用，系统提示注入说明 |
| `"both"`（默认） | ✅ | ✅ | 兼具，对齐 v1 的 `long_term_memory_mode` 默认 |

**两种构造方式**（二选一，`client` 优先）：

```python
from agentscope.middleware import Mem0Middleware

# 方式 1：传 AgentScope 模型 —— 中间件内部构建 OSS AsyncMemory，
#         mem0 的抽取 LLM 和 embedding 都走你的 AgentScope 模型
mw = Mem0Middleware(
    user_id="alice",                       # 必填
    chat_model=my_chat_model,
    embedding_model=my_embedding_model,    # dimensions 须匹配 mem0 向量库（默认 Qdrant 1536）
    # mem0_config=MemoryConfig(...),       # 可选：自定义向量库/历史库/reranker
    mode="both",
)

# 方式 2：传预构建的 mem0 client —— 适合托管版 Platform 或多 agent 共享同一 mem0
from mem0 import AsyncMemoryClient
mw = Mem0Middleware(
    user_id="alice",
    client=AsyncMemoryClient(api_key="m0-..."),
    mode="both",
)

# 挂载到 agent（agent_control/both 模式需把工具加进 toolkit）
agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    toolkit=Toolkit(tools=await mw.list_tools()),   # static_control 下返回 []
    middlewares=[mw],
)
```

**参数表**：

| 参数 | 默认 | 说明 |
|---|---|---|
| `user_id` | （必填） | mem0 用户隔离维度 |
| `client` | `None` | 预构建的 `AsyncMemory`/`AsyncMemoryClient`，给定则忽略模型参数 |
| `chat_model` / `embedding_model` | `None` | 内部构建 OSS mem0 用的 AgentScope 模型（embedding 的 `dimensions` 须匹配向量库） |
| `mem0_config` | `None` | `MemoryConfig`，自定义向量库/历史库；与 `client` 互斥 |
| `mode` | `"both"` | 见上表 |
| `agent_id` | `None` | 更细的 mem0 命名空间；`None` 则只按 `user_id` 隔离 |
| `top_k` | `5` | 每次静态检索的记忆数；也是 `search_memory` 工具的默认值 |
| `threshold` | `None` | 最低相似度，`None` 让 mem0 决定 |
| `scope_search_by_agent` | `True` | `True`→检索带 `agent_id` 过滤（记忆按 agent 隔离）；`False`→同用户跨 agent 共享 |
| `await_write` | `True` | `True`→reply 后同步等写回；`False`→fire-and-forget（更快但异常只进日志） |
| `memory_section_header/intro` | 内置文案 | 注入记忆块时用的标题/引导语（`static_control`/`both`） |
| `tool_instructions` | 内置文案 | `agent_control`/`both` 下追加到系统提示的工具说明 |

`static_control`/`both` 模式下，检索到的记忆会以 `AssistantMsg(name="memory")` 形式拼进
`agent.state.context`；新对话在 reply 后写回 mem0。写回行为（v2.0.13+）：被中断的回复
（`finished_reason=INTERRUPTED`）不写回（中断 canned 文本不是对查询的回答）；带
`structured_output` 的回复写回其 JSON 序列化（纯文本回复照旧写 `get_text_content()`）。

### ReMeMiddleware — ReMe 长期记忆（v2.0.4+）

> 需额外安装：`pip install agentscope[reme]`（或 `pip install reme-ai`）。底层依赖
> [ReMe](https://github.com/agentscope-ai/ReMe)，但中间件会在进程内嵌入 ReMe 应用，**不需要单独启动服务**。

`ReMeMiddleware` 通过 `on_reply` 监听完整对话增量，并在每轮 reply 结束后调用 ReMe 的 `auto_memory`
自动写回；agent 不会手动写记忆，也没有 `add_memory` 工具。`mode` 只控制**检索**方式：

| `mode` | 自动检索 | 暴露工具 | 写回 |
|---|---|---|---|
| `"static_control"` | ✅ reply 开始时后台搜索，推理阶段尽力注入 | ❌ | ✅ 每轮自动 |
| `"agent_control"` | ❌ | ✅ `memory_search` | ✅ 每轮自动 |
| `"both"`（默认） | ✅ | ✅ `memory_search` | ✅ 每轮自动 |

```python
from agentscope.middleware import ReMeMiddleware
from agentscope.tool import Toolkit

reme_mw = ReMeMiddleware(
    workspace_dir=".reme",          # ReMe vault / workspace
    parameters=ReMeMiddleware.Parameters(
        chat_model=my_chat_model,       # 可选：注入给 ReMe 的 LLM 组件
        embedding_model=my_embedding_model,  # 可选：启用/注入向量检索
        mode="both",
        top_k=5,
    ),
)

agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    toolkit=Toolkit(tools=await reme_mw.list_tools()),
    middlewares=[reme_mw],
)

# AgentScope 不托管 middleware 生命周期；应用退出时可显式关闭
await reme_mw.close()
```

关键点：
- ReMe 的 `session_id` 从 `agent.state.session_id` 读取，不在 middleware 构造时传入；恢复会话时应恢复
  `AgentState(session_id=...)`。
- `chat_model` / `embedding_model` 固定在 middleware 构造参数中，适合一个 ReMe app 共享给多个 agent。
- 静态检索是后台任务，单次非常短的 reply 可能先结束；这种情况下本轮不注入，写回仍会执行。
- `embedding_model` 为 `None` 时，搜索仅按关键词；`chat_model` 为 `None` 时由 AgentScope 内置的
  最小 ReMe 配置从 ReMe 的 `LLM_*` 环境变量装配 LLM（v2.0.7 起不再接受 `config` 参数，
  内嵌应用一律使用 AgentScope 自有的精简配置；dream 整合只做 daily cards → digest nodes，
  v2.0.12+ 起不再生成兴趣主题/标签索引）。
- `Parameters.top_k` 须 ≥1，违例构造即抛 pydantic `ValidationError`（v2.0.12+）。

### AgenticMemoryMiddleware — 文件系统长期记忆（v2.0.4+）

与 `Mem0Middleware`（依赖外部 mem0）不同，`AgenticMemoryMiddleware` 把长期记忆存为工作目录下的
**Markdown 文件**（含 `MEMORY.md` 索引），由 Agent 自主读写，**零外部依赖**。它给系统提示注入一段
记忆管理指令（指导 Agent 何时、如何保存 user/feedback/project/reference 四类记忆），并在每次 reply
异步检索相关主题文件作为 `HintBlock` 注入。

> 对标 Claude Code 的 Auto Memory 思路：LLM 自行决定何时用 `Write` 工具落盘记忆文件，
> `Read` 读取已有记忆；中间件负责把 `MEMORY.md` 索引和检索结果送入上下文。

```python
from agentscope.middleware import AgenticMemoryMiddleware

mem_mw = AgenticMemoryMiddleware(
    workdir="./demo_workspace",   # 必填：工作目录，记忆文件存在其下的 memory_dir
    memory_dir="Memory",          # 记忆子目录，默认 "Memory"（含 MEMORY.md 索引）
    parameters=None,              # AgenticMemoryMiddleware.Parameters，None 用默认
    backend=None,                 # BackendBase；None 用本地文件系统（LocalBackend）
)

# 必须配合 Read/Write 工具，Agent 才能读写记忆文件
agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    toolkit=Toolkit(tools=[Read(), Write()]),
    middlewares=[mem_mw],
)
```

**记忆类型**（保存在 Markdown frontmatter 的 `type` 字段）：`user`（用户画像）/ `feedback`
（用户反馈与偏好）/ `project`（项目动态）/ `reference`（外部系统指引）。中间件指令会明确告诉
Agent **不该存什么**（代码结构、git 历史、临时任务状态等——这些可从项目本身派生）。

| 参数 | 默认 | 说明 |
|---|---|---|
| `workdir` | （必填） | 工作目录根路径 |
| `memory_dir` | `"Memory"` | 记忆文件子目录（`MEMORY.md` 索引也在其中） |
| `parameters` | `None` | `Parameters` 配置（`memory_max_tokens` / `memory_instructions` / `retrieval_async` / `retrieval_model` / `retrieval_max_tokens_per_md` / `retrieval_max_files` / `retrieval_max_tokens_per_frontmatter` 等；每次最多选 5 个相关文件为内置常量、不可配），`None` 用默认 |
| `backend` | `None` | `BackendBase`；`None` 用 `LocalBackend`，也可传 docker/e2b 后端实现远程记忆存储 |

> v2.0.12+：`retrieval_max_tokens_per_frontmatter`（默认 256）是每个记忆文件参与相关性筛选的
> `type` + `description` **共享** token 预算（先保 type 再保 description）；frontmatter 被字节上限
> 截断时读取窗口延伸到闭合的 `---` 再完整解析（此前长 frontmatter 会丢字段）。
> 四个 `*_tokens`/`*_files` 参数须 ≥0（v2.0.12+，违例构造抛 pydantic `ValidationError`）。

### 中间件提供工具

```python
class MyMiddleware(MiddlewareBase):
    async def list_tools(self) -> list[ToolBase]:
        return [MyCustomTool()]
```

### 使用方式

```python
agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    middlewares=[
        LoggingMiddleware(),
        PromptMiddleware(),
        TracingMiddleware(),
        TTSMiddleware(tts_model=tts_model),     # v2.0.2+
        ReplyBudgetControlMiddleware(token_budget=10000),
        ReMeMiddleware(workspace_dir=".reme"),
    ],
)
```

## Workspace 工作区系统

v2 新增工作区系统，为智能体提供隔离的执行环境。

### WorkspaceBase（抽象基类）

```python
from agentscope.workspace import WorkspaceBase, Offloader
```

工作区提供：
- **工具** — 内置工具（Bash/Read/Write/Edit/Glob/Grep）
- **MCP** — 动态管理 MCP 服务器（v2.0.6+ 起按 agent+session 隔离，见下文「MCP 隔离与生命周期」）
- **Skill** — 动态加载/卸载技能
- **Offload** — 持久化压缩上下文和工具结果

### LocalWorkspace — 本地工作区

```python
from agentscope.workspace import LocalWorkspace

workspace = LocalWorkspace(
    workdir="/path/to/workspace",
    workspace_id=None,                 # 可选，默认自动生成
    default_mcps=[mcp_client],         # 初始 MCP（仅首次生效）
    skill_paths=["/path/to/skills"],   # 初始技能目录（v2.0.5+ 支持 ~/path 展开）
    max_live_stateful_mcps=None,       # 可选，并发 live stateful MCP 上限（v2.0.6+；None 走默认推导，显式 0 亦生效）
    instructions="自定义指令模板",       # 支持 {workdir} 占位符
)
```

> ℹ️ v2.0.5+ 起，`skill_paths`、`LocalSkillLoader(directory=...)`、`workspace.add_skill(path)`
> 中的路径都会先 `expanduser` 再 `abspath`，因此可直接传 `~/my-skills/foo`，
> 不再被误解析为相对当前工作目录的字面量。

目录结构：

```
{workdir}/
├── .mcp          # MCP 配置（v2.0.6+ 起 per agent/session，schema 见下）
├── data/         # 卸载的多模态文件
├── skills/       # .seed 模板 + 每个 agent 一个分区（v2.0.6+，见「Skill 隔离与生命周期」）
└── sessions/     # 会话上下文和工具结果（按 session_id 分目录）
```

### DockerWorkspace — Docker 工作区

```python
from agentscope.workspace import DockerWorkspace

workspace = DockerWorkspace(...)
```

### E2BWorkspace — E2B 云沙箱

```python
from agentscope.workspace import E2BWorkspace

workspace = E2BWorkspace(...)
```

### Backend 抽象（v2.0.3+）

builtin 工具（Bash/Read/Write 等）的执行被抽象到 `BackendBase` 体系，local / docker / e2b / k8s /
opensandbox / daytona / applecontainer / bubblewrap 八种后端各自实现 `exec_shell` / `read_file` /
`write_file` 原语。各 `*Backend` 均已对外导出，供自定义工具/工作区的高级开发者直接构造：

```python
from agentscope.workspace import (
    DockerBackend, E2BBackend, K8sBackend, OpenSandboxBackend, DaytonaBackend,
    AppleContainerBackend, BubblewrapBackend,  # 后两者 v2.0.5+
)
from agentscope.tool import BackendBase, LocalBackend, ExecResult, DirEntry  # DirEntry v2.0.6+
```

> ℹ️ 普通用 `LocalWorkspace` / `DockerWorkspace` / `E2BWorkspace` 的开发者无需手动构造 Backend——workspace 内部会自行创建。
> `K8sBackend` / `OpenSandboxBackend` / `DaytonaBackend` / `AppleContainerBackend` / `BubblewrapBackend`
> 也已对外导出，对应的沙箱 workspace 同理。
> v2.0.12+：`LocalBackend(workdir: str | None = None)`——传入时 `getcwd()` 返回该目录
> （构造时解析为绝对路径），`None` 维持旧行为返回进程 `os.getcwd()`；`LocalWorkspace` 内部
> 即以 `LocalBackend(workdir=self.workdir)` 初始化，使内置 `Glob`/`Grep` 的相对 `path`
> 以 workspace 目录（而非进程 CWD）为基准。

### K8sWorkspace — K8s Pod 工作区（v2.0.4+）

基于 `kubernetes_asyncio` 管理 Pod + PVC 生命周期，适合在自有 K8s 集群中为每个智能体分配
带持久化卷的隔离执行环境。文件 I/O 走 **tar-over-exec**（因 `kubernetes_asyncio` 的 WebSocket
对原始二进制流不可靠）:

```python
from agentscope.workspace import K8sWorkspace

workspace = K8sWorkspace(
    workspace_id=None,                # None 时自动生成;给定则按名字复用已有 Pod(校验身份归属)
    kubeconfig=None,                  # None 用集群内 ServiceAccount;本地开发传 ~/.kube/config 路径
    namespace="agentscope",           # 目标命名空间
    image="python:3.11-slim",         # Pod 镜像
    image_pull_policy="IfNotPresent",
    image_pull_secrets=None,          # 私有仓库的 Secret 名列表
    resources=None,                   # 资源请求/限制,透传给 Pod spec
    node_selector=None, tolerations=None, service_account=None,
    gateway_port=DEFAULT_GATEWAY_PORT,
    extra_pip=None,                   # bootstrap 时额外 pip install 的包
    # PVC 持久化(Pod 重启后 /workspace 仍在)
    storage_class=None,               # None 用集群默认 StorageClass
    storage_size="1Gi",
    delete_pvc_on_close=False,        # True: close 时连 PVC 一起删;False: 只删 Pod,数据保留
    env=None,                         # Pod 环境变量
    instructions=_DEFAULT_INSTRUCTIONS,
    default_mcps=None, skill_paths=None,
)
# 必须先 initialize(或用 async with)
```

关键点:
- Pod/PVC 同名,为 `as-ws-{workspace_id 小写净化}-{sha256 前 16 位}`（v2.0.13+ 加哈希后缀防
  不同 ID 净化后同名冲突），挂载到 `/workspace`,Pod 被删/重建后数据仍在；initialize 时若存在
  旧命名（无哈希）的资源且身份归属匹配则继续沿用，新旧同时存在时报错提示先清理。
- `initialize()` 按名字查找 Pod 并校验其 workspace 身份（annotation/label
  `agentscope.workspace.id` 必须精确匹配,防同名资源被误接管）:Running 则复用,Failed/Unknown 则重建。
- `close()` 删 Pod;`delete_pvc_on_close=True` 才会连 PVC 一起删。
- bootstrap 阶段会在 Pod 内安装 `ripgrep`/`uv`/`curl` 并建 venv,首次启动较慢。

### OpenSandboxWorkspace — OpenSandbox 工作区（v2.0.4+）

基于 [OpenSandbox](https://github.com/herenchn/open-sandbox) SDK,适合用托管沙箱服务
替代自建 Docker/K8s。文件 I/O 走 SDK 原生 `files.read_bytes` / `files.write_files`,
exec 走 `commands.run`:

```python
from agentscope.workspace import OpenSandboxWorkspace

workspace = OpenSandboxWorkspace(
    workspace_id=None,                # None 自动生成;给定则按 sandbox metadata 复用
    image=DEFAULT_IMAGE,
    api_key="",                       # OpenSandbox 服务 API key
    domain="", protocol="http",
    request_timeout_seconds=DEFAULT_REQUEST_TIMEOUT,
    timeout_seconds=DEFAULT_TIMEOUT,
    renew_interval_seconds=None,      # v2.0.13+;None 用租约一半,0 每次访问都续期
    gateway_port=DEFAULT_GATEWAY_PORT,
    env=None, sandbox_metadata=None, resource=None,
    entrypoint=None, network_policy=None, extra_pip=None,
    instructions=_DEFAULT_INSTRUCTIONS,
    default_mcps=None, skill_paths=None,
)
```

关键点:
- 通过 `Sandbox.create/connect/resume` 管理 sandbox;AgentScope 把 workspace_id 存进
  sandbox 的 `agentscope.workspace.id` metadata 键,用于后续查找并重新挂载。
- `close()` 调用 `sandbox.pause()`——**只暂停不销毁**,文件系统保留,下次可 resume,适合
  频繁启停的场景。
- bootstrap 阶段在 sandbox 内安装 `ripgrep`/`uv`/`curl` 并建 venv。
- `timeout_seconds` 是 **sandbox 租约**兼 create/connect/resume 超时（默认 300s）。
  v2.0.13+ 起租约**按访问续期**——长命令与调用间隙不再是静默漏损：到期前自动 renew，
  因此 `timeout_seconds` 要留足单条长命令 + 空闲间隙的余量。`renew_interval_seconds`
  控制续期间隔（须满足 `0 <= x < timeout_seconds`，否则构造抛 `ValueError`）。租约
  已被 provider 回收时后续操作抛 `SandboxLeaseLost`（`RuntimeError` 子类）；服务化
  manager 侧续期返回 404 会逐出缓存句柄并重建 sandbox（**临时文件无法找回**）。

### DaytonaWorkspace — Daytona 沙箱工作区（v2.0.4+）

基于 [Daytona](https://www.daytona.io/) SDK,适合用托管或自托管的 Daytona 沙箱服务。与其他
沙箱 workspace 不同,Daytona 的 `workdir` / `_gateway_home` **不在构造时写死**,而是在
`initialize()` 阶段从 SDK 的 `get_work_dir()` / `get_user_home_dir()` 派生(因为 snapshot 可能
以非 root 用户运行)。文件 I/O 走 `sandbox.fs.upload_file` / `download_file`,exec 走
`sandbox.process.exec`:

```python
from agentscope.workspace import DaytonaWorkspace

workspace = DaytonaWorkspace(
    workspace_id=None,                # None 自动生成;给定则按 label 复用已有沙箱
    api_key="",                       # "" 让 Daytona SDK 从环境读取凭据
    api_url="",                       # 自托管部署 URL;"" 用 SDK 默认
    target="",                        # Daytona 区域/target;"" 用 SDK 默认
    timeout_seconds=DEFAULT_TIMEOUT,  # create/start/recover/stop/等待 pause/应用 auto-stop 超时
    auto_stop_interval=None,          # v2.0.13+;None 保持 provider 策略,0 禁用,正整数设分钟数
    gateway_port=DEFAULT_GATEWAY_PORT,
    env=None,                         # 沙箱环境变量
    sandbox_metadata=None,            # 额外 label,与 workspace-id label 合并
    extra_pip=None,                   # bootstrap 时额外 pip install 的包
    os_user=None,                     # None 让 Daytona/snapshot 决定运行用户
    instructions=_DEFAULT_INSTRUCTIONS,
    default_mcps=None, skill_paths=None,
)
# 必须先 initialize(或用 async with)
```

关键点:
- **唯一运行时派生路径的 workspace**:`workdir`、`_gateway_home`(= `{user_home}/.agentscope`)、
  uv 二进制(`{user_home}/.local/bin/uv`)都在 `_provision_backend` 时从 SDK 读取,而非类常量。
- **沙箱状态机最复杂**:`_ensure_existing_sandbox_ready()` 处理 `started/stopped/paused/
  pausing/stopping/starting/resuming/error(可恢复)` 共 8 种状态,按 label
  `agentscope.workspace.id` 查找并重连。
- v2.0.13+ `auto_stop_interval` 控制 Daytona provider 的闲置自动停止:`None`(默认)保持
  provider 自身策略;`0` 禁用;正整数设分钟数。注意 Daytona 追踪的是 **provider 侧活动**,
  与 workspace 的 `ttl`(追踪访问)是两回事——长任务建议 `auto_stop_interval=0` 显式关闭,
  防止 agent 运行中沙箱被 provider 停掉。校验:非 `None`/非 int(含 bool)抛 `TypeError`,
  负数抛 `ValueError`;重挂载已有沙箱时应用该策略,应用失败则重挂载失败。
- `close()` 调用 `sandbox.stop(force=False)`——**非 pause(E2B/OpenSandbox 用 pause)、非 delete
  (Docker/K8s 删容器/Pod)**,文件系统保留以便下次 label 重连。
- exec 命令被 `shlex.quote` 折叠成单行并追加 `2>&1`(Daytona SDK 无独立 stderr 字段)。
- 依赖 `daytona` 包,延迟导入,未安装不影响其他 workspace。
- 每个 workspace 拥有独立的 `AsyncDaytona` 客户端。

### AppleContainerWorkspace — Apple Container 工作区（v2.0.5+）

基于 macOS 26+（Apple Silicon）的 `container` CLI（Apple Container），提供 Apple 原生的轻量
沙箱。架构上镜像 Docker/E2B，只是把 SDK 换成系统级 `container` 命令。**无 Python 包依赖**，
也**没有对应的 pip extra**——只需系统装好 `container` CLI（macOS 26+ 自带，需先 `container system start`）。

```python
from agentscope.workspace import AppleContainerWorkspace

workspace = AppleContainerWorkspace(
    workspace_id=None,                 # None 自动生成；给定则按容器名 as_ws_<id> 复用
    base_image="python:3.11-slim",     # 默认 python:3.11-slim
    gateway_port=5600,                 # MCP gateway 端口
    cpus=2,                            # CPU 核数
    memory="2G",                       # 内存上限
    env=None,                          # 容器环境变量
    extra_pip=None,                    # bootstrap 时额外 pip install 的包
    instructions=_DEFAULT_INSTRUCTIONS,
    default_mcps=None, skill_paths=None,
)
# 必须先 initialize（或用 async with）
```

关键点：
- `_provision_backend` 执行 `container run -d --name as_ws_<id> --cpus .. --memory .. <image> sleep infinity`，
  并绑定 `AppleContainerBackend(container_id=..., workdir="/workspace")`。
- 文件 I/O 走 `container exec` / `container cp`（临时文件进容器）；MCP gateway 机制与 Docker/E2B 一致。
- `close()` 执行 `container stop` 后 `container rm -f`——**容器文件系统即持久层，停止即丢失**
  （无 host workdir 概念，与 Docker volume / K8s PVC 的持久化语义不同）。

### BubblewrapWorkspace — bubblewrap 沙箱工作区（v2.0.5+）

基于 Linux [bubblewrap](https://github.com/containers/bubblewrap)（`bwrap`）的无 daemon 沙箱，
适合在不依赖 Docker/容器运行时的 Linux 环境里做命名空间隔离。**无 Python 包依赖**，也没有对应
pip extra——只需系统装好 `bwrap` 二进制（多数 Linux 发行版原生可用）。**仅 Linux**：
`_provision_backend` 会校验 `sys.platform.startswith("linux")` 和 `shutil.which("bwrap")`。

```python
from agentscope.workspace import BubblewrapWorkspace

workspace = BubblewrapWorkspace(
    workspace_id=None,                 # None 自动生成
    host_workdir=None,                 # None 创建临时目录并在 close 时删除；给定则用该宿主目录
    host_cache_dir=None,               # None 按 blake2b(host_workdir) 派生私有缓存目录
    gateway_port=None,                 # MCP gateway 端口；None 自动选取
    share_net=True,                    # 必须为 True（MCP gateway 需跨多次 bwrap 调用经 loopback 互通）
    env=None,                          # 沙箱环境变量
    extra_pip=None,                    # bootstrap 时额外 pip install 的包
    instructions=_DEFAULT_INSTRUCTIONS,
    default_mcps=None, skill_paths=None,
)
# 必须先 initialize（或用 async with）
```

关键点：
- `BubblewrapBackend.exec_shell` **每次调用都新起一个 `bwrap` 进程**：`bwrap --die-with-parent
  --new-session --unshare-all --bind <host_workdir> /workspace --bind <tmp> /tmp --share-net ...`，
  只读挂载 `/usr`/`/bin`/`/lib` 等及网络/证书配置文件，`--clearenv` 后注入受控环境。
- `read_file`/`write_file` 用沙箱内 `sh -c` + `realpath` 限制只允许写 `/workspace` 和 `/tmp`，
  并拒绝符号链接逃逸；`_validate_mount_sources` 每次执行前用 `(st_dev, st_ino)` 校验挂载源未被替换。
- bootstrap 阶段在沙箱内装 `uv`、建 venv、下载并校验 `ripgrep` 14.1.0（SHA256）。
- `share_net=False` 会直接抛 `ValueError`。

### WorkspaceManager（服务化）

服务化部署（`create_app`）通过 `WorkspaceManager` 按用户/agent/session 隔离策略派发 workspace
实例,并带 TTL 缓存 + 后台 sweeper 自动清理空闲 workspace。八种实现对应八种后端:

```python
from agentscope.app.workspace_manager import (
    LocalWorkspaceManager, DockerWorkspaceManager, E2BWorkspaceManager,
    K8sWorkspaceManager, OpenSandboxWorkspaceManager, DaytonaWorkspaceManager,  # 后三者 v2.0.4+
    AppleContainerWorkspaceManager, BubblewrapWorkspaceManager,                # 后两者 v2.0.5+
    IsolationPolicy,  # PER_AGENT / PER_USER / PER_SESSION
)

# K8s 集群部署示例
ws_manager = K8sWorkspaceManager(
    isolation=IsolationPolicy.PER_AGENT,
    namespace="agentscope",
    image="python:3.11-slim",
    storage_size="1Gi",
    ttl=3600.0,           # 空闲 workspace 存活时间(秒)
    sweep_interval=300.0, # sweeper 扫描间隔
    delete_pvc_on_close=False,
    default_mcps=None, skill_paths=None,
)
app = create_app(..., workspace_manager=ws_manager)
```

- 所有 manager 共享同一套 API:`get_workspace(user_id, agent_id, session_id, workspace_id=None)` /
  `close(workspace_id)` / `close_all()`,调用方无需关心后端类型。
- `__aenter__` 启动后台 sweeper,`__aexit__` 停止 sweeper 并 `close_all()`。
- `PER_AGENT` 下同一 agent 的多个 session 复用同一 workspace 实例，但 MCP 仍按 session 隔离
  （见「MCP 隔离与生命周期」）；session 删除时由 `SessionService` 调 `purge_session` 清理其状态，
  不影响其他 session。

Daytona 部署示例(托管或自托管,`api_url` 留空用 SDK 默认):

```python
from agentscope.app.workspace_manager import DaytonaWorkspaceManager

ws_manager = DaytonaWorkspaceManager(
    isolation=IsolationPolicy.PER_AGENT,
    api_key="",                        # "" 让 Daytona SDK 从环境读取
    api_url="",                        # 自托管 URL;"" 用 SDK 默认
    target="",
    auto_stop_interval=None,           # v2.0.13+;透传给 workspace,None/0/正整数语义同上
    ttl=3600.0,
    sweep_interval=300.0,
    default_mcps=None, skill_paths=None,
)
app = create_app(..., workspace_manager=ws_manager)
```

### 八种 Workspace 都支持内置工具（v2.0.3+）

`LocalWorkspace` / `DockerWorkspace` / `E2BWorkspace` / `K8sWorkspace` / `OpenSandboxWorkspace` /
`DaytonaWorkspace` / `AppleContainerWorkspace` / `BubblewrapWorkspace` 均实现了 `list_tools()`，
返回六个内置工具（Bash/Read/Write/Edit/Grep/Glob）。区别仅在于**执行后端**：

| Workspace | 内置工具执行位置 |
|---|---|
| `LocalWorkspace` | 本地文件系统（`LocalBackend`）；Windows 上 shell 工具自动用 `PowerShell`（v2.0.5+），非 Windows 用 `Bash` |
| `DockerWorkspace` | 容器内（`DockerBackend`） |
| `E2BWorkspace` | E2B 云沙箱内（`E2BBackend`，路径 `/home/user/workspace`） |
| `K8sWorkspace`（v2.0.4+） | K8s Pod 内（`K8sBackend`，tar-over-exec 文件 I/O） |
| `OpenSandboxWorkspace`（v2.0.4+） | OpenSandbox 内（`OpenSandboxBackend`，SDK 原生 files API） |
| `DaytonaWorkspace`（v2.0.4+） | Daytona 沙箱内（`DaytonaBackend`，`sandbox.fs` + `sandbox.process.exec`） |
| `AppleContainerWorkspace`（v2.0.5+） | Apple Container 内（`AppleContainerBackend`，`container exec`/`container cp`） |
| `BubblewrapWorkspace`（v2.0.5+） | bubblewrap 沙箱内（`BubblewrapBackend`，每次 `bwrap` 新起隔离进程） |

```python
# E2B/Docker workspace 必须先 initialize（或用 async with），才能取内置工具
async with E2BWorkspace(...) as ws:
    tools = await ws.list_tools()   # 6 个工具，全部跑在沙箱内
    # 此时 workspace 内部已创建 E2BBackend
```

> ⚠️ `E2BWorkspace.list_tools()` 在未 initialize 时会抛 `RuntimeError`——这是有意为之，避免
> 内置工具静默回退到 `LocalBackend` 跑在宿主机上。`DockerWorkspace` 同理。

### 生命周期管理

```python
# 方式 1：上下文管理器（推荐）
async with workspace:
    agent = Agent(
        name="Assistant",
        system_prompt="...",
        model=model,
        offloader=workspace,
    )
    # workspace 自动 initialize 和 close

# 方式 2：手动管理
await workspace.initialize()
# ... 使用 workspace ...
await workspace.close()

# 重置为空状态
await workspace.reset()
```

### 动态管理

```python
# 添加/移除 MCP（agent_id/session_id 为仅关键字参数，默认 "" 即旧版遗留 id）
await workspace.add_mcp(new_mcp_client, agent_id=agent_id, session_id=session_id)
await workspace.remove_mcp("weather", agent_id=agent_id, session_id=session_id)

# 添加/移除 Skill（agent_id 仅关键字参数，默认 None → 默认分区，v2.0.6+）
await workspace.add_skill("/path/to/skill/dir", agent_id=agent_id)
await workspace.remove_skill("skill-name", agent_id=agent_id)

# 查询
tools = await workspace.list_tools()     # 内置工具列表
mcps = await workspace.list_mcps(        # 该 agent/session 的 MCP 客户端列表
    agent_id=agent_id, session_id=session_id,
)
skills = await workspace.list_skills(agent_id=agent_id)   # 该 agent 的 Skill 列表
instructions = await workspace.get_instructions()  # 系统提示片段
```

### MCP 隔离与生命周期（v2.0.6+）

同一 workspace 可被多个 agent/session 共享（尤其 `PER_AGENT` 隔离下，同一 agent 的多个 session
共用一个 workspace 实例），但 **MCP 的声明和 live 实例按 `(agent_id, session_id)` 隔离**，
互不串扰：

- **延迟实例化 + 私有实例**：MCP 只在某 session 第一次调用 `list_mcps` 时才连接，
  每个 session 拿到独立实例——有状态 MCP（浏览器 cookie、登录态）不会跨 agent/session 泄漏。
  实例被 LRU 淘汰后，下次 `list_mcps` 会按声明顺序重建。
- **声明继承**：未自行增删过 MCP 的 session 会从 `default_mcps` 拷贝一份副本；
  显式清空的 session 记为 `[]`（这是有意义的状态，会持久化进 `.mcp`）。
- **`agent_id` / `session_id` 仅关键字参数**：因两者都是普通字符串，强制关键字传参以防
  位置参数误命中另一个 session。`None` 等价于遗留的空串 `""`。

`.mcp` 文件 schema 升到 **v2**：

```jsonc
{
  "version": 2,
  "mcps": {
    "<agent_id>": { "<session_id>": [ /* MCPClient 配置 */ ] }
  }
}
```

- v1 文件（裸 JSON 数组）启动时自动迁移到 `("", "")` 遗留 id 下，下次写入即升级为 v2。
- 文件损坏或不可读时回退到 `default_mcps`，不阻断启动。

**LRU 容量管理**：`max_live_stateful_mcps`（构造参数，默认 `max(40, 2 * <stateful defaults>)`；
仅 `None` 走默认推导，显式传 `0` 亦按原样生效——禁用全部 live stateful MCP，v2.0.12+）
限制并发存活的 **stateful** MCP 实例总数（stateless 不占名额，无连接可回收）。超出时按
`_mcp_last_used` 时间戳 LRU 淘汰**其他** agent/session 的实例；发起方自身的集合永不被淘汰，
因此总能拿到完整默认集。

**`purge_session`**（基类方法）：删除 session 时由 `SessionService.delete_session` 调用，
关闭该 session 的 MCP 实例、清除其 `.mcp` 声明、删除其 `sessions/{session_id}/` offload 目录：

```python
await workspace.purge_session(agent_id=agent_id, session_id=session_id)
```

- best-effort——任何失败只记日志、不抛异常，因此 workspace 后端不可达也不会回滚已提交的删除。
- 逐个移除 MCP 不等价：清空的 session 会持久化为 `[]`，会永远留在 `.mcp` 里。

**运行时 headers（v2.0.8+）**：容器/云沙箱 workspace（Docker/E2B/sandbox 等，MCP 经网关代理）
中的 live MCP 客户端同样支持 `set_runtime_headers()`（需先 `connect()`，否则 `RuntimeError`）；
`connect()` 注册时会随请求一并携带运行时 headers，因此断线重连后仍然生效。v2.0.13+ 每次成功
更新都会失效代理缓存的工具目录（**含与现值等价的更新**——新列出的代理无法得知 gateway 上哪些
运行时覆盖已激活，与直连 MCPClient「实际变化才失效」不同）；发现期间 headers 再变则重试一次，
仍被失效抛 `RuntimeError`。

> 服务化路由的 MCP 端点（`/workspace/mcp/...`）已自动带 `agent_id`/`session_id`；
> `add_mcp` 重名时返回 **HTTP 409 Conflict**。

**stdio MCP 命令允许列表（v2.0.13+）**：stdio MCP 会让服务端把 `command` 作为本地进程拉起，
网络可达的部署上不限量的注册等于以服务 OS 用户远程执行代码。`create_app` 的
`allowed_stdio_commands` 参数（`list[str] | None`）就是这条面的闸门：

- `None`（默认）：不限制，保持旧行为。
- 非空列表：条目**精确匹配**（含路径，不做 basename/路径归一化），按你会输入的样子列
  `"npx"`、`"uvx"`。`POST /workspace/mcp` 直接注册被拒命令返回 **403**；
  `POST /workspace/mcp/from-library`（含 hub card 安装的）把被拒条目报在响应 `failed` 里，
  其余条目继续处理。
- `[]`：经这两条路由的新增 stdio MCP 全部拒绝。
- 已在 workspace 里的条目与 `default_mcps` 种子是运维定义的，不在检查范围内。

### Skill 隔离与生命周期（v2.0.6+）

Skill 可被 agent 原地编辑（改进自己的技能），因此与 MCP 一样需要隔离——**每个 agent 拥有独立的
skill 分区** `skills/<agent_id>/`，一个 agent 对技能的增删改不会落到另一个 agent 身上：

```
skills/
├── .seed/          # 模板：skill_paths 初始写入处，每个 agent 首次出现时从此复制出自己的分区
├── <agent_id_1>/   # agent_1 的技能分区（含 .index 哈希索引）
├── <agent_id_2>/   # agent_2 的技能分区
└── default/        # 无 agent（纯 SDK 调用）时使用的默认分区
```

- **惰性装备（equip）**：agent 第一次调用 `list_skills`/`add_skill` 时才把自己的分区从 `skills/.seed`
  复制出来。分区一旦存在即为"已装备"标记——agent 之后删掉的 seed 技能不会再次出现（与 MCP 的
  `default_mcps` 同一套规则）。
- **`agent_id` 仅关键字参数**：`list_skills` / `add_skill` / `add_skill_archive` / `remove_skill` 均接受
  `agent_id`，`None` 映射到 `default` 分区（SDK 无 agent 直接驱动 workspace 的场景）。
- **`skill_paths` 是种子而非安装目标**：构造参数 `skill_paths` 只在首次 `initialize` 时打进 `.seed` 模板，
  随后每个 agent 各自从 `.seed` 装备——沙箱只需上传一次而非每个 agent 一次。
- **索引文件**：`LocalWorkspace` 在每个分区下用 `.index`（旧版 `.skills`）做哈希索引，按分区 mtime
  检测人工增删并自动对账。
- **布局迁移**：升级时若存在旧版扁平 `skills/` 布局，`initialize` 会自动把这些技能搬进 `.seed`
  模板（幂等，已迁移的目录只含分区、无操作）。

**`purge_agent`**（基类方法）：删除 agent 时由 `SessionService.delete_agent` 调用，best-effort 删除该
agent 的整个 skill 分区（MCP 声明按 session 维度，由 `purge_session` 随各 session 删除清理）：

```python
await workspace.purge_agent(agent_id=agent_id)
```

> 服务化路由的 Skill 端点（`/workspace/skills/...`）已自动带 `agent_id`。

> v2.0.12+：`add_skill`（本地路径）与 `add_skill_archive`（归档流，即 `POST /workspace/skill/upload`
> 底层）统一在落盘前校验 SKILL.md——YAML front matter 须可解析且 `name` / `description` 均非空，
> 否则抛 `ValueError("Invalid skill at ...: missing or malformed SKILL.md (requires 'name' and
> 'description' fields).")`，失败不留残余；workspace 扫描/安装/更新路径也都以 `utf-8-sig` 读
> SKILL.md（带 BOM 的文件此前在这些路径会被判为缺字段而静默跳过）。同期删除了按**服务器本地路径**
> 安装 skill 的 `POST /workspace/skill`（早已 deprecated，多主机部署下无意义）——改用
> `POST /workspace/skill/upload` 或 `POST /workspace/skill/from-library`；SDK 的
> `workspace.add_skill(path)` 不受影响。

### 与 Agent 集成

```python
# 作为 offloader 使用（启用上下文卸载）
agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    toolkit=Toolkit(),
    offloader=workspace,
)
```

当配置了 offloader 时：
- 压缩的上下文会持久化到 `sessions/{session_id}/context.jsonl`
- 超长工具结果会持久化到 `sessions/{session_id}/tool_result-{id}.txt`
- Agent 的 system_prompt 会自动附加 workspace 指令

## App 服务化

v2 提供 FastAPI 工厂函数，用于将 Agent 托管为 REST + SSE 服务。

### create_app

```python
from agentscope.app import create_app, SubAgentTemplate
from agentscope.app.rag import CollectionPerKbManager, LocalBlobStore, S3BlobStore
from agentscope.app.storage import RedisStorage, AsyncSQLAlchemyStorage
from agentscope.app.message_bus import RedisMessageBus
from agentscope.app.workspace_manager import LocalWorkspaceManager

app = create_app(
    storage=RedisStorage(),               # 存储后端（必填）；也可用 AsyncSQLAlchemyStorage（v2.0.5+）
    message_bus=RedisMessageBus(),         # 消息总线（必填）
    workspace_manager=LocalWorkspaceManager(basedir="./workspaces"),  # 工作区管理器（必填）
    knowledge_base_manager=None,           # 可选：启用知识库服务层
    knowledge_parsers=None,                # 可选：Parser 列表或 media_type -> Parser dict（默认 [TextParser()]）
    knowledge_chunkers=None,               # 可选：Chunker 类列表（默认 [ApproxTokenChunker]；v2.0.8+，注意传类不传实例）
    blob_store=None,                       # 可选：默认 LocalBlobStore("./blobs")
    enable_index_worker=True,              # True=API 进程内嵌索引 worker
    extra_credentials=[MyCredential],      # 自定义 Credential 类
    extra_middlewares=[MyFastAPIMiddleware()],   # FastAPI 中间件（如 CORS、限流）
    extra_agent_middlewares=my_middleware_factory,  # agent 中间件工厂
    extra_agent_tools=my_tool_factory,     # agent 工具工厂
    tool_offload_timeout_secs=10.0,        # 慢工具转后台执行前的等待上限（秒，v2.0.12+）；None 关闭工具卸载
    custom_subagent_templates=[...],       # 子智能体模板（v2.0.2+）
    custom_agent_cls=MyAgent,              # 自定义 Agent 子类（v2.0.2+）
    resource_access_policy=None,           # 跨用户资源共享策略（v2.0.4+）
    mcp_hubs=None,                         # MCP hub 列表（v2.0.5+）
    skill_hubs=None,                       # Skill hub 列表（v2.0.5+）
    channels=None,                         # Channel 适配器类列表（v2.0.6+，如 [DingTalkChannel, FeishuChannel, DiscordChannel]）
    enable_channel_worker=True,            # 本进程是否持有 channel 长连接（v2.0.7+，多副本部署设 False）
    enable_scheduler=True,                 # 是否启用定时任务调度（v2.0.8+）
    download_secret=None,                  # 下载令牌签名密钥（v2.0.8+，缺省自动生成）
    realtime_ice_servers=None,             # 浏览器 WebRTC ICE servers（v2.0.10+，供 GET /realtime/config）
    allowed_stdio_commands=None,           # stdio MCP 命令允许列表（v2.0.13+，见 MCP 隔离一节）
)

# 独立运行
import uvicorn
uvicorn.run(app, host="0.0.0.0", port=8000)

# 挂载到已有 FastAPI
root.mount("/agentscope", app)
```

> ⚠️ 当前签名中 `storage` / `message_bus` / `workspace_manager` / `knowledge_base_manager` /
> `knowledge_parsers` / `knowledge_chunkers` / `blob_store` / `enable_index_worker` / `mcp_hubs` /
> `skill_hubs` 位于 `*` 之前（可按位置传参）；`enable_channel_worker` / `enable_scheduler` /
> `extra_*` / `tool_offload_timeout_secs` / `custom_*` / `channels` / `resource_access_policy` / `download_secret` /
> `realtime_ice_servers` / `allowed_stdio_commands` / `title` / `version` 均为**仅关键字参数**。推荐全部用关键字传参。
> 旧参数名 `knowledge_chunker`（传实例）已 deprecated，传入仅取其类并告警，请改用 `knowledge_chunkers`。
>
> 注意区分两类 middleware 参数：
> - `extra_middlewares` —— 加到 **FastAPI 应用**层（ASGI 中间件，处理 CORS/鉴权/限流等 HTTP 层逻辑）。
> - `extra_agent_middlewares` —— 加到**每个 Agent 实例**的 `MiddlewareBase` 中间件工厂（拦截 reply/reasoning 等）。
>
> `extra_agent_middlewares` 是一个异步工厂，每个 chat turn 装配 agent 时调用一次，可返回
> user/session 专属中间件（鉴权、审计、租户隔离等）。签名有两种，服务端用 `inspect.signature` 探测
> 后按兼容形式调用——**旧的三参数工厂继续可用**（v2.0.6+ 新增第四个参数）：
> ```python
> # 旧形式（仍兼容）：(user_id, agent_id, session_id) -> Awaitable[list[MiddlewareBase]]
> # 新形式（v2.0.6+）：(user_id, agent_id, session_id, workspace) -> Awaitable[list[MiddlewareBase]]
> async def longterm_memory_factory(user_id, agent_id, session_id, workspace):
>     # workspace 是该 session 解析出的 WorkspaceBase，暴露 workdir / get_backend()，
>     # 便于挂文件系统级中间件（如 AgenticMemoryMiddleware）。
>     from agentscope.middleware import AgenticMemoryMiddleware
>     return [AgenticMemoryMiddleware(workdir=workspace.workdir, backend=workspace.get_backend())]
> ```
> 默认 PER_AGENT workspace 隔离下，同一 agent 跨 session 复用同一 workspace，故这样挂的长期记忆会跨 session 保留。
>
> 另有 AG-UI 协议适配层：服务会把内部 `AgentEvent` 转换成 [AG-UI](https://docs.google.com/document/d/1F8gZV5mcrzBB_Lu6p1Tq7v5K0eJ7r5K2/) 兼容的 SSE 事件流，方便接入标准 AG-UI 客户端。

### 服务化 RAG 参数

`knowledge_base_manager` 不为 `None` 时，知识库路由、文档上传、后台索引和 session 级 RAG 注入会启用。
服务层常用导入集中在 `agentscope.app.rag`：

```python
from agentscope.app.rag import (
    CollectionPerKbManager,
    LocalBlobStore,
    S3BlobStore,
    run_worker,
)
from agentscope.rag import QdrantStore, TextParser, PDFParser, ApproxTokenChunker

vector_store = QdrantStore(url="http://localhost:6333")
kb_manager = CollectionPerKbManager(storage=storage, vector_store=vector_store)

app = create_app(
    storage=storage,
    message_bus=RedisMessageBus(),
    workspace_manager=LocalWorkspaceManager(basedir="./workspaces"),
    knowledge_base_manager=kb_manager,
    knowledge_parsers=[TextParser(), PDFParser()],
    knowledge_chunkers=[ApproxTokenChunker],  # 传 Chunker 类列表（非实例），默认 [ApproxTokenChunker]
    blob_store=LocalBlobStore(root_dir="./blobs"),
    enable_index_worker=True,      # 单进程/开发：API lifespan 内启动 IndexWorker + sweeper
)
```

BlobStore 负责保存上传文档原始字节，直到索引 worker 读取并入库：
- `LocalBlobStore(root_dir="./blobs")`：本地开发/单节点，URI 形如 `local://...`。
- `S3BlobStore(bucket=..., endpoint_url=...)`：S3 兼容对象存储，支持 AWS S3、MinIO、R2、OSS 等，URI 形如 `s3://bucket/key`。

`enable_index_worker=False` 用于 API 与索引 worker 分离的部署。独立 worker 从 `agentscope.app.rag`
导入 `run_worker`，复用同一组 storage/message_bus/knowledge_base_manager/blob_store/parser/chunker 配置。

索引 worker 按 embedding 模型能力过滤内容（v2.0.13+）：模型不支持多模态（`supports_multimodal=False`）
时丢弃 DataBlock chunks 仅索引文本 chunks（重新编号；纯图无文本的文档报错"需要多模态 embedding
模型"）；任何类型的文档切分后无任何 chunks 都按索引失败报错（PDF 的报错信息额外提示扫描件应先
OCR 再上传——其余类型报"无可索引内容"）。

### 消息总线（MessageBus）

`create_app` 的 `message_bus` 参数决定跨 session/进程的消息传输后端（事件扇出、唤醒空闲消费者、分布式锁等）。提供两种实现：

```python
from agentscope.app.message_bus import MessageBus, RedisMessageBus, InMemoryMessageBus

# 生产 / 多进程部署：Redis
bus = RedisMessageBus(...)

# 单节点 / 本地开发：纯内存（无 Redis 依赖，仅单进程内有效）
bus = InMemoryMessageBus()
```

- `RedisMessageBus` —— 生产环境、多 worker 部署必选。外部传入的 `connection_pool` 返回
  bytes 或 str 均可（v2.0.13+，按 client encoder 解码）。
- `InMemoryMessageBus`（v2.0.3+）—— 单进程部署的轻量选项，无需 Redis，适合本地开发与测试。**不支持多进程**；`try_lock` 自 v2.0.8+ 起按 `ttl_secs` 过期租约（与 Redis `SET NX EX` 同语义，持锁者崩溃不再永久阻塞 key）。
- `MessageBus` —— 上述两者的抽象基类，可自行子类化实现自定义后端。v2.0.12+ 新增的
  `queue_read(key, max_count=100)` / `queue_replace(key, payloads)`（可编辑聊天队列所需）是
  **带默认实现的普通方法**（默认抛 `NotImplementedError("This bus does not support editable queues.")`），
  不是抽象方法——已有自定义 bus 不会被破坏，但要支持服务化聊天输入队列需自行覆盖；
  内置两种 bus 均已实现。同期新增的 `acquire_lock_bounded(key, *, ttl_secs=600, timeout_secs=2.0)`
  （限时取锁，超时抛 `TimeoutError`）与 `registry_get_many` 也带默认实现。
  v2.0.12dev 主干再补两个低层方法：`registry_del_if(namespace, field, *, expected)`（原子
  compare-and-delete，默认实现返回 `False` 的 no-op）与 `registry_set_if` 的 `expected`
  支持 `None`（仅当字段不存在时创建）——**覆写过 `registry_set_if` 的自定义 bus 必须处理
  `None`**；二者为后台任务记录所需。
  队列 `queue_push` 的 `ttl_secs` 语义为**整 key 滑动 TTL**（每次 push 刷新整个队列的过期，
  内存与 Redis 实现已一致；`None` 保留已有过期设置、`<=0` 立即删除整个队列）。

> ℹ️ MessageBus 属于服务化层基础设施，普通 agent 开发者无需直接使用——由 `create_app` 启动的 FastAPI 服务在内部持有并调用。

### 存储后端（Storage）

`create_app` 的 `storage` 参数决定服务化的持久化后端（credentials / agents / sessions / 会话消息 /
schedules / teams / knowledge bases / knowledge documents / MCP·Skill 用户库 / channels /
SOPs / SOP runs / voice profiles（v2.0.12+）共 13 类记录）。两种实现：

```python
from agentscope.app.storage import RedisStorage, AsyncSQLAlchemyStorage

# Redis（默认，生产多进程部署常用）
storage = RedisStorage(...)

# SQLAlchemy（v2.0.5+）—— 支持 SQLite / PostgreSQL / MySQL 等 SQLAlchemy async 方言
storage = AsyncSQLAlchemyStorage(
    url="sqlite+aiosqlite:///./agentscope.db",   # 或 postgresql+asyncpg://... / mysql+aiomysql://...
    create_tables=True,   # True: __aenter__ 时 CREATE TABLE（开发/首次启动）
    auto_migrate=False,   # True: 走 Alembic upgrade head（生产迁移）
    engine=None,          # 可传入预构建的 AsyncEngine
    engine_kwargs=None,   # 透传给 create_async_engine
)
```

- `AsyncSQLAlchemyStorage` 依赖 `storage-sql` extra（`sqlalchemy[asyncio]>=2.0` + `alembic>=1.13`），
  具体 async 驱动（`aiosqlite`/`asyncpg`/`aiomysql` 等）**不在 extra 内**，由用户自装。
- 通过 `app.storage.__init__` 惰性导入（`__getattr__`），未装 sql extra 不会触发 SQLAlchemy 导入。
- 表定义刻意只用跨方言子集（plain `JSON`、无 generated column、upsert 按方言分发），兼容主流数据库。
- 频道记录同样落库（v2.0.7+，`channels` 表 + Alembic 迁移 `0003`）：bot 唯一性用
  `platform_bot_id` 列上的 UNIQUE 约束保证，与 Redis 后端能力对齐。
- SOP 过程与运行记录落库（v2.0.9+，`sops` / `sop_runs` 表 + Alembic 迁移 `0004`）。
- 音色档案落库（v2.0.12+，`voice_profiles` 表 + Alembic 迁移 `0005_voice_profiles`；upsert 不允许跨用户覆写）；
  同期修复数据库 URL 含 `%`（如百分号编码的密码）时 Alembic 迁移报 ConfigParser 错误。
- 附带 Alembic 迁移脚手架（`app/storage/_sql/_alembic/`），`auto_migrate=True` 时自动 `alembic upgrade head`。

> ℹ️ `StorageBase` 是两者的抽象基类，可自行子类化。普通 agent 开发者无需直接操作 storage——
> 由 `create_app` 启动的 FastAPI 服务在内部持有。
>
> ⚠️ v2.0.12+ `StorageBase` 新增 4 个**抽象方法**：`upsert_voice_profile(user_id, record) -> str` /
> `get_voice_profile(user_id, profile_id)` / `list_voice_profiles(user_id)` /
> `delete_voice_profile(user_id, profile_id) -> bool`——自定义 Storage 子类不实现会在实例化时报
> `TypeError`（内置 Redis / SQL 后端均已实现）。

### 内置路由

- `agent_router` — 智能体管理
- `chat_router` — 对话（REST + SSE；v2.0.12+ 含可编辑聊天输入队列 `/chat/queue*`，见下文）
- `background_task_router` — 后台任务只读查询（`/background-tasks`，v2.0.12+，见下文）
- `credential_router` — 凭据管理
- `model_router` — 模型配置
- `embedding_model_router` — 列出某 credential 类型下可用 embedding 模型（`GET /embedding-model/`，v2.0.5+）
- `tts_model_router` — TTS 模型配置（v2.0.2+）
- `voice_profile_router` — 音色档案与语音复刻（`/voice-profile`，v2.0.12+，见下文）
- `asr_router` — 语音转写模型发现与浏览器语音输入（`/asr-model/`、`/asr/*`，v2.0.12+，见下文）
- `schedule_router` — 定时任务
- `session_router` — 会话管理
- `workspace_router` — 工作区操作（含产物文件读取，v2.0.6+）
- `hub_router` — Hub 浏览与安装（v2.0.5+）
- `mcp_router` — 用户 MCP 库（v2.0.5+）
- `skill_router` — 用户 Skill 库（v2.0.5+）
- `channel_router` — IM 频道管理（`/channels`，v2.0.6+）
- `sop_router` — SOP 标准作业程序管理与运行（`/sops`，v2.0.9+）
- `realtime_router` — 实时语音模型发现与浏览器 WebRTC 协商（`/realtime`，v2.0.10+）
- `health_router` — `/health` 健康检查（v2.0.6+）

### 服务化聊天输入队列与 steering（v2.0.12+）

`POST /chat/` 对普通用户输入（`Msg | list[Msg]`）不再立即启动，而是进入**每 session 一条的
服务端 FIFO 队列**，session 空闲时由唤醒调度按序出队执行：响应 `ChatTriggerResponse.status`
由恒为 `"started"` 改为 `"started" | "queued"`——普通输入返回 `"queued"` + 新字段
`queue_item_id`；HITL 恢复事件（确认/外部执行结果）与 `None` 续跑仍直接 `"started"`。
上限：每 session 100 条待处理、每用户合计 500 条（超出 429；队列忙 503）。出队前可编辑：

| 端点 | 用途 |
|---|---|
| `GET /chat/queue?agent_id=&session_id=` | 列出待处理项 → `ChatQueueResponse{items: [ChatQueueItem]}` |
| `PATCH /chat/queue/{item_id}` | body `{agent_id, session_id, input}` 替换该项输入（已开始的项 409） |
| `DELETE /chat/queue/{item_id}?agent_id=&session_id=` | 删除待处理项 |
| `PATCH /chat/queue/order` | body `{agent_id, session_id, item_ids}` 重排（`item_ids` 须是当前全部待处理 id 的精确排列，拒绝过期快照） |
| `POST /chat/queue/{item_id}/steer` | body `{agent_id, session_id, reply_id}` 把该项改投给**正在运行**的 reply（steering，见上文 SteeringMiddleware；reply 已过期或项已开始 409） |

- `ChatQueueItem` 字段：`id` / `created_at` / `input` / `state`（`"queued" | "steering" | "failed"`）/
  `error`（steering 失败原因）；steering 中的项若 reply 结束仍未注入，回退为 `queued` 等正常出队。
- 事件流新增 `CustomEvent` 通知：`chat_input_started`（排队项开始执行）/ `chat_input_failed` /
  `chat_input_cancelled` / `chat_queue_changed`（队列快照变化）/ `chat_input_injected` /
  `chat_input_steer_failed`（steering 结果）。
- 自定义 `MessageBus` 须覆盖 `queue_read` / `queue_replace` 才支持该队列（见上文「消息总线」）。

### 客户端外部工具与交互式提问（v2.0.12+）

`POST /chat/` 请求体新增两个**客户端能力声明**字段，随本次 run 生效（不持久化到
session，排队 / 调度重试路径均保留）：

- `client_builtin_tools: list["AskUser"]`（≤1 个）——声明客户端支持内置外部工具
  `AskUser`，服务端为本 run 自动注入 `AskUser()`（见
  [tools.md](tools.md)「AskUser」节）；无人值守调用方不传即可。
- `client_external_tools: list[ClientExternalToolDefinition]`（≤16 个）——声明
  客户端可**代替服务端执行**的自定义工具，agent 发出 external tool call 后由
  客户端执行、以 `ExternalExecutionResultEvent` 回传结果。每个定义：

  - `name`：必须以 `client__` 前缀开头（`^client__[a-zA-Z0-9_-]+$`，1–64 字符），
    请求内唯一；与服务端任一工具同名直接报错（fail closed，客户端按名字分发
    待执行调用，无法安全猜测哪个实现胜出）；
  - `description`：面向模型的工具描述（1–2000 字符）；
  - `read_only`（默认 `False`）：`True` → 权限检查恒 `ALLOW`（纯读客户端状态），
    `False` → 恒 `ASK`（可能改动客户端状态）；
  - `input_schema`：仅支持 JSON Schema Draft 2020-12、仅本地 `#` 引用（拒绝远程
    `$ref` 与其他方言）、序列化后 ≤64KB，且必须是带 `properties` 的 object 类型。

> ℹ️ 声明随排队输入存储时宽松解析：排队能力里不合法的定义只记日志并忽略，
> 不会丢弃整条排队输入。恢复 `ExternalExecutionResultEvent` 时即使本次未声明
> `AskUser` 也会校验其 `metadata`（禁用工具只约束未来调用，不改变已等待结果的契约）。

### 后台任务查询 /background-tasks（v2.0.12+）

工具执行超过 `tool_offload_timeout_secs` 被卸载到后台后（占位结果 + 完成后 HintBlock 推送
回 session），可用两个**只读**端点跟踪任务（`X-User-ID` 鉴权同其他端点）：

| 端点 | 用途 |
|---|---|
| `GET /background-tasks?session_id=` | 列当前用户全部后台任务（`session_id` 可选过滤）→ `{tasks: [BackgroundTaskInfo], total}` |
| `GET /background-tasks/{task_id}` | 查单个任务；不存在或属于其他用户统一 404 |

`BackgroundTaskInfo` 字段：`task_id` / `session_id` / `agent_id` / `tool_name` /
`summary`（工具调用摘要 ≤128 字符，形如 `Bash(command=ls -la, ...)`，**未脱敏**，可能含
敏感参数，勿展示给终端用户）/ `status`（`"running" | "completed" | "failed" | "cancelled"`；
工具 `state=ERROR` → `failed`、`INTERRUPTED` → `cancelled`）/ `started_at` /
`execution_started_at`（实际执行开始时刻，早于卸载；旧版本产生的记录为 `null`）/
`completed_at` / `error_summary`（仅 failed，≤512 字符）。

保留策略：每用户最多保留 50 条终态记录（按完成时间淘汰最旧），终态记录 TTL 24h；
运行中记录带 120s 租约（worker 崩溃后约 2 分钟自动过期）——多副本部署下任意实例都能
回答查询。内置 Web UI 提供 background 面板轮询该端点（v2.0.12+）。

**卸载占位符的结构化 metadata**：工具被卸载时返回的占位 `ToolChunk`/`ToolResponse`
（`state=SUCCESS`，`<system-reminder>` 文本）附带约定键，下游无需解析文本即可程序化识别：

```python
resp.metadata == {
    "background_task_id": "...",   # 与占位文本、REST 查询同一 id
    "tool_name": "Bash",
    "tool_state": "running",       # 占位符固定为 running
    "offloaded_at": 1762680000.0,  # time.time() 时间戳
}
```

### /health 健康检查端点（v2.0.6+）

`GET /health` 报告服务存活性和**按组件的就绪状态**，不做任何 I/O——只检查 `app.state` 上挂载的对象，
所以探测它不会触碰 Redis、数据库或 workspace 后端：

```json
{
  "status": "ok",            // 或 "not_ready"
  "version": "2.0.6",
  "components": {
    "storage": "ok",
    "message_bus": "ok",
    "workspace_manager": "ok",
    "background_task_manager": "ok",
    "chat_run_registry": "ok",
    "scheduler_manager": "ok",
    "resource_access_service": "ok",
    "chat_service": "ok",
    "session_service": "ok",
    "mcp_hubs": "ok",        // 未配置则为 "disabled"
    "skill_hubs": "ok",      // 未配置则为 "disabled"
    "knowledge_base": "disabled"  // 未启用 KB 时为 disabled；启用但 worker 缺失为 not_ready
  }
}
```

- 组件状态取值：`ok` / `not_ready`（应存在但缺失）/ `disabled`（可选组件未配置）。
- 任一组件 `not_ready` 时整体 `status="not_ready"` 并返回 **HTTP 503**。
- **核心用途**：捕获 sub-app 误挂（`root.mount("/agentscope", app)`）。Starlette 不运行被挂载子 app 的
  lifespan，导致所有 lifespan 组件缺失、业务端点全部失效；此端点会把这种静默误配置变成一个明确的 503 信号。
- 需要 `X-User-ID` 鉴权（与其它业务端点一致）。

### 服务化实时语音 /realtime（v2.0.10+ 主干）

浏览器对持久化 session 发起语音对话的完整链路（模型侧概念见
[realtime.md](realtime.md)）：

1. **配置模型**：`PATCH /sessions/{id}` 设置 `realtime_model_config`
   （`type` = realtime 适配器类型、`credential_id` 引用已存凭证、`model`、`parameters`
   如 voice / turn_detection）。候选可先经 `GET /realtime/models?provider=...`
   （即 `credential.list_realtime_models()`）与 `GET /realtime/config`（部署提供的
   ICE servers）查询。ICE servers 经 `create_app(realtime_ice_servers=[{urls, username,
   credential}, ...])` 或环境变量 `AGENTSCOPE_REALTIME_ICE_SERVERS`（JSON 数组）配置
   （v2.0.10+）；未配置时返回空列表，浏览器走默认 STUN。
2. **WebRTC 协商**：浏览器 `RTCPeerConnection` 生成 offer 后
   `POST /realtime/sessions/{session_id}/offer`（body `{agent_id, sdp}`），服务端返回
   answer SDP。`RealtimeService` 按该 session 的工具配置组装 `RealtimeAgent`
   （workspace、团队角色、channel 工具等同文本对话），音频经
   `WebRTCAudioTransport`（aiortc）双向转发；浏览器侧通过名为 `control` 的
   datachannel 发 `ControlFrame`（文本轮 / HITL 确认 / 中断）。
3. **会话互斥**：语音运行同样占用 session 锁（与文本 chat run 互斥，409）；
   同一 session 发起新 offer 会自动关闭上一个连接。
4. 未配置 `realtime_model_config` 或配置了 `turn_detection="none"`（浏览器语音
   模式不支持）返回 409；aiortc 缺失返回 503（随 `agentscope[service]` extra 安装）。

服务化运行期其他 v2.0.10 修复：删除定时任务后经 `scheduler_manager.notify_changed`
通知持有定时器的节点（消息总线尽力通知，丢失由周期 reconcile 兜底）；
定时任务默认开始时间锚定为带时区的绝对时刻；被拒 chat run 的协程不再悬挂；
Redis 订阅清理不受任务取消影响；Docker workspace 初始化失败清理半成品；
OpenSandbox 未设置的 exit code 按失败处理；workspace skill 删除幂等。

### 服务化语音输入 /asr（v2.0.12+）

浏览器语音输入（转写成文字后再作为普通消息发送），模型侧见 [models.md](models.md) 的 ASR 小节：

| 端点 | 用途 |
|---|---|
| `GET /asr-model/?provider=<credential 类型>` | 列出该 provider 的批式与实时 ASR 模型卡 → `{models, total}`（未注册 provider 404） |
| `POST /asr/transcriptions` | multipart：`file` / `credential_id` / `model` / `parameters`（JSON 字符串，默认 `"{}"`），仅批式模型 → `{text}`；文件 > 25 MiB 返回 413，空文件或参数非法 400 |
| `POST /asr/realtime/token` | body `{credential_id, model}` → `{token, expires_at}`：以 `download_secret` HMAC 签名、绑定用户与 credential+model 作用域、有效 60s |
| `WS /asr/realtime?token=...` | 首帧 `{"type": "start", credential_id, model, parameters, sample_rate}`，随后二进制 PCM16 帧，最后 `{"type": "stop"}`；服务端回 `ready` / `transcript{text, is_last}` / `error{detail}` JSON 帧（鉴权失败关闭码 1008、其他错误 1011、正常 1000） |

- Session 新增 `asr_model_config: ASRModelConfig(type, credential_id, model, parameters)`
  （`SessionConfig` / 创建 / 更新请求均有；PATCH 不传保留、传 null 清空），供前端选择语音输入
  模型——服务端只校验 credential 可见性。`ASRModelConfig` 自 `agentscope.app.storage` 导出。

### pipeline 语音模式（v2.0.13+）

浏览器端 ASR → chat → TTS 三段管线的语音会话（与 `/realtime` 的专用 realtime 模型相对，
这里复用普通 chat 模型 + 独立 ASR/TTS 配置）。服务层核心变化：

- Session 新增 `pipeline_voice_config: PipelineVoiceConfig`（创建 / PATCH 均支持，PATCH 语义
  同其他配置：不传保留、传 null 清空、省略的模型保持原值）：`asr_model_config` /
  `chat_model_config` / `tts_model_config` 三段各自独立，均 `None` 时该段跟随普通聊天
  设置（如 session 的 chat model / TTS 配置）。`PipelineVoiceConfig` 自
  `agentscope.app.storage` 导出。
- `POST /chat/` 请求体新增 `mode`（`"chat"`（默认）| `"pipeline_voice"`）与
  `submission_id`（经 submissions 端点预留的提交身份）、`client_request_id`（相关 ID，
  排队项开始执行时回显）：`submission_id` 只允许配合 `pipeline_voice`，且该模式要求
  新输入消息（不能是 HITL 恢复/`None` 续跑）。
- 提交租约与回执（保证语音输入的幂等与可查询）：

| 端点 | 用途 |
|---|---|
| `POST /chat/submissions?agent_id=&session_id=` | 发送语音输入前预留一个 **600s 过期**的提交身份（队列满 429 / 忙 503） |
| `POST /chat/submissions/{submission_id}/cancel` | 取消该提交 |
| `GET /sessions/{session_id}/inputs/{message_id}/result?agent_id=` | 按**持久化执行回执**解析已提交输入的结果 → `{state: "reply" | "finished" | "unknown", reply_id}`（可选 `submission_id`；404 = 会话不存在）。回执保留 1h，查询不依赖可能被裁剪的事件回放日志 |

- 语音 TTS 由服务层按首轮流水的配置快照绑定到该 reply（`ChatTTSMiddleware`，
  首轮失败/未配置则该轮静音、后续轮回落普通聊天语音设置）；TTS 初始化失败的
  `tts_error` 事件在 reply 开始前带 `message_ids`（见上文 TTSMiddleware）。

### 音色档案与语音复刻 /voice-profile（v2.0.12+）

把复刻出的音色保存为用户私有的**音色档案**，session 的 TTS 配置引用档案即可使用（SDK 侧
语音复刻见 [models.md](models.md)）：

| 端点 | 用途 |
|---|---|
| `GET /voice-profile/available-engines` | 列出当前用户**自有** credential 可用的引擎（`cosyvoice` / `dashscope_tts` / `openai_tts` / `gemini_tts` / `minimax_tts`，末者 v2.0.13+）及模型卡、是否支持复刻 |
| `GET /voice-profile/` · `GET /voice-profile/{id}` | 列表 `{profiles, total}` / 单个（不存在 404） |
| `POST /voice-profile/` · `PATCH /{id}` · `DELETE /{id}` | body `{data: VoiceProfileData}` 创建（201 `{profile_id}`，同名 409）/ 更新 / 删除（204） |
| `POST /voice-profile/openai-consent` | 上传 OpenAI 说话人授权录音（`audio_base64`、`language` 等）→ `{consent_id}` |
| `POST /voice-profile/clone` | body `{engine, credential_id, model, audio_base64 \| audio_url, ...}` 调 provider 复刻 → `{voice_id, credential_id}`（**不自动建档**） |

- 只接受用户自有 credential（共享的 403）；音频解码后 ≤ 10 MiB（`minimax_tts` 引擎放宽到
  20 MiB，v2.0.13+；否则 413）；模型卡
  `voice_cloning=false` 或 `gemini_tts` 引擎复刻返回 400；SDK `ValueError` → 400、`VoiceCloningError` → 502。
- `VoiceProfileData(name, engine, model, credential_id, voice, metadata)` / `VoiceProfileRecord`
  自 `agentscope.app.storage` 导出；保存时 engine / credential_id / model / voice 必须非空。
- Session `TTSModelConfig` 新增 `voice_profile_id`：创建/PATCH session 时做完整校验——credential
  类型须与 `type` 一致、参数通过对应 TTS 类 `Parameters` 校验；只能用复刻音色的模型（如
  `cosyvoice-v3.5-*`）必须绑定档案；绑定档案时 credential / type / model / voice 须与档案一致。
  运行时每轮按最新档案覆盖这些字段（OpenAI 非预置音色自动包成 `{"id": voice}`）。

### 定时任务 schedule_router（`/schedule`）

`POST /schedule/` 的 `CreateScheduleRequest` 主要字段：`name` / `description` / `cron_expression` /
`timezone`（默认 `"UTC"`）/ `agent_id` / `chat_model_config` / `enabled` / `stateful` / `permission_mode`
（默认 `DONT_ASK`；v2.0.13+ 起非法值直接报错并列出合法值——agent 侧 `ScheduleCreate` 工具同此，
此前 REST 层 422 但工具侧静默回退 `DONT_ASK`，定时任务会跑在所有审批都成拒绝的最严格模式
而调用方不知情），以及 v2.0.12+ 起真正生效的 `started_at` / `ended_at`：

- `started_at` / `ended_at`：`AwareDatetime | None`，**必须带 UTC 偏移**（如 `"2026-11-01T20:26:00+08:00"`，
  naive 时间或非法格式 422），均为闭区间端点；`started_at` 省略取创建时刻，`ended_at` 省略表示不结束；
  `ended_at <= started_at` 返回 422。此前请求模型没有这两个字段、传入被静默忽略。
  `PATCH /schedule/{id}` 仍不支持修改起止时间。
- cron 的日（day-of-month）与周（day-of-week）**两字段都受限**（都不含 `*`）时按标准 cron 取**并集**
  （v2.0.12+）：`0 9 1 * 1` = 每月 1 号 09:00 **或**每周一 09:00（重合只触发一次）；任一字段含 `*`
  （包括 `*/2`）仍取交集。此前一律取交集。REST 与 agent 工具创建的定时任务都受影响。

服务化运行期其他 v2.0.12 修复：定时任务 reconcile 串行化（并发时旧快照不再复活已删除/禁用的任务）；
删除 session / SOP run 前先校验归属（不再先取消他人的 run）；知识库删除失败时保留源 blob、文档
注册被取消时清理已上传的 blob；`POST /agents` / `PATCH /agents/{id}` 写入时校验 context 比例
（`reserve_ratio < trigger_ratio`，启用运行时注入时 `context_buffer_ratio < trigger_ratio`），违规
422——存量非法记录仍可读取修复。

### workspace 产物文件读取与状态端点（v2.0.6+）

服务化后，前端可读取某 session 对应 workspace 内的产物文件（图表、报告等），并查询 session
当前聚焦的目录及其 git 状态。背后的解析、下载令牌签发、skill 上传、git 汇总统一收敛到
`WorkspaceService`（`app.state.workspace_service`，lifespan 内装配）：

```python
# 1. 列目录（返回 DirectoryListing，含解析后的绝对路径）
# GET /workspace/directories?agent_id=...&session_id=...&path=./
# -> {path: "/abs/resolved", entries: [{name, is_dir, size_bytes, updated_at}, ...]}
# path 可绝对可相对（相对于 workspace 根），不限定在根目录内（沙箱后端的可达 FS 就是沙箱）。
# 回传解析后的绝对 path，是因为相对调用者无法自行算出根（LocalBackend 是宿主目录，容器后端是沙箱内固定路径）。

# 2. session 工作目录状态（v2.0.6+）
# GET /workspace/status?agent_id=...&session_id=...
# -> WorkspaceStatus{workdir, cwd, git: GitStatus | None}
# cwd 取自 session 自身的 cwd（见 SessionConfig.cwd），而非查询参数——它是 session 的锚点。
# git 是尽力而为：非仓库/git 缺失/命令超时/后端不可达都收敛为 git=null，其余字段照常返回。

# 3. 申请一次性下载 token（浏览器原生下载无法带自定义 header，故用 URL 里的能力令牌）
# POST /workspace/files/download-token
#      {agent_id, session_id, path}  ->  {token, expires_at}
# token 默认 60s 有效，HMAC 签名绑定 (expires_at, user_id, agent_id, session_id, path)
# ——scope 为 workspace/{agent_id}/{session_id}/{path}（v2.0.13+ 起绑定 agent+session，
# 此前只绑 path：一个 session 的 token 可被重放到同一用户的另一 session）。

# 4. 下载文件
# GET /workspace/files?token=...   （带 token 时无需 X-User-ID header）
# 或 GET /workspace/files  + X-User-ID header（直接鉴权）
```

- v2.0.13+ 起只有白名单媒体类型（text/plain、text/markdown、application/pdf、五种光栅图格式
  ——png/jpeg/gif/webp/bmp，外加 application/json）会以 inline 方式供浏览器预览；其余
  （尤其可执行脚本的 text/html、image/svg+xml）一律强制 `Content-Disposition: attachment`
  下载并附 `X-Content-Type-Options: nosniff`，防止构造的上传文件在应用 origin 内跑脚本。

- `DirectoryListing`（v2.0.6+，`path` + `entries`）取代原先裸 `DirectoryEntry` 列表，`entries` 中的
  `DirectoryEntry`（`name` / `is_dir` / `size_bytes` / `updated_at`）由 workspace 后端的
  `BackendBase.scandir` 产生，目录恒返回 `size_bytes=null`。
- `GitStatus` 汇总分支 / HEAD SHA / ahead-behind / 增删行 / staged/unstaged/untracked/conflicted 文件数。
  通过 `git --no-optional-locks status --porcelain=v2 -z` + `git diff --shortstat HEAD` 收集，
  `--no-optional-locks` 避免与 agent 自身 Bash 抢 `.git/index.lock`；命令设 5s 超时。
- download-token 是**能力令牌而非身份**：只授权"该用户读取该路径一小段时间"，便于浏览器 `<a download>`
  或导航式下载把凭证放在 URL 里。换用 OAuth/JWT 时只改令牌签发来源，校验逻辑不变。

### workspace 文件编辑端点（v2.0.13+）

前端聊天界面里浏览/预览/编辑 workspace 文件（编辑器面板），三个端点均在
`WorkspaceService` 上实现（读取与保存时会**重新校验**编辑资格，`edit-access` 只是提前探测）：

| 端点 | 用途 |
|---|---|
| `GET /workspace/files/edit-access?agent_id=&session_id=&path=` | 探测该路径是否可编辑 → `FileEditAccess` |
| `GET /workspace/files/text?agent_id=&session_id=&path=` | 读文本快照 → `TextFileSnapshot`（`path` 解析后路径 + `text` 内容 + `revision`＝内容 sha256） |
| `PUT /workspace/files/text?agent_id=&session_id=&path=` | body `TextFileSaveRequest`（`text` 新内容 + 基于的 `revision` + `expected_path` 快照返回的路径）保存 |

- **编辑范围** = workspace 根 ∪ 持久化的 session cwd（选择 cwd 即授予该目录内编辑权；解析时
  排除文件系统根目录与后端用户 home——这不是宿主隔离，选定具体目录仍会扩大编辑面）。
  范围外的文件仍可经只读端点（`GET /workspace/files`）读取，但不能开编辑器。
- 保存是**乐观并发控制**：携带读取时的 `revision`（内容 sha256），服务端版本已前进则拒绝——
  但无法排除 Agent 或外部进程的写入，检查是尽力而为。单文件 ≤ 2 MiB；CRLF/CR/LF
  **混合**行尾直接 422 拒绝（不静默归一化），统一行尾原样落盘。
- `X-User-ID` 仍是临时身份机制而非认证，该 API 依旧要求可信部署。
- 容器后端的就地覆写（k8s / OpenSandbox 归档型）经共享的 `workspace/_overwrite.py`：
  先从 stdin 读完整草稿再打开目标文件（长度不符抛 `EOFError` 不触碰文件）；远端写入可能
  已完成但未获确认时抛 `WriteUnconfirmedError` → HTTP 502 `save_unconfirmed`（提示重新
  加载确认文件状态，勿盲目重试）。

## Channel — 接入 IM 平台（v2.0.6+）

Channel（频道）把 AgentScope agent 接入即时通讯平台（钉钉 / 飞书 / Discord），让 IM 群/私聊里的消息
直接驱动 agent 会话。这是**纯服务化层**功能——只在 `create_app` 启动的 FastAPI 服务里生效，
SDK 层的 `Agent` / `reply_stream` 本身不变。

### 启用

通过 `create_app` 的 `channels` 参数传入适配器**类**（不是实例）。传入至少一个类即开启整个
channel 子系统（路由、生命周期调度、回复转发）；为 `None`（默认）则该功能完全关闭：

```python
from agentscope.app import create_app
from agentscope.app.channel import DingTalkChannel, DiscordChannel, FeishuChannel

app = create_app(
    storage=storage,
    message_bus=message_bus,
    workspace_manager=ws_manager,
    channels=[DingTalkChannel, DiscordChannel, FeishuChannel],   # v2.0.6+
)
```

内置三个适配器：

| 类 | `channel_type` | 认证字段 | 连接方式 |
|---|---|---|---|
| `DingTalkChannel` | `"dingtalk"` | `client_id` + `client_secret` | dingtalk-stream WebSocket 长连接（独立线程，v2.0.7+） |
| `FeishuChannel` | `"feishu"` | `app_id` + `app_secret` | lark-oapi WebSocket 长连接（独立线程 + 自有 loop） |
| `DiscordChannel` | `"discord"` | `bot_token` + `application_id` | discord.py gateway WebSocket（跑在 app loop） |

> 钉钉适配器通过 `agentscope[channel]` 安装（含 `dingtalk-stream`）；其 `Config` 支持
> `only_at_reply` / `show_tool_process` / `show_thinking` / `max_media_bytes`，以及两个
> 可选卡片模板 id：`approval_card_template_id`（工具审批卡片，配置后 send 类工具才可用）、
> `streaming_card_template_id`（AI 卡片流式回复，留空则用普通 Markdown）。

### 数据模型

频道实例本身是持久化记录 `ChannelRecord`，由 REST CRUD 管理；运行中的适配器实例是它的投影。
核心字段：

```python
from agentscope.app.storage import (
    ChannelRecord, ChannelBinding, RoutingConfig,
    SessionSettings, SessionScope,
)

# 一条路由规则：匹配某事件 → 决定由哪个 agent 处理 + 如何分组会话
ChannelBinding(
    match_key="chat_id",        # 匹配 event.chat_id；也可是 "user_id" 或 event.metadata 里的 key
    match_value="oc_xxx",       # 精确匹配；"*" 表示 catch-all（必须且只能在最后一条）
    agent_id="agent-uuid",      # 命中后由哪个 agent 处理
    session_scope=SessionScope.PER_CHAT,   # 会话分组粒度
)

# 路由配置：有序规则列表，首条命中生效；末条必须是 catch-all（v2.0.13+ bindings 必填——
# 缺失/为空直接校验失败，频道记录不能存成不可路由状态）
RoutingConfig(bindings=[..., ChannelBinding(match_value="*", agent_id="默认agent")])

# 派生会话设置
SessionSettings(
    chat_model_config={...},              # 必填，频道创建的会话无全局默认模型
    fallback_chat_model_config=None,      # 可选 fallback 模型
    permission_mode="default",            # 默认 default——工具审批走交互卡片而非自动拒绝
)
```

- `SessionScope.PER_CHAT`：每个群一个会话（私聊天然 per-user）。
- `SessionScope.PER_CHAT_USER`：群内每个成员隔离成独立会话。
- `(agent_id, session_id)` **由纯函数从事件确定性派生**（`uuid5` of `channel:agent:scope_key`），
  无持久化的 channel→session 映射表——所以多节点零协调得到同一结果，会话创建幂等。

### 架构：入站数据面 vs 出站转发

Channel 子系统分两层，避免双向耦合：

```
IM 平台 ──消息──▶ Channel(适配器) ──emit──▶ ChannelGateway ──▶ 派生 (agent,session) ──▶ run
                  (维持长连接、归一化事件)     (薄编排：路由/会话/媒体聚合)                 │
                  ◀──send_response─── ChannelLifecycleDispatcher ◀──订阅 run 事件流─────┘
                                       (出站转发：把回复折叠后送回平台)
```

- **`ChannelGateway`**（入站）：`process(event)` 是唯一入口。消息 → 路由到 `(agent_id, session_id)`
  并入队为一个 run（空闲时是新的 user turn；运行中则注入为 `HintBlock` inbox 提示）。卡片点击 →
  校验审批令牌后从 session state 读权威的待审批工具调用并 resume run。**不收集也不发送回复**。
- **`ChannelLifecycleDispatcher`**（出站 + 生命周期）：每节点一个，把本节点的活跃适配器集合
  与 storage 对账（lifecycle 通知 + 定期 sweep 自愈）。它还订阅每个频道相关 run 的事件流，
  无缝地（先订阅、再回放日志、按 `entry_id` 去重）喂给本地 channel 的 `send_response`——
  channel 负责折叠渲染（流式卡片/确认卡片），dispatcher 只喂数据。
- **`ChannelService`**：无状态 CRUD（校验、写记录、发 lifecycle 通知），不持有任何运行实例。

> 这种拆分让**定时/后台 run** 的输出也能送达频道——不只是入站消息触发的回复。

### 权限审批走交互卡片

频道会话默认 `permission_mode="default"`。当一个工具调用需要用户确认（`RequireUserConfirmEvent`）时：

1. 出站转发层先在服务端持久化审批记录 `ChannelApprovalRecord`（钉住 channel / chat / agent /
   session / reply / tool_call / **发起者 requester** 七元组，v2.0.13+），channel 再在平台上渲染
   一张**确认卡片**（飞书 interactive card / Discord button）——卡片只携带一个**不透明审批令牌**
   `approval_id`，不含可伪造的路由信息（此前卡片直接钉住 `(agent_id, session_id, tool_call_id)`）。
2. 用户点击 → channel 发出 `ChannelConfirmationResultEvent`（v2.0.13+ 仅带 `approval_id` 等
   查找键），经同一 gateway 入口；路由与授权数据一律以服务端记录为准，不信任回传 payload。
3. gateway 校验记录归属（channel/chat）与**点击者身份**——须为记录的 requester，否则
   UNAUTHORIZED 且 pending 保留待原发起者操作；另以一次性 claim 锁防双击重复入队。通过后
   （ACCEPTED）从 session state 读**权威的**待审批工具调用 resume 那个 run；缺失/过期/已被
   认领的点击为 STALE。处理结果以 `ChannelDecisionStatus`（AUTHORIZED / ACCEPTED /
   UNAUTHORIZED / STALE / ERROR）返回——`ChannelBase.start()` 的 emit 回调 v2.0.13+ 返回
   该状态，另有只读探测事件 `ChannelAuthConfirmationResultEvent`（校验但不认领、不 resume）。

### channel 暴露给 agent 的工具

每个 channel 可通过 `list_tools(workspace)` 暴露平台工具给 agent（例如「给当前对话以外的某个
群/用户发消息」）。飞书与钉钉各内置 5 个工具，组成发现 → 发送的闭环：

| 工具 | 作用 |
|---|---|
| `ListChats` / `ListChatMembers`（飞书）、`ListConversations` / `ListUsers`（钉钉） | 发现：返回目标 id |
| `SendMessage` / `SendFile` / `SendImage` | 发送：消费 discovery 给出的 id 定向送达 |

> ℹ️ 这些工具由频道实例按需注入到该会话的 workspace，普通 SDK agent 开发者无需手动注册。

### 钉钉知识库 wiki 工具（v2.0.8+ 主干）

平台带 wiki（知识库）的 channel 还可以让 agent **以消息发送者本人的身份**浏览和读取平台
知识库。`ChannelBase` 定义了三个 wiki 抽象方法与统一数据模型，channel 在
`ChannelCapability` 上声明 `wiki=True` 即自动获得对应的内置只读工具（当前仅钉钉实现）：

| 工具 | 作用 |
|---|---|
| `ListWikiSpaces` | 列出当前发送者可读的知识库空间（返回 `root_node_id` 供下一步浏览） |
| `ListWikiNodes` | 浏览某个空间的节点树（文件夹 / 文档，`has_children` / `is_document` 区分） |
| `ReadWikiDocument` | 读取一篇文档，**按 block 分段读取**（`next_start_index` 续读，长文档多次调用而非一次撑爆上下文） |

- 数据模型：`WikiSpace` / `WikiNode` / `WikiPage`（分页，`next_token`）/ `WikiDocument`
  （`content` 为 `TextBlock | DataBlock`，直达 agent 无需转换）。
- 身份绑定：会话记录 `ChannelOrigin.channel_user_id`（发起会话的平台用户），工具用它
  调用 channel 的 wiki 方法——**访问权限按发送者评估，模型无法提供或伪造身份**；
  工具为只读查询，权限检查恒 ALLOW。
- 分页统一：`limit`（1–50）+ `next_token`，非空 token 传入下一次调用翻页。

### 自定义平台

继承 `ChannelBase` 即可接入新平台——子类在**类自身**上声明平台元数据，service 据此自动渲染
前端表单、做 bot 唯一性校验、按记录构造实例：

```python
from agentscope.app.channel import ChannelBase, ChannelCapability

class MyChannel(ChannelBase):
    channel_type = "myplatform"          # 唯一类型 id
    display_name = "My Platform"
    platform_bot_id_field = "bot_id"     # 用于拒绝同一 bot 绑两个频道

    class Credentials(BaseModel):        # 凭据字段；password 格式会脱敏
        bot_id: str
        token: str = Field(json_schema_extra={"format": "password"})

    class Config(BaseModel):             # 非密的行为开关
        only_at_reply: bool = True

    capabilities = ChannelCapability(text=True, markdown=False, interactive=True)

    def __init__(self, channel_id, credentials, config): ...
    async def start_listening(self, emit): ...   # 维持长连接，归一化事件后 await self._emit(event)
    async def send_response(self, event, events): ...  # 消费 run 事件流并送达平台
```

### REST API

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/channels/types` | 列出已注册的平台类型 + JSON Schema（前端渲染表单用） |
| GET | `/channels/` | 列出当前用户的频道（凭据脱敏） |
| POST | `/channels/` | 创建频道（拒绝同一 bot 重复绑定，返回 409） |
| GET/PATCH/DELETE | `/channels/{id}` | 详情 / 更新路由·会话·配置（凭据与类型不可变）/ 删除 |
| POST | `/channels/{id}/enable` · `/disable` | 启停 |
| GET | `/channels/{id}/status` | 实时连接状态（`stopped/connecting/connected/retrying/failed`） |
| GET | `/channels/{id}/sessions` | 该频道派生的会话 |
| GET | `/channels/{id}/chat_ids` | 路由配置可用的群（平台列表 ∪ 被动见过 inbound 的） |

> ⚠️ Channel 功能属于服务化部署层，依赖 MessageBus + `RedisStorage` 或
> `AsyncSQLAlchemyStorage`（SQL 后端自 v2.0.7+ 起支持频道记录持久化；storage 与 bus 独立注入，
> 多节点部署的标准形态是 **SQL storage + Redis bus**）。
> 普通单 agent SDK 开发无需关心。多节点部署时，平台对一个 bot 只给一条事件连接——
> 多副本直连会浪费连接甚至重复消费消息。默认 `enable_channel_worker=True` 适合桌面/单进程
> 部署；跑多副本 API 时设 `False`，把长连接交给专用 channel worker 进程持有（v2.0.7+），
> channel REST API 与 webhook 投递在任一节点都可用，变的只是连接归属。



Hub 让 agent service 从外部注册中心**浏览 → 安装到个人库（library）→ 拉入 workspace**，
无需手写 `MCPClient` 配置或手动复制 skill 文件。内置两个 hub：

| Hub | 注册内容 | 默认地址 | 认证 |
|---|---|---|---|
| `GitHubMCPHub` | MCP server（GitHub 官方 MCP Registry） | `https://api.mcp.github.com` | 免认证，token 仅提升限流 |
| `ClawSkillHub` | Skill（[ClawHub](https://clawhub.ai) 公共 registry） | `https://clawhub.ai` | 免认证，token 仅提升限流 |

Hub 通过 `create_app` 注入（不在配置文件中）：

```python
import os
from agentscope.app import create_app
from agentscope.app.hub import GitHubMCPHub, ClawSkillHub

app = create_app(
    storage=...,
    message_bus=...,
    workspace_manager=...,
    mcp_hubs=[GitHubMCPHub()],                              # 默认连 GitHub MCP Registry
    skill_hubs=[ClawSkillHub(api_token=os.getenv("CLAWHUB_API_TOKEN"))],
)
```

- `hub_id` 必须匹配 `[a-zA-Z0-9_-]+`（用作 URL path segment），同种 hub id 重复会抛 `ValueError`。
- hub 的 HTTP client 在进程生命周期内只建一次（lifespan `__aenter__`），跨请求复用。

### Card 概念

Hub 上的一个条目叫 **card（卡片）**，是元数据模板，不是可直接使用的客户端：

- `MCPCard` 的 `config_template` 带 `${...}` 占位符（API key 等），由用户在安装时填值，
  占位符定义在 `inputs_schema`（JSON Schema，密钥字段标 `writeOnly:true` + `format:password`）。
  从 GitHub MCP Registry 安装 remote server 时，URL 与 header 中的 `{VAR}` 占位符都会重写为
  `${VAR}` 并声明进 inputs（v2.0.12+，此前 URL 占位符原样入库永远填不上值）。
- `SkillCard` 无配置项——安装 skill 只是把文件复制进 workspace，没有输入表单。
- card 有两个**故意分离**的标识：`id`（hub 本地寻址，可任意不透明字符串）与
  `name`（安装后的客户端/skill 名，必须匹配 `[a-zA-Z0-9_-]+`，会组成工具名 `mcp__{name}__{tool}`）。
- card 在不同 hub 间不合并，全局由 `(hub_id, card_id)` 二元组标识。

### 直接用 Hub 客户端（Python 异步 API）

```python
from agentscope.app.hub import GitHubMCPHub, ClawSkillHub, MCPCard, SkillCard

mcp_hub = GitHubMCPHub()
page = await mcp_hub.list_mcps(user_id="u1", q="github", limit=20)  # MCPHubPage
card = await mcp_hub.get_mcp(user_id="u1", card_id="github-mcp")    # MCPCard

skill_hub = ClawSkillHub()
page = await skill_hub.list_skills(user_id="u1", q="browser")        # SkillHubPage
card = await skill_hub.get_skill(user_id="u1", card_id="runware/music")  # SkillCard
archive = await skill_hub.download(user_id="u1", card_id="runware/music")  # SkillArchive
```

抽象方法（所有 hub 子类须实现）：
- `MCPHubBase.list_mcps(user_id, q=None, cursor=None, limit=20) -> MCPHubPage`
- `MCPHubBase.get_mcp(user_id, card_id) -> MCPCard`
- `SkillHubBase.list_skills(user_id, q=None, cursor=None, limit=20) -> SkillHubPage`
- `SkillHubBase.get_skill(user_id, card_id) -> SkillCard`
- `SkillHubBase.download(user_id, card_id, version=None) -> SkillArchive`

> ℹ️ `MCPHubBase` / `SkillHubBase` 是抽象基类，可自行子类化对接私有 registry。
> `SkillArchive` 是 `NamedTuple(format, stream)`，`format` 为 `"zip"|"tar"|"tar.gz"`，
> `stream` 是字节流，可流式写入 workspace 而不必整体缓存。

### HTTP 路由（推荐用法）

启动 service 后调用，`user_id` 通常由鉴权中间件注入：

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/hub/mcp` | 列出所有已注册 MCP hubs |
| GET | `/hub/mcp/{hub_id}/cards` | 浏览/搜索（query: `q`/`cursor`/`limit` 1-200） |
| GET | `/hub/mcp/{hub_id}/cards/{card_id}` | 取单个 MCP card（含需用户填的 inputs） |
| POST | `/hub/mcp/{hub_id}/cards/{card_id}/install` | 安装 MCP 到个人库 |
| GET | `/hub/skill` | 列出所有已注册 skill hubs |
| GET | `/hub/skill/{hub_id}/cards` | 浏览/搜索 skill |
| GET | `/hub/skill/{hub_id}/cards/{card_id}` | 取单个 skill card（含 `SKILL.md` 正文） |
| POST | `/hub/skill/{hub_id}/cards/{card_id}/install` | 安装 skill 到个人库 |

**MCP 安装**（`POST .../install`，body 为 `InstallMCPRequest`）：

```json
{
  "name": "my-github-mcp",      // 可选，默认 card.name；冲突时换名，同名返回 409
  "values": {"GITHUB_TOKEN": "ghp_xxx"}   // 对 card.inputs_schema 的填值
}
```

安装时用 `render_mcp(card, values, name)` 把模板渲染成可连接的 `MCPClient`，
快照入库（`MCPRecord` 含 `hub_id`/`card_id`/`version`/`values`）。
**安装时不测连接**——错的 key 在首次使用时才暴露。

**Skill 安装**（`POST .../install?name=...`）只记录 card 元数据（`SkillRecord` 含 `SKILL.md` 正文快照），
**不在此下载归档**——文件在拉入 workspace 时才按需从 hub 重新获取。

### 拉入 workspace

library 里的 MCP/skill 需拉入会话 workspace 才生效：

| 方法 | 路径 | 作用 |
|---|---|---|
| POST | `/workspace/mcp/from-library` | 把库里的 MCP 拉入会话 workspace |
| POST | `/workspace/skill/from-library` | 把库里的 skill 拉入会话 workspace |
| POST | `/workspace/skill/upload` | 浏览器文件夹上传安装 skill（不经 hub，限单文件 50 MiB / 总 500 MiB / 100 文件） |

### ClawHub 的 card id 按 owner 作用域

ClawHub 上 **slug（skill 名）并不唯一**——多个 publisher 可能用同一个 slug（如 `music`）。
裸 slug 有歧义时，ClawHub API 会返回 `409 AMBIGUOUS_SKILL_SLUG`。

为此，从 search/detail 端点取到的 card（含 owner 信息）其 `id` 形如 `"owner/slug"`（如 `runware/music`），
下载时带 `ownerHandle` 参数精确定位；`name` 仍是裸 slug（成为 workspace 目录名，不能带分隔符）。
catalog 浏览端点不返回 owner，歧义在 install/拉取时由 409 兜底提示。

> ℹ️ v2.0.6 起，`409 AMBIGUOUS_SKILL_SLUG` 的响应体会被解析成可读提示（列出所有同名 publisher 的 ref，
> 引导用户按名搜索后选装），而非原始 JSON。

> ℹ️ Hub 功能完全通过 FastAPI HTTP 路由暴露，**无 CLI 命令**。
> 前端 WebUI 有完整的 hub 浏览/安装界面。普通 agent 开发者（非服务化部署）一般无需直接用 hub 类。

## SubAgentTemplate — 子智能体模板（v2.0.2+）

`SubAgentTemplate` 是创建子智能体（团队 worker）的可复用蓝图。在 `create_app` 注册后，内置的 `AgentCreate` 工具会暴露 `subagent_type` 参数，leader 智能体据此路由到对应模板：

```python
from agentscope.app import SubAgentTemplate
from agentscope.permission import PermissionContext, PermissionMode

app = create_app(
    # ...
    custom_subagent_templates=[
        SubAgentTemplate(
            type="explorer",
            description="只读探索智能体，用于调研代码库、收集信息，不做修改。",
            system_prompt_template=(
                "你是团队 {team_name} 的成员 {member_name}。{team_description}"
            ),  # 占位符: {team_name}/{team_description}/{member_name}/
               #          {member_description}/{leader_name}
            permission_context=PermissionContext(mode=PermissionMode.EXPLORE),
            override_leader_mode=True,   # True: worker 用模板的 mode；False: 继承 leader
        ),
    ],
)
```

字段说明：

| 字段 | 说明 |
|---|---|
| `type` | 模板类型标识（如 `"explorer"`/`"coder"`），作为 `AgentCreate` 的 `subagent_type` 枚举值 |
| `description` | 给 LLM 看的描述，出现在 `AgentCreate` 工具 schema 中 |
| `system_prompt_template` | 系统提示格式串，支持占位符 `{team_name}` `{team_description}` `{member_name}` `{member_description}` `{leader_name}` |
| `context_config` | 子智能体的上下文压缩配置（默认 `ContextConfig()`） |
| `react_config` | 子智能体的 ReAct 循环配置 |
| `permission_context` | 创建时的权限上下文（如只读/完全访问） |
| `override_leader_mode` | `True`→worker 使用模板 mode；`False`（默认）→继承 leader 当前 mode |
| `extend_leader_permission_rules` | `True`（默认）→leader 的 allow/deny/ask 规则叠加在模板规则之上（模板优先匹配） |
| `extend_leader_working_directories` | `True`（默认）→leader 工作目录合并进模板目录（模板在键冲突时优先） |
| `tasks_context` | 预定义任务上下文，用于初始化子智能体的工作流 |

- 不注册任何模板时，使用内置的 `DEFAULT_SUB_AGENT_TEMPLATE`。
- `type` 不允许重复，否则 `create_app` 抛 `ValueError`。
- 另有 `custom_agent_cls` 参数可整体替换 `Agent` 类（用于团队编排等定制场景）。

### 团队 Leader 的 HITL 事件暴露（v2.0.3+）

在多智能体团队中，worker 子智能体若需要人工确认（`RequireUserConfirmEvent`）或外部执行
（`RequireExternalExecutionEvent`），事件会被**投影到 team leader 的会话事件流**，leader 的前端无需
单独订阅每个 worker。这是服务层行为，通过内部 `EventProjector`（`app/_service/_projectors/`）实现，
普通开发者**无需新增 `create_app` 参数**——只要 worker 通过 `SubAgentTemplate` 创建并归属到同一个 team，
HITL 事件就会自动冒泡到 leader session。

### AgentInvite — 邀请已有 agent 入队（v2.0.4+）

`AgentCreate` 是从 `SubAgentTemplate` **新建** worker；`AgentInvite`（leader 内置工具）则是**借用**一个
**已存在的、用户拥有的 agent** 入队：被邀请的 agent 保留自己的 system_prompt / model / workspace / MCP /
skills / 权限，只为团队新建一个 session 来承载并行的团队对话。团队解散或 leader 被删除时，**只清理借用的
session，原 agent 记录不受影响**，仍可独立使用。

哪些 agent 能被邀请，由其 `InviteConfig` 控制（在 `create_app` 的 agent CRUD 接口里配置）：

| `InviteConfig` 字段 | 说明 |
|---|---|
| `invitable: bool` | 是否允许被 `AgentInvite` 借用，默认 `False` |
| `invite_description: str \| None` | 给 leader LLM 看的简介，`invitable=True` 时**必须非空** |

```python
# 通过 REST 创建 agent 时设置（也可在 UpdateAgentRequest 中更新）
POST /agents
{
  "name": "DBA助手",
  "system_prompt": "...",
  "invite_config": {
    "invitable": true,
    "invite_description": "精通 PostgreSQL/MySQL 的 DBA，可处理建表、索引、慢查询优化"
  }
}
```

- leader 调用 `AgentInvite` 时，`target` 参数是形如 `"AgentName@9f3c1a20"`（名字 + agent_id 前缀）的句柄。
- 邀请产生 `role="invited"` 的 team member，与 `AgentCreate` 产生 `role="team"` 的成员区分。
- HITL 事件投影对 invited 成员同样生效。

### Session Status 端点（v2.0.4+）

`GET /sessions/{session_id}/status?agent_id=...` 返回 session 的统一状态（合并"集群活跃度"和"持久化挂起态"
两路信号为单一枚举），供前端轮询一个 session 当前处于什么阶段：

| `SessionStatus` | 含义 |
|---|---|
| `running` | 有 worker 正在运行该 session |
| `awaiting_permission` | 无 worker 运行，末尾有工具调用等待用户确认（优先级高于 external） |
| `awaiting_external_result` | 无 worker 运行，末尾有工具调用等待外部执行结果 |
| `idle` | 无 worker 运行，且无挂起工具调用 |

v2.0.6+ 起，`GET /sessions`（列表）返回的每个 `SessionView` 也直接内联了 `status` 字段，
前端渲染侧边栏时无需再逐个轮询状态端点。同时该端点的 `is_running` 被标记为 **deprecated**——
它仅在 worker 持有 run lease 时为 `True`，而 session 停在确认提示上时读作 `False`
（明明在等用户）；应改用 `status`：

```json
{
  "session": { ... },            // 已裁剪：context/summary/tool_context 被清空（见下）
  "is_running": false,           // deprecated，用 status
  "status": "awaiting_permission",
  "team": null
}
```

> ⚠️ `GET /sessions` 为减少侧边栏渲染负载，对返回的 `session` 记录做了**裁剪**（v2.0.6+）：
> `state.context`（模型看到的对话）、`state.summary`（压缩摘要）、`state.tool_context`
> （缓存了它读过的每个文件）一律清空——否则列出 20 个 session 就要传输 20 份完整记录。
> `permission_context` / `tasks_context` 因体量小而保留，前端面板可据此初始化。
> 读取某 session 的消息请走 `GET /sessions/{id}/messages`。

v2.0.13+ 起列表支持服务端分页：`GET /sessions?limit=20&offset=0`（`limit` 1–200，省略则返回全部；
`offset` 从最新往旧跳过）。`total` 字段相应修正为**匹配总数**（此前错误地等于当前页条数），
排序按 `(created_at, id)` 新→旧（时间戳相同的平局由 id 打破，不再依赖存储遍历顺序）。SQL 后端
的分页投影在数据库内完成（新增 `session_list` 索引表 + Alembic `0006`），不再为排序加载全部
session 完整 payload；其余存储后端沿用 `StorageBase.list_sessions_page` 的默认实现（全量取回后
裁剪、切片），自定义存储后端自动继承。

### Session 工作目录（cwd，v2.0.6+）

`SessionConfig.cwd` 记录 session 当前聚焦的目录（绝对路径或相对于 workspace 根的相对路径，
`None` 表示根）。通过 `PATCH /sessions/{session_id}` 更新（body 的 `cwd` 字段，传 `null` 重置到根、
省略则保持不变）。

- 它**纯粹是查看锚点**：不改变 `Bash` / `Glob` / `Grep` 的实际执行位置。
- 写入时不做校验——这个值只是"一个要去查看的地点命名"，路径消失会在真正读取时报错而非阻断修改。
- 相对值刻意保持相对：workspace 根是后端相关的（LocalBackend 是宿主目录，容器后端是沙箱内固定路径），
> 只能异步解析，在这里去规范化反而会在 session 跨后端迁移时变陈旧。使用点用
> `backend.abspath(cwd, cwd=workspace.workdir)` 解析（两种形式都能处理）。
- 配合 `GET /workspace/status` 读取该 cwd 的 git 状态（见 workspace 端点一节）。

> ⚠️ `PATCH /sessions/{session_id}` 在有 chat run 持有 session 时返回 **409 Conflict**：
> agent 在 run 开始时一次性快照配置，运行中修改当前 reply 会被忽略，且写入会与 run 自身的状态持久化竞争。
> 补丁合并后的 `SessionConfig` 校验失败（如必填配置置 `null`）返回 **422**（v2.0.12+，
> 此前以 500 漏出）；`PATCH /channels/{id}` 同理——非法补丁整体 422 拒绝，不再把
> `null` 写入存储。

### 跨用户资源共享（ResourceAccessPolicy，v2.0.4+）

服务层把"谁能看/改谁的资源"抽成**可注入的策略基类**——这是服务端（REST 层）的扩展点,不是 SDK 层 API。
AgentScope **自身不存储** group/org/share 记录,group/org 的成员表、共享规则由部署方自行实现
（从配置、LDAP、外部 IAM 等读取）。默认实现 `DenyAllResourceAccessPolicy` 拒绝一切跨用户访问,
保持历史 owner 隔离行为。

**可共享的三种资源**:`credential` / `agent` / `knowledge_base`。

```python
from agentscope.app.access import (
    ResourceAccessPolicyBase,   # 抽象基类,部署方继承它
    ResourceKind,               # CREDENTIAL / AGENT / KNOWLEDGE_BASE
    ResourcePermission,         # READ / EDIT(EDIT 蕴含 READ)
    ResourceRef,                # 策略返回的跨 owner 资源引用
)

class OrgPolicy(ResourceAccessPolicyBase):
    """示例:按组织成员表共享资源。group/org 成员关系存在你自己的存储里。"""
    async def list_accessible(
        self, viewer_id: str, kind: ResourceKind, storage,
    ) -> list[ResourceRef]:
        # 查你自己的成员表,返回该 viewer 能看到的(其他 owner 的)资源引用
        return [
            ResourceRef(
                kind=kind,
                owner_id="alice",           # 资源所有者的 user_id
                resource_id="cred-openai",  # 目标资源 id
                permission=ResourcePermission.READ,
            ),
            ...
        ]

    # 可选:更细粒度的写权限判断(默认按 list_accessible 返回的 permission)
    async def can_edit(self, viewer_id, kind, owner_id, resource_id, storage) -> bool:
        ...

app = create_app(
    ...,
    resource_access_policy=OrgPolicy(),  # 不传则用 DenyAllResourceAccessPolicy
)
```

行为细节:
- 注入策略后,**既有 CRUD 端点自动透明支持跨 owner 资源**——无需新增 `/groups`、`/share` 端点。
  `GET /credential` / `GET /agent` / `GET /knowledge_bases` 会把"自有(editable=True)"和
  "策略授予的跨 owner 项"合并返回(共享 credential 的 `data` 字段对非所有者脱敏,只剩 `type`/`name`)。
- `PATCH` / `DELETE` 先经 `resolve_for_edit` 拿到 `owner_id`,再通过所有者的 storage key 回写——
  即「shared editor writes back through the owning user's storage key」。
- runtime 路径(chat / embedding / model / tts_model / knowledge_base / toolkit router)改用
  `resolve_credential/resolve_agent/resolve_knowledge_base`,拿到未脱敏的原始记录正常跑 agent。
- `source == "team"` 的 agent(团队 worker)被显式排除在共享之外。
- 共享关系完全由策略实现决定,不落进 AgentScope 自己的存储 schema。`TeamMember.owner_id` 字段
  就是为此预留,文档原话:"a future admin-share layer can slot in without a schema migration"。

## SOP 服务层（v2.0.9+）

把 SDK 层的 [SOP 标准作业程序](pipeline.md)（`agentscope.sop`）搬到服务层：**过程定义持久化为
记录、运行由 ChatService 的普通会话驱动、人工裁决走 REST 端点**。纯服务化层功能，
`create_app` 启动即自动装配（`app.state.sop_service`），无需额外参数。

### 数据模型（`agentscope.app.storage`）

- `SOPData`——过程定义：`name` / `description` / `steps: list[SOPStepDataV1]`（至少一步）/
  `workspace_grain` / `session_settings`（按 session key 的会话初始配置）。存为 `SOPRecord`。
- `SOPStepDataV1`——一个里程碑：`subject` / `description`（该步要达成什么）/
  `executor: SOPAgentRef`（agent_id + session_key，谁在哪个会话里干活）/
  `verifier: SOPVerifier | None` / `max_attempts`（默认 3）。
- `SOPVerifier` 二选一（按 `type` 判别）：
  - `AgentVerifier`——由 agent 裁决（`agent: SOPAgentRef` + `criteria` 附加标准）；
  - `HumanVerifier`——由人裁决（`question` 问什么），等人通过 `POST /sops/runs/{id}/verdict` 回答。
- `SOPWorkspaceGrain`——运行分到几个 workspace：`RUN`（整次运行一个，步骤间可交接文件，
  默认）/ `PER_SESSION_KEY`（每个会话一个，步骤间文件互不可见）。workspace 总是为运行新铸，
  绝不与其他运行共享。
- `SOPRunRecord`——一次运行：`sop_id` + `definition`（启动时对定义的**快照**，之后编辑定义
  不影响在跑的运行）+ `sessions`（session_key → session_id）+ `state: SOPRunState`（SDK 层
  同款可持久化运行状态）。
- 同一 `session_key` 不能被两个不同 agent 使用（校验抛 `ValueError`）；共享同一 key 的引用
  共享同一个会话。

### REST API（`sop_router`）

| 方法 | 路径 | 作用 |
|---|---|---|
| GET | `/sops/schema` | `SOPData` 的 JSON Schema（前端据此渲染过程编辑器） |
| GET / POST | `/sops` | 列出 / 创建过程 |
| GET / PATCH / DELETE | `/sops/{sop_id}` | 读取 / 整体替换 / 删除过程 |
| POST | `/sops/{sop_id}/runs` | 启动一次运行（body 的 `inputs` 由第一步读取） |
| GET | `/sops/runs` | 列出运行（新→旧） |
| GET / DELETE | `/sops/runs/{run_id}` | 查看运行（含 `state` 进度）/ 删除 |
| POST | `/sops/runs/{run_id}/verdict` | 人工裁决：`{step_index, passed, message}`（`message` 原样转达给执行者重试） |

### 运行方式：每步半轮会话

`SOPService` 用 `SOPEngine` 驱动运行，但每个步骤的 executor / verifier 半轮都在**普通 chat
session** 里发生（与 SDK 层把 agent 对象握在手里不同，服务层的 agent 会话可挂起、可跨进程）：

- executor 的会话被注入 `SubmitHandover` 工具——以结构化输出交出 handover；
- verifier（agent）的会话被注入 `SubmitVerdict` 工具——裁决 `{passed, message}`；
- 还没有提交物时给 executor，提交后给 verifier（同一次 turn 只给一个）。
- `SOPStepSubmitMiddleware`（服务层自动挂上）把步骤 agent 拘在提交工具上：reply 结束却
  没有成功提交时吞掉 `ReplyEndEvent` 并注入提示让它继续，超过 `max_nudges`（默认 3）次
  判该次尝试失败（计一次 attempt，而不是永远挂着）。
- 步骤 turn 挂起（等待权限确认 / 外部执行结果）时，其 dispatch claim 记在 MessageBus 上，
  后续带答案的 turn 沿 claim 续跑；挂起中的会话收到 inbox 消息（如团队回传）不会误触
  发续跑，payload 排队等恢复后再排空。

> ℹ️ SDK 层的 `SOPEngine`（本地运行、agent 对象直连）与服务层 SOP（定义存储、REST 管理、
> 会话化驱动）共享 `agentscope.sop` 的状态模型（`SOPRunState` 等）；选哪个取决于是否需要
> 服务化部署与人工裁决流程。
