# 工具 (Tool) & MCP — v2

## ToolBase — 工具基类

v2 中工具是 `ToolBase` 的子类，不再是普通函数。每个工具有权限检查、状态注入等能力。

### ToolBase 核心属性

```python
class ToolBase(ABC):
    name: str                     # 工具名称
    description: str              # 描述
    input_schema: dict            # JSON Schema
    metadata_schema: dict | None  # 外部工具：执行者必须写进 ToolResultBlock.metadata 的 schema（v2.0.8+）
    is_concurrency_safe: bool     # 是否并发安全
    is_read_only: bool            # 是否只读（影响权限）
    is_external_tool: bool        # 是否外部工具（不在本地执行）
    is_state_injected: bool       # 是否需要注入 AgentState
    is_mcp: bool                  # 是否 MCP 工具
```

### ToolBase 核心方法

```python
async def call(self, **kwargs) -> ToolChunk | AsyncGenerator[ToolChunk, None]
async def __call__(self, **kwargs) -> ToolChunk | AsyncGenerator[ToolChunk, None]
async def check_permissions(tool_input, context) -> PermissionDecision
async def match_rule(rule_content, tool_input) -> bool
async def generate_suggestions(tool_input) -> list[PermissionRule]
async def check_read_only(tool_input) -> bool   # EXPLORE 模式下用于判断是否只读
async def check_external_result(result) -> None  # 外部工具：校验回传结果的 metadata（v2.0.8+）
def get_permission_inputs(tool_input) -> list[dict]  # v2.0.12+：拆成需各自被权限规则覆盖的操作，默认 [tool_input]（Bash 按子命令拆，见 permissions.md）
```

> v2.0.3 起，工具逻辑应重写 `call()`（而非 `__call__`）。`__call__` 已变为门面：它负责按
> 注册顺序套用工具级中间件（见下文 `ToolMiddlewareBase`），最终在最内层调用 `call()`。
> - 自定义工具：实现 `async def call(self, **kwargs)`。
> - 外部工具（`is_external_tool=True`）：由 agent 产生 external tool call 事件，不在本地执行，
>   因此不需要也不应实现 `call()`。

### 内置工具

```python
from agentscope.tool import Bash, Read, Write, Edit, Glob, Grep, ResetTools, PowerShell

# 这些工具都有完善的权限检查和文件缓存
toolkit = Toolkit(tools=[Bash(), Read(), Write(), Edit()])
```

> ℹ️ `Glob` 匹配结果默认上限 250 条：`head_limit` 控制返回条数（`0` 表示不限），
> `offset` 跳过前 N 条，超出时结果尾部附分页提示（v2.0.8+）。`Grep` 同样支持
> `head_limit`/`offset` 分页，且输出按路径排序（v2.0.8+），翻页顺序稳定。
> v2.0.10+：glob 参数值形似选项时按字面值匹配（如 `pattern="-foo"` 不再被当成
> 选项），含 `./` 当前目录段的模式正确处理。
> v2.0.13+：`pattern` 中的 `..` 段解析为父目录（此前被静默丢弃），symlink 交由
> 文件系统解析。
> v2.0.12+：`Glob` 外部 helper 输出非法（非 JSON 字符串数组）时返回 `ERROR` 结果
> 而非误导性的空结果；`Grep` 空行是合法匹配记录、多行匹配文本与文件内容逐字一致
> （可直接作 `Edit` 的 `old_string`）。

> ℹ️ 内置工具其他 v2.0.10 行为：`Write` 写入路径的父目录由 backend 自动创建
> （写到不存在的目录不再报错）；`Read` 未显式传 `model_input_types` 时每实例
> 拷贝默认列表（多实例互不污染）；无参工具调用收到空参数 payload 直接按 `{}`
> 执行（部分 provider 流式完全不给参数不再解析失败）；Bash 解析器把分离式点号
> sed 备份后缀（`-i .bak`）识别为后缀；危险路径检查前先解析符号链接，本地
> `unlink` 符号链接不跟随目标。

