# `src/tau_ai/google.py` 与 `mistral.py` 代码详解（面向 Python 初学者）

> 系列第 13 篇（收官篇）。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)、[anthropic](./anthropic-module-explained.md)、[harness](./harness-module-explained.md)、[session](./session-module-explained.md)、[tau_ai 包导读](./tau-ai-package-explained.md)、[tau_ai 基础设施](./tau-ai-infra-explained.md)、[openai_compatible](./openai-compatible-module-explained.md)、[openai_codex](./openai-codex-module-explained.md)。
> 本文讲解最后两家厂商适配器 `google.py`（402 行）与 `mistral.py`（416 行），日期：2026-10-19。

## 整体作用：两家"借船"的厂商

前两篇的适配器一家比一家复杂：anthropic 是干净的独立协议，openai_compatible 要适配整个兼容阵营的两代 API，openai_codex 连身份体系都是自己的。到了 Google 和 Mistral，画风突变——**它们直接拿 `OpenAICompatibleConfig` 当自己的配置类**：

```python
# google.py:32-37
def __init__(
    self,
    config: OpenAICompatibleConfig,     # ← 不是 Google 专属配置，直接借用
    *, ...
) -> None:

# mistral.py:33-41 同款
```

API key、base_url、超时/重试三元组、`reasoning_effort`、`max_tokens`——这些字段两家都用得上，于是不另造配置类，从第 10 篇的 `env.py` 现借。两家适配器各有一两处用不上的字段（比如 mistral 忽略 `thinking_format`/`compat`），属于"借船出海"的小代价。

本篇的真正主题是包导读篇预告过的**复制-变异式复用**：五个适配器零基类、零互导，新增一家厂商 = 复制最接近的现有文件，再把厂商差异逐一改掉。看 Mistral 的 `_stream`（`mistral.py:74-160`）——它几乎是 `openai_compatible.py:154-269` 信封的**逐行拷贝**，只改了 headers 内联、错误 data 少个字段这类细节。这种复用方式的代价是"改一处要记得改多处"（比如坏 JSON 降级逻辑被复制了四份），好处是**每个文件自成一体、互不拖累**：改 Mistral 永远不会弄坏 Google。

两个文件的结构骨架与 anthropic/openai_compatible 完全同款：`__init__` + `aclose` + `stream_response` 信封 + `_should_retry`，加上各家的 payload 构造、消息翻译和 SSE 解析。信封部分（HTTP ≥ 400 分流、重试、取消、`emitted_content` 防重放）第 10/11 篇已逐行讲过，本篇不再重复——**只讲差异**。

## 开场语法：递归函数（初学者版）

Google 篇章有一段全包唯一的"递归清洗"代码。先补递归这块砖：**函数在自己的函数体里调用自己**。每一次递归调用处理"更小一号"的输入，直到碰到不需要再递归的"底"，然后层层返回：

```python
def count_leaves(value):
    """数出嵌套结构里的'叶子'个数（可运行对照）。"""
    if isinstance(value, dict):
        return sum(count_leaves(v) for v in value.values())   # 字典 → 对每个值递归
    if isinstance(value, list):
        return sum(count_leaves(item) for item in value)      # 列表 → 对每项递归
    return 1                                                  # 底：既不是字典也不是列表

print(count_leaves({"a": 1, "b": {"c": [2, 3]}}))   # 4
```

递归天生适合**未知深度的嵌套结构**——比如 JSON Schema：工具的参数模式里，`properties` 套 `properties` 能套十几层，写循环你得自己维护"栈"，递归则让 Python 的函数调用栈替你记账。下面看真代码。

## 1. `google.py`：Gemini 的四个独特之处

### 1.1 认证放在 URL 里（`google.py:69-72`）

```python
url = (
    f"{self._config.base_url.rstrip('/')}/models/"
    f"{model}:streamGenerateContent?alt=sse&key={self._config.api_key}"
)
```

前三家都把密钥放在请求头（`x-api-key` 或 `Authorization: Bearer`），Gemini 的惯例是**放在查询参数 `key=` 里**——所以请求头只剩 `content-type`（`:73-76`）。端点命名也别致：`/models/{模型名}:streamGenerateContent`，冒号后跟动作名，`alt=sse` 指定流式格式。这提醒我们：**"OpenAI 兼容"不是行业铁律，只是最大公约数**。

### 1.2 用布尔字段区分思考与正文（`google.py:189-200`）

