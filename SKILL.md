---
name: agentscope-dev
description: |
  AgentScope 2.0 (agentscope-ai) 多智能体框架开发指南。当用户提到 AgentScope、agentscope、
  多智能体开发、基于 AgentScope 构建 agent/智能体应用时使用此 skill。即使用户只是说"写个 agent"、
  "多智能体"、"帮我用 agentscope"也应触发。注意：这是 agentscope-ai/agentscope v2 版本，
  与旧版 modelscope/agentscope 的 API 完全不同（无 memory 模块，pipeline 为 v2 全新设计）。
涵盖：Agent 创建、Credential/Model 配置、Toolkit/ToolBase 工具注册（含 ToolMiddlewareBase 工具级中间件、Windows PowerShell 工具、
AskUser 多选提问外部工具）、
MCPClient 集成、AgentState 状态管理、Event 事件系统、Permission 权限、ToolGroup、Skill 技能系统、
Middleware 中间件（含 TTSMiddleware / ReplyBudgetControlMiddleware / TracingMiddleware / Mem0Middleware 跨会话长期记忆 /
ReMeMiddleware 内嵌 ReMe 长期记忆 / AgenticMemoryMiddleware 文件系统长期记忆 / RAGMiddleware 检索增强 /
SteeringMiddleware 运行中追加输入引导 reply，及 on_check_permission
权限检查洋葱 hook、on_reply 吞 ReplyEndEvent 续跑回复循环）、Agent 结构化输出（structured_schema Pydantic 模型）、运行时状态注入（时间/任务/上下文压缩感知/重复工具错误提醒/agent 自主压缩工具）、
Workspace 工作区（八种 Workspace 均支持内置工具，Backend 抽象：LocalBackend / DockerBackend / E2BBackend /
K8sBackend / OpenSandboxBackend / DaytonaBackend / AppleContainerBackend / BubblewrapBackend）、Embedding/TTS 多模态模型
（Embedding v2.0.3 重构为泛型基类，dimensions 必填 + FileEmbeddingCache 文件缓存；TTS 含 OpenAITTSModel /
DashScope CosyVoice / GeminiTTSModel（v2.0.12+ 增 3.8 结构化语音 + style 风格指令）/ MiniMaxTTSModel（v2.0.12+）等 +
VoiceCloningClient 语音复刻（v2.0.12+，v2.0.13+ 增 MiniMax）；ASR 语音转写 agentscope.asr：ASRModelBase 批式/实时双协议 +
OpenAIASRModel gpt-4o-transcribe，v2.0.11+；DashScopeASRModel / DashScopeRealtimeASRModel，v2.0.12+）、
thinking_enable 三态思考开关（None 不发送交给 provider 默认，v2.0.12+）、
内容拦截错误归一化（模型构造参数 raise_on_refusal / raise_on_content_filter → 统一 ContentBlockedError
带 phase/provider/original_code 等结构化字段，v2.0.12+）、Gemini 4 Argon/Carbon thinking_level
推理档位（v2.0.12+）、RAG 知识库（agentscope.rag：
KnowledgeBase / QdrantStore / MilvusLiteStore / MongoDBStore / ElasticsearchStore / Parser-Chunker 管线 / RAGMiddleware static+agentic 双模式 + LLM 重排序）、
SubAgentTemplate 子智能体模板（含团队 Leader HITL 事件投影 + AgentInvite 邀请已有 agent）、App 服务化（含 KnowledgeBaseManager /
BlobStore / 内嵌或独立索引 worker / MessageBus 消息总线：
RedisMessageBus / InMemoryMessageBus / Session Status 端点（含 list_sessions 内联 status + 裁剪 context） /
AsyncSQLAlchemyStorage 持久化 / /health 健康检查端点 / workspace 文件读取与状态端点（WorkspaceService +
DirectoryListing + WorkspaceStatus/GitStatus + session cwd 工作目录）/ extra_agent_middlewares 工厂 workspace 参数 /
Anthropic thinking_mode 推理控制 / Channel IM 频道接入钉钉、飞书与 Discord / Skill 按 agent 分区隔离 / 服务化实时语音
/realtime 端点：浏览器 WebRTC offer/answer 接 RealtimeAgent（v2.0.10+，v2.0.12+ 起 gpt-live-1 全双工 +
Chat 委托）/ 可编辑服务端聊天输入队列 + steering 改投 / /background-tasks 后台任务只读查询 + 工具卸载
占位符结构化 metadata（v2.0.12+）/ pipeline 语音模式（PipelineVoiceConfig 三段配置 + 提交租约与
执行回执，v2.0.13+）/ workspace 文件编辑端点（edit-access / text 快照 + 乐观 revision 保存，v2.0.13+）/
/asr 浏览器语音输入 / /voice-profile 音色档案（v2.0.12+））、Agent 中断（UserInterruptEvent）、
回复错误上报（ErrorType 分类 + ReplyFinishedReason.ERROR）、跨用户资源共享（ResourceAccessPolicy 抽象）、
Hub 注册中心（GitHubMCPHub / ClawSkillHub，从 hub 浏览-安装-拉入 workspace）、
终端控制台 console（launch_console 交互式终端对话调试 / ConsoleRenderer 事件流渲染，内置 HITL 工具确认与 Ctrl+C 中断，agent 与 pipeline 均可传入）、
Pipeline 流水线（GoalPipeline 执行者-校验者目标达成循环 + TeamPipeline 领导者-成员委派团队，
对外暴露与 Agent 相同的 reply_stream 事件流，v2.0.9+）、
SOP 标准作业程序（agentscope.sop：SOP/SOPStep/SOPEngine 固定里程碑序列 + handover 隔离 + SOPRunState 可持久化运行状态，v2.0.8+；
服务层 SOP 管理化：/sops REST API 过程存储/运行启动/人工裁决 + SubmitHandover/SubmitVerdict 提交工具，v2.0.9+）、
终端 UI TUI（launch_tui 全屏 Textual 聊天 + launch_realtime_ui 语音会话界面 + ChatUI/MessagesUI 可嵌入组件，v2.0.8+）、
A2A 协议远程智能体（A2AAgent 客户端适配器 + A2AAgentState，连接任意 A2A 1.0 服务）、
实时语音智能体（RealtimeAgent 双向音频流 + agentscope.realtime 模块：DashScopeRealtimeModel Qwen-Omni /
DashScopeAudioRealtimeModel Qwen-Audio / OpenAIRealtimeModel GPT Realtime / GeminiRealtimeModel Live API
（含 3.8 Live Extended Thinking 后台推理 + 非阻塞工具，v2.0.12+）/
XAIRealtimeModel Grok Voice / OpenAILiveModel GPT-Live（全双工 + delegation_agent_factory 委托普通 ChatAgent
执行深度任务、工具经委托后端，v2.0.12+）六路适配器 + RealtimeModelCard + Transport Frame 传输（AudioFrame/ControlFrame）+
VAD 话轮检测 + TurnAggregator/TurnMetrics + send() 离散输入入口，v2.0.8+；新增 Qwen3.8 Omni Realtime /
Qwen-Audio 3.1 Realtime 模型卡与服务层浏览器 WebRTC 语音端点，v2.0.10+）、VolcengineChatModel 火山引擎豆包模型
（VolcengineCredential + thinking_enable/reasoning_effort，v2.0.8+）、分类器模型 agentscope.classifier
（Binary/Choice/Score 三类概率化问题 + JevClassifierModel 接 TypeSafe Jev System One，v2.0.8+；
OpenAIClassifierModel 接 OpenAI Decisions API + RefusalAnswer 拒答类型，v2.0.10+）、
ModelRouterMiddleware 按输入路由 chat model、MiniMax 模型（MiniMaxCredential +
MiniMaxChatModel 接 Anthropic 兼容端点，M3/M2.7/M2.7-highspeed，v2.0.9+）、set_id_factory 全局 ID 工厂等。
---

# AgentScope 2.0 开发指南 (agentscope-ai)

AgentScope 2.0 是完全重构的版本，API 与 1.x (modelscope/agentscope) 不兼容。当前文档对应本地源码 `2.0.12dev`。

