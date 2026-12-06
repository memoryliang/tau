# `provider.stream_response` 深入解读（面向 Python 初学者）

> 系列第 5 篇（loop.py 的补充篇）。上一篇见 [loop-module-explained.md](./loop-module-explained.md)。
> 聚焦 `loop.py:76` 的 `async for provider_event in provider.stream_response(...)`，日期：2026-08-18。

## 1. 先拆语法：`async for x in <可迭代物>:`

```python
async for provider_event in provider.stream_response(
        model=model, system=system, messages=messages, tools=tools, signal=signal,
    ):
```

执行顺序分两步：

**第一步：求值 `in` 右边的表达式。** 调用 `provider.stream_response(...)`，得到一个**异步生成器对象**——一张"取货凭证"。此刻**什么网络请求都没发生**，函数体一行都没执行（生成器的惰性本质）。

**第二步：`async for` 反复"取货"。** 每次循环：

1. 向生成器要下一个值——生成器从上次暂停处继续跑，直到撞上下一个 `yield`；
2. 期间若要等网络数据就异步等待（不阻塞线程）；
3. 交出的值绑定给 `provider_event`，执行循环体（loop.py 里的 `isinstance` 翻译链）；
4. 回到 1，直到生成器 `return`（取完了）。

画面：**厂商层生成器吐一个事件 → 主循环翻译转发一个 → 厂商层再吐下一个**，两层像流水线上的两个工人，全程没有"下载完再处理"的环节。

## 2. `provider` 是什么？

满足 `ModelProvider` 协议的任意对象（`tau_ai/provider.py:21-34`）：

```python
class ModelProvider(Protocol):
    """Provider-neutral interface for streaming model responses."""

    def stream_response(
        self,
        *,
        model: str,
        system: str,
        messages: list[AgentMessage],
        tools: list[AgentTool],
        signal: CancellationToken | None = None,
    ) -> AsyncIterator[ProviderEvent]:
        ...
```

鸭子接口（`Protocol`）：任何类只要有这个签名的方法就能当 `provider` 用。`tau_ai` 包里的具体实现：

| 文件 | 对接的厂商 |
|---|---|
| `anthropic.py` | Anthropic（Claude） |
| `google.py` | Google（Gemini） |
| `mistral.py` | Mistral |
| `openai_compatible.py` | OpenAI 及一切兼容 OpenAI 接口的服务 |
| `openai_codex.py` | OpenAI Codex |
| `fake.py` | **假 provider**（测试用，不发真请求） |

适配器架构的意义：`loop.py` 只认协议，换模型 = 换 `provider` 对象，主循环一行不改。

## 3. `stream_response` 里面到底干了什么？

以 `AnthropicProvider`（`anthropic.py:52-236`）为例。本质：**发一个 HTTP 请求给 Anthropic API，把返回的字节流实时翻译成 `ProviderEvent` 不断吐出**。

### 3.1 小语法：同步的壳，异步的芯

```python
    def stream_response(self, *, ...) -> AsyncIterator[ProviderEvent]:   # 注意：没有 async！

        async def iterator() -> AsyncIterator[ProviderEvent]:
            ...真正的实现（里面全是 yield）...

        return iterator()
```

`stream_response` 本身**不是 `async def`**：内部定义真正的异步生成器 `iterator` 并返回。调用时立刻返回生成器对象，此刻还什么都没发生。套壳写法让"获取迭代器"零成本、内部可以使用 `yield`。

### 3.2 准备阶段（`anthropic.py:64-81`）：中立类型 → 厂商格式

```python
            payload = _build_messages_payload(
                model=model, system=system, messages=messages, tools=tools, ...
            )
            headers = {..., "x-api-key": self._config.api_key}
            url = f"{self._config.base_url.rstrip('/')}/messages"
```

`_build_messages_payload` 做**反方向翻译**：把中立类型（`AgentMessage`、`AgentTool`）拼成 Anthropic API 要求的 JSON 请求体。loop.py 里看到的是"厂商事件 → 中立事件"的翻译；这里是出发前的"中立数据 → 厂商格式"。每个适配器最重的活就在这两个方向。

### 3.3 发起流式 HTTP 请求（`anthropic.py:87-89`）

```python
                    async with client.stream("POST", url, json=payload, headers=headers) as response:
```

- `client` 是 `httpx.AsyncClient`（Python 主流异步 HTTP 库）。
- **`async with`** 是 `with`（上下文管理器）的异步版：进入时获取资源、离开时**保证清理**（关闭连接）。
- `client.stream(...)`：不等服务器的完整响应，建立连接后**开始读一点就交一点**。整个流式体系的最底层地基。

### 3.4 消费 SSE 数据流（`anthropic.py:132-194`）——最核心的一段

```python
                        async for line in response.aiter_lines():
                            if signal is not None and signal.is_cancelled():
                                return
                            event = _parse_sse_line(line)
                            chunk = _loads_object(event)
                            event_type = chunk.get("type")
                            if event_type == "content_block_start":
                                ...
                            elif event_type == "content_block_delta":
                                ...
```