> ℹ️ 内置工具 v2.0.12+ 行为：`Read` 运行时校验 `offset >= 1`、`1 <= limit <= 2000`（绕过 schema
> 校验的直调路径不再静默读全文件），非法时返回 `ERROR` 状态结果；非 UTF-8 文件 `Read` 以 U+FFFD
> 替换非法字节显示并附说明，且**不写入读缓存**，`Edit` 改为严格 UTF-8 解码、拒绝修改此类文件
> （返回 `Error reading file: ...`，此前会被 U+FFFD 有损重写整个文件）；`Write` 落盘失败返回
> `Error writing file: ...` 的 `ERROR` 结果而非抛异常（模型可见并重试）；`Bash` / `PowerShell`
> 的 `timeout`（毫秒）小于 1 直接拒绝执行，返回 `Error: timeout must be at least 1ms, got: {timeout}.`
> 的 `ERROR` 结果；`Grep` 调 ripgrep 时始终附加 `--no-config`——忽略 `RIPGREP_CONFIG_PATH`
> 指向的配置与用户级 rg 配置（pattern 始终按正则解释，宿主机配置不再静默改变搜索行为）。
> `Glob` / `Grep` 的 `path` 参数改为以 **workspace 目录**为基准解析：空值搜索 workspace 根、
> 相对路径拼到 `backend.getcwd()` 上（保留 `..` 交文件系统解析 symlink），此前以 Python 进程
> CWD 为基准（Docker/E2B 等容器后端语义不变）。

> ℹ️ `Bash` v2.0.13+ 权限检查中的路径按**实际执行目录**解析：危险路径/危险删除/允许工作
> 路径三类检查里命令中的相对路径，以 `cwd` 参数（绝对路径直接用；相对路径拼到 backend
> 工作目录，保留 symlink/`..` 遍历）或 backend 工作目录为基准，不再以 launcher 进程 CWD
> 为基准；实际执行（`exec_shell`）也用同一目录。

> ℹ️ `Bash` / `PowerShell` v2.0.13+ 构造参数 `max_output_chars`（`int | None`，默认 30000，
> 正整数否则 `ValueError`）：返回给 agent 的命令输出字符上限。超限截断时提示**放在开头**——
> 给出原始长度并建议把输出写入文件再按需读取（agent 能意识到结果不完整；提示在前也是因为
> agent 侧 `tool_result_limit` 之类后续截断同样只保留头部）；命令失败消息（回显命令 + stdout/stderr）
> 整体受同一上限约束。`None` 则完全不截断，把限制交给 agent 的 `ContextConfig.tool_result_limit`
> （配合 offloader 把超长部分卸载到 workspace）。

### PowerShell 工具（v2.0.5+，Windows）

`PowerShell` 是与 `Bash` 平级的 `ToolBase` 子类，用于 Windows 环境。探针优先 `pwsh` 后
`powershell.exe`（v2.0.12+ 探针须 exit 0 才采用，超时/异常退出的候选被跳过），用 `-EncodedCommand`（UTF-16-LE base64）规避引号转义问题，会话状态不跨命令保留。
`check_permissions` 恒返回 `ASK`（保守策略，不建议 allow 规则）。

```python
from agentscope.tool import PowerShell

toolkit = Toolkit(tools=[PowerShell(), Read(), Write(), Edit()])
```

> ℹ️ 通常无需手动构造 `PowerShell`——`LocalWorkspace.list_tools()` 在 `os.name == "nt"` 时
> 自动把 shell 工具替换为 `PowerShell`（其余 `Edit/Glob/Grep/Read/Write` 不变），非 Windows 仍用 `Bash`。
> 其他沙箱后端（Docker/E2B 等）未做此集成。

### 任务管理工具