```python
for part in parts:
    ...
    text = part.get("text")
    if isinstance(text, str) and text:
        self.emitted_content = True
        if part.get("thought") is True:
            self._thinking_parts.append(text)
            events.append(ProviderThinkingDeltaEvent(delta=text))
        else:
            self._content_parts.append(text)
            events.append(ProviderTextDeltaEvent(delta=text))
```

Gemini 的 SSE 没有"思考事件"这种独立类型——每个数据块是完整的 `GenerateContentResponse` 片段，正文和思考混在同一个 `parts` 列表里，**靠每个 part 的 `thought` 布尔字段区分**。全包五家：四家用独立的事件类型/字段名承载思考，只有 Gemini 用"同一字段 + 标志位"。

`part.get("thought") is True` 的 `is` 值得停一下：不是 `if part.get("thought"):`（真值判断）而是**身份比较**——只有当值精确等于布尔 `True` 才算思考。防御的是真值语义的宽松：`thought: "true"`（字符串）、`thought: 1`（数字）在真值判断下都会中招。用 `is True` 把"必须是那个布尔值"钉死。（这是 Python 里少数 `is` 用于值的正当场景——且**仅限** `True`/`False`/`None` 这几个单例常量，其他值禁止用 `is` 比较。）

### 1.3 工具调用"整块到达"（`google.py:201-215`）

```python
function_call = part.get("functionCall")
if isinstance(function_call, Mapping):
    ...
    tool_call = ToolCall(
        id=_string_or_default(function_call.get("id"), default_id),
        name=_string_or_default(function_call.get("name"), ""),
        arguments=_object_or_empty(function_call.get("args")),
        thought_signature=... ,
    )
    self._tool_calls.append(tool_call)
    events.append(ProviderToolCallEvent(tool_call=tool_call))
```

对比前两篇的"碎片拼接流水线"（`_ToolCallBuilder` 攒 arguments 字符串），Gemini 的工具参数**作为 dict 一次到齐**——`args` 直接就是 `{"path": "main.py"}`，没有碎片、没有拼接、没有坏 JSON 降级。前两篇最复杂的基础设施在这里整个消失。这就是"适配器"的含义：**复杂度不长在抽象层，长在厂商格式里**；厂商简单，适配器就短。

两个 Google 特有细节：id 缺省时合成 `tool-call-{序号}`（`len(self._tool_calls)` 计数）；`thoughtSignature` 若存在就装进 `ToolCall.thought_signature`——这是 messages 篇提过的**跨轮签名**：Gemini 在思考后调用工具时给一个签名字段，下一轮回传时必须原样带回（`google.py:337-338` 的翻译函数做了这件事），否则模型拒绝接续。

### 1.4 思考配置的"分档迷宫"（`google.py:258-307`）

`_google_thinking_config` 是本文件最绕的函数，因为 Gemini 家族的思考控制**不统一**：

| 输入 | 产出 | 原因 |
|---|---|---|
| `effort="none"` + Gemini 3 Pro | `{"thinkingLevel": "LOW"}` | Gemini 3 Pro **关不掉**思考，最低只能 LOW |
| `effort="none"` + Gemini 3 Flash / Gemma 4 | `{"thinkingLevel": "MINIMAL"}` | 同上，档位不同 |
| `effort="none"` + 其他 | `{"thinkingBudget": 0}` | 老模型用 0 预算真正关闭 |
| `effort ∈ {MINIMAL, LOW, MEDIUM, HIGH}` | `{"includeThoughts": true, "thinkingLevel": ...}` | Gemini 3 系的档位制 |
| 其他（如 `2.5-pro` 的 xhigh） | `{"includeThoughts": true, "thinkingBudget": 数字}` | 老模型用**token 预算**数字制 |

预算表（`_google_budget`，`:277-291`）按模型子串查不同的字典：`"2.5-pro" in model` → `{minimal: 128, low: 2048, medium: 8192, high: 32768}`……都不匹配时返回 **`-1`**——Gemini 的约定，-1 表示"动态预算，模型自己看着办"。`xhigh` 一进来就被归并成 `high`（`:279-280`）——Tau 的五档力度（含 xhigh）映射到 Gemini 的四档，多出来的档要有去处。

模型嗅探（`:310-319`）依旧是字符串 `in` 判断（`"gemini-3" in model.lower() and "pro" in model.lower()`）。这段代码的教训是：**映射表 + 少量 if** 是对付"厂商文档里的例外清单"的最短路径——每一条分支都能在 Google 的文档里找到出处，代码只是把文档翻译成了字典。

