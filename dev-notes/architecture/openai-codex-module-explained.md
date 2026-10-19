# `src/tau_ai/openai_codex.py` 代码详解（面向 Python 初学者）

> 系列第 12 篇。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)、[anthropic](./anthropic-module-explained.md)、[harness](./harness-module-explained.md)、[session](./session-module-explained.md)、[tau_ai 包导读](./tau-ai-package-explained.md)、[tau_ai 基础设施](./tau-ai-infra-explained.md)、[openai_compatible](./openai-compatible-module-explained.md)。
> 本文讲解 `openai_codex.py`（743 行）——走 ChatGPT 订阅的 Codex 适配器，日期：2026-10-19。

## 整体作用：不靠 API key 的那家

模块文档字符串只有一句：*"OpenAI Codex subscription Responses provider."* 关键词是 **subscription（订阅）**。

上一篇的 `openai_compatible.py` 走 `api.openai.com`，用 API key 按量付费；本文件连的是**完全不同的服务器**——`https://chatgpt.com/backend-api`（`openai_codex.py:35`），也就是 ChatGPT 网页版背后的私有接口，用的是**ChatGPT 订阅身份**（登录态的 Bearer token + 账号 id），不按 token 计费、走订阅额度。顺带一提，模型名带 `codex` 的请求在上一篇会被路由到 Responses API——那是"用 API key 调 codex 模型"；本文件则是"用 ChatGPT 订阅调 codex"，两条路互不相干。

最重要的架构事实：**它与 `openai_compatible.py` 零互相导入**。两者都解析 Responses 格式的 SSE，却是两份平行演化的独立实现——只共享 env 常量、http/http_errors/retry 基础设施和 events 契约（包导读篇说的"复制-变异式复用"）。对比着读这两篇，正好观察"同一个问题，两套取舍"。

| | `openai_compatible.py`（第 11 篇） | `openai_codex.py`（本篇） |
|---|---|---|
| 服务器 | `api.openai.com` 等兼容端点 | `chatgpt.com/backend-api` |
| 身份 | API key（静态字符串） | 订阅 token + 账号 id（**会轮换**） |
| 解析架构 | 信封 + 可替换 parser 对象 | 信封 + 独立异步生成器状态机 |
| 工具调用事件 | finalize 时批量 yield | **完成即 yield** |
| 工具调用 id | `call_id` 即 id | `call_id\|item_id` 复合 id |
| 429 处理 | 一律可重试 | **配额耗尽标记 → 不重试** |
| SSE 解析 | 假定一条 data 一行 | **支持多行 data 聚合** |

## 开场语法：`Callable[[], Awaitable[X]]` 与依赖注入（初学者版）

本篇的钥匙是 `openai_codex.py:46` 这行类型别名：

```python
type OpenAICodexCredentialResolver = Callable[[], Awaitable[OpenAICodexCredentials]]
```

拆开读：`Callable[[], Awaitable[OpenAICodexCredentials]]` 表示"**无参数、调用后返回可等待对象**的东西"——通俗说就是"一个 async 函数，`await` 它能得到凭据"：

```python
async def my_resolver() -> OpenAICodexCredentials:
    token = await refresh_oauth_token()      # 比如去刷新 OAuth token
    return OpenAICodexCredentials(access_token=token, account_id="acc_123")

config = OpenAICodexConfig(credential_resolver=my_resolver)   # 传函数本身，不带括号
```

为什么搞这么一层间接？因为**订阅 token 不是静态的**：它由 OAuth 登录流程签发、会过期、会被刷新——token 从哪来、怎么续，是 ChatGPT 登录模块（`tau_coding/oauth.py`）的事，适配器不该也不想知道。适配器只说："我每次发请求前会 `await credential_resolver()`，你把新鲜凭据给我。"这就是**依赖注入**：把"一个待定步骤"做成参数交出去，由调用方填空。`config` 里存的是**函数本身**（取凭据的**能力**），不是函数结果（某一次的凭据）——每次需要时现取现用，永远新鲜。