**核心特性**：事件驱动架构、权限系统（含 on_check_permission 中间件 hook、批量确认豁免、
DEFAULT/DONT_ASK 只读快路径）、上下文自动压缩、工具组管理、Skill 技能系统、MCP 统一客户端、
REST+SSE 智能体服务（MessageBus 消息总线，含 InMemoryMessageBus 单节点轻量选项；
AsyncSQLAlchemyStorage 多数据库持久化存储；`/health` 健康检查端点 v2.0.6+；
workspace 产物文件读取端点 v2.0.6+）、八种 Workspace 均支持
内置工具在容器/云沙箱执行（LocalBackend / DockerBackend / E2BBackend / K8sBackend / OpenSandboxBackend /
DaytonaBackend / AppleContainerBackend / BubblewrapBackend）、Middleware 中间件（含
TTSMiddleware / ReplyBudgetControlMiddleware / TracingMiddleware OpenTelemetry 追踪 /
Mem0Middleware 跨会话长期记忆 / ReMeMiddleware 内嵌 ReMe 长期记忆 / AgenticMemoryMiddleware
文件系统长期记忆（v2.0.4+）/ RAGMiddleware 检索增强）、工具级洋葱中间件（ToolMiddlewareBase）、
Embedding/TTS 多模态模型（Embedding v2.0.3 重构为泛型基类，dimensions 为必填契约参数 + 多模态路由 + FileEmbeddingCache 文件缓存；
TTS 含 OpenAITTSModel / DashScopeTTSModel / DashScopeRealtimeTTSModel / DashScopeCosyVoiceTTSModel / GeminiTTSModel / MiniMaxTTSModel），
RAG 知识库（agentscope.rag：KnowledgeBase + QdrantStore + MilvusLiteStore（v2.0.4+）+ MongoDBStore（v2.0.4+）
+ ElasticsearchStore（v2.0.5+）+ Parser/Chunker 索引管线 + RAGMiddleware static/agentic 双模式
+ LLM 重排序 rerank_model，v2.0.8）、
SubAgentTemplate 子智能体模板（含团队 Leader HITL 事件投影 + AgentInvite 邀请已有 agent 入队）、
服务化知识库（KnowledgeBaseManager + LocalBlobStore/S3BlobStore + 内嵌或独立索引 worker）、
Session Status 统一状态查询端点（v2.0.4+）、Agent 中断机制（UserInterruptEvent，v2.0.4+）、
回复错误上报（ErrorType 分类 + ReplyFinishedReason.ERROR，v2.0.5+）、
Agent 结构化输出（structured_schema，v2.0.5+）、运行时状态注入（InjectionConfig，v2.0.5+；
重复工具错误提醒与 agent 自主上下文压缩工具 CompressContext 为 v2.0.8）、
跨用户资源共享（ResourceAccessPolicy 抽象，group/org 场景）、
Workspace 新增 AppleContainerWorkspace / BubblewrapWorkspace（v2.0.5+）、Windows PowerShell 工具（v2.0.5+）、
skill 路径支持 `~` 展开（v2.0.5+）、Hub 注册中心（GitHubMCPHub / ClawSkillHub，v2.0.5+，
从 hub 浏览 MCP/Skill → 安装到个人库 → 拉入 workspace）、
服务化 `/health` 健康检查端点（v2.0.6+，按组件就绪探测，sub-app 误挂时返回 503）、
workspace 产物文件读取与状态端点（`GET /workspace/directories` 返回 `DirectoryListing` 含解析后绝对路径 /
`GET /workspace/status` 返回 `WorkspaceStatus`（workdir + cwd + `GitStatus`） / `/workspace/files` + download-token，
背后统一收敛到 `WorkspaceService` 服务层，v2.0.6+）、
Session 工作目录（`SessionConfig.cwd` 锚点 + `GET /workspace/status` git 状态，v2.0.6+）、
`GET /sessions` 返回的 `SessionView` 内联 `status` 字段并裁剪 `context/summary/tool_context`（`is_running` deprecated，v2.0.6+；v2.0.13+ 支持 `limit`/`offset` 服务端分页、`total` 为匹配总数、排序 `(created_at, id)` 确定性）、
`PATCH /sessions/{id}` 在 run 持有 session 时返回 409（v2.0.6+）、
`extra_agent_middlewares` 工厂新增第四个 `workspace` 参数（旧三参数继续兼容，v2.0.6+）、
`cur_iter` 轮次计数修复（一轮仅在全部 tool call 拿到结果后才计数，新增 `AgentState.get_unfinished_tool_calls`，v2.0.6+）、
BackendBase 抽象对外导出 `DirEntry`（v2.0.6+）、
Anthropic 新增 `thinking_mode` / `thinking_display` / `reasoning_effort` 推理控制参数（v2.0.6+）、
Channel IM 频道（接入钉钉 / 飞书 / Discord，ChannelBase 适配器 + ChannelGateway 入站路由 +
ChannelLifecycleDispatcher 出站转发 + 确定性派生会话 + 交互卡片权限审批，v2.0.6+；钉钉适配器
与 `enable_channel_worker` 专用连接 worker 为 v2.0.7+；钉钉知识库 wiki 工具
`ListWikiSpaces`/`ListWikiNodes`/`ReadWikiDocument` 以消息发送者身份读取平台 wiki，
`ChannelCapability.wiki=True` 声明能力即自动注入，长文档按 block 分段读取，v2.0.8+）、
Skill 按 agent 隔离（`skills/.seed` 模板 + 每 agent 一个分区，惰性装备、原地可编辑、删除 agent 时
`purge_agent` 清理，`list/add/remove_skill` 带 `agent_id`，v2.0.6+）、
终端控制台 console（`launch_console` 交互式终端对话：自动渲染流式回复、处理工具调用 y/n 确认、Ctrl+C 中断当前 reply；
`ConsoleRenderer` 被动事件渲染器，可嵌入自定义循环消费 `reply_stream`；试运行 / 调试首选入口，无 session 与持久化；
v2.0.8 `agent` 参数接受 `Agent | PipelineProtocol`；v2.0.12+ 原生处理 `AskUser` 外部工具——终端逐题收集答案打包
`ExternalExecutionResultEvent` 自动回传）、
Pipeline 流水线（`GoalPipeline` 执行者-校验者目标达成循环：executor 产出执行报告 → verifier 结构化验收
pass/fail/impossible → fail 带反馈重试至 `max_iters`；支持 HITL 暂停恢复，对外暴露与 Agent 相同的事件流，v2.0.8；
v2.0.9+ verifier 重试提示以内容块保留多模态目标；v2.0.11+ `max_retries` 结构化输出重试上限真正生效，
executor/verifier 各自计数、超限抛 `RuntimeError`、HITL 恢复不重置；v2.0.12+ 预算按单次产出计——
每产出一份合法报告/裁决即归零，不再跨多轮迭代累计）、
`TeamPipeline` 领导者-成员委派团队（v2.0.9+）：leader 经自动注入的外部工具 `TeamAssign(member, prompt)`
把任务委派给 `TeamMember(agent, description)` 成员——成员在自己上下文里跑，最终回复作为工具结果回给
leader（只见摘要不见中间步骤）；同轮多成员并发、同成员多委派按序串行；HITL 按 `reply_id` 路由到
挂起参与者（成员挂起则 leader 同步挂起）；`reset_members=True` 每 reply 结束清空成员上下文，
`UserInterruptEvent` 中断所有挂起参与者、成员回复的 `finished_reason` 映射工具结果状态，v2.0.9+）、
SOP 标准作业程序（`agentscope.sop`：`SOP` 固定里程碑序列定义 + `SOPStep`（executor 产出 handover /
verifier 裁决，拒绝带反馈重试至 `max_attempts`）+ `SOPStepBase` 自定义步骤 + `SOPEngine` 运行器
（形如 agent，HITL 挂起恢复，`SOP_STEP_STARTED/ENDED` 事件）+ `SOPRunState` 可持久化运行状态；
步骤间仅通过 handover 交接物传递信息，v2.0.8+）、
SOP 服务层（v2.0.9+）：`/sops` REST API——`SOPData` 过程定义存储（`SOPStepDataV1` 的 executor/verifier
按 `agent_id + session_key` 引用会话，verifier 为 AgentVerifier 或 HumanVerifier）、
`POST /sops/{id}/runs` 启动运行（`SOPRunRecord` 持定义快照 + sessions 映射 + SOPRunState）、
`POST /sops/runs/{id}/verdict` 人工裁决、`GET /sops/schema` 供前端渲染编辑器；
每步半轮由 ChatService 普通会话驱动——executor 会话注入 `SubmitHandover`、verifier 会话注入
`SubmitVerdict`，`SOPStepSubmitMiddleware` 强制步骤 agent 以提交工具结束 turn（不提交则 nudge，
超 `max_nudges` 判失败计一次尝试）；`SOPWorkspaceGrain.RUN`/`PER_SESSION_KEY` 控制运行分几个
workspace（整跑共享 vs 每会话隔离）；SQL 后端新增 `sops`/`sop_runs` 表（Alembic `0004`））、
终端 UI TUI（`agentscope.tui`：`launch_tui` 全屏 Textual 交互聊天（Agent / pipeline 均可传入，
含 HITL 确认/外部执行/中断控件与 `/exit`）+ `launch_realtime_ui` 语音会话界面（RealtimeAgent
转写显示，v2.0.8+）+ `ChatUI`/`MessagesUI` 可嵌入组件；`pip install "agentscope[tui]"`，v2.0.8+）、
达到 `max_iters` 后强制一次无工具的最终文本总结再结束（总结消息 `finished_reason=EXCEED_MAX_ITERS`，v2.0.8）、
A2A 协议远程智能体（`A2AAgent`：A2A 1.0 远端 agent 的有状态客户端适配器，不继承 Agent，
提供 reply/reply_stream/observe 同风格接口，`agentscope[a2a]` extra；`A2AAgentState` 持有
context_id/task_id 支持会话续接与 Task 续跑，DataBlock 事件新增 `name` 与 `data`/`url` 二选一，v2.0.8）、
工具参数 schema 引导修复（`Toolkit` 执行前按工具 `input_schema` 自动修复 LLM 给错的参数类型，
如 `{"n": "42"}` → `{"n": 42}`；无法修复的参数原样保留交回校验报错，v2.0.8）、
`AskUser` 内置外部工具（多选题向用户收集偏好/澄清意图/做决策：1–4 问题、每题 2–4 选项、
header/context/preview/multi_select，"Other" 自由输入自动提供；答案的 `output` 给模型读、
结构化答案放 `ToolResultBlock.metadata`（`AskUserMetadata` 形状）供程序分支；外部工具可声明
`metadata_schema`，回传结果经 `check_external_result` schema 校验（仅成功结果参与校验）、
不符保持挂起可重发，v2.0.8+）、
RAG 检索分数统一 higher-is-better（距离度量的后端返回取负后的距离，`score_threshold` 在距离度量下为负值，v2.0.8）、
`Msg.append_usage` 累计 token 用量公共方法（上下文压缩调用的开销也计入 context 尾部消息的 usage，v2.0.8）、
实时语音智能体（`agentscope.realtime` 模块 + `RealtimeAgent`：双向音频流、五路 provider 适配器
DashScope Qwen-Omni/Qwen-Audio、OpenAI GPT Realtime、Gemini Live、xAI Grok Voice，
LocalAudioTransport 传输、可选 VAD 话轮检测、断线自动重连、`TurnAggregator`/`TurnMetrics`，
工具调用与 HITL 确认复用 Agent 事件体系，v2.0.8+；v2.0.12+ 增至六路——`OpenAILiveModel`
GPT-Live 全双工 + Chat Agent 委托）、
火山引擎豆包模型（`VolcengineChatModel` + `VolcengineCredential`，`thinking_enable`/`reasoning_effort`
思考参数，v2.0.8+）、
MiniMax 模型（v2.0.9+）：`MiniMaxCredential`（默认国际站 `api.minimax.io/anthropic`，国内换
`api.minimax.cn/anthropic`）+ `MiniMaxChatModel`（继承 `AnthropicChatModel` 走 Anthropic 兼容端点，
`thinking_enable` 自适应思考），模型卡 `MiniMax-M3`（默认，1M 上下文 + 图片/视频输入）/
`MiniMax-M2.7` / `MiniMax-M2.7-highspeed`（204.8k 上下文，纯文本）、v2.0.12+ 同一 credential 增
`MiniMaxTTSModel`（T2A HTTP API，`speech-01~2.8` 系列输出 MP3）、
Kimi K2.7 Code 系列模型卡启用图片与视频输入（v2.0.9+）、
on_reply 中间件可吞掉 `ReplyEndEvent` 续跑回复循环（v2.0.6+，最终 `Msg` 仅在事件逃出中间件链后产生；
`ExceedMaxItersEvent` 同步 deprecated，改查 `ReplyEndEvent.finished_reason`）、
MCP 有状态客户端支持 close 后重连（v2.0.6+）、
MCP 运行时 headers（`MCPClient.set_runtime_headers` 不断连替换后续请求 headers，凭证轮换无需重连，
仅 Streamable HTTP，v2.0.8+）、
最终消息 token 用量统一保留（所有结束路径——正常完成/中断/超迭代总结/结构化输出——的
最终 `Msg` 都带本轮累计 `usage`，上下文压缩吞掉当前回复消息时 usage 也不丢，v2.0.8+）、
`AskUser` 参数硬校验（题内选项 label、批次内问题文本重复直接抛 `ValidationError`，v2.0.8+）、
Bash 只读白名单移除 `tee`（写文件的命令不再判只读，v2.0.8+）、
`InMemoryMessageBus.try_lock` 按 `ttl_secs` 过期租约（持锁者崩溃不再永久阻塞 key，v2.0.8+）、
`PPTParser` 读取组合形状（grouped shapes）内文本（v2.0.8+）、
Ollama 新增 `qwen3:8b` / `llama3.2:3b` / `phi4-mini` 内置模型卡（v2.0.8+）、
多提供商格式化器把工具结果媒体延迟到该轮全部 tool 消息之后再发送（多模态工具结果不再丢失，v2.0.8+）、
内置 Grep 工具输出按路径排序、`offset`/`head_limit` 分页顺序稳定（v2.0.8+）、
`ToolGroup` 构造时复制传入的 `tools`/`mcps` 列表（`add_tool` 不再原地突变调用方数据，v2.0.8+）、
Embedding 多模态能力以公开属性 `supports_multimodal` 暴露（DashScope/Gemini，v2.0.8+）、
`ApproxTokenChunker` 丢弃空白文本块、`ExcelParser` 保留仅图片/仅表头的 sheet（v2.0.8+）、
`ReplyBudgetControlMiddleware` 计数在 `ReplyStartEvent` 重置（`ReplyEndEvent` 被外层中间件吞掉也不再 KeyError，v2.0.8+）、
被 `UserInterruptEvent` 打断的 reply 清理后统一走 `CancelledError` 路径、RealtimeAgent 的
`interrupt()` 自动携带当前 `reply_id`（v2.0.8+）、
各 provider 新增 14 个模型卡（Claude Fable 5.1、GPT-6 Astra、GLM-5.3、DeepSeek v4.1-flash/flash、
Qwen3.8-flash/Omni-flash/27b、Gemini 3.7/3.8-flash、Grok 4.6、豆包 Seed 2.1 pro/turbo、gemma4，v2.0.8+）、
分类器模型 `agentscope.classifier`（类型化概率判定：`BinaryQuestion`/`ChoiceQuestion`/`ScoreQuestion`
三类问题 → `BinaryAnswer`/`ChoiceAnswer`/`ScoreAnswer` 概率化答案，一次调用共享 state 回答多个命名问题；
`JevClassifierModel` 接 TypeSafe Jev System One API，`pip install "agentscope[classifier-jev]"`，
`TypeSafeCredential` 仅服务分类器（无 chat model），v2.0.8+）、
`ModelRouterMiddleware` 模型路由中间件（每条 reply 开始时按最新用户消息分类，从
`ChatModelCandidate(name/model/description)` 候选中选模型临时换给 `agent.model`，reply 结束恢复；
路由模型可为 classifier 或普通 chat model（后者走结构化输出）；路由失败/选中未知候选时
保持 agent 原模型，恢复中的 reply 保持原路由不重判，v2.0.8+）、
`set_timestamp_factory` 全局时间戳工厂（Msg/Event/ModelResponse/Task 等所有实体的
created_at/finished_at 统一走工厂，v2.0.8+）、
上下文压缩截断工具结果时保留 `metadata` 与 created_at/finished_at 时间戳（v2.0.8+）、
Write 工具行数统计改用 `splitlines`（与 Read 的行号口径一致）、Bash 解析器对 sed 的每个
`-e`/`--expression` 表达式逐一过 denylist（组合短标志中混入的 -e 不再漏检；`--expression=脚本`/
`--in-place=后缀` 等 `--选项=值` 内联形式同样拆开解析，`--file`（-f 长写法，从文件读脚本）也
拒绝，v2.0.8+）、
`FileEmbeddingCache` 单个向量集文件超过 `max_cache_size` 时直接不入缓存并告警（不再按最旧
驱逐清空整个缓存，v2.0.8+）、
QdrantStore `metadata_filter` 支持 float 值（MatchValue 仅接受 str/int/bool，float 改用
Range 区间精确匹配；NaN/inf 等非有限浮点抛 `ValueError`，v2.0.8+）、
xAI 格式化器工具结果中的媒体 DataBlock 回退为占位符字符串（v2.0.8+；v2.0.10 起改为
提升 URL 图片为真实 image part，见下）、
xAI 多智能体格式化器转发折叠历史消息中的图片（折叠进 `<history>` 的多模态消息
DataBlock 附加到同一 user 消息，不再丢失，v2.0.8+）、
`ModelRouterMiddleware` 全新 reply 不再继承上一条 reply 路由到的模型（仅恢复中的
reply 沿用原路由，v2.0.8+）、
定时任务 `day_of_week` 数字按标准 cron 语义归一（周日=0/7，构建 APScheduler 触发器前
映射为星期名，无效取值抛 `ValueError`，v2.0.8+）、
sandbox gateway 镜像构建改 `uv pip install --no-deps "agentscope"`（依赖由
requirements.txt 覆盖）、已连接的无状态 MCP 也随 workspace 关闭注销（不再泄漏在
gateway 上）、
`WordParser` 表格提取保留单元格内嵌套表格的文本、`AgenticMemoryMiddleware` 检索
`selected_files` 先去重再截前 5（重复选择不再挤占名额，v2.0.8+）、
DashScope/Gemini Embedding 改异步调用（`asyncio.to_thread` / `client.aio`）不再阻塞事件循环（v2.0.8+）、
`LocalAudioTransport` 重启时重置输入队列与播放游标（上一会话的哨兵/音频不泄漏进新会话，v2.0.8+）、
`workspace.add_mcp` 返回注册的 client（含 sandbox gateway 代理，v2.0.9+）、
内置 Edit/Write 落盘后刷新读缓存（连续编辑不再要求先重新 Read，v2.0.9+）、
Read 工具显式空 `model_input_types=[]` 表示模型不接受原生媒体（不回退默认类型，v2.0.9+）、
Bash 只读快路径拦截 git 子命令的破坏性参数（`git grep -O<cmd>`/`--output=<file>` 等不再判只读）、
sed 短选项附着值解析（`-ne'5p'` / `-e's/a/b/'` / `-i.bak` 组合标志拆开过 denylist，v2.0.9+）、
DeepSeek 格式化器保留 user 消息图片（纯文本模型仍发字符串）、Moonshot 格式化器保留视频、
xAI 格式化器只转发 `input_types` 声明的图片类型（v2.0.9+）、
`ExcelParser` 单元格文本保留原样（`"00123"`/`"NA"` 不被 pandas 类型推断与 NA 置换）、
`PPTParser` 保留插入占位符的图片内容（未填充占位符不算图片）、Word/Excel 解析器错误规范化
（缺路径/无效文档抛文档化错误，v2.0.9+）、
上下文压缩 prompt 插值当前时间（与运行时注入同款时间文本，v2.0.9+）、
A2A reply 被 running-Task 检查拒绝时不消费已观察消息（重试仍能发，v2.0.9+）、
Embedding/TTS 响应时间戳走配置的时间戳工厂、
挂起中的服务化会话收到 inbox 消息不再以 None 误触续跑（payload 排队等恢复，v2.0.9+）、
LocalBackend 在 Windows SelectorEventLoop 下创建子进程的报错附明确提示、
TUI diff 变更行统计只把首对 `---`/`+++` 当头（内容以 `-`/`+` 开头的行也计数，v2.0.9+）、
Omni 模型音频流、可配置 ID/时间戳工厂（set_id_factory / set_timestamp_factory）、
DashScope Omni 流式音频的 spoken transcript 同步追加为文本块（文本不再只藏在音频 delta 里，
agent 同时收到文本与音频，对齐 OpenAI Chat 模型行为，v2.0.10+）、
OpenAI TTS 每次调用 `synthesize(**kwargs)` 可覆盖 voice/response_format/instructions 等默认参数
（返回音频的 media_type 按覆盖后实际生效的 response_format 标注，v2.0.10+）、
DashScope TTS 合成错误显式抛 `RuntimeError`（流式/非流式 status_code 非 200 不再静默吞错，v2.0.10+）、
`ExcelParser` 以 `header=None` 读表（首行按数据保留：重复表头不再被 pandas 改名、
空表头不再变 "Unnamed: ..."，v2.0.10+）、
`WordParser` 表格省略的首尾单元格（`w:gridBefore`/`w:gridAfter`）以空串补齐
（缺省列的网格位置不再错位，v2.0.10+）、
`Msg.append_usage` 消息持有 usage 副本（传入的 `Usage` 对象不被采纳突变，v2.0.10+）、
`LocalSkillLoader` 以 `utf-8-sig` 读 SKILL.md（Windows 编辑器写入的 BOM 不再隐藏
frontmatter 起始分隔符，v2.0.10+）、
DashScope TTS 每次调用 `synthesize(**kwargs)` 可覆盖 model/text/voice 等请求参数
（api_key 与 stream 由内部强制设置不可覆盖，v2.0.10+）、
`FileEmbeddingCache` 的 `max_file_number=0` 生效（写后不保留任何缓存文件，`None` 才是
不限；新文件因超过 `max_cache_size` 被拒后文件数上限仍独立执行，v2.0.10+）、
内置 Edit 工具拒绝空 `old_string`（schema 加 minLength=1，运行时报错提示空文件改用
Write 填充，v2.0.10+）、
内置 Grep 命令在搜索路径前加 `--`（横线开头的路径不再被 rg 解析为选项，v2.0.10+）、
Anthropic / OpenAI Responses 流式工具调用无参数时以 `{}` 收尾（对齐各自非流式行为，
无参调用不再丢失，v2.0.10+）、
Ollama 每个工具调用生成独立随机 id（按位置拼接的 id 不再跨轮重复，v2.0.10+）、
`PDFParser` 逐页提取纳入统一错误处理（pypdf 惰性读取失败同样抛文档化 `ValueError`，v2.0.10+）、
`ElasticsearchStore` 分页遍历逐次刷新 pit_id（finally 关闭的不再是被轮换抛弃的旧 PIT，v2.0.10+）、
TracingMiddleware chat span 上报 minimax provider 名（v2.0.10+）、
服务层 `PATCH /mcp` 重命名经 `MCPClient` 校验（非法名称当场返回 422，不再存成
后续读取必 500 的坏记录，v2.0.10+）、
OpenAI Decisions API 分类器 `OpenAIClassifierModel`（默认模型 `gpt-6-luna`，需 `openai>=3.26.0`；
Binary/Choice/Score 问题分别映射 predicate/choice/score，`instructions` 缺省用问题名、
Binary criteria 拼进 instructions；输入支持文本/JSON/内联图片（仅 `Base64Source` 的 image DataBlock）；
provider 拒答返回新答案类型 `RefusalAnswer`——单题拒答不影响同请求其他答案，v2.0.10+）、
服务化实时语音 `/realtime` 路由（`GET /realtime/models?provider=` 列 realtime 模型卡、
`GET /realtime/config` 返回浏览器 WebRTC ICE servers、`POST /realtime/sessions/{id}/offer`
以浏览器 SDP offer 换 answer：`RealtimeService` 把持久化 session 组装成带完整 toolkit 的
`RealtimeAgent`（走 session 锁，同 session 重复 offer 自动关闭旧连接；未配置
`SessionConfig.realtime_model_config` 或 `turn_detection="none"` 返回 409；WebRTC 栈 aiortc
随 `agentscope[service]` extra 提供，v2.0.10+）、
Credential 新增 `get_realtime_model_classes()` / `list_realtime_models()`（与 chat/embedding/tts
同构的 realtime 模型发现入口，v2.0.10+）、
RealtimeAgent 传输层 Frame 化（`TransportBase.incoming()` 产出 `TransportFrame` =
`AudioFrame` | `ControlFrame`，`ControlFrameType` 四值 TEXT/USER_CONFIRM/INTERRUPT/
EXTERNAL_EXECUTION_RESULT（第四值 v2.0.12+，委托任务外部执行结果）分别对应
`send()` 文本轮 / 权限确认 / 中断三个公共方法，远端浏览器与 Python 调用方走同一语义路径；
播放侧 `send_audio(pcm, item_id)` / `clear_audio()`（返回打断前 `PlayoutPosition`）/ `playout()`；
`send(inputs)` 是非音频输入唯一入口（str/Msg 文本轮、`UserConfirmResultEvent`、`ExternalExecutionResultEvent`
（v2.0.12+）、`UserInterruptEvent`，
文本轮要求 `model.supports_text_input`，provider 不可达抛 `ModelDisconnectedError`）；输入/输出/VAD
采样率不一致在 `reply_stream` 开始即抛 `ValueError`，v2.0.10+）、
新增 realtime 模型卡 `qwen3.8-omni-flash-realtime`（Qwen-Omni 系，支持 image/jpeg 输入与工具）与
`qwen-audio-3.1-realtime-plus`（Qwen-Audio 系）；DashScope realtime 协议 audio format 统一 `pcm`、
输入转写默认模型换 `qwen3-asr-flash-realtime`（v2.0.10+）、
无参工具调用收到空参数 payload 直接按 `{}` 执行（部分 provider 流式完全不给参数不再 JSON
解析失败，v2.0.10+）、
`FunctionTool(is_state_injected=True)` 注入参数 `_agent_state` 从推断的 input_schema 剔除
（模型不再看到注入参数；返回 awaitable 的同步函数同样被 await，此前仅识别 async def，v2.0.10+）、
内置 Write 父目录改由 backend 创建（写到不存在的目录不再报错）；内置 Read 未显式传
`model_input_types` 时每实例拷贝默认列表（多实例互不污染）；Bash 解析器把分离式点号 sed
备份后缀（`-i .bak`）识别为后缀；glob 参数值形似选项时按字面值匹配、含 `./` 当前目录段的
模式正确处理；危险路径检查前先解析符号链接、本地 unlink 符号链接不跟随目标（v2.0.10+）、
`ReplyBudgetControlMiddleware` 预算耗尽时若结构化输出尚未完成，注入专用提示且 tool_choice
只开放结构化输出工具（不再一刀切禁工具把结构化输出卡死，v2.0.10+）、
DeepSeek/Moonshot 设置 thinking.type 默认值前拷贝 extra_body（调用方传入的 dict 不被突变，v2.0.10+；
v2.0.12+ 起仅在显式设置 `thinking_enable` 时写入）、
OpenAI Chat 非流式音频输出包真实 WAV 头（RIFF/data chunk 尺寸准确，可落盘直接播放，v2.0.10+）、
流式音频累加的最终块把占位 WAV 头（0xFFFFFFFF）重写为真实 chunk 尺寸（流式与非流式
落盘均为合法 WAV；非规范 44 字节布局原样保留，v2.0.10+）、
OpenAI Responses API 流错误显式传播、refusal 文本与 reasoning 文本保留（不再静默丢弃，v2.0.10+）、
Gemini 可空 cache token usage 归一、Anthropic 流式 usage 时间戳刷新、OpenAI embedding 响应缺 usage
容忍（v2.0.10+）、
CosyVoice 合成回调错误显式传播（不再静默吞错，v2.0.10+）、
服务化索引 worker 查 parser 前规范化文档 content-type（剥 `;charset=` 参数并小写）、
`LOG_LEVEL` 先解析再配置 worker logger（v2.0.10+）、
RAG Parser 修复：Word 表格单元格内嵌图片提取、PPT 文本框软换行规范化、PPTX 延迟 XML 读取
错误统一抛文档化 `ValueError`、Excel 原生错误单元格（`#N/A`/`#REF!` 等）保留原样（v2.0.10+）、
LocalWorkspace 安装 skill 时目录名冲突检查加文件系统探测（大小写不敏感文件系统上不再覆盖
已有同名目录，v2.0.10+）、
服务化修复一组：删除定时任务后经 `scheduler_manager.notify_changed` 通知持有定时器的
节点（消息总线尽力通知，丢失由周期 reconcile 兜底）、定时任务默认 `started_at` 锚定带时区绝对时刻
（naive 时间曾被按 schedule 时区误读导致开始时刻漂移）、被拒 chat run 的协程关闭、Redis 订阅
清理防取消异常、Docker 初始化失败清理、OpenSandbox 未设置的 exit code 视为失败、workspace
skill 删除幂等（v2.0.10+）、
TeamPipeline 某成员组失败时先 join/取消同轮兄弟任务再结束（异常保留、任务不泄漏，v2.0.10+）、
SOPEngine 恢复时若步骤已自标 FAILED 则结束该运行不再重试（v2.0.10+）、
xAI chat 格式化器把工具结果中的 URL 图片媒体提升为真实 image part（此前为占位符字符串，v2.0.10+）、
Moonshot 格式化器跳过空 thinking 块、DashScope realtime 及时释放已完成工具调用名（重名工具调用
不再冲突）、自有 streamable-HTTP MCP client 改经 SDK factory 构建、Hub 解析 BOM 前缀的 skill
frontmatter（v2.0.10+）、
`TTSModelBase` 成为真正的抽象基类（继承 `ABC`，未实现抽象方法的子类在实例化时即报错，v2.0.10+）、
GeminiChatModel 尊重调用方传入的 per-call config（此前 `**config_kwargs` 在 merge 前部会被
模型级默认值覆盖，现调用方 config 优先，v2.0.10+）、
Moonshot 缓存 prompt tokens 改从 `usage.prompt_tokens_details.cached_tokens` 读取
（此前读顶层 `usage.cached_tokens` 恒为 0；details 缺失回退 0，v2.0.10+）、
OllamaEmbeddingModel 的 embedding_cache 按 host 隔离（解析后的 endpoint——含 `OLLAMA_HOST`
解析——纳入缓存 key 但不进请求 payload，不同端点同名模型不再互相命中缓存，v2.0.10+）、
ChatModelBase 公共流 `aclose()` 等待底层 provider 流清理完成（HTTP 连接等资源真正释放后
才返回，v2.0.10+）、
context.jsonl 归档时嵌套媒体一并卸载（`ToolResultBlock.output` 与 `HintBlock.hint` 列表里的
内联 base64 DataBlock 同样提取到 `data/` 并改写为 `workspace://` URL，JSONL 行宽保持有界，v2.0.10+）、
ASR 语音转写模块 `agentscope.asr`（v2.0.11+）：`ASRModelBase` 抽象基类统一批式与实时两种协议——
批式直接 `transcribe(audio)` 完成整段转写；实时用 `async with` 会话 + `push(audio)` 增量送入 +
`transcribe(None)` 收尾（最终响应 `is_last=True`），`ASRResponse.content` 为 `TextBlock | None`；
`ASRModelCard` 模型卡 + `list_models(custom_yaml_dir=None)` 按实现的批式/实时模式过滤；
首个实现 `OpenAIASRModel` 接 OpenAI Audio Transcriptions API（默认 `gpt-4o-mini-transcribe`，
另带 `gpt-4o-transcribe` 模型卡，`Parameters` 支持 `language`/`prompt`，输入
flac/mpeg/mp4/ogg/wav/webm）；Credential 同构新增 `get_asr_model_classes()` / `list_asr_models()`，
`OpenAICredential` 返回 `[OpenAIASRModel]`、
MCP Python SDK 升级 2.x（依赖由 `mcp<2.0.0` 改为 `mcp>=2.0.0`，HTTP 栈引入 `httpx2>=2.5.0`；
内部适配 SDK 2.x 字段 snake_case 化——`inputSchema→input_schema`、`readOnlyHint→read_only_hint`、
`isError→is_error`、`mimeType→mime_type`、`McpError→MCPError`，对外 API 不变，v2.0.11+）、
并发工具执行时取消正确传播（caller task 被取消时，并行工具执行路径排空队列中事件后重新抛出
`CancelledError`，不再 `uncancel()` 吞掉异常——未到达 toolkit 的被取消调用不产生 INTERRUPTED
工具结果，靠异常传播让 reply 循环收尾，v2.0.11+）、
`FunctionTool` 支持 `functools.partial` 包装的函数（解包 partial 链取有效 `__name__`/`__doc__`
（显式设置优先），类型注解逐个解析并按层合并、partial 可覆盖部分注解，schema 与 docstring
参数描述正常生成，v2.0.11+）、
TUI ask user 表单右方向键切换到下一题（当前题已作答且非末题时生效，此前仅 ← 回退，v2.0.11+）、
各 formatter 的 `URLSource` `file://` 本地文件 URL 先按 `url2pathname` 解码百分号编码再打开
（OpenAI/Anthropic/Gemini/DashScope/Moonshot/xAI/Ollama 全部生效，含中文/空格路径不再报
找不到文件，v2.0.11+）、
`ConsoleRenderer` 新增 `reset()`（清空累积消息、结束流式行、`last_msg` 归 None；流失败或放弃时
调用，HITL 正常暂停不要调；内部按 reply_id 保留暂停中的回复，agent 切换不丢 pending，
v2.0.11+）、
TUI 工具确认/表单的已处理记录按 (reply_id, tool_call_id) 二元组区分（不同 reply 中同 id 的
工具调用不再被误当作已处理跳过，v2.0.11+）、
MongoDB 检索 `numCandidates` 封顶 10000 且 `top_k > 10000` 显式抛 `ValueError`（v2.0.11+）、
tracing 中 pydantic 工具结果（含 `Msg`）用 `model_dump()` 序列化为可读 JSON 而非 `repr`
（失败回退 repr，v2.0.11+）、context.jsonl 归档空批次时不再写入空行（v2.0.11+）、
DashScope embedding 多模态路径把构造时 `dimensions` 作为 `dimension` 传给 API
（此前配置值被忽略、实际用服务端默认维度；文本路径一直正常传递，v2.0.11+）、
Gemini embedding `parameters` 真正生效（`task_type` 等文本参数传给 API，此前被忽略；
per-call kwargs 优先，v2.0.11+）、
`OpenAIASRModel.transcribe` 的 per-call kwargs > 构造 `parameters` > 内置默认
（v2.0.11+ 起可覆盖 `response_format` 等内置默认——此前传入会因关键字重复直接报错；
非 JSON 响应格式返回纯文本也能解析）、
KnowledgeBase 删除强制多租户作用域（`delete_document` 在 `metadata_filter` 设定时同时按
过滤键限定删除范围；底层 `VectorStoreBase.delete` 新增 `metadata_filter` 参数，内置
Qdrant/MilvusLite/MongoDB/Elasticsearch 均支持，自定义后端带过滤删除时不支持会报错而非
无作用域删除；`insert_document` 元数据合并改写入 chunk 副本、不再原地修改调用方 chunks，
集合初始化加 `asyncio.Lock` 串行化，v2.0.11+）、
MCP 工具结果保留结构化数据（无文本内容时 `structuredContent` 序列化为 JSON 追加为
TextBlock，此前被直接丢弃，v2.0.11+）、
Gemini function calling 的 thought signature 跨轮保留（模型返回的工具调用签名编码进
`gemini_ts:` 前缀的 call id，格式化回历史时还原为 `thought_signature` part，多轮工具
调用不再丢签名，v2.0.11+）、
`OpenAIClassifierModel` 的 per-call kwargs 可覆盖 `model`/`input` 实例默认值（仅本次
调用生效，v2.0.11+）、Gemini embedding per-call `output_dimensionality` 可覆盖构造时
`dimensions`（此前传入会因关键字冲突报错，v2.0.11+）、Ollama embedding 的
`usage.tokens` 保留服务端 `prompt_eval_count`（此前恒为 None，v2.0.11+）、
`WordParser` 文本框文本独立成行且只读一次（不再拼进句子中间、不经 mc:Fallback 重复
读取）、块级内容控件（`w:sdt`，如自动目录）内的段落/表格不再漏读、空行判定修正（v2.0.11+）、
`ExcelParser` worksheet 解析失败抛 `ValueError`（此前记 warning 跳过该 sheet，v2.0.11+）、
Credential 新增 `get_chat_model_classes()`——暴露 credential 支持的全部对话模型类，
`OpenAICredential` 同时返回 `[OpenAIChatModel, OpenAIResponseModel]`（Chat Completions 与
Responses API 双面），`list_models()` 改为合并所有类的模型卡、`ModelCard` 新增 `model_class`
字段标识卡片所属模型类，服务化 chat run 配置支持显式 `model_class` 选择 API 面（v2.0.12+）、
MCP 工具进度流（`MCPClient`/`MCPTool` 构造参数 `stream_progress=True` 时 `call()` 返回异步生成器：
进度 chunk 的 `metadata["mcp_progress"]` 带 `progress`/`total`/`message`，最终结果最后产出；
尽力而为快照——最多缓存 1024 个进度更新、溢出丢最旧，最终结果不丢；sandbox gateway 代理的工具
只返回最终结果；经 Agent 执行时进度以 `CustomEvent(name="mcp_progress")` 进入工具执行事件流、
不写入消息内容；同时 MCPClient/MCPTool
内部全面改用 SDK 2.x 高层 `mcp.Client`，直接构造 `MCPTool` 时 `session` 参数类型变为
`mcp.Client`、`client_gen` 应产出已连接的 `mcp.Client`（旧式 transport 元组带
`DeprecationWarning` 兼容），v2.0.12+）、
`JevClassifierModel` 调用级 `model=` 覆盖真正到达 Jev system_one 调用（仅本次生效不记忆，
v2.0.12+）、七个模型适配器（Anthropic/DashScope/DeepSeek/Moonshot/OpenAI Chat/OpenAI
Responses/Volcengine）把 API 返回的可空 usage 计数器归一为 0（此前 `null` 会传进
`Usage` 累计，v2.0.12+）、`RealtimeModelCard` 新增 `release_date` 字段（v2.0.12+）、
Steering 运行中引导（v2.0.12+）：`SteeringMiddleware(source)` + 进程内 `SteeringQueue`，在
`ReplyStartEvent` 之后 `queue.submit(msgs, session_id=, reply_id=)` 追加输入，下一个推理边界以
`HintBlock` 注入、不打断模型/工具调用（纯文本终稿后到达的输入会压下终稿再迭代一轮），
`SteeringReceipt.wait()` 返回 `injected`/`unconsumed`/`failed`；服务化可编辑聊天输入队列（v2.0.12+）：
`POST /chat/` 普通输入改为入队返回 `status="queued"` + `queue_item_id`、session 空闲时 FIFO 出队，
`/chat/queue*` 端点列出/编辑/删除/重排，`POST /chat/queue/{id}/steer` 把排队项改投运行中的 reply
（每 session 100 / 每用户 500 上限；自定义 `MessageBus` 需覆盖带默认实现的 `queue_read`/`queue_replace`）、
客户端外部工具与交互式提问（v2.0.12+）：`POST /chat/` 请求体 `client_builtin_tools=["AskUser"]` 让服务端
注入 `AskUser` 交互提问、`client_external_tools` 声明 ≤16 个 `client__` 前缀自定义工具由客户端代替执行
（read_only 决定权限 ALLOW/ASK、与服务端工具同名报错、JSON Schema 2020-12 校验、仅本次 run 生效不持久化；
console `launch_console` 已原生处理 `AskUser` 终端问答）、
`thinking_enable` 三态（v2.0.12+）：全部 11 个 chat 适配器统一 `bool | None = None`，`None` 不发送
思考参数交给 provider 默认——DeepSeek/DashScope/Ollama/Moonshot（非 K3）/Gemini 此前默认**强制关闭**
思考，要保持旧行为须显式 `False`；Anthropic/MiniMax 的 `False` 改发 `disabled`；OpenAI/xAI 的
`reasoning_effort` 单独设置即生效，OpenAI `False` 发 `"none"`、xAI `False` 抛 `ValueError`、
Anthropic `enabled` 模式 budget 按有效 max_tokens（extra_body > 调用级 > Parameters > 8192）推导
`max(1024, max_tokens // 2)`、显式上限不再被改写，`input_tokens` 计入缓存读写（与其他 provider
口径一致，v2.0.12+）、Kimi K3.1 Pro / Pro Highspeed 模型卡（K3 系列始终思考、剥离 temperature/top_p
等）、`claude-sonnet-4-5` 标 deprecated、`TypeSafeCredential` 注册进 `CredentialFactory`、Ollama
结构化输出降级参与 no_think（v2.0.12+）、
`DataBlock` 支持 provider 专属媒体参数（`extra="allow"`，如 `detail`/`fps`/`cache_control`/
`video_metadata`，各 formatter 按 API 嵌套规则放置）、多智能体格式化器保留 HintBlock（此前被丢弃，
运行时注入的提示可能到不了模型）、Volcengine 音频输入（mp3/wav/aac/m4a）、OpenAI Chat 消息 `name`
自动规范化（v2.0.12+）、`Msg.get_text_content()` 恒返回 `str`（无文本块时为 `""`，此前为 `None`——
`is None` 判断需改，v2.0.12+）、`ToolResponse.append_chunk` 只按 id 续接 Base64 DataBlock（URL 块与文本
按到达顺序追加，v2.0.12+）、
语音复刻（v2.0.12+）：`VoiceCloningClientBase` + `OpenAIVoiceCloningClient` / `DashScopeVoiceCloningClient` /
`MiniMaxVoiceCloningClient`（v2.0.13+，MP3/M4A/WAV ≤20MiB，音色 7 天有效）
（`credential.get_voice_cloning_client_class()`，`TTSModelCard.voice_cloning` 标记支持的模型，OpenAI
克隆音色传 `voice={"id": voice_id}`）、`TTSMiddleware(continue_on_error=True)` 容错（停用语音继续
文本并发 `tts_error` 事件）、服务化 `/voice-profile` 音色档案（⚠️ `StorageBase` 新增 4 个 voice profile
**抽象方法**，自定义 Storage 必须实现）、`DashScopeCredential.websocket_url` 与 DashScope TTS 端点路由
（依赖 `dashscope>=1.20.0`）、CosyVoice 冷启动后的 push 失败显式抛出、Gemini TTS 只取首个音频候选、
DashScope ASR（`DashScopeASRModel` 批式 / `DashScopeRealtimeASRModel` 实时，`push` 返回累计全文）+
`ASRModelCard.parameters_overrides` + 服务化 `/asr` 浏览器语音输入（批式上传 / 实时 WebSocket +
60s token）与 `SessionConfig.asr_model_config`（v2.0.12+）、
权限规则按子命令匹配（v2.0.12+）：deny/ask 规则任一子命令命中即生效、allow 规则须覆盖每个子命令
（新增 `ToolBase.get_permission_inputs`），`ACCEPT_EDITS`/`DONT_ASK` 的文件系统命令自动放行要求每个
子命令都是文件系统命令（`touch a && curl ... | sh` 不再搭便车放行）、内置 Read 运行时校验
offset/limit、非 UTF-8 文件 Read 以 U+FFFD 显示且 Edit 拒绝修改（不再有损重写）、Write 失败返回
ERROR 结果、PowerShell 探针须 exit 0（v2.0.12+）、workspace 安装 skill 校验 SKILL.md front matter
（`name`/`description` 必填否则 `ValueError`）且全路径 `utf-8-sig`，删除按服务器本地路径安装的
`POST /workspace/skill`（v2.0.12+）、
GoalPipeline `max_retries` 按单次产出归零、TeamPipeline 成员失败时先中断 leader 挂起的委派、HITL
恢复完成的轮次计入 `max_iters`、`ReplyBudgetControlMiddleware` 上一 reply 的预算 hint 在新 reply
开始时移除、废弃的 `InjectionConfig.context_buffer_ratio` 覆盖作用于深拷贝（v2.0.12+）、
`create_app(tool_offload_timeout_secs=10.0)` 慢工具转后台的等待上限（`None` 关闭）、`POST/PATCH /agents`
写入时校验 context 比例（422）、定时任务 `started_at`/`ended_at` 真正生效（须带 UTC 偏移）且 cron
日/周两字段都受限时按标准取并集（v2.0.12+）、
Embedding 调用级参数优先级对齐（OpenAI per-call `dimensions`、DashScope 文本 `parameters` 与 per-call
`api_key` 生效）、DashScope 响应按 index 还原输入顺序、Gemini 多模态读写 `embedding_cache`、DashScope
多模态缓存 key 深拷贝（此前永不命中）、`FileEmbeddingCache` 负值抛 `ValueError`、`MilvusLiteStore`
`batch_size <= 0` 抛 `ValueError`、MongoDB 列举接口 `metadata_filter` 按 `$eq` 字面匹配、`WordParser`
保留段内 tab/软换行并跳过 `w:del` 删除修订、文本框内多段落各自换行、AgenticMemory 长 frontmatter
读到闭合 `---` 完整解析、RealtimeAgent 流结束时清理未绑定的本地用户话轮（v2.0.12+）、
内容拦截错误归一化（v2.0.12+）：`ChatModelBase` 构造参数 `raise_on_refusal` / `raise_on_content_filter`
（默认 `False`，opt-in）把 provider 的拒绝/内容过滤信号归一为 `ContentBlockedError`——结构化字段
`phase`（INPUT/OUTPUT/UNKNOWN）/`provider`/`original_code`/`request_id`/`partial_output`/`requires_review`
（要求人工审查，仅 OpenAI Responses 置 True）；OpenAI Chat/Responses 支持双开关，Anthropic/MiniMax
仅 refusal，DashScope/DeepSeek/Gemini/Moonshot/Volcengine 仅 content_filter；该异常不消耗模型 SDK
重试预算，INPUT/UNKNOWN 阶段不以同 payload 重试，仅 OUTPUT 且无部分输出才在 `max_retries` 内重试、
`requires_review`/`partial_output` 直接上抛；无关默认行为：OpenAI Chat 空 content + 非空 refusal 时
refusal 文本填为 `TextBlock`（此前静默丢弃）、
Gemini 4 Argon / Carbon 模型（v2.0.12+）：`Parameters.thinking_level: low|medium|high`（不设默认
medium）取代 budget 思考——设 `thinking_budget` 报错、`temperature`/`top_p`/`top_k` 被丢弃并告警、
`max_output_tokens > 65536` 报错、http 超时默认 15 分钟；非 Gemini 4 设 `thinking_level` 报错；
per-call kwargs 接受 `thinkingConfig`/`maxOutputTokens` 等 camelCase 别名（snake/camel 同传报错）、
Gemini 3.8 Live Extended Thinking（v2.0.12+）：`gemini-3.8-live-extended-thinking` 模型卡
（`RealtimeModelCard.supports_extended_thinking`）+ `Parameters.thinking_level`（后台推理深度，
非扩展思考模型设置报错）；工具全部 NON_BLOCKING——`ToolCallEvent.non_blocking=True` 时立即执行
且不自动 request_response，回复等后台工具全部完成 + 模型 IDLE；新增 `InputTranscriptionDeltaEvent`
（未定稿输入转写增量，定稿替换占位 UserMsg）；`RealtimeModelBase` 新增可选方法
`push_tool_result_silently()`（迟到工具结果不打断生成）/ `start_turn()`（本地 VAD 新话轮通知）、
Gemini 3.8 TTS（v2.0.12+）：`gemini-3.8-flash-tts` / `gemini-3.8-flash-lite-tts` 结构化语音 +
`Parameters.style` 交付风格指令（非 3.8 模型设置报错）；`TTSModelBase.validate_parameters()`
classmethod 构造期校验钩子；`GeminiTTSModel` `stream` 默认 False→True、
内置工具修复组（v2.0.12+）：`Bash`/`PowerShell` `timeout < 1ms` 拒绝执行返回 ERROR 结果；`Grep`
始终 `--no-config`（宿主机 ripgrep 配置不再改变搜索语义）；`Glob`/`Grep` 相对 `path` 以 workspace
目录为基准（`LocalBackend(workdir=...)` 新参数，`LocalWorkspace` 内部即如此装配，此前以进程 CWD
为基准）；QdrantStore `search()` score 符号按 collection 实际 metric 归一（构造参数 `distance`
只管新建 collection；命名向量/非 dense 抛 `ValueError`）；Gemini formatter 失败工具结果发
`error` 键（成功仍 `output`）；schema 引导修复检测到嵌套参数被丢弃时整体回退原始解析结果。
MCP 工具注解信任开关（v2.0.13+）：`MCPClient` 构造参数 `trust_annotations`（默认 `True`）设
`False` 时忽略服务器自报告的 `readOnlyHint`——该注解会让工具在**所有**权限模式自动放行，
不完全信任的服务器应关闭；关闭后回落普通工具判定（DEFAULT→ASK、DONT_ASK/EXPLORE→DENY，
显式 ALLOW 规则仍生效），设置随 `model_dump` 序列化。
`set_runtime_headers` 实际变化即失效缓存的工具目录（重新拉取，已返回工具保持原 schema；
发现期间 headers 再变重试一次后 `RuntimeError`）、`DashScopeASRModel.transcribe(model=...)`
调用级模型覆盖真正生效（仅本次调用，同时用于 unsupported 参数过滤）、
MilvusLite/MongoDB/Elasticsearch 的 `metadata_filter` 遇 `None` 值抛错拒绝（无法区分显式
null 与缺失键；Qdrant 仍支持 IsNull）、模型卡 yaml 的 null `parameter_overrides` 作为删除
标记应用后不再保留。
Channel 审批卡安全化（v2.0.13+）：确认卡片改携带不透明审批令牌 `approval_id`，服务端持久化
`ChannelApprovalRecord`（channel/chat/agent/session/reply/tool_call/requester 七元组）作为权威
路由与授权数据——点击者须为记录的 requester（不一致 UNAUTHORIZED 且 pending 保留）、一次性
claim 锁防双击，结果以 `ChannelDecisionStatus`（AUTHORIZED/ACCEPTED/UNAUTHORIZED/STALE/
ERROR）返回；`ChannelConfirmationResultEvent` 字段相应简化，新增只读探测事件
`ChannelAuthConfirmationResultEvent`。gateway 代理的 `set_runtime_headers` 每次成功更新都失效
工具目录（含等价更新，与直连版「实际变化才失效」不同）；`MCPClient.close()` 清空缓存工具目录
（重连后重新发现）；`RoutingConfig.bindings` 必填（不可存成不可路由状态）；`PPTParser` 的
`slide_prefix`/`slide_suffix` 只装饰真实文本块（无文本幻灯片不再产出 wrapper-only Section）；
服务化索引 worker 按 embedding 模型能力过滤——非多模态模型丢弃 DataBlock chunks 仅索引文本
（纯图文档报错）、PDF 无可索引文本报错并提示扫描件先 OCR；`WordParser` 文本框内图片只读一次
（`mc:AlternateContent` 的 DrawingML/VML 双分支是同一内容的副本，只取首个含图片的分支）；
DashScope CosyVoice/Realtime TTS 的 `max_retries` 修正为「初始尝试后的重试次数」——默认 3 即
最多共 4 次尝试，设 0 也会执行一次合成（此前 0 次都不执行）。
服务化 stdio MCP 命令允许列表（v2.0.13+）：`create_app(allowed_stdio_commands=...)`——stdio MCP
会把 `command` 拉起为本地进程，网络可达部署上不设限等于远程代码执行。`None`（默认）不限制；
列表精确匹配（含路径），直接注册被拒 403、from-library（含 hub card）被拒条目报 `failed`；
`[]` 全禁。已有 workspace 条目与 `default_mcps` 不受影响。`Bash`/`PowerShell` 构造参数
`max_output_chars`（默认 30000，`None` 不截断交给 `tool_result_limit`）——超限截断提示放开头
（给原始长度与写文件建议）；服务化 `GET /workspace/files` 只白名单媒体类型内联预览
（含 application/json，text/html/SVG 强制下载 + nosniff）；`WordParser` 修订跟踪删除/移走
的内容全面跳过（表格单元格文本/换行、图片，删除段落标记的段落不算空行）。
服务化 pipeline 语音模式（v2.0.13+）：`SessionConfig.pipeline_voice_config`
（`PipelineVoiceConfig`：asr/chat/tts 三段独立配置，chat 未设时跟随普通聊天设置）供
浏览器 ASR→chat→TTS 三段管线语音会话；`POST /chat/` 请求体新增 `mode="pipeline_voice"` +
`submission_id`/`client_request_id`，配套 `POST /chat/submissions`（语音输入前预留
600s 过期的提交租约）、取消该提交、`GET /sessions/{id}/inputs/{message_id}/result`
（按持久化执行回执解析已提交输入的结果，回执保留 1h，不再依赖会裁剪的事件回放日志）。
服务化 workspace 文件编辑三端点（v2.0.13+）：`GET /workspace/files/edit-access`（路径级
编辑资格探测）/ `GET /workspace/files/text`（返回带内容 revision 的 `TextFileSnapshot`）/
`PUT /workspace/files/text`（乐观 revision 检查保存，≤2MB、校验行尾）；编辑范围 =
workspace 根 + 持久化 session cwd（解析时排除文件系统根与后端用户 home）。
Bash 只读白名单收紧 rg/tree（v2.0.13+）：仅**字面量参数**的常用调用才判只读——rg 放行
-n/-i/-F/-l/-S/--files/--line-number/--pretty 及带值的 -e/--regexp/-g/--glob，tree 放行
-a/-d/-f 及带值的 -I/-P/-L；含未识别标志、引号外 glob/替换展开、行继续等非字面量
一律不判只读（`rg --pre` 可执行任意命令、`tree -o` 写文件）。
飞书频道修复（v2.0.13+）：群聊文本中 `@_user_N` mention 占位符——@bot 的删去、@群成员
渲染为 `@名字`（或 open_id），不再仅在 `only_at_reply` 时清理；视频消息按 `file_key` 下载
本体（`image_key` 是封面，此前下到的是封面图）。
`PPTParser` 读取 `mc:AlternateContent` 包裹的形状（v2.0.13+，如含公式的文本框——
python-pptx 会跳过它们）：按文档顺序遍历 XML，AlternateContent 依次尝试 Choice/Fallback
分支直到一个产出内容，组内同样递归。`ScheduleCreate` 工具收到非法 `permission_mode` 直接
抛 `ValueError` 列出合法值（此前静默回退 `DONT_ASK`——最严格模式下所有审批都成拒绝，
调用方并不知情）。`SteeringQueue.acknowledge` 先整批校验再逐个 settle（重复 id 此前会在
第二个 pop 抛错、留下部分已 settle 的回执）。`AnthropicMultiAgentFormatter` 丢弃空
system prompt（Anthropic 拒绝空 text block，与 chat formatter 行为对齐）。
`AgentState.get_reply_message` / `has_awaiting_tool_calls` / `get_awaiting_tool_calls` 的
`name` 参数改为可选（`None` 不再限定作者，供服务层按 reply_id 定位当前回复；
`get_unfinished_tool_calls` 签名未变）。
Bash 权限路径按实际执行目录解析（v2.0.13+）：危险路径/危险删除/允许工作路径三类检查中
命令里的相对路径，改按**实际执行目录**（`cwd` 为绝对路径直接用；相对路径拼到 backend
工作目录；未传用 backend 工作目录）解析，不再以 launcher 进程 CWD 为基准——容器/沙箱
后端下权限判定与实际执行位置一致；实际执行也用同一目录，相对 `cwd` 不再静默落到进程 CWD。
`ContextConfig.tool_result_limit` / `ReActConfig.max_iters` 加 `ge=0` 校验（负值构造即
`ValidationError`）。
mem0 写回修复（v2.0.13+）：被中断的回复（`finished_reason=INTERRUPTED`）不写回 mem0
（agent 的中断 canned 文本不是对查询的回答）；带 `structured_output` 的回复写回其 JSON
序列化（此前结构化回复取文本为空、从不写回）。
SOPEngine 步骤尝试耗尽时在发出 `SOP_STEP_ENDED` 事件**之前**把 phase 置 FAILED
（消费者 checkpoint 到的结束事件携带结算后状态，不再等 return 后才结算）。
OpenAI Responses 的 `tool_choice="none"` 直接发 `"none"`（`allowed_tools.mode` 只接受
auto/required，包装 none 会被 API 拒绝）；工具结果媒体类型小写归一后匹配的修复从
OpenAI/Anthropic 扩展到其余全部 formatter（DashScope/Gemini/MiniMax/Moonshot/Ollama/
Volcengine/xAI）；DashScope `qwen2.5-vl-embedding` 多模态限制改每请求单条目（API 总把
全部内容融合成单个向量，违背每输入一向量契约）。
索引 worker 租约续期间隔去掉 5s 下限（短租约时下限会把续期推到过期点或之后，sweeper
在该窗口回收文档会让活 worker 显得已死；`lease_ttl<=0` 构造抛 `ValueError`）。
RedisMessageBus 兼容返回 bytes 或 str 的外部连接池（按 client encoder 解码）；Bash 解析器
改读 tree-sitter 节点 `node.text`（字节偏移按字符切片在多字节字符下错位）；工具 schema
扁平化对 discriminator `mapping` 引用先做 RFC 6901 转义解码再判断是否指向被移除的 defs；
服务化 embedding 构建校验 credential 类型与所选 provider 一致（不匹配 400，防 API key 发给
别的 provider）；`ReplyBudgetControlMiddleware` 累加容忍恢复的 reply（`ModelCallEndEvent`
到来时计数器可能尚未建账，不再 KeyError）。官方新增 MLflow OTLP tracing 示例
（`examples/mlflow`：TracingMiddleware + OTLP/HTTP 导出 agent/model/tool 三层 span）。
Daytona 沙箱自动停止策略（v2.0.13+）：`DaytonaWorkspace` / `DaytonaWorkspaceManager` 构造参数
`auto_stop_interval`——`None`（默认）保持 provider 策略、`0` 禁用自动停止、正整数设分钟数；
Daytona 追踪 provider 侧活动（与 `ttl` 追踪 workspace 访问是两回事），长任务建议设 `0`
防运行中被 provider 停掉；非 int（含 bool）抛 `TypeError`、负数抛 `ValueError`，重挂载已有
沙箱时应用该策略、失败即重挂载失败；`timeout_seconds` 语义扩为 create/start/recover/stop/
等待 pause/应用 auto-stop 的统一超时。
OpenSandbox 租约按访问续期（v2.0.13+）：`timeout_seconds` 即 sandbox 租约（兼
create/connect/resume 超时），到期前自动 renew，长命令与调用间隙不再静默漏租约；
`OpenSandboxWorkspace` / `OpenSandboxWorkspaceManager` 新增 `renew_interval_seconds`
（`None` 用租约一半、`0` 每次访问都续期，须 `0 <= x < timeout_seconds` 否则 `ValueError`）；
租约已被回收时后续操作抛 `SandboxLeaseLost`（`RuntimeError` 子类），manager 侧续期 404
逐出缓存句柄重建 sandbox（临时文件无法找回）。
服务化 chat 模型应用模型卡参数默认值（v2.0.13+）：按 `ChatModelConfig` 构造模型时，匹配的
内置模型卡 `parameters_overrides` 中的 `default` 填充省略参数（显式配置值——包括 `None`——
优先）；同时 `qwen3.5-omni-plus` / `gpt-audio-mini` 的 `voice` 不再带默认值。
`UserMsg`/`AssistantMsg`/`SystemMsg` 传单个裸 ContentBlock（漏了 list 包装）直接抛
`TypeError` 并提示 `content=[block]`（此前报晦涩的 pydantic 校验错误）。
`TextParser` 接受 `text/xml`（与 `application/xml` 同路由文本解析，服务模式上传 xml 不再
匹配不到 parser）；`LocalSkillLoader` 在全部扫描路径（根目录与 scan_subdir 子目录）按
大小写不敏感定位 SKILL.md（`skill.md`/`Skill.md` 变体不再漏载）。
AgentScope 2.0.12 已正式发布，main 进入 2.0.13dev。

