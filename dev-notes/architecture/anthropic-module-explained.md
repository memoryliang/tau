# `src/tau_ai/anthropic.py` 代码详解（面向 Python 初学者）

> 系列第 6 篇。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)。
> 本文整合 loop.py:76 的执行时机讲解，并完整走读 Anthropic 适配器，日期：2026-08-19。

## 第一部分：`loop.py:76` 的执行机制

### 语法拆解：`async for` 的真身

```python
async for provider_event in provider.stream_response(
        model=model, system=system, messages=messages, tools=tools, signal=signal,
    ):
```

是下面代码的语法糖：

```python
gen = provider.stream_response(model=..., system=..., ...)   # ① 求值右边：只创建生成器对象
while True:
    try:
        provider_event = await gen.__anext__()               # ② 取货：可能要等网络
    except StopAsyncIteration:
        break                                                #    生成器耗尽，循环结束
    <循环体：isinstance 翻译链>                                # ③ 处理这个事件
```

每次"取货"时，生成器从上次冻结处复活、跑到下一个 `yield` 交出事件、再次冻结。数据一个一个流过，不存在"下载完再处理"。

### 三个时刻：何时调用、何时"正式"调用

| 时刻 | 发生什么 | 谁触发 |
|---|---|---|
| **T0**：程序执行 `run_agent_loop(...)` | 只创建生成器 A（loop 自身也是生成器），body 零执行 | 调用方 |
| **T1**：UI 拉动 A，A 复活推进到 `loop.py:76` 这一行 | **`provider.stream_response(...)` 此刻被调用**——动态分派找到具体厂商类的方法，执行 `anthropic.py:52` 的外壳，返回生成器 B。**仍无网络请求** | 外层消费者的拉取 |
| **T2**：`async for` 紧接着第一次拉取 B | **B 的 body 正式启动**（`anthropic.py:63` 的 `iterator()`）：拼 payload → 发 HTTP → 读 SSE → 在 `anthropic.py:127` 碰到第一个 `yield` 交出 `ProviderResponseStartEvent`，冻结 | T1 的下一步 |

T1（调用）与 T2（body 启动）是同一行代码里先后紧挨的两步：**调用 = 造遥控器，取货 = 按下遥控器**。

**每轮重新调用**：`loop.py:76` 位于 `while` 大循环内，每个 turn 都重新走一遍 T1/T2，产生全新生成器、发出全新 HTTP 请求——3 轮任务 = 3 次 `stream_response` 调用，每次带着已增长的 `messages`。跨轮状态全在 `messages` 列表里。

**怎么找到厂商代码**：`provider.stream_response` 在执行那一刻做运行时属性查找——在对象所属的类里找名为 `stream_response` 的方法。`provider` 指向谁由启动时的工厂决定（`provider_runtime.py:46` 的 `create_model_provider` 按 `isinstance` 分发），经 CLI/TUI → session → harness 注入到 `run_agent_loop` 的参数里。

## 第二部分：`anthropic.py` 全文走读

### 文件地图（357 行）

```
1-30    模块头、imports、两个常量
33-246  AnthropicProvider 类（适配器主体）
  36-50   __init__ / aclose     客户端注入与所有权
  52-236  stream_response       核心：外壳 + 异步生成器内芯
  238-241 _get_client           惰性创建 HTTP 客户端
  243-246 _should_retry         重试判定
249-264 _AnthropicToolBuilder   工具参数碎片拼装器
267-298 _build_messages_payload 中立类型 → Anthropic 请求体
301-330 _anthropic_message      单条消息的翻译表
333-338 _anthropic_tool         单个工具的翻译
341-356 三个零信任小工具        SSE 行解析 / JSON 解析 / 字符串提取
```

架构细节：`anthropic.py` 属于 `tau_ai` 包，却从 `tau_agent` 包导入消息和工具类型（:11-12）；而 `loop.py` 反过来从 `tau_ai` 导入协议。两个包**互相引用对方的类型，但从不引用对方的实现**——中立类型是共享语言，模块层面无循环导入。

### 模块头与常量（:1-30）

```python
ANTHROPIC_VERSION = "2023-06-01"
DEFAULT_MAX_TOKENS = 4096
```