对照第 11 篇的 `parser_factory`：那里注入的是"造解析器的工厂"，这里注入的是"取凭据的异步函数"——同一个思想（**传动作，不传结果**）的两次应用。

## 文件地图（743 行）

```
:35       DEFAULT_OPENAI_CODEX_BASE_URL   chatgpt.com/backend-api
:38-43    OpenAICodexCredentials          access_token + account_id
:46       OpenAICodexCredentialResolver   异步凭据解析器类型别名
:49-62    OpenAICodexConfig               配置单（含 resolver）
:65-219   OpenAICodexProvider             主角类
            :68-82    构造 / aclose（标准样板）
            :84-203   stream_response：外壳 + 信封（凭据每轮现取）
            :205-208  _get_client
            :210-219  _should_retry（多一个 body 参数）
:222-260  _ToolCallBuilder                双 id 碎片桶（复合 id 在此）
:263-290  _build_codex_payload            请求体（verbosity/include/parallel）
:293-342  _messages_to_responses_input    消息翻译（input_text 块、msg_N 合成 id）
:345-352  _tool_to_codex                  工具翻译（strict: None）
:355-495  _codex_provider_events          SSE 状态机（全文件心脏）
:498-520  _iter_sse_objects               多行 data 的 SSE 解析器
:523-592  工具追踪三件套：from_item / track / untrack / for_event
:595-623  事件字段提取：item_id / call_id / output_index
:626-676  收尾提取：done 消息文本 / finish_reason / 错误消息
:679-705  _build_codex_headers / _resolve_codex_url
:708-722  _split_tool_call_id / _loads_object
:725-743  _is_retryable_status / _is_terminal_rate_limit（配额识别）
```

## 1. 凭据三件套（`openai_codex.py:38-62`）

```python
@dataclass(frozen=True, slots=True)
class OpenAICodexCredentials:
    """Bearer token and account id required by ChatGPT Codex Responses."""

    access_token: str
    account_id: str


type OpenAICodexCredentialResolver = Callable[[], Awaitable[OpenAICodexCredentials]]


@dataclass(frozen=True, slots=True)
class OpenAICodexConfig:
    credential_resolver: OpenAICodexCredentialResolver   # ← 第一个字段，必填
    base_url: str = DEFAULT_OPENAI_CODEX_BASE_URL
    ...
    originator: str = "tau"
    reasoning_effort: str | None = None
    reasoning_summary: str = "auto"
```

`OpenAICodexCredentials` 是个纯数据快照（frozen + slots，第 10 篇的配置三连），`resolver` 是它的"活期来源"。配置单与 `OpenAICompatibleConfig` 的差异一目了然：**没有 `api_key`**（身份走 resolver）、**没有 `compat` 逃生舱**（对端是 ChatGPT 自家服务，不用适配五花八门的兼容厂商）、超时/重试默认值直接复用第 10 篇的三个 `DEFAULT_OPENAI_COMPATIBLE_*` 常量。`originator: "tau"` 会进请求头，向服务端自报家门。

## 2. `stream_response` 信封（`openai_codex.py:84-203`）

外壳 + `iterator()` 车间的两段式与第 11 篇相同，但车间里有四处 Codex 特有改动：

### 2.1 凭据每轮现取（`:111-117`）

```python
attempt = 0
while True:
    emitted_content = False
    try:
        credentials = await self._config.credential_resolver()
        headers = _build_codex_headers(
            self._config.headers,
            access_token=credentials.access_token,
            account_id=credentials.account_id,
            originator=self._config.originator,
        )
```

对比第 11 篇：那边 headers 在 `while` 循环**外**造一次（API key 恒定不变）；这边在**每轮 attempt 内部**先取凭据再造 headers——重试可能发生在几十秒之后，token 也许已被后台刷新，用旧 token 重试只会再吃一次 401。**"会过期的东西，用前现取"**是处理凭据的通用纪律。

还有一个连锁设计：`await credential_resolver()` 写在 `try` 块**里面**——resolver 是外部注入的代码，可能抛任何异常（网络失败、登录过期、文件读不到），不能让它炸穿适配器。