**安装**：`pip install agentscope`（Python >= 3.11）

## 架构概览

```
Agent (单一类，reply_stream 返回事件流，reply 返回最终消息)
 ├── ChatModelBase     → LLM 调用（通过 credential.get_chat_model_class() 创建）
 ├── Toolkit           → 管理 ToolBase 工具 + MCPClient + Skill
 │   └── ToolBase 子类 → 每个工具可挂 ToolMiddlewareBase 洋葱中间件
 ├── AgentState        → 状态（context/summary/permission/task）
 ├── Middlewares       → 中间件链（on_reply/on_reasoning/on_acting/on_model_call/on_system_prompt）
 ├── Offloader         → 上下文卸载（可指向 Workspace）
 └── Config
      ├── ContextConfig    → 上下文压缩配置
      ├── ReActConfig      → 推理-行动循环配置
      └── ModelConfig      → 重试/fallback 模型配置
```

**一切皆异步** + **事件驱动**：`agent.reply_stream()` 返回 `AsyncGenerator[AgentEvent]`，`agent.reply()` 返回 `Msg`。

**多模态（v2.0.2+）**：独立的 `embedding` / `tts` / `asr` / `formatter` 模块；Credential 统一暴露
`get_chat_model_class()` / `get_embedding_model_class()` / `get_tts_model_classes()` /
`get_asr_model_classes()`（ASR 为 v2.0.11+，v2.0.12+ DashScope 也提供）/
`get_voice_cloning_client_class()`（语音复刻，v2.0.12+）；Omni 模型可通过
`DATA_BLOCK_*` 事件流式输出语音，`TTSMiddleware` 可把任意文本回复转语音。