### 1.5 消息翻译与"动态键名"（`google.py:322-347`）

```python
response: dict[str, JSONValue] = {
    "name": message.name,
    "response": {"output" if message.ok else "error": message.content},
}
```

三处 Gemini 方言：assistant 的角色名是 **`"model"`** 不是 `"assistant"`（`:340`）；parts 可能为空时兜底 `[{"text": ""}]`（Gemini 拒绝空 parts）；工具结果作为 `functionResponse` part 放回 **user** 角色里，且成败用**动态键名**表达——成功装进 `response.output`，失败装进 `response.error`。`"output" if message.ok else "error"` 是表达式级的三元选择：**键名本身是算出来的**。这写法初见别扭，实则是"字段结构固定、只有名字二选一"场景的最简表达。

### 1.6 Schema 消毒：开场语法的实战（`google.py:358-371`）

```python
_UNSUPPORTED_GOOGLE_SCHEMA_KEYS = frozenset({"additionalProperties", "$schema"})


def _sanitize_google_schema(value: JSONValue) -> JSONValue:
    """Strip JSON Schema keywords Gemini's OpenAPI-subset parser rejects."""
    if isinstance(value, dict):
        return {
            key: _sanitize_google_schema(subvalue)
            for key, subvalue in value.items()
            if key not in _UNSUPPORTED_GOOGLE_SCHEMA_KEYS
        }
    if isinstance(value, list):
        return [_sanitize_google_schema(item) for item in value]
    return value
```

Tau 的工具参数用完整 JSON Schema 描述（tools 篇），但 Gemini 只认 OpenAPI 子集，见到 `additionalProperties`、`$schema` 这两个关键字会**拒绝整个请求**。消毒函数把整棵 schema 树**递归**清洗一遍：字典 → 字典推导式过滤关键字段、**每个幸存的值递归调用自己**；列表 → 每项递归；其他（字符串/数字/布尔）→ 原样返回（递归的"底"）。

对照开场语法的三件套：**递归调用**（`:365`、`:370` 两处）+ **底**（`:371`，非容器类型）+ **每层更小**（字典的值、列表的项必然是原结构的子结构，递归必然走向底）。返回**新字典/新列表**而不是原地删除——遍历的同时修改正在遍历的容器是 harness 篇第 11 节的老坑，"造新的"一劳永逸。`frozenset` 是不可变集合（第 10 篇 `tuple[str, ...]` 的集合版：常量数据配不可变类型）。

### 1.7 两个诚实的观察

- **`google.py:79` 有一行死代码**：`parser = _GoogleStreamParser()` 在 `while` 循环外造了一个解析器，紧接着循环内 `:81` 又造了一个——外面那个从未被使用。无害（下一行就被覆盖），但属于复制信封模板时留下的指纹；
- **这个解析器没有 `fatal` 标志**：流中坏 JSON 返回空列表继续跑（`:171-172`），`feed` 只返回事件列表、没有 `(events, stop)` 二元组。比 chat 版宽松、比 responses 版（第 11 篇）还宽松——三份解析器三种宽松度。

## 2. `mistral.py`：防御"命名漂移"的艺术

Mistral 的挑战与 Google 不同：它的接口**大体是 OpenAI 形状**（`/chat/completions`、`choices`、`delta`），但各版本端点的字段命名和类型**时南时北**。这个文件一半的代码在做"多猜几个名字"。

### 2.1 双命名兼容（`mistral.py:197-199`、`:413`）

```python
self._finish_reason = (
    choice.get("finish_reason") or choice.get("finishReason") or self._finish_reason
)
```

```python
tool_calls = delta.get("tool_calls") or delta.get("toolCalls")
```

`finish_reason`（snake_case）和 `finishReason`（camelCase）都试——`or` 链：第一个存在且非空就用它，否则试第二个，否则保留旧值（第 11 篇讲过的 `or` 保留旧值写法，这里串了三节）。工具调用同理。**同一份数据两种命名**通常是 API 演化时新旧版本并存留下的地层，适配器选择"都接"。

### 2.2 字符串 `"null"` 与 dict 形参数（`mistral.py:242-256`）

