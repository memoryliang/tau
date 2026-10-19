# `src/tau_ai/openai_compatible.py` 代码详解（面向 Python 初学者）

> 系列第 11 篇。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)、[anthropic](./anthropic-module-explained.md)、[harness](./harness-module-explained.md)、[session](./session-module-explained.md)、[tau_ai 包导读](./tau-ai-package-explained.md)、[tau_ai 基础设施](./tau-ai-infra-explained.md)。
> 本文讲解全包最大的厂商适配器 `openai_compatible.py`（925 行），日期：2026-10-19。

## 整体作用：一个适配器，两代 API

模块文档字符串（`openai_compatible.py:1-9`）是一份**路线图声明**：

> Most OpenAI-compatible models are served over `/chat/completions`. Newer reasoning models (e.g. `gpt-5.5`/`gpt-5.4` and the `*-codex` family) reject the combination of function tools and `reasoning_effort` on that endpoint and require `/v1/responses` instead. This adapter routes those models to the Responses API at request time while leaving every other model on the original chat-completions path unchanged.

翻译：大多数"OpenAI 兼容"的模型走经典的 **Chat Completions** 端点（`/chat/completions`）；新一代推理模型（`gpt-5.5`、`gpt-5.4` 和 `*-codex` 系）在这个端点上**拒绝**"函数工具 + reasoning_effort"的组合，必须改走新的 **Responses API**（`/v1/responses`）。本适配器在**发请求的那一刻按模型名路由**，其余模型保持老路径不变。

"OpenAI 兼容"是个庞大的阵营：OpenAI 官方之外，DeepSeek、Qwen、Z.ai（智谱）、OpenRouter、Together、vLLM 本地部署……都提供 `/chat/completions` 形状的接口，但每家都有小怪癖（思考开关的参数名不一样、有的不支持某个字段）。所以这个文件一半是"标准协议实现"，另一半是**兼容性补丁集**。925 行里真正的"流式 HTTP"只有一份（第 6 节的信封），其余是两套 SSE 解析器、两套请求体构造和一堆防御性小函数。

一张图先立住骨架：

```
stream_response(:72)
   │ 按模型名/config.api 路由
   ├──────────────────────────────┐
   ▼                              ▼
_stream_chat_completions(:98)   _stream_responses(:128)
   │ _build_chat_payload          │ _build_responses_payload
   │ URL: /chat/completions       │ URL: /responses
   │ parser=_ChatStreamParser     │ parser=_ResponsesStreamParser
   └──────────────┬───────────────┘
                  ▼
          _stream(:154) 共享信封
     HTTP + 重试 + 取消 + 事件转发
                  ▼
     7 种 ProviderEvent（包导读篇）
```

## 开场语法：SSE 是什么？（初学者版）

读这个文件前必须懂 **SSE（Server-Sent Events）**——大模型流式响应的标准运输方式。

普通 HTTP 请求是"一问一答"：请求发过去，等半天，一个完整响应回来。但大模型是一个 token 一个 token 吐字的，让用户干等 30 秒再看到全文，体验极差。SSE 的做法：**借 HTTP 的管道，让服务器持续往外滴水**——响应头发完后**连接不断开**，服务器一行一行地写文本，客户端读一行处理一行：

```
HTTP/1.1 200 OK
Content-Type: text/event-stream

data: {"choices":[{"delta":{"content":"你"}}]}

data: {"choices":[{"delta":{"content":"好"}}]}

data: [DONE]
```

三条语法规则：① 每条消息以 `data:` 开头；② 消息之间用**空行**分隔；③ 约定俗成的哨兵值 `data: [DONE]` 表示"说完了"（Chat Completions 有；Responses API 没有，靠终止事件收尾）。

客户端这边的读法就是适配器里的循环（`openai_compatible.py:224-236` 的雏形）：`async for line in response.aiter_lines():` 一行行拿，非 `data:` 行跳过，`data:` 后面的 JSON 解析、分发。

### 真正的难题：工具调用是"拆成碎片"飞过来的

文本流好办——碎片拼起来就行。麻烦的是**工具调用**：模型决定调用 `read_file("main.py")` 时，这段 JSON 参数也是**切成碎片**混在 SSE 流里飞过来的：