**实时语音（v2.0.8+）**：`agentscope.realtime` 模块（realtime 模型适配器 + 模型卡片 + Transport 传输 + VAD）
与 `RealtimeAgent` 语音智能体（双向音频流 + 工具调用 + HITL），详见
[references/realtime.md](references/realtime.md)。
> ⚠️ TTS / Embedding / Omni 音频 / Realtime 属于官方 Voice Agent 路线（roadmap）的进行中方向，
> API 可能随版本变动，使用前请以源码为准。

## ⚠️ v2 vs v1 关键区别

| 概念 | v1 (modelscope) | v2 (agentscope-ai) |
|---|---|---|
| Agent | AgentBase/ReActAgentBase/ReActAgent | 单一 `Agent` 类 |
| 记忆 | MemoryBase/InMemoryMemory/RedisMemory | `AgentState.context` (list[Msg]) |
| 格式化器 | FormatterBase/ChatFormatter 等 | `formatter` 模块存在，但由各 model 实现内部使用，Agent 无需手动选 |
| 管道 | MsgHub/SequentialPipeline/FanoutPipeline | `pipeline` 模块全新设计：`GoalPipeline` 执行者-校验者循环 / `TeamPipeline` 领导者-成员委派（v2.0.9），其余编排直接用 asyncio |
| 工具 | 普通函数 + Toolkit | `ToolBase` 子类 + `Toolkit` |
| MCP | HttpStatefulClient/StatelessClient 等 | 统一 `MCPClient` |
| 消息 | Msg(name, role, content) | `UserMsg/AssistantMsg/SystemMsg` 工厂函数 |
| 认证 | 直接传 api_key | `Credential` 体系 |