### 2.2 双保险的异常面（`:174-201`）

```python
except httpx.HTTPError as exc:
    if not emitted_content and self._should_retry(attempt):
        ...重试...
    yield ProviderErrorEvent(message=str(exc), data={"attempts": attempt + 1})
    return
except Exception as exc:  # noqa: BLE001 - provider errors are surfaced as events
    yield ProviderErrorEvent(message=str(exc), data={"attempts": attempt + 1})
    return
```

第一个 `except` 与第 11 篇同款（网络错误 + 没吐过内容才重试）。第二个 `except Exception` 是全包唯一的"裸接一切"：resolver 或任何未预料环节抛的异常，一律转成 `ProviderErrorEvent` 收场，而不是让异常撕毁事件流。`# noqa: BLE001` 是给 lint 工具的留言："我知道 blanket except 通常是坏味道，这里是故意的"——**把'错误转成事件'的架构决定贯彻到最后一环**（包导读篇 3.5 节）。注意它**不重试**：来路不明的异常，原因未知，重试是赌博。

### 2.3 `emitted_content` 降级为局部变量（`:109`、`:166-172`）

第 11 篇里这个标志住在 parser 对象上；本篇没有 parser 对象（解析是独立异步生成器），所以它就是个**局部变量**，在转播循环里就地更新：

```python
async for event in _codex_provider_events(response, signal=signal):
    if isinstance(event, ProviderTextDeltaEvent | ProviderToolCallEvent):
        emitted_content = True
    yield event
```

这行还藏了一个 3.10+ 的新语法：**`isinstance` 直接接受联合类型**——`isinstance(x, A | B)` 等价于旧写法 `isinstance(x, (A, B))`，更贴近类型标注的读法。

### 2.4 `_should_retry` 多吃一个 body（`:210-219`）

```python
def _should_retry(self, attempt: int, *, status_code: int | None = None, body: str = "") -> bool:
    if attempt >= self._config.max_retries:
        return False
    return status_code is None or _is_retryable_status(status_code, body)
```

签名比第 11 篇多一个 `body`——因为 429 要"验尸"（见第 7 节）。这就是适配器层自定义 `_should_retry` 而不放基础设施的原因：**重试策略是每家厂商自己的事**，`retry.py` 只提供"等多久"，不提供"要不要等"。

## 3. `_ToolCallBuilder` 与复合 id（`openai_codex.py:222-260`）

```python
def build(self) -> ToolCall:
    """Build a complete Tau tool call."""
    arguments_text = "".join(self.arguments_parts)
    arguments = _loads_object(arguments_text) if arguments_text else {}
    if arguments is None:
        arguments = {"_raw_arguments": arguments_text}
    item_id = self.item_id or f"fc_{self.call_id}"
    return ToolCall(
        id=f"{self.call_id}|{item_id}",
        name=self.name,
        arguments=arguments,
    )
```

坏 JSON 降级 `{"_raw_arguments": ...}` 与第 11 篇同款（三处复制了这段逻辑——复制-变异式复用的代价之一）。真正的新东西是**复合 id**：`ToolCall.id` 装的是 `"call_id|item_id"` 两个 id 用竖线拼成的字符串。

为什么？回顾 messages 篇：`ToolCall.id` 会被写进转录、下一轮**原样回传**给厂商。Responses API 的历史回传需要**两个** id：`function_call` item 的 `call_id` 字段（配对工具结果用）和 `id` 字段（item 标识用）。而 Tau 的中立消息模型只有一个 `id` 槽位——于是把两个 id 打包进一个字符串，回传时再拆开（`:708-712`）：

```python
def _split_tool_call_id(value: str) -> tuple[str, str | None]:
    if "|" not in value:
        return value, None
    call_id, item_id = value.split("|", 1)
    return call_id, item_id or None
```