- `ANTHROPIC_VERSION`：API 用请求头声明版本（:77），API 升级不破坏旧客户端。
- `DEFAULT_MAX_TOKENS`：**Anthropic API 强制要求传 `max_tokens`**，不传报错——所以必须有兜底常量。

`import httpx`（:9）：Python 最主流的异步 HTTP 客户端库。

### 构造与清理：客户端注入 + 所有权（:36-50）

```python
    def __init__(self, config, *, client: httpx.AsyncClient | None = None) -> None:
        self._config = config
        self._client = client
        self._owns_client = client is None

    async def aclose(self) -> None:
        if self._client is not None and self._owns_client:
            await self._client.aclose()
            self._client = None
```

依赖注入：HTTP 客户端可从外面传入（测试传假客户端），不传就自己造。`_owns_client` 记录所有权——**谁创建，谁负责关闭**。`self._xxx` 下划线前缀 = 内部私有。`aclose` 对应 `ClosableModelProvider` 协议，应用层靠它统一清理。

`_get_client`（:238-241）是**惰性初始化**：第一次真正发请求时才创建客户端。

### `stream_response` 外壳（:52-63, 236）

```python
    def stream_response(self, *, ...) -> AsyncIterator[ProviderEvent]:   # 没有 async
        async def iterator() -> AsyncIterator[ProviderEvent]:
            ...全部实现...
        return iterator()
```

"同步的壳，异步的芯"：调用立即返回生成器，重活都在内芯里。与 T1/T2 直接对应。

### 请求准备（:64-81）

```python
            payload = _build_messages_payload(model=..., system=..., messages=..., tools=..., ...)
            headers = {
                **(dict(self._config.headers or {})),    # 自定义头打底
                "anthropic-version": ANTHROPIC_VERSION,
                "content-type": "application/json",
                "x-api-key": self._config.api_key,
            }
            url = f"{self._config.base_url.rstrip('/')}/messages"
```

- **`{**a, "k": v}` 字典合并**：`**` 把一个字典摊进新字典，自定义头打底、标准头覆盖。`headers or {}` 是 or 兜底（`None` 是假值）。
- `rstrip('/')` 去末尾斜杠防 `//messages`。

### 重试循环与流式请求（:83-89）

```python
            attempt = 0
            while True:
                emitted_content = False
                try:
                    async with client.stream("POST", url, json=payload, headers=headers) as response:
```

`while True` 是重试循环；`client.stream(...)` 流式请求（读一点交一点）；`json=payload` 自动序列化；`async with` 保证关闭连接。

### HTTP 错误分流（:90-125）

- `body.decode(errors="replace")`：非法字节用 � 替换，不崩溃（错误页可能是任意编码）。
- 可重试 → yield 重试事件、指数退避、`continue`；等待中被取消则 `return`。
- 不可重试 → `yield ProviderErrorEvent` 后 `return`。
- `_should_retry`（:243-246）：次数没用完且状态码在 `{408, 409, 429, 500, 502, 503, 504}`（全是临时性错误；401/403 重试无意义）。`in {集合}` 是集合成员判断。

### SSE 消费循环（:127-209）——核心

开播并准备三个累积容器（:127-130）：

```python
                        yield ProviderResponseStartEvent(model=model)
                        content_parts: list[str] = []                         # 正文碎片仓
                        tool_builders: dict[int, _AnthropicToolBuilder] = {}  # 工具拼装台
                        finish_reason: str | None = None
```

**SSE（Server-Sent Events）**：服务器持续推送一行行 `data: {...}` 文本，每行是带 `type` 字段的小 JSON。`response.aiter_lines()` 逐行异步读取（:132）：

| SSE 事件 | 处理（行号） |
|---|---|
| `content_block_start`（tool_use） | 建一个 `_AnthropicToolBuilder`，记下工具 id/名字（:147-156） |
| `content_block_delta`（text_delta） | `content_parts.append(text)` + `yield ProviderTextDeltaEvent`（:162-167） |
| `content_block_delta`（thinking_delta） | `yield ProviderThinkingDeltaEvent`（:168-172） |
| `content_block_delta`（input_json_delta） | **工具参数碎片**追加进 builder（:173-181） |
| `message_delta` | 记下 `stop_reason`（:182-187） |
| `error` | `yield ProviderErrorEvent` 后 return（:188-194） |
| 其他（message_start、content_block_stop、message_stop…） | **静默跳过**（无分支命中） |