```
data: {"choices":[{"delta":{"tool_calls":[{"index":0,"id":"call_1","function":{"name":"read_file","arguments":""}}]}}]}

data: {"choices":[{"delta":{"tool_calls":[{"index":0,"function":{"arguments":"{\"path\":"}}]}}]}

data: {"choices":[{"delta":{"tool_calls":[{"index":0,"function":{"arguments":"\"main.py\"}"}}]}}]}
```

第一片带来 id 和函数名，后面每片追加一小截参数 JSON 字符串（`{"path":` + `"main.py"}` 拼起来才是完整的 `{"path":"main.py"}`）。客户端必须**按 `index` 分桶、把碎片攒起来、流结束时拼装**——这就是 `_ToolCallBuilder` 存在的全部理由。

## 文件地图（925 行）

```
:1-9      模块文档字符串：两代 API 的路由声明
:39       _RESPONSES_ONLY_PREFIXES   必须 Responses API 的模型名前缀
:42-47    _use_responses_api         路由判定函数
:50-279   OpenAICompatibleProvider   主角类
            :56-70     构造 / aclose（客户端所有权）
            :72-96     stream_response：路由器
            :98-126    _stream_chat_completions：老路径准备
            :128-152   _stream_responses：新路径准备
            :154-269   _stream：共享流式信封（全文件心脏）
            :271-279   _get_client / _should_retry
:282-298  _StreamParser（Protocol）  解析器的形状说明
:301-364  _ChatStreamParser          Chat Completions SSE 解析器
:367-467  _ResponsesStreamParser     Responses API SSE 解析器
:470-503  _ToolCallBuilder           老路径的工具调用碎片桶
:506-557  _ResponsesToolCallBuilder  新路径的工具调用碎片桶
:560-610  _build_chat_payload        老路径请求体（compat 开关在此）
:613-648  _apply_chat_reasoning      六种思考格式适配
:655-684  _build_responses_payload   新路径请求体
:687-733  effort 归一化 / 消息翻译 / 工具翻译（新路径）
:736-824  Responses 条目注册/收尾/排序/失败消息等
:827-925  零信任小工具群（_str_or_none、_parse_sse_line、_loads_object…）
```

结构规律和 anthropic 篇如出一辙：**类只管"流"，模块级函数只管"翻译"**——请求体构造、消息翻译、SSE 行解析全是没有状态的纯函数，类的方法薄薄一层做编排。

## 1. 路由层（`openai_compatible.py:39-47`）

```python
_RESPONSES_ONLY_PREFIXES: tuple[str, ...] = ("gpt-5.5", "gpt-5.4")

def _use_responses_api(model: str) -> bool:
    """Return whether ``model`` must be served over the Responses API."""
    normalized = model.strip().lower()
    if "codex" in normalized:
        return True
    return any(normalized.startswith(prefix) for prefix in _RESPONSES_ONLY_PREFIXES)
```

路由判定是一个"字符串嗅探"：模型名去空白、转小写后，**包含 `codex` 字样或以两个新前缀开头**的走 Responses API。两处细节：

- 变量注解 `tuple[str, ...]`——"元素是字符串的元组"，`...` 表示"任意长度"；用元组而非列表是因为这份数据是**常量**，不可变类型防误改；
- `any(...)` 接一个生成器表达式，"任一前缀匹配即为真"——短路求值，命中即停。

另一个路由输入在 `stream_response`（`:82`）：`if self._config.api == "openai-responses" or _use_responses_api(model):`——配置可以直接钉死走哪条路（某些兼容厂商明确要求），否则按模型名自动判断。`or` 短路：配置说了算，配置没说才嗅探。

## 2. 构造与清理（`openai_compatible.py:56-70`）

```python
def __init__(self, config: OpenAICompatibleConfig, *, client: httpx.AsyncClient | None = None) -> None:
    self._config = config
    self._client = client
    self._owns_client = client is None
```