`split("|", 1)` 的第二个参数 **maxsplit=1**：只按第一个竖线切一刀（防 id 本身含竖线时切烂）。`item_id or None` 把空字符串收敛成 None。`_messages_to_responses_input` 里翻译 assistant 历史时对每个 tool_call 调它（`:323`）、翻译工具结果时也调它（`:334`）——**打包一次，拆包两次**。兼容性上老历史的 id 可能没有竖线（旧版数据），`if "|" not in value` 分支兜住，整串当 call_id。

`set_arguments`（`:233-235`）也和第 11 篇不同：那边是另开 `arguments_final` 槽位存终稿、build 时二选一；这边**直接把碎片列表整个替换**成 `["终稿"]`——终稿永远赢，连碎片都不留。更粗暴，也更简单。

## 4. 请求体：`_build_codex_payload`（`openai_codex.py:263-290`）

```python
payload = {
    "model": model,
    "store": False,
    "stream": True,
    "instructions": system or "You are a helpful assistant.",
    "input": _messages_to_responses_input(messages),
    "text": {"verbosity": "low"},
    "include": ["reasoning.encrypted_content"],
    "tool_choice": "auto",
    "parallel_tool_calls": True,
}
```

四个 Codex 特有键，逐个说：

- **`instructions` 兜底句**：`system or "You are a helpful assistant."`——空系统提示词时补一句，ChatGPT 后端对空 instructions 不友好。`or` 短路：有就用真的，没有给个无害默认；
- **`text.verbosity: "low"`**：控制输出啰嗦程度的 Codex 私有参数；
- **`include: ["reasoning.encrypted_content"]`**：要求服务端把**加密的思考内容**附在响应里，下一轮随转录回传——模型推理链条的"加密接力棒"，客户端解不开也不用解，只负责搬运；
- **`tool_choice: "auto"` + `parallel_tool_calls: True`**：显式声明"工具自己决定调不调、可以并行调多个"。普通 Responses 端点默认行为已够用，ChatGPT 后端要明说。

消息翻译 `_messages_to_responses_input`（`:293-342`）与第 11 篇同名函数的差异：user 文本要包成 `[{"type": "input_text", "text": ...}]` **块列表**（那边是裸字符串）；assistant 文本要带 `status: "completed"` 和合成 id `msg_0`/`msg_1`（用 `assistant_index` 计数器生成，`:295`、`:318`）——ChatGPT 后端校验 item 结构比标准端点严，缺了就 400。

## 5. 全文件心脏：`_codex_provider_events`（`openai_codex.py:355-495`）

第 11 篇用"信封 + parser 对象"分层；本篇换了一种切法：**解析本身就是一个大异步生成器**，接受 httpx 响应和取消信号，吐出最终事件。没有类、没有协议——就是一串局部状态 + 一个大 if 链。

### 5.1 六件家当（`:360-366`）

```python
content_parts: list[str] = []                    # 正文碎片
tool_calls: list[ToolCall] = []                  # 已完成的工具调用
active_tools: list[_ToolCallBuilder] = []        # 正在组装的工具
tools_by_item_id: dict[str, _ToolCallBuilder] = {}
tools_by_call_id: dict[str, _ToolCallBuilder] = {}
tools_by_output_index: dict[int, _ToolCallBuilder] = {}
finish_reason: str | None = None
```

注意同一个 builder 会被**同时登记进 4 个容器**（1 个列表 + 3 个字典）。为什么？因为后续事件的关联字段不可靠——有的带 `item_id`、有的只带 `call_id`、有的只带 `output_index`，甚至啥都不带。三个字典是三条查找路径，`active_tools` 列表是最后的学生名册。

### 5.2 `_iter_sse_objects`：全包唯一的多行 data 解析（`:498-520`）