## 最小示例

```python
import asyncio
from agentscope.agent import Agent
from agentscope.credential import OpenAICredential
from agentscope.message import UserMsg
from agentscope.tool import Toolkit

async def main():
    credential = OpenAICredential(api_key="sk-xxx")
    model = credential.get_chat_model_class()(
        credential=credential,
        model="gpt-4o",
    )

    agent = Agent(
        name="Assistant",
        system_prompt="你是一个有用的助手。",
        model=model,
        toolkit=Toolkit(),
    )

    # 方式 1：流式事件
    msg = UserMsg("user", "你好！")
    async for event in agent.reply_stream(msg):
        print(event.type, event)

    # 方式 2：直接获取最终消息
    final_msg = await agent.reply(msg)

asyncio.run(main())
```

## 核心组件速查

| 需要做什么 | 参考文件 |
|---|---|
| 配置模型和认证 | [references/models.md](references/models.md) |
| Embedding / TTS / ASR 多模态模型（含 GeminiTTSModel、CosyVoice、OpenAITTSModel、语音复刻 VoiceCloningClient、OpenAIASRModel、DashScope ASR） | [references/models.md](references/models.md) |
| 分类器模型（JevClassifierModel 概率判定 / ModelRouterMiddleware 模型路由） | [references/models.md](references/models.md) |
| 创建消息和内容块 | [references/messages.md](references/messages.md) |
| 注册工具 (ToolBase，含 Windows PowerShell) | [references/tools.md](references/tools.md) |
| 集成 MCP | [references/tools.md](references/tools.md) |
| 管理状态 (AgentState) | [references/state.md](references/state.md) |
| Agent 配置和事件（含结构化输出 / 运行时状态注入 / 错误上报） | [references/agent-events.md](references/agent-events.md) |
| A2A 协议远程智能体（A2AAgent 客户端适配器 / A2AAgentState） | [references/agent-events.md](references/agent-events.md) |
| 实时语音（RealtimeAgent / realtime 模型适配器 / Transport / VAD） | [references/realtime.md](references/realtime.md) |
| Pipeline 流水线（GoalPipeline 执行者-校验者循环 / TeamPipeline 领导者-成员委派） | [references/pipeline.md](references/pipeline.md) |
| SOP 标准作业程序（SOP/SOPStep/SOPEngine/SOPRunState + 服务层 /sops API） | [references/pipeline.md](references/pipeline.md) |
| 终端控制台（launch_console 交互调试 / ConsoleRenderer 事件渲染） | [references/agent-events.md](references/agent-events.md) |
| 终端 UI（launch_tui 全屏聊天 / ChatUI / MessagesUI 组件） | [references/agent-events.md](references/agent-events.md) |
| 权限和工具组（含 on_check_permission hook） | [references/permissions.md](references/permissions.md) |
| RAG 知识库（KnowledgeBase / ElasticsearchStore / RAGMiddleware） | [references/rag.md](references/rag.md) |
| 中间件（含 TTS / Tracing / Mem0 / ReMe / AgenticMemory / Steering 运行中引导 / on_check_permission）和工作区 | [references/middleware-workspace.md](references/middleware-workspace.md) |
| 服务化、RAG 服务层与子智能体模板 (SubAgentTemplate) | [references/middleware-workspace.md](references/middleware-workspace.md) |
| Workspace 全部后端（含 AppleContainer / Bubblewrap）+ 跨用户资源共享 | [references/middleware-workspace.md](references/middleware-workspace.md) |
| Hub 注册中心（GitHubMCPHub / ClawSkillHub，浏览-安装-拉入 MCP/Skill） | [references/middleware-workspace.md](references/middleware-workspace.md) |
| Channel IM 频道（钉钉 / 飞书 / Discord，接入即时通讯平台驱动 agent 会话） | [references/middleware-workspace.md](references/middleware-workspace.md) |