与 `anthropic.py:36-44` 完全同款：配置对象 + 可选注入客户端 + `_owns_client` 所有权标记（谁创建谁关闭；测试可以注入假客户端，`aclose` 时只关自己生的）。`aclose`（`:66-70`）关完还把 `self._client` 置 None，防"关闭后再用"。这是全包五适配器共享的样板，第 6 篇细讲过，不再展开。

## 3. 共享流信封 `_stream`（`openai_compatible.py:154-269`）—— 全文件的心脏

这是本篇最重要的一节。`_stream` 接收**五个参数**：`model`、`url`（去哪）、`payload`（带什么）、`parser_factory`（怎么解析）、`signal`（何时停）——然后包办所有端点**都一样**的部分。文档字符串（`:163-169`）自己总结得很准：

> The per-endpoint differences (SSE chunk handling and final-message assembly) live in the `_StreamParser` produced by `parser_factory`; everything else — HTTP, status/network retries, cancellation, the opening `response_start` event — is identical across endpoints.

### 3.1 同步前厅 + 异步车间

```python
def _stream(self, *, ...) -> AsyncIterator[ProviderEvent]:
    async def iterator() -> AsyncIterator[ProviderEvent]:
        client = self._get_client()
        ...
    return iterator()
```

和 `fake.py`（包导读篇 4.2 节）、anthropic 篇同一个两段式：外层 `def` 是前厅（返回生成器对象，一行业务没跑），内层 `async def iterator()` 是车间（第一次 `async for` 才启动）。

### 3.2 每轮重试：解析器从零开始（`:178-180`）

```python
attempt = 0
while True:
    parser = parser_factory()
```

`while True` 重试循环的第 0 件事：**给这一轮造一个全新的解析器**。为什么？解析器是有状态的（攒文本碎片、攒工具调用碎片）。如果重试时复用上一轮的解析器，上一轮的半截内容会混进这一轮——状态污染。`parser_factory` 是**工厂函数**（传的是 `_ChatStreamParser` 类本身，不带括号；调用 `parser_factory()` 才产生实例）——第 9 篇协议 + 第 10 篇基础设施之外，这是本文件的第一设计支柱：**信封不管解析，解析器不管 HTTP，工厂把它俩临时配对**。

### 3.3 HTTP ≥ 400 分流（`:185-220`）

这一段与 `anthropic.py:90-125` 逐行同构（第 10 篇第 5 节的时间线就是走这里）：

- 可重试（`_should_retry`）→ 算退避 → `yield provider_retry_event(...)` → `attempt += 1` → `wait_for_retry`（被取消则 `return`）→ `continue`；
- 不可重试 → `yield ProviderErrorEvent(message=provider_http_error_message(...))` → `return`。

错误消息的组装交给第 10 篇讲过的 `provider_http_error_message`——适配器自己不拼文案。

### 3.4 逐行转播（`:222-242`）

```python
yield ProviderResponseStartEvent(model=model)

async for line in response.aiter_lines():
    if signal is not None and signal.is_cancelled():
        return

    event = _parse_sse_line(line)
    if event is None:
        continue

    events, stop = parser.feed(event)
    for parser_event in events:
        yield parser_event
    if stop:
        break

if parser.fatal:
    return
for parser_event in parser.finalize():
    yield parser_event
return
```

逐块拆：

- **`response_start` 在确认 HTTP 200 之后、读流之前发**——"厂商接单了"；
- **每行先看取消牌**，再交给 `_parse_sse_line`（`:882-886`：剥掉 `data:` 前缀，非 data 行返回 None 跳过。注意这里用了 `removeprefix`——Python 3.9+ 的现代化去前缀写法，第 10 篇 http.py 的切片写法是老派风格，两种都能用）；
- **`parser.feed(event)` 返回二元组 `(events, stop)`**：一批事件 + "要不要停"。信封只负责把 events 转播出去、收到 stop 就跳出——**解析决策全在 parser，信封无脑执行**；
- **`parser.fatal` 检查（`:238-239`）**：解析器如果已经发过终止性错误事件（比如流中坏 JSON），信封**直接 return、不再调 `finalize()`**——否则 finalize 会拼出一个"看起来正常"的 `ProviderResponseEndEvent`，错误后面跟一个假圆满收尾，下游会懵；
- 正常结束才 `finalize()`：把攒好的工具调用和最终消息一次性补发。