```python
async def _iter_sse_objects(response: httpx.Response) -> AsyncIterator[dict[str, JSONValue]]:
    data_lines: list[str] = []
    async for line in response.aiter_lines():
        stripped = line.strip()
        if not stripped:                      # 空行 = 消息边界
            if data_lines:
                data = "\n".join(data_lines).strip()
                data_lines = []
                parsed = _loads_object(data)
                if parsed is not None:
                    yield parsed
            continue
        if not stripped.startswith("data:"):
            continue
        value = stripped.removeprefix("data:").strip()
        if value == "[DONE]":
            break
        data_lines.append(value)

    if data_lines:                            # 流结束还剩残留 → 最后解析一次
        parsed = _loads_object("\n".join(data_lines).strip())
        if parsed is not None:
            yield parsed
```

SSE 规范里，**一条消息可以由多个连续的 `data:` 行组成，空行才是消息结束符**（多行要拼接）。第 11 篇的解析假定"一行 data = 一条完整消息"，对标准端点够用；ChatGPT 后端偶尔把大 JSON 拆成多行，于是这里有了一个**攒行器**：非空 `data:` 行先攒进 `data_lines`，遇到空行才 `\n` 拼起来解析、产出。两个细节：流正常结束时 `break` 后循环外还有一次"残留检查"（`:517-520`，服务器忘发空行也不丢数据）；`[DONE]` 在这里 `break`（`:513-514`）——但注意状态机并**不依赖**它收尾（见 5.4）。

### 5.3 状态机的 if 链（`:368-490`）

| 事件 type | 处理 |
|---|---|
| `error` / `response.failed` | 发 `ProviderErrorEvent` → `return`（终止） |
| `response.output_item.added` | function_call 条目 → 建 builder、**登记 4 容器** |
| `response.function_call_arguments.delta` | **三级查找**定位 builder → 追加参数碎片 |
| `response.function_call_arguments.done` | 定位 builder → `set_arguments` 终稿**整体替换** |
| `response.output_text.delta` | 正文碎片 → 转播 |
| `response.reasoning.delta` / `..._summary_text.delta` / `..._text.delta` | 思考碎片 → 转播（三种类型名全收，`:431-435`） |
| `response.output_item.done` / `.completed` | function_call → 补元数据、`build()`、**立即 yield `ProviderToolCallEvent`**、从 4 容器注销 |
| 同上但 item 是 `message` 且**正文碎片为空** | 整块提取文本兜底（非流式响应路径） |
| `response.done` / `.completed` / `.incomplete` | 记 finish_reason → `break` |

**"完成即 yield"**是与第 11 篇最大的行为差异：那边工具调用攒到 finalize 批量发；这边 `output_item.done` 一到就发出（`:477`）。对下游的体感差别：并行调三个工具时，这边每完成一个下游就能开始执行一个——流水线更早启动。`done` 时若查不到 builder 还有兜底（`:453-454`）：直接从 item 现场新建一个再登记——保证终稿绝不丢。

三级查找 + 兜底（`_tool_builder_for_event`，`:573-592`）：

```python
item_id = _event_item_id(event)
if item_id is not None and item_id in by_item_id:
    return by_item_id[item_id]
call_id = _event_call_id(event)
if call_id is not None and call_id in by_call_id:
    return by_call_id[call_id]
output_index = _event_output_index(event)
if output_index is not None and output_index in by_output_index:
    return by_output_index[output_index]
if len(active_tools) == 1:
    return active_tools[0]
return None
```

四连问：有 item_id 查 item_id 表 → 有 call_id 查 call_id 表 → 有 output_index 查 index 表 → **活跃工具恰好只有一个？那就是它**（此时不需要任何关联字段也不会认错）。四问全落空才放弃。字段提取函数（`:595-623`）本身也是防御性样板：`item_id` 可能藏在事件顶层，也可能藏在 `item` 子对象里，两处都试。

`_event_output_index`（`:619-623`）里藏着一个非常 Python 的细节：

```python
if isinstance(output_index, int) and not isinstance(output_index, bool):
    return output_index
```

为什么要排除 `bool`？**因为 `bool` 是 `int` 的子类**——`isinstance(True, int)` 是 `True`！服务端若发来 `"output_index": true` 这种怪 JSON，不加排除就会被当成 `1`。这是 Python 类型系统的著名冷知识，写库代码时数值字段必须防这一手。