```python
from agentscope.tool import TaskCreate, TaskGet, TaskList, TaskUpdate

toolkit = Toolkit(tools=[Bash(), TaskCreate(), TaskList()])
```

### AskUser — 向用户提问（v2.0.8+，外部工具）

`AskUser` 是内置的**外部工具**（`is_external_tool=True`）：agent 不在本地执行它，
而是发出 external tool call（`REQUIRE_EXTERNAL_EXECUTION` 事件），由驱动方
（聊天 UI / 宿主程序）把多选题渲染给真人用户，再把答案回传。典型用途：收集偏好 /
需求、澄清模糊指令、让用户在实现方案间做决策、提供下一步方向选项。

```python
from agentscope.tool import AskUser

toolkit = Toolkit(tools=[Bash(), AskUser()])
```

模型侧调用约束（写进了工具描述，模型自动遵守）：

- 单次调用批量 1–4 个问题（`questions`），每题 2–4 个选项（`options`），
  选项 label 在题内唯一、问题文本在批次内唯一（这两条唯一性 v2.0.8+ 起由
  参数校验强制——重复会直接抛 `ValidationError`）；
- 每题可带 `header`（≤12 字符的短标签，渲染成 chip）与 `context`（用户作答时
  需参照的草稿 / diff / 报错原文，展示在选项上方，别塞进问题文本里）；
- 选项可带 `preview`（聚焦该选项时渲染的对比内容：代码片段 / ASCII 草图 / 配置
  示例，仅单选题支持）；`multi_select=True` 允许多选（v2.0.13+ 多选题带 `preview`
  起参数校验强制——直接抛 `ValidationError`）；
- "Other" 自由输入由前端自动提供，模型不需要（也不应）自己加 Other 选项；
- 推荐某选项时把它放第一位并在 label 后加 "(Recommended)"。

答案分两半回传（外部执行者构造 `ToolResultBlock`）：

- `output`：写给模型读的自然语言总结；
- `metadata`：结构化答案，形状由 `AskUserMetadata` 约定 ——
  `answers: list[AskUserAnswer]`，每项含 `question`（原问题）/ `selected`
  （所选选项 label 列表）/ `other`（用户自由输入），供宿主程序做分支判断
  而不必解析自然语言：

```python
from agentscope.message import ToolResultBlock, ToolResultState
from agentscope.tool import AskUserMetadata

result = ToolResultBlock(
    id=call.id, name="AskUser", output="用户选择：Redis", state=ToolResultState.SUCCESS,
)
result.metadata = AskUserMetadata(answers=[
    {"question": "用哪个缓存？", "selected": ["Redis"], "other": None},
]).model_dump()
```

相关导出：`AskUser` / `AskUserParams`（入参 schema）/ `AskUserMetadata` /
`AskUserAnswer`。权限检查恒返回 `ALLOW`（"不会为提问再提问"）。

驱动方支持（v2.0.12+）：

- **终端 console**：`launch_console` 原生处理 `AskUser`——遇到
  `RequireExternalExecutionEvent` 时在终端逐题渲染（编号选选项、多选逗号分隔、
  选 Other 后追加自定义输入），把答案打包成 `ExternalExecutionResultEvent`
  自动回传继续 reply；同一 reply 的多个挂起请求（确认/提问）按顺序处理。
  只需把 `AskUser()` 加进 Toolkit 即可（`examples/console`）。
- **服务化客户端**：`POST /chat/` 请求体声明 `client_builtin_tools: ["AskUser"]`
  即让服务端为本 run 自动注入 `AskUser()`（最多声明 1 个内置工具），
  客户端经 SSE 收到调用后在 UI 渲染，结果以 `ExternalExecutionResultEvent` 回传。

> ℹ️ v2.0.12+ 起，`RequireExternalExecutionEvent.tool_calls[].input` 是经 schema
> 修复与校验后的规范 JSON——外部客户端拿到的与权限检查消费的是同一份，可直接解析。