### 3.5 网络异常分支（`:243-267`）

```python
except httpx.HTTPError as exc:
    if not parser.emitted_content and self._should_retry(attempt):
        ...重试...
    yield ProviderErrorEvent(message=str(exc), data={"attempts": attempt + 1})
    return
```

HTTP 状态码错误发生在"收到响应"时；`httpx.HTTPError` 捕获的是**连接层故障**（超时、断连、DNS 失败）。能否重试的判据是**两个条件的与**：

1. **`not parser.emitted_content`**——"还没吐过任何内容"。`emitted_content` 是解析器上的公开标志（协议里声明，`:287`），只要 yield 过一个文本/思考/工具碎片就变 True。为什么这是硬条件？**流式响应无法撤回**：用户已经看到了半截回答，重发请求会从头再答一遍，用户看到重复内容。所以"吐过一个字就不重试"；
2. `_should_retry(attempt)`——重试额度没用完（`:276-279`；`status_code=None` 走网络错误分支，直接放行到额度检查）。

`_should_retry` 的状态码集合在 `_is_transient_status`（`:924-925`）：`{408, 409, 425, 429} or >= 500`——请求超时/冲突/太早/限流和一切服务器端错误算瞬时故障；401（密钥错）、404（模型名错）这类**重试也不会好**的错误不浪费时间。

## 4. `_StreamParser` 协议（`openai_compatible.py:282-298`）

```python
class _StreamParser(Protocol):
    """Per-endpoint SSE handler driven by the shared streaming envelope."""

    emitted_content: bool   # 吐过内容吗？（信封用来判断断流能否重试）
    fatal: bool             # 已经发过终止错误吗？（信封用来决定跳过 finalize）

    def feed(self, event: str) -> tuple[list[ProviderEvent], bool]: ...
    def finalize(self) -> list[ProviderEvent]: ...
```

包导读篇讲的 Protocol 知识直接复用：这是**文件私有的**形状说明（类名带下划线），只约束两个解析器实现；两个属性 + 两个方法。`feed` 吃一行 SSE 数据、吐"事件列表 + 是否停止"；`finalize` 在流结束后补发收尾事件。**协议的注释比代码还长**——`emitted_content`/`fatal` 的语义全靠注释讲清楚，这本身就是文档。

## 5. `_ChatStreamParser`（`openai_compatible.py:301-364`）—— 老路径解析器

### 5.1 家当（`:304-309`）

```python
self.emitted_content = False
self.fatal = False
self._content_parts: list[str] = []                      # 正文碎片桶
self._tool_call_builders: dict[int, _ToolCallBuilder] = {}  # 工具碎片桶，按 index 分桶
self._finish_reason: str | None = None                   # 结束原因（可能分好几片来）
```

### 5.2 `feed`（`:311-347`）

```python
def feed(self, event: str) -> tuple[list[ProviderEvent], bool]:
    if event == "[DONE]":
        return [], True

    chunk = _loads_object(event)
    if chunk is None:
        self.fatal = True
        return [ProviderErrorEvent(message="Provider returned invalid JSON chunk")], True

    choice = _first_choice(chunk)
    if choice is None:
        return [], False
```

四步：哨兵 `[DONE]` → 停；坏 JSON → **fatal**（发错误事件并要求停止——老路径对流中垃圾零容忍）；取 `choices[0]`（usage 尾包等没有 choices 的块 → 安静跳过）；然后从 delta 里分流三种内容：

```python
self._finish_reason = choice.get("finish_reason") or self._finish_reason
delta = choice.get("delta")
if not isinstance(delta, Mapping):
    return [], False
```

`finish_reason` 的 `or` 写法值得看：新值非空就用新值，否则**保留旧值**（`or` 的短路：左边真值直接用左边）。因为有的块带 finish_reason、有的不带，这行实现"有则更新、无则不变"。