惯用法：

- **`setdefault(key, 默认)`**（:151、:175）：get-or-create 一步到位。
- **`_string_or_empty(...) or finish_reason`**（:186）：or 链兜底——新值为空串（假值）就保留旧值。
- 每行检查取消（:133-134）：按 Esc 最多等一行就停。

**为什么工具参数要 builder**：模型输出 `read_file({"path": "main.py"})` 时参数 JSON 碎片化到达（先 `{"pa` 后 `th": "main.py"}`），收到碎片时参数不完整，只能攒。

收尾拼装（:196-209）：

```python
                        tool_calls = [
                            builder.build(index) for index, builder in sorted(tool_builders.items())
                        ]                                   # 按 index 排序保持模型原序
                        for tool_call in tool_calls:
                            yield ProviderToolCallEvent(tool_call=tool_call)
                        yield ProviderResponseEndEvent(     # ← loop.py:97 在等的就是它
                            message=AssistantMessage(
                                content="".join(content_parts),
                                tool_calls=tool_calls,
                            ),
                            finish_reason=finish_reason,
                        )
                        return
```

**`MessageEndEvent` 里"完整成品"的出生地**：正文拼接、参数解析、完整 `AssistantMessage` 组装全在此。`loop.py:98-99` 收到后 append 进历史。

### 网络异常处理（:210-234）

关键在 **`emitted_content` 标志**：只有**一个字都没吐过**才允许重试——已经显示半截回答再重发会重复。每个会吐内容的地方置 True（:156、:165、:171、:181）。`type(exc).__name__`（:223）取异常类名放进诊断数据。

### `_AnthropicToolBuilder`（:249-264）

```python
    def build(self, index: int) -> ToolCall:
        arguments_text = "".join(self.arguments_parts)
        arguments = _loads_object(arguments_text) if arguments_text else {}
        if arguments is None:
            arguments = {"_raw_arguments": arguments_text}     # 坏 JSON 降级为原始文本
        return ToolCall(
            id=self.id or f"tool-call-{index}",                # id 为空就合成
            name=self.name,
            arguments=arguments,
        )
```

三重防御：参数拼完后可能仍不是合法 JSON（截断等）——不崩溃，降级为 `{"_raw_arguments": 原文}` 让模型自行纠正；id 为空合成 `tool-call-{index}`。

### `_build_messages_payload`（:267-298）

```python
    resolved_max_tokens = max_tokens or DEFAULT_MAX_TOKENS          # None/0 → 4096
    if thinking_budget_tokens is not None:
        resolved_max_tokens = max(resolved_max_tokens, thinking_budget_tokens + 1024)
    payload = {
        "model": model, "max_tokens": resolved_max_tokens,
        "stream": True,                        # ← 流式开关
        "system": system,                      # Anthropic：system 与 messages 分开传
        "messages": [_anthropic_message(m) for m in messages],
    }
    if thinking_mode == "adaptive" and thinking_effort is not None:
        payload["thinking"] = {"type": "adaptive", "display": "summarized"}
        payload["output_config"] = {"effort": thinking_effort}
    elif thinking_budget_tokens is not None:
        payload["thinking"] = {"type": "enabled", "budget_tokens": thinking_budget_tokens}
    if tools:
        payload["tools"] = [_anthropic_tool(t) for t in tools]     # 空清单不传这个键
```

- 思考 token 计入 max_tokens，预算 8000 时上限必须 ≥ `8000 + 1024`（给正文留量）。
- `"stream": True` 是整个流式世界的起点。

### `_anthropic_message`（:301-330）—— 消息翻译表（最值得细看）

三个**厂商差异的活标本**：

1. **中立层的 `ToolResultMessage`（role="tool"）在 Anthropic 格式里变成 role="user"** + `tool_result` 内容块，靠 `tool_use_id` 关联（OpenAI 则用独立 role="tool"）。中立层抹平了这类差异——整套适配器存在的意义。
2. **助手的 content 从字符串变成块列表**：文字一块（`text`）、每个工具调用一块（`tool_use`）；中立层的 `arguments` 在这里改名叫 `input`。
3. `is_error: not message.ok`：布尔取反——"成功标志"翻译成"错误标志"。