### 5.4 注销的三重谨慎与无条件收尾

`_untrack_tool_builder`（`:554-570`）把"注销"做得比"登记"更讲究：

```python
if builder.item_id and by_item_id.get(builder.item_id) is builder:
    del by_item_id[builder.item_id]
...
for output_index, tracked_builder in tuple(by_output_index.items()):
    if tracked_builder is builder:
        del by_output_index[output_index]
```

- **`is builder` 身份比较**：字典里当前登记的必须是"这一个"对象才删——万一同槽位已被新 builder 覆盖，不能误删别人的（harness 篇第 10.3 节 `finally` 清令牌的 `is` 同款防御）；
- **`tuple(by_output_index.items())` 遍历拷贝**：output_index 表无法反查 key，只能全表扫——而循环体里在 `del`，"边遍历边改"正是 harness 篇第 11 节演示过的深坑，`tuple()` 先拍快照躲开它。本文件与 harness 遥隔两层包，防的是同一个坑；
- 注销后的 builder 若还有事件找上门，三级查找自然查不到 → 走"恰好一个活跃"或 None → 不会错认成新工具。

状态机循环结束后（正常读完或 `break`），**无条件**补发 `ProviderResponseEndEvent`（`:492-495`）——哪怕没等到 `response.completed`（比如 `[DONE]` 提前截断），下游也能拿到带成品消息的收尾事件。对比第 11 篇：那边 `fatal` 时跳过 finalize（错误后不给假圆满）；这边错误路径是 `return` 直接终止、同样不会误发收尾——**两种实现，同一 invariant：错误与圆满收尾永不共存**。

## 6. 请求头与 URL（`openai_codex.py:679-705`）

```python
headers = {
    **dict(configured_headers or {}),
    "Authorization": f"Bearer {access_token}",
    "chatgpt-account-id": account_id,
    "originator": originator,
    "User-Agent": f"tau ({system()} {release()}; {machine()})",
    "OpenAI-Beta": "responses=experimental",
    "accept": "text/event-stream",
    "content-type": "application/json",
}
```

`Authorization` 不再用配置里的静态 key，而是**本轮现取的订阅 token**；`chatgpt-account-id` 标明多账号下的哪个工作区；`User-Agent` 用 `platform` 三件套（`system()`/`release()`/`machine()`，`:8` 导入）拼出"tau (Darwin 25.6.0; arm64)"这样的自报家门——私有接口通常要求可识别的客户端标识。

`_resolve_codex_url`（`:699-705`）是三段式智能拼接：base_url 已含 `/codex/responses` 原样、已含 `/codex` 补 `/responses`、否则补 `/codex/responses`——用户配置 `https://chatgpt.com/backend-api` 或带全路径的中转地址都能接对。

## 7. 429 验尸：`_is_retryable_status`（`openai_codex.py:725-743`）

```python
def _is_retryable_status(status_code: int, body: str) -> bool:
    if status_code == 429 and _is_terminal_rate_limit(body):
        return False
    return status_code in {408, 409, 425, 429} or status_code >= 500


def _is_terminal_rate_limit(body: str) -> bool:
    normalized = body.lower()
    markers = (
        "gousagelimiterror",
        "freeusagelimiterror",
        "monthly usage limit reached",
        "available balance",
        "insufficient_quota",
        "out of budget",
        "quota exceeded",
        "billing",
    )
    return any(marker in normalized for marker in markers)
```

一般 429 = "太快了，歇会儿再来"，重试有意义；但订阅场景下 429 常常是**额度耗尽**（月末配额用完、余额不足）——这种重试多少次都是 429，纯属浪费时间和重试额度。怎么区分？**读响应体找标记词**：`monthly usage limit reached`、`insufficient_quota`、`billing`……命中任何一个，判定"终局性限流"，`_should_retry` 返回 False，直接走 `ProviderErrorEvent` 把真相告诉用户（错误消息里带着原文，用户看到 "monthly usage limit reached" 就知道该等下月或升级订阅）。