```python
content = delta.get("content")
if isinstance(content, str) and content:
    self.emitted_content = True
    self._content_parts.append(content)
    events.append(ProviderTextDeltaEvent(delta=content))

thinking = _thinking_delta_text(delta)
if thinking:
    self.emitted_content = True
    events.append(ProviderThinkingDeltaEvent(delta=thinking))

for tool_call_delta in _tool_call_deltas(delta):
    self.emitted_content = True
    index = int(tool_call_delta.get("index", 0))
    builder = self._tool_call_builders.setdefault(index, _ToolCallBuilder())
    builder.add_delta(tool_call_delta)
```

三路分拣：`content` 字符串 → 正文碎片（转播 + 存档）；思考字段（`_thinking_delta_text` 嗅探三个候选键名 `reasoning_content`/`reasoning`/`thinking`，`:916-921`——不同厂商对"思考内容"起的名字不同，全试一遍）→ 思考碎片；`tool_calls` 列表 → **按 `index` 分桶**交给 builder。`dict.setdefault(index, _ToolCallBuilder())` 是"没有就先造一个空桶"的一步式写法——注意每次调用都会构造一个 `_ToolCallBuilder()` 实例（哪怕桶已存在），微小冗余换来一行 clarity，此处可接受。

### 5.3 `finalize`（`:349-364`）

```python
tool_calls = [builder.build(index) for index, builder in sorted(self._tool_call_builders.items())]
events = [ProviderToolCallEvent(tool_call=tool_call) for tool_call in tool_calls]
events.append(ProviderResponseEndEvent(
    message=AssistantMessage(content="".join(self._content_parts), tool_calls=tool_calls),
    finish_reason=self._finish_reason,
))
return events
```

流结束的收尾三件事：**按 index 排序**拼装工具调用（模型可能并行调多个工具，到达顺序不能保证，`sorted` 恢复模型声明的顺序）；逐个发 `ProviderToolCallEvent`（注意：**完整调用**在最后才发，不是边攒边发）；最后发 `ProviderResponseEndEvent`，附上**完整成品** `AssistantMessage`（正文碎片 join + 全部工具调用）——下游从此不必自己拼碎片。

## 6. `_ResponsesStreamParser`（`openai_compatible.py:367-467`）—— 新路径解析器

Responses API 的 SSE 不是"一个 delta 对象"而是**带 `type` 的事件序列**（`response.output_text.delta`、`response.completed`……），解析器就是一个**按 type 分发的状态机**。

### 6.1 与老路径的四个关键差异

1. **没有 `[DONE]`**：`:378-381` 显式忽略它（`return [], False`）——流的终点是 `response.completed`/`response.incomplete` 终止事件（`:434-436`，记下 status 并要求停止）；
2. **工具调用按 `item_id` 关联**，不是 `index`：`self._tool_call_builders: dict[str, ...]`（`:374`）；
3. **坏 JSON 静默跳过**（`:384-385` 返回空），不像 chat 版那样 fatal——两条路径策略不一致（见第 10 节诚实备注）；
4. **服务端终稿覆盖碎片**：`response.function_call_arguments.done` 事件带着**完整参数**（`:421-425` → `builder.set_final(arguments=...)`），build 时终稿优先于碎片拼接（见 7.2 节）。

### 6.2 `feed` 的分发表

| chunk type（`:391-446`） | 处理 |
|---|---|
| `response.output_text.delta` / `response.refusal.delta` | 正文碎片（refusal=拒答文本也算正文） |
| `response.reasoning_summary_text.delta` / `response.reasoning_text.delta` | 思考碎片 |
| `response.output_item.added` | 注册 function_call 条目（`_register_responses_item`） |
| `response.function_call_arguments.delta` | 按 `item_id` 追加参数碎片 |
| `response.function_call_arguments.done` | 记服务端**权威完整参数** |
| `response.output_item.done` | 终稿回填（`_finalize_responses_item`） |
| `response.completed` / `response.incomplete` | 记 status，要求停止 |
| `response.failed` / `error` | **fatal**：发错误事件并停止 |

`_normalize_finish_reason`（`:794-800`）把 Responses 的 status 翻译回 chat 风格：有工具调用 → `"tool_calls"`；`incomplete` → `"length"`；否则 `"stop"`。统一口径让下游（loop）不用认识两套结束原因。