## Credential 体系

v2 使用 Credential 对象封装 API 认证，每个提供商有自己的 Credential 类：

```python
from agentscope.credential import (
    OpenAICredential,
    AnthropicCredential,
    DashScopeCredential,
    GeminiCredential,
    OllamaCredential,
    DeepSeekCredential,
    MoonshotCredential,
    XAICredential,
    VolcengineCredential,   # v2.0.8+ 火山引擎 Ark
    MiniMaxCredential,      # v2.0.9+ MiniMax（Anthropic 兼容端点）
)

# 各提供商的 credential
credential = OpenAICredential(api_key="sk-xxx")
credential = AnthropicCredential(api_key="sk-ant-xxx")
credential = DashScopeCredential(api_key="ds-xxx")
```

Credential 不仅管理对话模型，还统一暴露多模态能力（v2.0.2+）：

```python
credential.get_chat_model_class()       # 对话模型类
credential.list_models()                # 对话模型卡片
credential.get_embedding_model_class()  # Embedding 模型类（未支持返回 None）
credential.get_tts_model_classes()      # list[TTS 模型类]（未支持返回空列表）
credential.list_tts_models()            # list[TTSModelCard]
credential.get_asr_model_classes()      # list[ASR 模型类]（v2.0.11+，未支持返回空列表）
credential.list_asr_models()            # list[ASRModelCard]（v2.0.11+）
credential.get_voice_cloning_client_class()  # 语音复刻 client 类或 None（v2.0.12+，OpenAI/DashScope）
```