**SSE（Server-Sent Events）**：Anthropic 等 API 不是返回一个大 JSON，而是持续发送一行行 `data: {...}` 的事件文本。每行是一个带 `type` 字段的小 JSON（`chunk`）。`response.aiter_lines()` 逐行异步读取，按 `type` 分发：

| chunk 类型 | 含义 | 处理 |
|---|---|---|
| `content_block_start`（tool_use） | 一个工具调用块开始了 | 记下工具的 id 和名字（:147-156） |
| `content_block_delta`（text_delta） | 正文新到一小段 | `yield ProviderTextDeltaEvent`（:167），攒进 `content_parts` |
| `content_block_delta`（thinking_delta） | 思考新到一小段 | `yield ProviderThinkingDeltaEvent`（:172） |
| `content_block_delta`（input_json_delta） | **工具参数的 JSON 新到一小片** | 追加进对应的 builder（:178-180） |
| `message_delta` | 快结束了 | 记下 `stop_reason`（:182-187） |
| `error` | 出错 | `yield ProviderErrorEvent` 后 return（:188-194） |

**最反直觉的一点：工具的参数也是碎片化到达的。** 模型要调 `read_file({"path": "a.py"})` 时，参数 JSON 被切成若干 `input_json_delta` 碎片（先来 `{"pa`，再来 `th": "a.py"}`）。代码用 `_AnthropicToolBuilder` 逐片拼接——此时还不能 yield 工具调用事件，参数没拼完整。

### 3.5 收尾：拼装成品（`anthropic.py:196-209`）

```python
                        tool_calls = [
                            builder.build(index) for index, builder in sorted(tool_builders.items())
                        ]
                        for tool_call in tool_calls:
                            yield ProviderToolCallEvent(tool_call=tool_call)

                        yield ProviderResponseEndEvent(
                            message=AssistantMessage(
                                content="".join(content_parts),
                                tool_calls=tool_calls,
                            ),
                            finish_reason=finish_reason,
                        )
                        return
```

流读完后：文字碎片用 **`"".join(列表)`** 拼成完整正文；工具 builder 按 index 排序各拼出完整 `ToolCall`（列表推导式 + `sorted`）；最后把完整 `AssistantMessage` 装进 `ProviderResponseEndEvent` yield 出去。

**这正是 `MessageEndEvent` 能带"完整成品"的答案**——成品在厂商适配器的收尾处组装。

### 3.6 重试与容错（`anthropic.py:83-111, 210-234`）

外面包着 `while True` 重试循环：

- HTTP ≥400：`_should_retry`（:243-246）只在 408/409/429/500/502/503/504 这些**临时性**错误时重试（401 密钥错误重试也没用）。要重试就 `yield ProviderRetryEvent`（→ 上层 `RetryEvent`），指数退避后 `continue`。
- 网络异常（`except httpx.HTTPError`，:210）：只有**还没吐出过任何内容**时才重试（`emitted_content` 标志）——已经显示了半截回答再重发会重复，只能报错。
- 每读一行检查 `signal.is_cancelled()`（:133-134）——用户按 Esc 能及时停。

## 4. 全链路鸟瞰

```
Anthropic 服务器
   │  SSE 字节流：data: {"type":"content_block_delta",...}（一行行）
   ▼
httpx 的 response.aiter_lines()          ← async for（anthropic.py:132）
   │  逐行解析、拼装
   ▼
ProviderEvent 流                          ← yield（anthropic.py:167 等）
   │  provider.stream_response(...)       ← async for（loop.py:76）
   │  isinstance 翻译
   ▼
AgentEvent 流                             ← yield（loop.py:84-107）
   │  harness / UI 消费
   ▼
终端上的打字机效果、工具状态栏……
```

**每一层都是异步生成器，用 `async for` 咬合**——数据像水一样从服务器逐滴流到终端，全程没有一处"攒够了再处理"。`loop.py:76` 那行代码，就是这条河流中间的那道闸门。

## 5. 五个参数回顾

| 参数 | 作用 |
|---|---|
| `model` | 用哪个模型（如 `"claude-sonnet-5"`） |
| `system` | 系统提示词（Anthropic API 里和 messages 分开传） |
| `messages` | **到目前为止的完整对话历史**——模型每轮能"看见"什么全由它决定 |
| `tools` | 可用工具清单（转成 JSON Schema 附在请求里，模型才知道能调什么） |
| `signal` | 取消信号，流式读取中随时检查 |

## 值得记住的 Python 知识点小结

- **惰性求值**：调用生成器函数只拿到"遥控器"，函数体在首次取值时才开始执行。
- **`async with`**：异步上下文管理器，进入获取资源、离开保证清理。
- **SSE**：服务器逐行推送 `data: {...}` 事件文本的协议，是 AI 流式 API 的通用底座。
- **`"".join(parts)`**：拼接大量字符串的标准姿势（比循环 `+=` 高效）。
- **"同步的壳返回异步的芯"**：`def f() -> AsyncIterator` 内部 `return iterator()` 是常见惯用法。
- **builder/累积模式**：碎片化到达的数据（文字、工具参数）先攒后拼，收尾时产出完整对象。