```python
def add_delta(self, delta: Mapping[str, Any]) -> None:
    call_id = delta.get("id")
    if isinstance(call_id, str) and call_id != "null":
        self.id = call_id
    ...
    arguments = function.get("arguments")
    if isinstance(arguments, str):
        self.arguments_parts.append(arguments)
    elif isinstance(arguments, Mapping):
        self.arguments_parts.append(dumps(arguments))
```

两个 Mistral 特供补丁：

- **`call_id != "null"`**：Mistral 有时发的不是 JSON 的 `null`，而是**字面量字符串 `"null"`**（四个字母）——不加这个判断，工具调用的 id 就被污染成字符串 "null"，历史回传时配对错乱；
- **arguments 既可能是 JSON 字符串也可能是现成的 dict**：标准 OpenAI 流式协议规定参数是**字符串碎片**（待拼接），Mistral 有时直接给**完整 dict**——那就 `dumps()` 序列化回字符串、混进碎片列表一起 join，后续逻辑零改动。**把异构输入在入口处归一化**，是保持内部逻辑简单的关键一招。

### 2.3 content 的三种形态与思考块（`mistral.py:375-409`）

```python
def _content_deltas(delta): ...   # content 可能是：字符串 / 字符串列表 / [{type:"text", text}] 块列表
def _thinking_deltas(delta): ...  # 思考住在 content 块列表里 type=="thinking" 的项
```

Mistral 的思考内容**不单独设字段**，而是混在 `content` 块列表里，`type: "thinking"` 标识；`thinking` 字段本身还可能是字符串或 `[{text: ...}]` 嵌套列表（`:403-408` 两层剥洋葱）。`_content_deltas`/`_thinking_deltas` 两个提取器把所有形态收敛成干净的字符串列表——**解析器的 `feed` 主流程因此只面对一种形状**。归一化发生在边缘、简单性留给核心，与 2.2 同一哲学。

### 2.4 其他三处小差异

- **URL 自动补 `/v1`**（`:341-345`）：`_mistral_base_url` 检查 `endswith("/v1")`，没有就补——用户配置 `https://api.mistral.ai` 或 `https://api.mistral.ai/v1` 都能对；
- **空 system 不发**（`:299-300`）：`_system_messages` 返回空列表——openai_compatible 总是发一条 system 消息，Mistral 对空 system 敏感，所以有则发、无则省；
- **reasoning 白名单**（`:291-295`、`:348-349`）：思考开关对三个特定模型发 `reasoning_effort: "high"`（**硬编码 high**，Mistral 的该参数不吃档位），其余模型发 `prompt_mode: "reasoning"`。`"strict": False`（`:328`）也是 Mistral 特有——它不支持 OpenAI 的 strict 工具模式，显式关闭。

## 3. 全系列收官：五家厂商总对照表

13 篇至此，把五家适配器的差异压进一张表（细节都在对应篇目）：

| 维度 | anthropic | openai_compatible | openai_codex | google | mistral |
|---|---|---|---|---|---|
| 行数 | 356 | 925 | 743 | 402 | 416 |
| 配置 | 专属 `AnthropicConfig` | 专属 `OpenAICompatibleConfig` | 专属（含凭据 resolver） | **借** OpenAI 的 | **借** OpenAI 的 |
| 认证 | `x-api-key` 头 | `Authorization: Bearer` | 每轮现取的订阅 token | **URL `?key=`** | `Authorization: Bearer` |
| 端点 | `/messages` | `/chat/completions` 或 `/responses` | `/codex/responses` | `/models/{m}:streamGenerateContent` | `/v1/chat/completions`（自动补） |
| 流的形状 | `type` 字段事件 | choices/delta 或 `response.*` | `response.*`（多行 data） | candidates/parts | choices/delta（双命名） |
| `[DONE]` 哨兵 | 无 | chat 有 / responses 无 | 有但不依赖 | 无 | 有 |
| 思考的载体 | `thinking_delta` 事件 | 三个字段嗅探 / 专用事件 | 三种事件类型名 | **`thought` 布尔** | content 块 `type:"thinking"` |
| 工具参数 | 碎片拼接 | 碎片 + 终稿优先 | 终稿整体替换 + 三级查找 | **整块 dict 到达** | 碎片（兼容 dict 形态） |
| 工具调用事件时机 | finalize 批量 | finalize 批量 | **完成即 yield** | feed 中即时 | finalize 批量 |
| 429 特殊处理 | 无 | 无 | **配额标记→不重试** | 无 | 无 |
| 坏 JSON 参数 | 降级 `_raw_arguments` | 降级 `_raw_arguments` | 降级 `_raw_arguments` | 无需（整块 dict） | 降级 `_raw_arguments` |
| 独门防御 | thinking 预算 +1024 | compat 开关 + 六种思考格式 | 复合 id + 终局限流 | schema 消毒 + `thought is True` | `"null"` 字符串 + 驼峰兼容 |