详见 [references/models.md](references/models.md)。

## Agent 创建

```python
from agentscope.agent import Agent, ContextConfig, ReActConfig, ModelConfig
from agentscope.workspace import LocalWorkspace

# 创建模型实例
credential = OpenAICredential(api_key="sk-xxx")
model = credential.get_chat_model_class()(
    credential=credential,
    model="gpt-4o",
)

agent = Agent(
    name="Jarvis",
    system_prompt="你是一个有用的助手。",   # 注意：是 system_prompt 不是 sys_prompt
    model=model,                        # ChatModelBase 实例
    toolkit=toolkit,                    # 工具模块
    middlewares=[],                     # 中间件列表（可选）
    state=AgentState(),                 # 可选，传入已有状态
    offloader=None,                     # Offloader 或 Workspace（可选）
    context_config=ContextConfig(       # 上下文压缩配置
        trigger_ratio=0.8,
        reserve_ratio=0.1,
        tool_result_limit=50000,        # 工具结果 token 上限，默认 50000
    ),
    react_config=ReActConfig(           # ReAct 循环配置
        max_iters=50,                   # 最大迭代次数（v2.0.7+ 默认 50，此前为 20）
        # v2.0.8：达到上限且尚无最终消息时，先注入提示并禁用工具强制一次
        # 最终文本总结，再以 finished_reason=EXCEED_MAX_ITERS 结束
        # v2.0.12+：经 HITL 恢复完成的轮次同样计入 max_iters
        stop_on_reject=False,
    ),
    model_config=ModelConfig(           # 模型重试配置
        max_retries=0,
        fallback_model=None,
    ),
)
```

## Agent 方法

```python
# 流式事件（推荐用于 UI 渲染）
async for event in agent.reply_stream(user_msg):
    print(event.type)

# 直接获取最终消息（推荐用于后端）
final_msg: Msg = await agent.reply(user_msg)

# 接收外部观察消息（不触发推理）
await agent.observe(other_agent_msg)

# 手动触发上下文压缩
await agent.compress_context()
await agent.compress_context(instructions=HintBlock(hint="压缩时保留关键决策依据"))
```

**运行中引导 Steering（v2.0.12+）**：reply 进行中追加用户输入，不打断模型/工具调用，
在下一个推理边界以 `HintBlock` 注入、同一条 reply 内继续：

```python
from agentscope.middleware import SteeringMiddleware, SteeringQueue

queue = SteeringQueue()
agent = Agent(name="Jarvis", system_prompt="...", model=model,
              middlewares=[SteeringMiddleware(queue)])

async for event in agent.reply_stream(user_msg):
    if event.type == "REPLY_START":          # 此时输入窗口已打开
        receipt = queue.submit(UserMsg("user", "顺便把单测也补上"),
                               session_id=agent.state.session_id, reply_id=event.reply_id)
print(await receipt.wait())   # injected / unconsumed / failed（勿在循环体内 await，会卡住事件流）
```

详见 [references/middleware-workspace.md](references/middleware-workspace.md)（服务化对应
`POST /chat/queue/{item_id}/steer`）。

## 事件系统

`reply_stream()` 返回类型化的事件流，覆盖智能体执行的每一步：

```python
async for event in agent.reply_stream(user_msg):
    match event.type:
        case "REPLY_START": ...
        case "MODEL_CALL_START": ...      # 模型调用开始
        case "TEXT_BLOCK_START": ...
        case "TEXT_BLOCK_DELTA": print(event.delta, end="")  # 流式文本
        case "TEXT_BLOCK_END": ...
        case "THINKING_BLOCK_START": ...  # 推理块开始
        case "THINKING_BLOCK_DELTA": ...  # 推理过程
        case "THINKING_BLOCK_END": ...
        case "DATA_BLOCK_START": ...      # 数据流开始（如 omni 模型音频、TTS 音频）
        case "DATA_BLOCK_DELTA": ...      # 数据增量（base64，按 block_id 串接）
        case "DATA_BLOCK_END": ...
        case "TOOL_CALL_START": ...       # 工具调用开始
        case "TOOL_CALL_DELTA": ...       # 工具参数增量
        case "TOOL_CALL_END": ...
        case "TOOL_RESULT_START": ...     # 工具执行开始
        case "TOOL_RESULT_TEXT_DELTA": ...# 工具结果增量
        case "TOOL_RESULT_DATA_DELTA": ...# 工具结果数据增量
        case "TOOL_RESULT_END": ...       # 工具执行结束
        case "MODEL_CALL_END": ...        # 模型调用结束（含 token 用量）
        case "EXCEED_MAX_ITERS": ...      # 超过最大迭代次数（v2.0.6+ deprecated，改查 REPLY_END 的 finished_reason）
        case "REQUIRE_USER_CONFIRM": ...  # 需要用户确认
        case "REQUIRE_EXTERNAL_EXECUTION": ...  # 需要外部执行
        case "REPLY_END": ...             # 结束（finished_reason 可能为 ERROR，含 error: ErrorInfo）
```

## 终端控制台 Console

`agentscope.console` 提供两个入口，方便在终端里试运行 / 调试 agent，无需自己写事件渲染逻辑：

```python
from agentscope.console import launch_console, ConsoleRenderer
```

**`launch_console`** — 一行启动交互式对话：从 stdin 读输入，自动渲染流式回复，agent 请求确认时提示 `y/n`，`Ctrl+C` 中断当前 reply（再 `Ctrl+C` 或输入 `exit` 退出）。无 session 管理、无持久化，对话仅存于 `agent.state`，随进程结束。`agent` 参数也可传 pipeline（`Agent | PipelineProtocol`，v2.0.8）：

```python
agent = Agent(name="Friday", system_prompt="...", model=model, toolkit=toolkit)
await launch_console(agent)          # 默认 verbosity="default"
# 参数：user_name（输入提示符）/ verbosity（"quiet"|"default"|"debug"）/ max_tool_result_lines（默认 20）
```

**`ConsoleRenderer`** — 被动事件渲染器，适合嵌入自己的循环（脚本、测试、自定义 UI）。把 `reply_stream` 的事件一行式输出，并通过 `last_msg` 暴露累积的回复消息：

```python
renderer = ConsoleRenderer(verbosity="default", max_tool_result_lines=20)
try:
    async for event in agent.reply_stream(user_msg):
        renderer.render(event)
except BaseException:
    renderer.reset()                 # 流失败/放弃时清理（v2.0.11+；HITL 暂停不要调）
    raise
print(renderer.last_msg)             # 累积出的 Msg
```

`verbosity`：`"quiet"` 仅回复文本与错误；`"default"` 额外含思考、工具调用/结果、提示块、token 用量、HITL 通知；`"debug"` 再加生命周期等默认不可见事件。详情见
[references/agent-events.md](references/agent-events.md)。

**终端 UI TUI（v2.0.8+）**：需要全屏富文本界面时用 `agentscope.tui`（`pip install "agentscope[tui]"`）：

```python
from agentscope.tui import launch_tui

await launch_tui(agent)   # Agent | PipelineProtocol 均可；全屏聊天 + HITL 控件，/exit 退出
```

基于 Textual，支持流式渲染、工具确认/外部执行/`AskUser` 交互控件、中断与历史消息回放；
`ChatUI` / `MessagesUI` 组件可嵌入自己的 Textual 应用。语音智能体用
`launch_realtime_ui(agent, transport)` 显示 RealtimeAgent 会话转写（agent 与 transport
均为借用、须已启动）。详情见 [references/agent-events.md](references/agent-events.md)。

## Pipeline 流水线（v2.0.8）

`agentscope.pipeline` 把多个 agent 按固定逻辑编排成整体，对外暴露与 `Agent` 相同的
`reply_stream` 事件流，可直接传给 `launch_console` 等接受 agent 的接口：

```python
from agentscope.pipeline import GoalPipeline

# executor 执行目标 → verifier 结构化验收（pass/fail/impossible）
# fail 带反馈重试，直到通过 / 判定不可达成 / 达到 max_iters
pipe = GoalPipeline(executor=executor, verifier=verifier, max_iters=10)

async for event in pipe.reply_stream(UserMsg("user", "跑通 parser 模块的单元测试")):
    ...   # 透传两个 agent 的全部事件（含 HITL，支持暂停恢复）

await launch_console(pipe)    # 交互式调试整个流水线
```

executor / verifier 通常共享同一个 Workspace（verifier 才能读到 executor 的产物）。详情见
[references/pipeline.md](references/pipeline.md)。

`TeamPipeline`（v2.0.9+）编排**领导者-成员**团队：leader 通过自动注入的外部工具
`TeamAssign(member, prompt)` 把任务委派给成员，成员在自己上下文里跑完、最终回复作为工具
结果回给 leader（leader 只见摘要不见中间步骤）：

```python
from agentscope.pipeline import TeamPipeline, TeamMember

team = TeamPipeline(
    leader=leader,
    members=[TeamMember(agent=coder, description="写代码与测试，返回改动清单")],
)
async for event in team.reply_stream(UserMsg("user", "给 parser 加缓存")):
    ...   # leader 与成员的全部事件；同轮多成员并发，同成员按序串行
```

成员挂起 HITL 时 leader 同步挂起；`reset_members=True`（默认）每条 reply 结束清空成员上下文。
详情见 [references/pipeline.md](references/pipeline.md)。

## SOP 标准作业程序（v2.0.8+）

`agentscope.sop` 表达**固定顺序的里程碑**：每步完成并验证通过后才进下一步，定义与运行状态
分离（一个 `SOP` 定义可驱动多次运行，进度存于可持久化的 `SOPRunState`）。步骤间只通过
**handover 交接物**传递信息——下一步看不到上一步的文件、工具输出或对话：

```python
from agentscope.sop import SOP, SOPStep, SOPEngine

sop = SOP(name="需求交付", steps=[
    SOPStep(subject="写方案", description="给出技术方案", executor=writer),
    SOPStep(subject="实现", description="完成编码与自测",
            executor=coder, verifier=reviewer, max_attempts=3),
])

engine = SOPEngine(sop)                    # 形如 agent，可传 launch_console / launch_tui
async for event in engine.reply_stream(UserMsg("user", "给 parser 模块加上缓存")):
    ...   # executor/verifier 的全部事件；HITL 挂起后带答案事件再调 reply_stream 恢复
```

- `SOPStep`：executor 以结构化输出交出 handover；verifier（可省略）裁决 `{passed, message}`，
  拒绝时 message 原样回传重试，至 `max_attempts` 后该步 FAILED。
- `SOPEngine`：`SOP_STEP_STARTED/ENDED` 自定义事件；AWAITING 挂起不持协程；中断不耗预算。
- `SOPStepBase` 可继承自定义步骤（`state_type` 声明扩展状态，持久化往返保留）。
- 详情见 [references/pipeline.md](references/pipeline.md)。

## A2A 远程智能体（v2.0.8）