## 7. 工具调用碎片桶（`openai_compatible.py:470-557`）

### 7.1 `_ToolCallBuilder`（chat 版，`:470-503`）

三个字段 `id`/`name`/`arguments_parts`，`add_delta` 从碎片里**能捞什么捞什么**（id 或 name 每次出现就覆盖，arguments 字符串就追加）。`build`（`:493-503`）是重头戏：

```python
def build(self, index: int) -> ToolCall:
    arguments_text = "".join(self.arguments_parts)
    arguments = _loads_object(arguments_text) if arguments_text else {}
    if arguments is None:
        arguments = {"_raw_arguments": arguments_text}

    return ToolCall(
        id=self.id or f"tool-call-{index}",
        name=self.name,
        arguments=arguments,
    )
```

- 碎片 join 后尝试解析成 dict；**解析失败不扔数据，降级保存**：`{"_raw_arguments": 原始文本}`——模型输出的 JSON 语法有瑕疵时，工具执行层至少还能看到原文、或把"参数解析失败"作为错误结果回给模型（harness 篇第 14 节的"诚实失败"同款哲学：**宁可给下游脏而真的数据，不给干净而假的**）；
- `self.id or f"tool-call-{index}"`：厂商没给 id 就合成一个（ messages 篇讲过 `tool_call_id` 配对是硬约束，缺 id 会让历史回放被厂商拒绝）。

### 7.2 `_ResponsesToolCallBuilder`（`:506-557`）

多两个字段：`output_index`（排序键）和 `arguments_final`（服务端终稿）。`build` 的选择逻辑：

```python
arguments_text = (
    self.arguments_final
    if self.arguments_final is not None
    else "".join(self.arguments_parts)
)
```

**终稿存在就用终稿**（三元表达式），碎片拼接只是没有终稿时的兜底。服务端给的完整参数永远比客户端拼的碎片可信——万一碎片丢了一片，拼出来的 JSON 就是坏的；终稿是服务端担保的。

## 8. 请求体构造（`openai_compatible.py:560-684`）

### 8.1 `_build_chat_payload` 与 `compat` 开关表（`:560-610`）

```python
resolved_compat = dict(compat or {})
supports_store = bool(resolved_compat.get("supportsStore", True))
supports_usage = bool(resolved_compat.get("supportsUsageInStreaming", True))
supports_reasoning_effort = bool(resolved_compat.get("supportsReasoningEffort", True))
max_tokens_field = _string_compat(resolved_compat.get("maxTokensField"), default="max_completion_tokens")
```

`compat` 字典（第 10 篇讲过它是配置里的"逃生舱"）在这里兑现：每个开关 `get(键, 默认值)` + `bool()` 收敛——配置里写了 `{"supportsStore": false}` 的厂商（不支持 store 字段的老网关）就不会收到 `store: false`。开关全景：

| compat 键 | 默认 | 控制什么 |
|---|---|---|
| `supportsStore` | True | 发不发 `store: false` |
| `supportsUsageInStreaming` | True | 发不发 `stream_options.include_usage`（:588-589） |
| `supportsReasoningEffort` | True | 发不发 reasoning 参数 |
| `maxTokensField` | `"max_completion_tokens"` | token 上限字段名（老接口叫 `max_tokens`） |
| `openrouterProvider` | 无 | OpenRouter 的 `provider` 路由偏好原样透传 |
| `zaiToolStream` | 无 | Z.ai 的 `tool_stream: true` 私有开关（:608-609） |

这些键名的出处是 `tau_coding/provider_catalog.py` 的厂商目录（配置驱动，dev-notes 有专篇）。

### 8.2 `_apply_chat_reasoning`：六种思考格式（`:613-648`）

同一个意图（"开/关思考 + 设力度"），六家厂商有六种参数拼法，函数用一连串提前返回（guard clause）逐个认领：