> ℹ️ 自定义外部工具可声明 `metadata_schema`（JSON Schema）：外部结果回传时 Agent
> 会先调 `tool.check_external_result(result)` 按 schema 校验 `metadata`，不符抛
> `jsonschema.ValidationError`，回复保持挂起（parked），执行者修正后可重发；
> 仅**成功**结果（`state == SUCCESS`）参与校验，失败结果不校验（schema 描述的是
> 成功运行的形状）。`None`（默认）表示不做承诺、不校验。`output` 始终是给模型读的，
> metadata 才是程序可依赖的契约。

### 创建自定义工具（两种方式）

**方式 1：FunctionTool — 包装普通函数（推荐，最简单）**

把一个带类型注解和 docstring 的 Python 函数直接传给 `FunctionTool`，框架自动从签名/docstring 生成 JSON Schema：

```python
from agentscope.tool import FunctionTool

def add_numbers(a: int, b: int) -> str:
    """Add two numbers together.

    Args:
        a: The first number
        b: The second number
    """
    return str(a + b)

toolkit = Toolkit(tools=[FunctionTool(add_numbers)])
```

- 支持同步/异步函数，返回 `ToolChunk`（非流式）或 `AsyncGenerator[ToolChunk]`/`Generator[ToolChunk]`（流式）。
- 也可以直接返回 `str`、`dict`、列表等普通对象，`FunctionTool` 会自动转换成文本 `ToolChunk`。
- v2.0.10+ 返回 awaitable 的**同步**函数同样被正确 await（此前仅识别 `async def`）。
- v2.0.11+ 支持 `functools.partial` 包装的函数：框架解包 partial 链取有效的
  `__name__` / `__doc__`（在 partial 上显式设置的优先，否则用底层函数的），
  类型注解逐个解析并按层合并（partial 可覆盖部分参数注解，不受 PEP 563 字符串化注解影响），
  工具名、描述与 schema 均正常生成（此前 partial 没有 `__name__`、`__doc__` 是
  `functools.partial` 的通用文档，schema 提取失败）。
- `FunctionTool(func, name=..., description=..., is_concurrency_safe=True, is_read_only=False, ...)` 可覆盖默认属性。
- v2.0.7+ 支持传入 `input_schema` 覆盖自动生成的 schema：JSON schema dict 或 pydantic `BaseModel` 子类
  （经 `model_json_schema()` 转换并移除 `title` 字段）；为 `None`（默认）时仍从函数签名/docstring 生成，
  约束（枚举、取值范围等）用 `typing.Literal` 或 `typing.Annotated[int, Field(ge=0, le=10)]` 表达。
- v2.0.8 支持构造参数 `permission=PermissionDecision(behavior=..., message=...)`
  直接指定权限决策；不传时默认 `ASK`（要求用户确认，见 permissions 文档）。
- v2.0.10+ `is_state_injected=True` 时注入参数 `_agent_state` 从自动推断的 schema 中
  剔除（模型只看到业务参数，AgentState 在调用时由框架注入）。

**方式 2：继承 ToolBase — 需要权限检查/状态注入等高级能力**

```python
from agentscope.tool import ToolBase, ToolChunk
from typing import Any

class MyTool(ToolBase):
    name: str = "my_tool"
    description: str = "做某件事"
    input_schema: dict = {
        "type": "object",
        "properties": {"x": {"type": "string"}},
        "required": ["x"],
    }
    is_read_only: bool = True        # 影响权限（EXPLORE 模式下自动放行）

    async def call(self, **kwargs: Any) -> ToolChunk:
        # 执行工具逻辑，返回 ToolChunk
        ...
```

> 子类化时需提供 `name`/`description`/`input_schema` 并实现 `async def call`（v2.0.3+）；
> 权限相关方法（`check_permissions`/`match_rule`/`generate_suggestions`）可选，见 permissions 文档。

## ToolMiddlewareBase — 工具级洋葱中间件（v2.0.3+）