`A2AAgent` 是 [A2A 1.0 协议](https://a2a-protocol.org/)远程 agent 的客户端适配器：
不继承 `Agent`、无本地模型/工具/推理循环，但提供同风格接口（`reply` / `reply_stream` /
`observe`），可传入 `launch_console` 像本地 agent 一样对话。需安装 `pip install "agentscope[a2a]"`：

```python
import httpx
from a2a.client import A2ACardResolver
from agentscope.agent import A2AAgent
from agentscope.message import UserMsg

async with httpx.AsyncClient() as httpx_client:
    card = await A2ACardResolver(
        httpx_client=httpx_client, base_url="http://127.0.0.1:9999",
    ).get_agent_card()

async with A2AAgent(card) as agent:
    reply = await agent.reply(UserMsg("user", "你好"))
    # 再次 reply 自动复用远端 context_id；A2AAgentState 可持久化续接会话
```

远端 Task 的等待输入/取消/失败映射为 `COMPLETED`/`INTERRUPTED`/`ERROR`，详情见
[references/agent-events.md](references/agent-events.md)。

## 分类器模型 Classifier（v2.0.8+）

`agentscope.classifier` 做**类型化概率判定**：对一份共享输入（文本或 JSON）一次回答多个
命名问题，返回概率化答案而非生成文本。三类问题对应三类答案——二分类给概率、多选一给
选项及概率分布、评分标准给概率加权的期望分：

```python
from agentscope.credential import TypeSafeCredential
from agentscope.classifier import JevClassifierModel, ChoiceQuestion, ScoreQuestion

classifier = JevClassifierModel(credential=TypeSafeCredential(api_key="ts-xxx"))

res = await classifier(
    state="共享输入文本或 JSON",
    questions={
        "topic": ChoiceQuestion(criteria={"tech": "技术问题", "chat": "闲聊"}),
        "severity": ScoreQuestion(criteria=["无关紧要", "一般", "紧急"]),
    },
)
res.content["topic"]     # ChoiceAnswer: choice/confidence/probabilities
res.content["severity"]  # ScoreAnswer: score/confidence/legend/probabilities
```

- 需 `pip install "agentscope[classifier-jev]"`（typesafe-sdk），模型默认 `jev-latest`。
- `TypeSafeCredential` 只服务分类器（`get_chat_model_class()` 抛 NotImplementedError；v2.0.12+
  已注册进 `CredentialFactory`，`list_models()` 返回 `[]`）。
- v2.0.10+ 新增 `OpenAIClassifierModel` 接 OpenAI Decisions API
  （需 `openai>=3.26.0`，默认模型 `gpt-6-luna`，用 `OpenAICredential`）：输入额外支持
  `list[TextBlock | DataBlock]`（图片须 `Base64Source`）；provider 拒答某题时该题返回
  `RefusalAnswer`，不影响同请求其他答案。
- 典型搭配 `ModelRouterMiddleware`：每条 reply 开始时按最新用户消息从
  `ChatModelCandidate(name/model/description)` 候选中选模型换给 `agent.model`，
  结束后恢复；失败或未知候选保持原模型，详情见 [references/middleware-workspace.md](references/middleware-workspace.md)。


## 实时语音 RealtimeAgent（v2.0.8+）

`RealtimeAgent` 是双向流式语音智能体：一侧实时模型、一侧传输（麦克风/扬声器），
中间是话轮状态机。与 `Agent` 不同，没有请求/应答边界——音频持续流入，事件持续从
`reply_stream` 流出（仍是 `AgentEvent` 体系，含工具调用与 HITL 确认）：

```python
from agentscope.agent import RealtimeAgent
from agentscope.realtime import OpenAIRealtimeModel, LocalAudioTransport

model = OpenAIRealtimeModel(model="gpt-realtime-2.1", credential=credential)
agent = RealtimeAgent("Friday", "回答简短。", model)

async with agent:                              # 模型会话
    async with LocalAudioTransport() as t:     # 声卡（需 pip install sounddevice）
        async for event in agent.reply_stream(t):
            print(event)                       # 文本增量 / 工具调用 / 确认请求...
```

- 模型适配器：`DashScopeRealtimeModel`（Qwen-Omni，含 `qwen3.8-omni-flash-realtime`，v2.0.10+）/
  `DashScopeAudioRealtimeModel`（Qwen-Audio，支持文本输入与 smart_turn 端点，含
  `qwen-audio-3.1-realtime-plus`，v2.0.10+）/ `OpenAIRealtimeModel`（GPT Realtime）/
  `GeminiRealtimeModel`（Live API）/ `XAIRealtimeModel`（Grok Voice），
  统一构造 `(model, credential, parameters, model_card)`；
- 非音频输入统一走 `agent.send(...)`：文本轮（str/Msg，先打断进行中的回复）、
  HITL 确认结果（`UserConfirmResultEvent`）、中断（`UserInterruptEvent`）；
- 断线自动重连：provider 关闭会话后，下一句话音触发重连（指数退避，历史 transcript
  拼进 instructions 恢复上下文）；
- 可选本地 VAD（`vad=` 参数，开启时关闭 provider 自身话轮检测）、`TurnAggregator`
  清洗用户话轮、`agent.last_turn_metrics` 查看每轮时延分解；
- 服务化后浏览器可直接语音对话：`POST /realtime/sessions/{id}/offer` WebRTC 协商
  （v2.0.10+），见 [references/middleware-workspace.md](references/middleware-workspace.md)；
- 详情见 [references/realtime.md](references/realtime.md)。

## 消息创建

```python
from agentscope.message import UserMsg, AssistantMsg, SystemMsg, Msg

# 工厂函数（推荐）
msg = UserMsg("user", "你好")
msg = AssistantMsg("Jarvis", "你好！我能帮你什么？")
msg = SystemMsg("system", "系统提示")

# content 自动包装：字符串 → [TextBlock(text=...)]
# ⚠️ 单个裸 ContentBlock 不会被包装——UserMsg("user", TextBlock(...)) 直接抛 TypeError，
# 须写成 content=[block]（v2.0.13+ 明确报错）
```

## Toolkit 和 ToolBase

```python
from agentscope.tool import Toolkit, ToolGroup
from agentscope.tool import Bash, Read, Write, Edit, Glob, Grep  # 内置工具
from agentscope.tool import TaskCreate, TaskGet, TaskList, TaskUpdate  # 任务工具
from agentscope.tool import AskUser  # 多选提问外部工具（v2.0.8+）

# 基本用法
toolkit = Toolkit(tools=[Bash(), Read(), Write()])

# 带 MCP
toolkit = Toolkit(
    tools=[Bash()],
    mcps=[mcp_client],
)

# 带工具组
toolkit = Toolkit(
    tools=[Bash()],  # basic 组
    tool_groups=[
        ToolGroup(
            name="browser",
            description="网页浏览工具",
            instructions="先 navigate 再操作",
            tools=[Navigate(), Click()],
        ),
    ],
)
```

## MCPClient

```python
from agentscope.mcp import MCPClient
from agentscope.mcp import StdioMCPConfig, HttpMCPConfig

# 有状态 HTTP 连接
client = MCPClient(
    name="weather",
    is_stateful=True,
    mcp_config=HttpMCPConfig(url="https://api.weather.com/mcp"),
)
await client.connect()
tools = await client.list_tools()
# ...
await client.close()

# 无状态 HTTP 连接（无需 connect/close）
client = MCPClient(
    name="search",
    is_stateful=False,
    mcp_config=HttpMCPConfig(url="https://search.example.com/mcp"),
)
tools = await client.list_tools()

# StdIO 连接（必须有状态）
client = MCPClient(
    name="filesystem",
    is_stateful=True,
    mcp_config=StdioMCPConfig(command="mcp-server-filesystem"),
)
```

## AgentState

```python
from agentscope.state import AgentState, Task, TaskContext

state = AgentState()
state.context      # list[Msg] — 对话上下文
state.summary      # str | list[TextBlock|DataBlock] — 压缩摘要
state.session_id   # 会话 ID
state.tool_context # ToolContext — 工具缓存和激活的工具组
state.tasks_context # TaskContext — 任务列表
state.permission_context # PermissionContext — 权限上下文
state.middle_context # dict[str, Any] — 中间件跨 reply 存取数据
```

## Workspace（工作区）

```python
from agentscope.workspace import (
    LocalWorkspace, DockerWorkspace, E2BWorkspace,
    K8sWorkspace, OpenSandboxWorkspace, DaytonaWorkspace,  # 后三者 v2.0.4+
    AppleContainerWorkspace, BubblewrapWorkspace,          # 后两者 v2.0.5+
)

# 八种 workspace 都支持内置工具（Bash/Read/Write/Edit/Grep/Glob），只是执行后端不同：
# LocalWorkspace -> 本地；DockerWorkspace -> 容器；E2BWorkspace -> 云沙箱；
# K8sWorkspace -> K8s Pod + PVC 持久化（v2.0.4+）；OpenSandboxWorkspace -> OpenSandbox SDK（v2.0.4+）；
# DaytonaWorkspace -> Daytona 沙箱（v2.0.4+，支持自托管）；
# AppleContainerWorkspace -> macOS 26+ Apple Container CLI（v2.0.5+，Apple Silicon 原生沙箱）；
# BubblewrapWorkspace -> Linux bubblewrap（bwrap）无 daemon 沙箱（v2.0.5+）

# 本地工作区
workspace = LocalWorkspace(
    workdir="/path/to/workspace",
    default_mcps=[mcp_client],
    skill_paths=["/path/to/skills"],
)

async with workspace:
    # workspace 自动 initialize
    agent = Agent(
        name="Assistant",
        system_prompt="...",
        model=model,
        toolkit=Toolkit(),
        offloader=workspace,  # 启用上下文卸载
    )
```

## Agent 结构化输出（v2.0.5+）

`reply` / `reply_stream` 新增 `structured_schema` 参数，传一个 **Pydantic 模型类**，
Agent 会在 ReAct 循环中调用内置的 `GenerateStructuredOutput` 工具产出符合 schema 的结构化结果：

```python
from pydantic import BaseModel

class WeatherReport(BaseModel):
    city: str
    temperature: float

res = await agent.reply(
    UserMsg("user", "杭州天气如何？"),
    structured_schema=WeatherReport,
)
# res.structured_output == {"city": "Hangzhou", "temperature": 25.0}
```

- 不是 `Agent(...)` 构造参数，而是 `reply` / `reply_stream` 的参数。
- 流式获取最终结构化消息需 `reply_stream(..., structured_schema=..., yield_final_msg=True)`。
- `ReActConfig.structured_output_grace_iters`（默认 5）控制超过 `max_iters` 后留给结构化输出的额外迭代数。
- 详情见 [references/agent-events.md](references/agent-events.md)。

## 运行时状态注入（v2.0.5+）

Agent 默认在每轮推理前把**当前墙钟时间、任务状态、上下文压缩临近预警、重复工具错误提醒**
（最后者为 v2.0.8 新增）作为 `HintBlock` 注入 `state.context`（不改 system prompt，
避免破坏 prompt caching）。由 `InjectionConfig` 控制：

```python
from agentscope.agent import Agent, InjectionConfig

agent = Agent(
    name="Assistant",
    system_prompt="...",
    model=model,
    injection_config=InjectionConfig(
        inject_runtime_state=True,   # 默认开启
        timezone="Asia/Shanghai",
        time_interval=0.5,           # 距上次注入超过 0.5 小时再注入时间
        tool_retries_limit=3,        # v2.0.8：同名同参调用连续失败 N 次注入提醒
    ),
)
# 关闭：InjectionConfig(inject_runtime_state=False)
```

约束：`ContextConfig.context_buffer_ratio`（v2.0.8 自 InjectionConfig 迁入，原字段
deprecated 但传值仍生效）必须 < `ContextConfig.trigger_ratio`，否则构造报错。

v2.0.8：`ContextConfig(compression_tool_enabled=True)` 可向 agent 暴露内置
`CompressContext` 工具，配合注入预警让 agent 在任务间隙**自主**压缩上下文（详见
[references/agent-events.md](references/agent-events.md)）。

## 回复错误上报（v2.0.5+）

reply 出错时不再静默崩溃，而是把错误分类后写进 `Msg` 与 `ReplyEndEvent`：

```python
from agentscope.types import ReplyFinishedReason, ErrorType, ErrorInfo

msg = await agent.reply(user_msg)
if msg.finished_reason == ReplyFinishedReason.ERROR:
    print(msg.error.type, msg.error.message)
    # e.g. "rate_limit", "Rate limit or quota exceeded — try again later."
```

- `ReplyFinishedReason` 新增 `ERROR`（原 `COMPLETED/INTERRUPTED/EXCEED_MAX_ITERS`）。
- `ErrorType` 按 HTTP 语义分类：`authentication(401)` / `permission(403)` / `rate_limit(429)` /
  `invalid_request(400/422)` / `upstream(5xx)` / `connection` / `internal` / `setup`（服务化
  装配期失败，v2.0.8+）/ `unknown`。
- `ErrorInfo.message` 是通用文案，不泄露原始异常/密钥。
- 服务化（`create_app`）的 SSE 流也会合成 `finished_reason=ERROR` 的 `ReplyEndEvent`。

## 全局配置

### set_id_factory — 自定义 ID 生成策略（v2.0.3+）

所有 AgentScope 实体（Agent / Session / Credential / Msg 等）的 ID 默认用 `uuid.uuid4().hex`。
顶层 `agentscope.set_id_factory()` 可在启动时替换为任意无参 callable，用于接入 UUIDv7、
雪花 ID、带前缀的业务 ID 等：

```python
import agentscope

# 换成 UUIDv7（需自行安装/实现 uuid7）
agentscope.set_id_factory(lambda: uuid7().hex)
```

注意：
- **安全相关 token 不受影响**（如 gateway token、Redis 锁 token），始终用 `uuid.uuid4().hex`。
- 只需在程序启动时调用一次，全局生效。

### set_timestamp_factory — 自定义时间戳生成策略（v2.0.8+）

与 `set_id_factory` 对应，顶层 `agentscope.set_timestamp_factory()` 替换所有实体
（Msg / Event / ModelResponse / Task 等）`created_at`/`finished_at` 时间戳的生成方式
（默认 `datetime.now().isoformat()`）。v2.0.8 起全部实体统一走该工厂：

```python
import agentscope
from datetime import datetime, timezone

# 全部改用 UTC 时间
agentscope.set_timestamp_factory(lambda: datetime.now(timezone.utc).isoformat())
```

只需在程序启动时调用一次，全局生效。