| `thinking_format` / 条件 | 请求体写法 |
|---|---|
| `zai` / `qwen` | `enable_thinking: bool` |
| `qwen-chat-template` | `chat_template_kwargs: {enable_thinking, preserve_thinking: true}` |
| `deepseek` | `thinking: {type: enabled/disabled}` + `reasoning_effort` |
| `openrouter`（或参数名配成 `reasoning.effort`） | `reasoning: {effort}` |
| `together` | `reasoning: {enabled}` + `reasoning_effort` |
| 默认 | `reasoning_effort: "..."` |

没有继承、没有策略类——**一个 if 链解决**。这是"简单优先"的典型取舍：分支数量有限、每支只有两三行、新厂商来了加一个 if 即可；换成策略模式反而多出五个类。`include_reasoning_effort_none` 开关（`:639-640`、`:647-648`）服务一个刁钻场景：有的厂商要求**显式发** `effort: none` 才肯关思考，有的见到 none 反而报错——只能交给配置。

### 8.3 `_build_responses_payload`（`:655-684`）

```python
payload = {
    "model": model,
    "stream": True,
    # Stay stateless: the full transcript is resent every turn, so there is
    # no need for server-side retention. ``store: false`` also keeps the
    # path usable for zero-data-retention orgs, which reject ``store: true``.
    "store": False,
    "instructions": system,
    "input": _messages_to_responses_input(messages),
}
```

两处讲究：**`store: False`**（注释写明双重理由——Tau 每轮重发完整转录、无需服务端存档；零数据留存组织会直接拒绝 `store: true`）和 **`reasoning: {effort, summary: "auto"}`**（`:681`，注释说明 `summary: auto` 是让思考以 delta 事件流出来的开关，与老路径的思考碎片对齐）。`_messages_to_responses_input`（`:697-724`）做消息翻译：assistant 消息被**拆开**——文本是一个 item、每个工具调用各是一个 `function_call` item（参数重新 `dumps` 成 JSON 字符串）；工具结果是 `function_call_output` item 靠 `call_id` 配对。

## 9. 翻译与小工具函数群（`openai_compatible.py:687-925`）

剩余 200 多行是纯函数群，多数一眼即懂，点三个代表：

- **`_message_to_openai`（`:839-857`）**：三种消息 → OpenAI 三形态（user / assistant+tool_calls / role:"tool"）。注意它**没有** anthropic 版那样的 `raise TypeError` 兜底分支——`AgentMessage` 是穷尽联合，类型检查器保证三种都覆盖了；但若将来新增消息类型而此处漏改，运行时会静默返回 `None` 混进请求。这是"静态检查兜底"与"运行时显式报错"的取舍，anthropic 版选了后者（第 6 篇的翻译表）；
- **`_loads_object`（`:889-896`）/ `_first_choice`（`:899-906`）/ `_tool_call_deltas`（`:909-913`）**：第 10 篇讲过的零信任三件套在本文件的内联版——坏 JSON → None、结构不对 → None、逐元素 isinstance 过滤；
- **`_responses_failure_event` / `_responses_error_message`（`:803-824`）**：错误消息提取，又是"有则用、无则给默认文案"的防御式写法。

## 10. 串起来：一次带工具调用的完整流

场景：用户说"看看 main.py"，模型决定调 `read_file`，然后回答。走 chat/completions 路径：

| 时刻 | SSE 侧发生什么 | 适配器产出 |
|---|---|---|
| T0 | loop 调 `stream_response` → 路由判定非 codex/gpt-5.5 → `_stream_chat_completions` | `:82-96` |
| T1 | `_build_chat_payload` 造请求体（`stream: true`、工具清单、思考参数） | `:560-610` |
| T2 | `_stream` 信封 POST `/chat/completions`，HTTP 200 | `:182-184` |
| T3 | yield `ProviderResponseStartEvent` | `:222` |
| T4 | `data: {"delta":{"content":"我先"}}` → 正文碎片 | `ProviderTextDeltaEvent` |
| T5 | `data: {"delta":{"tool_calls":[{"index":0,"id":"call_1","function":{"name":"read_file","arguments":""}}]}}` → 建 0 号桶 | （暂无事件） |
| T6 | `data: {"delta":{"tool_calls":[{"index":0,"function":{"arguments":"{\"path\": \"main.py\"}"}}]}}` → 参数入桶 | （暂无事件） |
| T7 | `data: {"choices":[{"delta":{},"finish_reason":"tool_calls"}]}` → 记结束原因 | （暂无事件） |
| T8 | `data: [DONE]` → `feed` 返回 stop | 跳出循环 |
| T9 | `finalize()`：拼装 `ToolCall(id="call_1", name="read_file", arguments={"path": "main.py"})` | `ProviderToolCallEvent` + `ProviderResponseEndEvent(finish_reason="tool_calls")` |
| T10 | 下游 loop 翻译成 AgentEvent，harness 落账，TUI 显示"正在读取 main.py…" | loop.py:83-101 |