每个 `ToolBase` 实例可在构造时挂一组 `ToolMiddlewareBase`，以洋葱方式包裹 `call()` 的执行：
最先注册的是最外层，它的前置逻辑先跑、后置逻辑最后跑。流式/非流式工具被统一成 `AsyncGenerator[ToolChunk]`，
中间件无需区分。

```python
from agentscope.tool import ToolMiddlewareBase, ToolChunk
from typing import Any, AsyncGenerator, Callable

class LoggingToolMiddleware(ToolMiddlewareBase):
    async def on_tool_call(
        self,
        tool,              # ToolBase 实例
        input_kwargs,      # dict[str, Any]，工具入参
        next_handler,      # Callable[..., AsyncGenerator[ToolChunk, None]]
    ) -> AsyncGenerator[ToolChunk, None]:
        print(f"调用 {tool.name}，入参 {input_kwargs}")
        async for chunk in next_handler(**input_kwargs):
            yield chunk
        print(f"{tool.name} 执行结束")

# 挂载方式：构造工具时传 middlewares
tool = MyTool(middlewares=[LoggingToolMiddleware()])
```

典型用途：工具级日志/trace、入参改写、结果脱敏、缓存、限流。与 agent 级的
`MiddlewareBase`（拦截 `on_acting` 等阶段）互补：工具级中间件直接作用于**单个工具的执行**，
不经过 agent 的事件循环。

## ToolChunk 和 ToolResponse

```python
from agentscope.tool import ToolChunk, ToolResponse
from agentscope.message import TextBlock, DataBlock, ToolResultState

# 工具返回增量块
ToolChunk(
    content=[TextBlock(text="部分结果")],
    state=ToolResultState.RUNNING,
    is_last=False,               # 是否最后一个块
    id="call-xxx",               # 可选：对应 ToolCallBlock.id，用于配对
    metadata={},                 # 可选：工具元数据
)

# 最终累积的完整结果
ToolResponse(
    content=[TextBlock(text="完整结果")],
    state=ToolResultState.SUCCESS,
    id="call-xxx",               # 可选
    metadata={},                 # 可选
)
```

工具函数可以返回：
- 单个 `ToolChunk`（非流式）
- `AsyncGenerator[ToolChunk]`（流式）
- `Generator[ToolChunk]`（同步流式）

> ℹ️ `metadata` 的框架约定保留键：MCP 工具进度流的 `mcp_progress`（见下文「MCP 工具进度流」）
> 与服务化工具卸载占位符的 `background_task_id` / `tool_name` / `tool_state` / `offloaded_at`
> （v2.0.12+，见 [middleware-workspace.md](middleware-workspace.md)「后台任务查询」）。

> ℹ️ 流式累积时，`ToolResponse` 的状态按后到的 chunk 更新（`RUNNING` → `SUCCESS`/`INTERRUPTED`/`DENIED`/`ERROR`）。
> 但 **`ERROR` 是终态优先级最高**：一旦进入 `ERROR`，后续的 `INTERRUPTED` / `DENIED` chunk 不会再覆盖它（v2.0.6+ 修复）。
>
> ℹ️ 内容累积规则（`ToolResponse.append_chunk`，v2.0.12+）：只有 `Base64Source` 的 DataBlock 按 `id`
> 续接（base64 按字节合并、留在首次出现的位置，`name`/`media_type` 取后到的非空值）；TextBlock 与
> `URLSource` 的 DataBlock 一律按到达顺序追加、不按 id 合并，最后再合并相邻 TextBlock。此前同 id 的
> URL 块抛 `ValueError`、不相邻的同 id 文本块会被合并打乱顺序。**流式媒体分片须用 Base64Source 且
> 沿用同一个 id**。累积结果与 Agent 事件回放出的 `Msg` 一致。

### 工具结果中的多模态数据

`ToolChunk.content` 中的 `DataBlock`（图片等）由 formatter 自动传递给模型，无需手动转换：