用子串匹配错误文本当然不优雅（服务端改个措辞就失效），但对没有结构化错误码约定的私有接口，这是务实之选——`any(marker in normalized ...)` 一行完成"八选一存在性检查"。

## 8. 串起来：一次 Codex 请求的时间线

| 时刻 | 发生什么 | 代码 |
|---|---|---|
| T0 | loop 调 `stream_response` → payload 就绪、URL 拼接 | `:95-105` |
| T1 | attempt 0：`await credential_resolver()` 取新鲜 token → 造 headers | `:111-117` |
| T2 | POST → HTTP 200 → yield `ProviderResponseStartEvent` | `:118-165` |
| T3 | `_codex_provider_events` 开始消费 SSE | `:166` |
| T4 | `response.output_item.added`(function_call) → 建 builder、登记 4 容器 | `:389-399` |
| T5 | `response.output_text.delta` × N → 正文转播；`emitted_content = True` | `:425-429`、`:167-172` |
| T6 | `response.function_call_arguments.delta` × N → 三级查找 → 碎片入桶 | `:401-411` |
| T7 | `response.function_call_arguments.done` → 终稿整体替换碎片 | `:413-423` |
| T8 | `response.output_item.done` → 元数据回填 → `build()` 产出 `ToolCall(id="call_1|fc_abc")` → **立即 yield** → 4 容器注销 | `:440-477` |
| T9 | `response.completed` → 记 finish_reason → `break` | `:484-490` |
| T10 | 无条件 yield `ProviderResponseEndEvent`（正文 join + 全部工具调用） | `:492-495` |
| T11 | 下一轮：`_split_tool_call_id("call_1|fc_abc")` 拆开回传 | `:323`、`:708-712` |

岔路：T2 若是 429 且 body 含 "monthly usage limit reached" → `_is_terminal_rate_limit` 命中 → 不重试，`ProviderErrorEvent` 收场（`:725-743`）；T5 之后连接突断 → `emitted_content` 已 True → 不重试，报错收场（`:174-198`）。

## 值得记住的 Python 知识点小结

- **`Callable[[], Awaitable[X]]` 注入**：传"取凭据的动作"而非凭据本身——会过期的东西用前现取。
- **`type X = Callable[...]` 别名**：给复杂回调类型起可读的名字（PEP 695）。
- **`isinstance(x, A | B)`**：3.10+ 联合类型直接用于 isinstance。
- **`isinstance(True, int)` 是 True**：bool 是 int 子类，数值字段校验必须 `not isinstance(x, bool)` 排除。
- **复合 id 打包/拆包**：一个字符串槽位装两个 id（`call_id|item_id`），`split("|", 1)` 限切一刀。
- **多行 SSE data 聚合**：攒行、空行触发、流末残留检查——SSE 规范的完整实现。
- **多索引追踪**：同一对象登记进多个 dict + 一个 list，三级查找 + "恰好一个活跃"兜底。
- **注销用 `is` 身份比较**：只删"确实是它"的槽位，不误伤后来者。
- **遍历前 `tuple()` 拷贝**：边遍历边删字典条目，先拍快照（harness 篇同坑同解）。
- **裸 `except Exception` 事件化**：外部注入代码抛的一切异常都转成事件流出，`# noqa` 留言说明是故意的。
- **终局性限流识别**：429 + 响应体标记词 → 放弃重试，把真相交给用户。
- **状态机即生成器**：不造 parser 类，一个带局部状态的 async 生成器 + if 链同样 cleanly 分层。

收个尾。把本篇和第 11 篇并排看：同一个"Responses SSE"问题，一个解成"信封 + 可替换 parser 对象 + finalize 批量收尾"，一个解成"凭据注入 + 独立生成器状态机 + 完成即 yield"。没有谁抄谁——两个文件连同 google、mistral（下一篇）证明的是同一件事：**ModelProvider 协议足够薄，薄到每家都可以用自己的姿势把活干完，只要吐出的还是那 7 种事件**。这就是包导读篇说的"契约层是宪法"的最后一层含义：宪法不规定施工法。