`isinstance` 分发处理判别联合（与 `loop.py:83` 同手法、反方向）；`raise TypeError` 兜底——不该发生的就大声失败。

### `_anthropic_tool`（:333-338）

`AgentTool` → Anthropic 工具定义格式，几乎直译；`dict(...)` 复制一份避免共享可变引用。

### 三个零信任小工具（:341-356）

```python
def _parse_sse_line(line):  # 只留 "data:" 开头的行；removeprefix + strip
def _loads_object(text):    # json.loads；失败或非字典 → None，不崩溃
def _string_or_empty(value):# 非字符串 → 空串
```

所有 SSE 来的数据都经过消毒——坏 JSON 变 None、非字符串变空串，流程走错误分支而不是抛异常。**网络对面的数据一个字都不能信**。

## 第三部分：一次真实请求的端到端追踪

`messages`（中立格式）：

```python
[UserMessage(content="main.py 有什么 bug？"),
 AssistantMessage(content="我来看看", tool_calls=[ToolCall(id="toolu_01A", name="read_file",
                                                          arguments={"path": "main.py"})]),
 ToolResultMessage(tool_call_id="toolu_01A", name="read_file", ok=True, content="print('hello')…")]
```

**① T1**：`loop.py:76` 被执行到，调用 `stream_response` → 得到生成器 B。
**② T2**：第一次拉取 B，body 启动，`_build_messages_payload` 造出请求体：

```json
{
  "model": "claude-…", "max_tokens": 4096, "stream": true,
  "system": "You are Tau…",
  "messages": [
    {"role": "user", "content": "main.py 有什么 bug？"},
    {"role": "assistant", "content": [
      {"type": "text", "text": "我来看看"},
      {"type": "tool_use", "id": "toolu_01A", "name": "read_file", "input": {"path": "main.py"}}]},
    {"role": "user", "content": [
      {"type": "tool_result", "tool_use_id": "toolu_01A", "content": "print('hello')…", "is_error": false}]}
  ],
  "tools": [{"name": "read_file", "description": "…", "input_schema": {…}}]
}
```

**③** HTTP POST 发出，服务器逐行推送 SSE：

```
data: {"type": "message_start", …}                                  ← 无分支命中，跳过
data: {"type": "content_block_start", "index": 0, …}                ← 跳过（非 tool_use）
data: {"type": "content_block_delta", "delta": {"type": "text_delta", "text": "发现"}}
data: {"type": "content_block_delta", "delta": {"type": "text_delta", "text": "两个问题"}}
data: {"type": "message_delta", "delta": {"stop_reason": "end_turn"}} ← 记下 finish_reason
data: {"type": "message_stop"}                                      ← 跳过
```

**④ 每行对应的事件流向**（两层翻译流水线）：

| SSE 行 | anthropic.py yield | loop.py 翻译后 yield |
|---|---|---|
| （流开始） | `ProviderResponseStartEvent`（:127） | `MessageStartEvent` |
| text_delta "发现" | `ProviderTextDeltaEvent`（:167） | `MessageDeltaEvent` |
| （流结束） | `ProviderResponseEndEvent(message=AssistantMessage(content="发现两个问题"))`（:202） | `MessageEndEvent` + `messages.append`（loop.py:98-100） |

**⑤** `loop.py:120`：`tool_calls` 为空 → 最终答案 → 队列空 → `break` → `AgentEndEvent`。

## Python 知识点小结（本篇新增）

- **`{**a, "k": v}`**：字典展开合并；**`x or 默认值`**：假值兜底链。
- **`dict.setdefault(k, v)`**：get-or-create 一步完成。
- **`"".join(parts)`**：大量字符串拼接的标准姿势。
- **`decode(errors="replace")`**：字节转字符串永不崩溃。
- **`str.removeprefix()`**（3.9+）：安全去前缀。
- **惰性初始化**（`_get_client`）与**资源所有权**（`_owns_client`）：谁创建谁关闭。
- **防御性解析三件套**：坏 JSON→None、非字符串→空串、未知类型→显式异常——网络数据零信任。