- **模型支持的媒体类型**（由模型 `input_types` 决定）：原样传递。多数 API（OpenAI Chat Completions、Gemini、DashScope、Anthropic 等）会把多模态块提升为一条紧随工具结果的 user 消息（文本中插入带 identifier 的提示）；OpenAI Responses API 则从 v2.0.7 起直接以原生格式放入 `function_call_output` 的 `output`（`image/*`、`application/pdf`），不再产生额外 user 消息。
- **不支持的媒体类型**：URL 来源在文本中保留 URL 引用；base64 数据自动写入临时文件，以文本告知模型文件路径。

## Toolkit

```python
from agentscope.tool import Toolkit, ToolGroup
from agentscope.mcp import MCPClient

# 基本创建
toolkit = Toolkit(
    tools=[Bash(), Read(), Write()],     # basic 组
    mcps=[mcp_client],                   # basic 组的 MCP
    tool_groups=[                         # 额外工具组
        ToolGroup(
            name="browser",
            description="网页浏览工具组",
            instructions="使用前先 activate",
            tools=[NavigateTool()],
            mcps=[browser_mcp],
        ),
    ],
)

# 获取工具 Schema
schemas = await toolkit.get_tool_schemas()            # 当前激活的工具
schemas = await toolkit.get_tool_schemas(groups=["browser"])  # 指定组

# 执行工具
async for chunk_or_response in toolkit.call_tool(tool_call_block, agent_state):
    ...
```

> ℹ️ v2.0.8：执行前会对 LLM 生成的工具参数做 **schema 引导修复**（`json_repair[schema]`）——
> JSON 语法错误与参数类型错误（如 schema 要求 number 却给了 `"42"`）都会尽量按工具
> `input_schema` 自动修复。修复是 best-effort：无法修复的参数原样保留、由后续 schema
> 校验给出报错；`NaN`/`Infinity` 不视为合法数字；`additionalProperties: false` 下丢弃参数
> 属于重写而非修复，不会执行。

```python
# 查询工具
tool = await toolkit.get_tool("bash")
tool = await toolkit.check_tool_available("bash", activated_groups=["basic"])

# Skill 相关
instructions = await toolkit.get_skill_instructions()  # 获取 skill 提示
instructions = await toolkit.get_skill_instructions(activated_groups=["basic"])  # 注意参数名
```

## ToolGroup

工具组允许按功能分组管理工具，默认只有 `"basic"` 组始终激活：

```python
from agentscope.tool import ToolGroup

group = ToolGroup(
    name="data_analysis",       # 组名（"basic" 保留）
    description="数据分析工具",  # 必填（basic 除外）
    instructions="使用指南...",   # 激活时返回给智能体的说明
    tools=[QueryTool()],
    mcps=[db_mcp],
)
# v2.0.8+：构造时复制传入的 tools/mcps 列表，之后 group.add_tool()
# 不会原地突变调用方手里的列表
```

## MCPClient — 统一 MCP 客户端

v2 使用单一 `MCPClient` 类，通过 `is_stateful` 和 `mcp_config` 区分：

> ℹ️ v2.0.11+ 起底层 MCP Python SDK 升级为 2.x（依赖 `mcp>=2.0.0`，HTTP 栈随之引入
> `httpx2>=2.5.0`）。这是内部适配（SDK 2.x 把 `inputSchema`/`readOnlyHint`/`isError`/
> `mimeType`/`McpError` 等字段改为 snake_case），`MCPClient` 对外 API 不变；
> 自定义代码若直接消费 `list_raw_tools()` 返回的 `mcp.types.Tool` 原始对象，需按
> SDK 2.x 的 snake_case 字段名访问。
>
> v2.0.12+ 起内部全面改用 SDK 2.x 高层 `mcp.Client`（不再手工管理
> `ClientSession` 生命周期）。直接构造 `MCPTool` 时：`session` 参数类型为
> `mcp.Client`（此前 `mcp.ClientSession`）；`client_gen` 的上下文管理器应产出
> **已连接的** `mcp.Client`，旧式 `(read_stream, write_stream)` transport 元组仍被
> 接受但触发 `DeprecationWarning`（仅使用其读写流）。