若 T2 失败为 429：走第 10 篇第 5 节的重试时间线（同一份信封代码）。若 T6 之后连接突断：`emitted_content` 已是 True（T4 吐过正文）→ 不重试，发 `ProviderErrorEvent` 收场。

### 诚实备注：三个已知的毛边

读源码时值得知道的三处不一致/空白（不是 bug，是取舍的痕迹）：

1. **usage 只请求不消费**：`_build_chat_payload` 在 `supportsUsageInStreaming` 开启时请求了用量统计（`:588-589` 的 `stream_options.include_usage`），厂商会在流尾发一个只含 usage 的块——但解析器取 `choices[0]` 时它没有 choices、被静默丢弃，全包也没有承载 token 用量的事件类型。**请求了、没人接**；
2. **坏 JSON 策略不一致**：chat 路径流中坏 JSON → fatal 报错终止（`:316-318`）；responses 路径 → 静默跳过（`:384-385`）。两条路径对同样的意外行为不同；
3. **`_message_to_openai` 无运行时兜底**（`:839-857`）：未知消息类型会静默返回 `None`，靠类型检查器保证不会发生；anthropic 版则显式 `raise TypeError`。

## 值得记住的 Python 知识点小结

- **字符串嗅探路由**：`strip().lower()` 后 `in` / `startswith` 判定——简单有效的启发式，代价是新模型名可能漏判。
- **工厂函数注入**：传类本身（`parser_factory=_ChatStreamParser`）、调用时才实例化——每轮重试拿到干净解析器，状态不串。
- **文件私有 Protocol**：`_StreamParser` 只约束本文件的两个实现，形状注释即文档。
- **`or` 保留旧值**：`new or old` 实现"有则更新、无则不变"。
- **`dict.setdefault(key, factory())`**：一步完成"没有就建桶"。
- **`sorted(dict.items())`**：按 key 排序恢复到达顺序丢失的编号顺序。
- **降级而非丢弃**：坏 JSON 参数存进 `{"_raw_arguments": ...}`——脏而真胜过干净而假。
- **终稿优先**：服务端担保的完整数据（`arguments_final`）压过客户端拼的碎片。
- **compat 开关表**：`dict.get(key, default)` + `bool()` 把厂商怪癖变成声明式配置。
- **guard clause 早返回**：if 链逐个认领、提前 return，替代策略模式的轻量方案。
- **`emitted_content` 一次性标记**：流式响应不可撤回，吐过一个字就禁止重试，防用户看到重复输出。
- **`fatal` 与 `finalize` 互斥**：发过终止错误就跳过收尾，不给错误后面垫假圆满。
- **`removeprefix`**：3.9+ 的去前缀写法（对比 http.py 的切片老派风格）。
- **穷尽联合 + 静态检查**：翻译函数不写 else 兜底的底气来自 `AgentMessage` 联合的类型穷尽性。

收个尾。925 行拆完，剩下的其实是一句话：**一份信封 + 两套方言**。HTTP、重试、取消、事件转发只写了一遍（`_stream`）；chat 和 responses 两代 API 的差异被压缩进各自的解析器和请求体构造器；厂商怪癖被压缩进 `compat` 开关和一个 if 链。第 12 篇的 openai_codex.py 会展示同一份"Responses 方言"的另一种独立实现（凭据注入、即时 yield、配额识别），第 13 篇的 google/mistral 则是"chat 方言"的两家变体——读完你会发现，这个文件就是后面三篇的"母本"。