规律一目了然：**信封（HTTP/重试/取消/防重放）五家几乎逐字相同；差异全部集中在"翻译"——认证怎么带、流长什么样、思考藏在哪、工具怎么拼**。抽象层（`ModelProvider` + 7 种事件）之所以能用 34 行管住 2842 行的厂商代码，正因为它只约定了"翻译的输出"，从不约束"翻译的过程"。

## 4. 场景时间线：一次 Gemini 请求

| 时刻 | 发生什么 | 代码 |
|---|---|---|
| T0 | loop 调 `stream_response` → payload 就绪（含 thinkingConfig）、URL 拼 `?key=` | `google.py:59-72` |
| T1 | POST → 200 → yield `ProviderResponseStartEvent` | `:116` |
| T2 | 块到达：`parts[0] = {text: "让我想想", thought: true}` → 思考碎片 | `:195-197` |
| T3 | 块到达：`parts[0] = {text: "答案是"}`（无 thought）→ 正文碎片 | `:198-200` |
| T4 | 块到达：`parts[0] = {functionCall: {name: "read_file", args: {path: "main.py"}}, thoughtSignature: "sig..."}` → **整块**构建 ToolCall、立即 yield | `:201-215` |
| T5 | 块到达：`finishReason: "STOP"` → 记下 | `:180-182` |
| T6 | 流自然结束 → `finalize()` yield `ProviderResponseEndEvent(finish_reason="stop")` | `:218-228` |
| T7 | 下一轮：`_message_to_google` 把工具结果翻译成 `functionResponse`（`response.output` 键）+ `thoughtSignature` 回传 | `:329-347` |

## 值得记住的 Python 知识点小结

- **递归三件套**：递归调用（处理子结构）+ 底（非容器原样返回）+ 每层更小——未知深度嵌套的天然解法。
- **造新不改旧**：递归清洗返回新 dict/list，绕开"边遍历边改"深坑。
- **`frozenset`**：常量集合配不可变类型，同第 10 篇的 `tuple` 常量。
- **`is True` 身份判断**：只认布尔真值、拒绝 `"true"`/`1` 冒充——但仅限 `True`/`False`/`None` 单例可用。
- **动态键名**：`{"output" if ok else "error": content}`——键名本身就是条件表达式。
- **入口归一化**：dict 形参数 `dumps()` 进碎片列表、content 三形态收敛成字符串列表——异构挡在门口，核心只见一种形状。
- **`or` 链多猜名**：`a.get("snake") or a.get("camel") or old`——API 命名漂移的实用对策。
- **字面量 `"null"` 防御**：字符串 `"null"` 不是 JSON null，逐字比对排除。
- **映射表翻译**：模型分档预算 `{minimal: 128, ...}[normalized]`——把文档例外清单变成字典查找。
- **`-1` 哨兵值**：厂商自定义的"动态/自动"约定，照单全收并注释出处。

## 全包收尾：四层心智模型

13 篇 Code Explained 走到这里，`tau_ai` 全包（13 文件、3404 行）可以装进四句话：

1. **契约**（第 9 篇）：`ModelProvider` 协议 + 7 种事件——"谁能上岗、产出什么"，34 行管住全局；
2. **支撑**（第 10 篇）：配置、客户端、错误文案、退避重试——"请求的生老病死"，331 行无状态共享；
3. **信封**（第 6/11/12/13 篇反复出现）：同一段"HTTP → 分流 → 逐行转播 → 防重放"的循环被五家复制——**相同的是流程，不同的是翻译**；
4. **翻译**（每家自己的部分）：认证、请求体、SSE 形状、思考与工具的方言——复杂度长在厂商格式里，适配器只是忠实记录它。

下游的 loop（第 4 篇）只认识契约层：它把 `ProviderEvent` 翻译成 `AgentEvent`（`loop.py:83-101`），harness（第 7 篇）把事件转播给 UI。**换厂商 = 换一个 `stream_response` 的实现，其余 3400 行之外的一切照旧**——这便是 `tau_ai` 作为最底层存在的全部意义。