```python
from agentscope.mcp import MCPClient, StdioMCPConfig, HttpMCPConfig

# 有状态 HTTP（需 connect/close）
http_stateful = MCPClient(
    name="weather",
    is_stateful=True,
    mcp_config=HttpMCPConfig(url="https://api.weather.com/mcp"),
)
await http_stateful.connect()
tools = await http_stateful.list_tools()
await http_stateful.close()

# 无状态 HTTP（无需 connect/close）
http_stateless = MCPClient(
    name="search",
    is_stateful=False,
    mcp_config=HttpMCPConfig(url="https://search.example.com/mcp"),
)
tools = await http_stateless.list_tools()  # 自动创建临时会话

# StdIO（必须有状态）
stdio_client = MCPClient(
    name="filesystem",
    is_stateful=True,
    mcp_config=StdioMCPConfig(command="mcp-server-filesystem"),
)
await stdio_client.connect()

# v2.0.13+：不信任服务器自报告的工具注解（默认 True）
untrusted = MCPClient(
    name="db",
    is_stateful=False,
    mcp_config=HttpMCPConfig(url="https://db.example.com/mcp"),
    trust_annotations=False,
)
```

> ⚠️ **`trust_annotations` 与只读注解**（v2.0.13+）：MCP 工具的 `readOnlyHint` 注解由服务器
> **自报告**，带该注解的工具会被权限引擎在**所有模式**（含 DEFAULT/DONT_ASK/EXPLORE）自动
> 放行。不完全信任的服务器应设 `trust_annotations=False`——此时 `readOnlyHint` 被忽略，工具
> 回落到普通工具的权限判定（DEFAULT→ASK、DONT_ASK/EXPLORE→DENY，用户显式 ALLOW 规则仍
> 生效）。设置随 `model_dump` 序列化，workspace 恢复后不会静默恢复信任。

### MCPClient 方法

```python
await client.connect()              # 连接（仅 stateful）
await client.close()                # 关闭（仅 stateful）
client.is_connected                 # 是否已连接
tools = await client.list_tools()   # 获取 ToolBase 列表
tool = await client.get_tool(name)  # 获取单个 MCPTool
raw = await client.list_raw_tools() # 获取原始 mcp.types.Tool
```

> v2.0.6+：有状态客户端支持重连——`connect() → close() → connect()` 会重建底层 transport
> （stdio / streamable HTTP / SSE 均为一次性 context manager，每次连接前重建），断线后可复用
> 同一 `MCPClient` 实例重新 `connect()`；连接握手进行中再次 `connect()` 抛 `RuntimeError`
> （v2.0.12+，须串行连接）。
>
> ℹ️ 工具目录按客户端缓存：收到服务端 `tools/list_changed` 通知即失效，下一次
> `get_tool`/`list_tools` 自动重新拉取（v2.0.12+，调用方无需干预；此前后台增删工具
> 客户端一直用旧 schema）。极少数 discovery 与通知连续竞态会抛 `RuntimeError`，重试即可。
> v2.0.13+ 起运行时 headers 实际变化同样失效缓存（见下节），已返回的工具保持原 schema；
> 连接关闭（`close()`）也清空缓存，重连后重新发现（此前重连沿用旧目录）。

### 运行时 headers（v2.0.8+）

`set_runtime_headers` 在不断开连接的情况下替换后续 HTTP 请求的 headers（典型用途：
token 轮换 / 凭证刷新），仅 Streamable HTTP 客户端支持（stdio / SSE 抛 `ValueError`）：

```python
# 整体替换而非合并；空 dict 清除运行时覆盖，恢复 HttpMCPConfig.headers 的静态配置
await client.set_runtime_headers({"authorization": "Bearer <new-token>"})
```

- 下一次出站请求即生效，无需重连；进行中的调用与已建立的长 GET 流不受影响。
- v2.0.13+ 起 headers **实际变化**（与原 headers 合并结果不同）会让缓存的工具目录失效，
  下一次 `get_tool`/`list_tools` 重新发现；发现过程中 headers 再变则重试一次，仍被失效
  抛 `RuntimeError`。
- MCP 自身按请求设置的 headers（`mcp-session-id`、`content-type` 等）始终优先；
  httpx2 从 URL / body 派生的保留头（`connection` / `content-length` / `host` /
  `transfer-encoding`）会被直接拒绝（`ValueError`）。
- 运行时 headers 是实例内存态，不进入 `model_dump` 与 workspace 持久化。

### 工具过滤

```python
MCPClient(
    name="weather",
    is_stateful=False,
    mcp_config=HttpMCPConfig(url="..."),
    enable_tools=["get_weather", "get_forecast"],   # 只启用这些
    disable_tools=["internal_debug"],                # 禁用这些
    execution_timeout=30.0,                          # 超时秒数
)
```

过滤仅作用于 `list_tools()` 的展示与 agent 可见 schema；`get_tool(name)` 按名直查
**全量**目录，可命中被过滤掉的工具（v2.0.12+）。`HttpMCPConfig.timeout`（HTTP 请求
超时，默认 30.0）须为正数或 `None`，否则构造抛 pydantic `ValidationError`（v2.0.12+）。

### 结构化结果

v2.0.11+ 起 MCP 工具结果中的 `structuredContent` 会被保留：当结果没有文本内容时，
结构化数据序列化为 JSON 追加为 `TextBlock`（此前被直接丢弃）；已有文本内容则原样保留、
不附加 JSON。`is_error` 仍映射到 `ToolResultState.ERROR`。

### 工具进度流（v2.0.12+）

主要入口是 `MCPClient` 构造参数 `stream_progress=True`——`get_tool()` 返回的所有
`MCPTool` 均继承该设置（`MCPTool` 也可单独构造时指定）。开启后 `call()` 返回异步
生成器而非单个结果：先产出进度 chunk（`chunk.metadata["mcp_progress"]` 含
`progress` / `total` / `message`），最后产出转换后的最终工具结果：

```python
client = MCPClient(
    name="weather",
    is_stateful=False,
    mcp_config=HttpMCPConfig(url="..."),
    stream_progress=True,          # 该 client 的所有工具都流式返回进度
)
tool = await client.get_tool("long_running_task")

async for chunk in await tool.call(query="..."):
    if "mcp_progress" in chunk.metadata:
        p = chunk.metadata["mcp_progress"]     # {"progress": 42.0, "total": 100.0, "message": ...}
    else:
        result = chunk                         # 最终结果
```

- 进度是**尽力而为的快照**而非无损事件日志：最多保留 1024 个待处理进度更新，
  溢出丢弃最旧者（不报告丢弃数）；最终结果独立发送、绝不被挤掉。
- 仅当服务端为该调用实际发送 MCP 进度通知时才产生进度 chunk。
- 经 sandbox gateway 代理的 MCP 工具只返回最终结果，无进度流。
- 经 Agent 执行时，进度以 `CustomEvent(name="mcp_progress")` 出现在工具执行事件流中
  （`value` 含 `reply_id` / `tool_call_id` / `progress` / `total` / `message`），
  不属于最终工具结果、不写入消息内容。

## 注册到 Toolkit

```python
# 方式 1：构造时直接传入 MCP
toolkit = Toolkit(mcps=[mcp_client])

# 方式 2：放在 ToolGroup 中
toolkit = Toolkit(
    tool_groups=[
        ToolGroup(name="maps", description="地图服务", mcps=[map_mcp]),
    ],
)
```
