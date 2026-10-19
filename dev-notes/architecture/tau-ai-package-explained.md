# `src/tau_ai/` 包导读与契约层代码详解（面向 Python 初学者）

> 系列第 9 篇。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)、[anthropic](./anthropic-module-explained.md)、[harness](./harness-module-explained.md)、[session](./session-module-explained.md)。
> 本文是 `tau_ai` 包的导读篇，讲解包结构与"契约层"四个文件 `__init__.py`、`provider.py`、`events.py`、`fake.py`，日期：2026-10-19。

## 整体作用：tau_ai 在三层架构里的位置

前 8 篇把 `tau_agent` 层讲完了：消息模型（messages）、工具声明（tools）、Agent 层事件（events）、无状态主循环（loop）、有状态管家（harness）、会话环境（session）。回顾 `index.md` 里那张三层图：

```text
tau_ai       provider/model streaming layer    ← 本篇开始的新大陆
tau_agent    portable agent harness, loop, tools, events, sessions
tau_coding   CLI app, resources, skills, extensions, commands, TUI integration
```

`tau_ai` 是**最底层的厂商/模型流式层**。用 harness 篇的类比接着说：loop 是发动机，harness 是整辆车——那 `tau_ai` 就是**供油系统**：不管你加哪家炼油厂的油（Anthropic、OpenAI、Google、Mistral……），都能通过同一个油箱接口喂进发动机（loop），让整辆车跑起来。

换个更程序员的类比：**`ModelProvider` 协议是"标准插座"，五个厂商适配器是不同形状的插头，但插上之后都输出同一种电**——7 种统一的事件流。用电的人（loop、harness、UI）完全不需要知道电是哪家发的。

整个包共 **13 个 Python 文件、3404 行**，外加一个 `py.typed` 标记文件（告诉类型检查器"这个包带类型标注"），分三层：

```
┌─ 契约层（本篇讲）────────────────────────────┐
│ __init__.py   64 行   包门面：统一导出口        │
│ provider.py   34 行   ModelProvider 协议       │
│ events.py     91 行   7 种厂商事件             │
│ fake.py       43 行   测试用假厂商             │
├─ 基础设施层（第 10 篇讲）─────────────────────┤
│ env.py        122 行  环境变量 → 配置对象      │
│ http.py       81 行   httpx 客户端 + 代理归一化 │
│ http_errors.py 65 行  安全的错误消息提取        │
│ retry.py      62 行   指数退避 + 可取消睡眠     │
├─ 厂商适配器层（第 6/11/12/13 篇讲）───────────┤
│ anthropic.py          356 行  （第 6 篇已讲）  │
│ openai_compatible.py  925 行  （第 11 篇）     │
│ openai_codex.py       743 行  （第 12 篇）     │
│ google.py             402 行  （第 13 篇）     │
│ mistral.py            416 行  （第 13 篇）     │
└──────────────────────────────────────────────┘
```

一个值得先记住的全局事实：**五个厂商适配器之间零互相导入**。它们不共享基类、不互相调用函数，唯一共享的是上面两层——契约层规定"产出什么"，基础设施层提供"怎么连网、怎么重试"。新增一家厂商 = 复制一个最接近的现有文件，改掉厂商格式差异。这是"复制-变异式复用"，第 11～13 篇会反复见到。

### 包依赖图

```
tau_agent.types (JSONValue 类型别名)
  ├── tau_agent.tools (ToolCall, AgentTool) ──┐
  │     └── tau_agent.messages (AgentMessage) │
  │                                           │
events.py ── provider.py ── fake.py           │
   │            │                             │
   │            ├── anthropic.py               │
   │            ├── openai_compatible.py ←────┘ (五个都"长得像" ModelProvider)
   │            ├── openai_codex.py            │
   │            ├── google.py                  │
   │            └── mistral.py                 │
   │            └── env.py (只依赖 tau_agent.types，独立于 provider/events)
   └── __init__.py 汇总导出全部
```

注意箭头方向：`tau_ai` 依赖 `tau_agent` 的**类型定义**（消息长什么样、工具长什么样），而不是反过来——`tau_agent` 层通过 `ModelProvider` 协议反向认识 `tau_ai`，协议（接口）与实现（五家厂商）彻底解耦。

## 开场语法：`typing.Protocol` 与结构化类型（初学者版）

本包最核心的一行代码是 `provider.py:21` 的：

```python
class ModelProvider(Protocol):
```

**Protocol** 是 Python 3.8 引入的类型工具，专门用来表达"**长得像就行，不必认亲**"。先看它解决什么问题。

### 传统方案：继承（名义类型）

```python
from abc import ABC, abstractmethod

class ModelProvider(ABC):          # 抽象基类
    @abstractmethod
    def stream_response(self, *, model, system, messages, tools, signal=None):
        ...

class AnthropicProvider(ModelProvider):   # 必须"认亲"：显式继承
    def stream_response(self, *, model, system, messages, tools, signal=None):
        ...
```

继承的问题：**实现类必须 import 抽象基类并显式继承**。放到 Tau 的场景里就是：`anthropic.py` 要 `from tau_ai.provider import ModelProvider`——实现被迫依赖接口文件。耦合还不太严重，但如果接口在别人的包里（比如第三方厂商想写一个 Tau 适配器），强迫别人 import 你的基类就不友好了。

### Protocol 方案：结构化类型（鸭子类型的静态版）

Tau 的真实做法（`provider.py:21-34`）：

```python
class ModelProvider(Protocol):     # 只是一份"形状说明"
    def stream_response(self, *, model, system, ..., signal=None) -> AsyncIterator[ProviderEvent]:
        ...
```

而五个实现类**没有一个继承它**。`fake.py:13` 的 `class FakeProvider:` 后面括号里什么都没有，只要方法签名匹配，类型检查器（mypy/pyright）就承认它是一个 `ModelProvider`。这就像：

```python
class UsbC(Protocol):
    def transfer(self, data: bytes) -> bool: ...

class FlashDrive:                    # 没继承 UsbC
    def transfer(self, data: bytes) -> bool:
        return True

class Phone:                         # 没有 transfer 方法
    def call(self): ...

drive: UsbC = FlashDrive()   # ✅ 静态检查通过：形状匹配
phone: UsbC = Phone()        # ❌ 静态检查报错：缺 transfer 方法
```

一句话：**继承是"查户口"（你是谁家的），Protocol 是"验货"（你会不会这些方法）**。这正是 Python 鸭子类型（"走起来像鸭子、叫起来像鸭子，那就是鸭子"）的静态检查版——把"像不像"从运行时提前到了类型检查阶段。

### 三个容易踩的坑

1. **`isinstance` 默认不认 Protocol**。`ModelProvider` 没加 `@runtime_checkable` 装饰器，所以运行时 `isinstance(FakeProvider(), ModelProvider)` 会直接 `TypeError`（`isinstance()` 的第二个参数必须是类或元组，Protocol 类不行；加了 `@runtime_checkable` 才允许，但也只检查方法名存在、不检查签名）。Tau 的 Protocol 是**纯静态约束**，运行时不做任何检查——反正鸭子类型本来就按"有没有这个方法"办事。

2. **Protocol 类里写实现也合法，但这里全是 `...`**。`provider.py:18` 和 `provider.py:34` 的方法体是一个省略号 `...`。`...` 是 Python 内置常量 `Ellipsis`，语法上"这里有个表达式"但什么都不做——写接口说明时的惯用占位符，和 `pass` 二选一皆可，`...` 更能传达"这里故意是空的"。

3. **Protocol 方法体不执行**。实现类不会"继承"协议里的方法实现（除非显式继承），协议只是给类型检查器看的图纸。

## 1. `__init__.py`（64 行）—— 包的门面

```python
"""Provider and model streaming layer for Tau."""

from __future__ import annotations

from tau_ai.anthropic import AnthropicProvider
from tau_ai.env import (...)
from tau_ai.events import (...)
from tau_ai.fake import FakeProvider
from tau_ai.google import GoogleGenerativeAIProvider
from tau_ai.mistral import MistralConversationsProvider
from tau_ai.openai_codex import (...)
from tau_ai.openai_compatible import OpenAICompatibleProvider
from tau_ai.provider import CancellationToken, ModelProvider

__all__ = [ ... ]   # 26 个名字，按字母序
```

整个文件**没有一行自有逻辑**——只做"从各子模块进货，再摆上货架"。这种文件叫**门面（facade）**或 **re-export（再导出）**模块。

### 1.1 `import tau_ai` 时发生了什么？

Python 的规则：**执行 `import tau_ai` 就会从头到尾执行一遍 `tau_ai/__init__.py`**。于是上面 9 条 import 全部生效，5 个厂商适配器模块都被加载进内存。这就是探索时说的"**包级急加载**"。

但注意一个精妙的分工：各适配器模块**对第三方 SDK 的导入是惰性的**——`import tau_ai` 不会安装/加载 httpx 之外的重型依赖，anthropic/google 等官方 SDK 的 `import` 语句被放在了**方法内部**（用到才导入）。组合起来：

| 层次 | 导入时机 | 好处 |
|---|---|---|
| 包内模块（`tau_ai.anthropic` 等） | `import tau_ai` 时立即加载 | `from tau_ai import *` 一站式可用 |
| 第三方 SDK（httpx 的具体客户端等） | 调用方法时才加载 | 没用到某厂商就完全不碰它的依赖 |

### 1.2 `__all__`：白名单

`__init__.py:37-64` 定义了 26 个名字的列表。`__all__` 的两个作用：

1. **约束 `from tau_ai import *`**：星号导入只搬 `__all__` 里列的名字，模块里其他变量（哪怕是偶然没加下划线的）不会被"顺走"；
2. **给工具看的目录**：IDE 的自动补全、文档生成器、lint 工具（如 Ruff 的未使用导入检查）都以 `__all__` 为准判断"哪些是故意导出的"。

没有 `__all__` 的门面模块，`import *` 会搬走所有不以下划线开头的名字——包括那些 import 进来但本不想再暴露的。白名单一列，"我到底想给外界什么"就变成了一份可审查的清单。

### 1.3 为什么门面不放实现？

把所有公开 API 集中在一个 `__init__.py` 里导出，调用方就能永远写 `from tau_ai import ModelProvider`，**不用关心（也不该关心）这个名字物理上住在哪个子模块文件里**。将来把 `CancellationToken` 挪到别的文件，调用方一行不用改——门面把"内部文件布局"这个实现细节藏了起来。这也呼应 harness 篇讲过的"内部可变，出口稳定"：文件怎么重组是内部的事，出口（导出面）保持稳定。

## 2. `provider.py`（34 行）—— 两份协议，34 行的抽象层

整个文件原文骨架：

```python
"""Provider protocol for Tau model adapters."""

class CancellationToken(Protocol):          # provider.py:13
    """Minimal cancellation interface accepted by providers."""

    def is_cancelled(self) -> bool:
        """Return whether the current stream should stop."""
        ...


class ModelProvider(Protocol):              # provider.py:21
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
        """Stream one model response as Tau provider events."""
        ...
```

### 2.1 `CancellationToken`：一个方法的取消接口

`provider.py:13-18` 只要求一件事：`is_cancelled() -> bool`——"当前这股流该停了吗？"。第 4 篇和 harness 篇讲过**协作式取消**：取消方调用 `cancel()` 立牌子，流式方在安全检查点回头看牌子。协议里只出现"回头看"（读），不出现"立牌子"（写）——**providers 只需要读牌子，不需要有能力放倒牌子**，所以接口收缩到一个 `is_cancelled`。

细节：`tau_agent/tools.py:14` 还有一个长得几乎一样的 `ToolCancellationToken` 协议（工具执行用）。两份协议没有共享、没有继承——**各自层各自最小化**，靠结构匹配天然互通。这是"接口隔离原则"（给消费者刚刚好的接口，不多给）的一个低成本实现。

### 2.2 `stream_response` 签名逐符号拆解

```
def stream_response(
    self,
    *,                    ← ① 强制关键字参数分界线
    model: str,           ← ② 用哪个模型
    system: str,          ← ③ 系统提示词
    messages: list[AgentMessage],     ← ④ 完整对话历史
    tools: list[AgentTool],           ← ⑤ 可用工具清单
    signal: CancellationToken | None = None,   ← ⑥ 可选取消令牌
) -> AsyncIterator[ProviderEvent]     ← ⑦ 返回事件流
```

- **① `*` 单独一行**：loop 篇第 1 节讲过的强制关键字参数——调用方必须写 `provider.stream_response(model=..., messages=...)`，不能按位置传。五个参数里 `model`/`system` 都是字符串，按位置传极易传错顺序，关键字传法让错误在调用点就看得见；
- **⑦ 返回 `AsyncIterator[ProviderEvent]`**：注意 `stream_response` 本身是**普通同步方法**（`def` 不是 `async def`），返回的却是一个异步迭代器。"调用 = 拿到取货凭证，迭代 = 真正开始取货"的两段式设计——这是第 5 篇（provider.stream_response 深入）的主题，本文不重复展开，只强调一句：**这个签名形态是契约的一部分，五个真实厂商和 FakeProvider 都严格遵守**（调用瞬间绝不联网，第一次 `async for` 拉取才发起 HTTP 请求）。

34 行的 `provider.py` 就这么多。抽象层的"薄"是设计出来的：**契约越薄，实现越自由**。

## 3. `events.py`（91 行）—— 7 种厂商事件

如果说 `provider.py` 规定了"怎么要数据"，`events.py` 就规定了"数据长什么样"。全文 7 个类 + 1 个联合别名，没有任何逻辑代码。

### 3.1 七种事件全表

每个类都是 pydantic `BaseModel`，结构完全一致：`model_config = ConfigDict(extra="forbid")` + 一个 `type: Literal[...]` 判别字段 + 业务字段。

| 类（行号） | `type` 值 | 业务字段 | 语义：谁在什么时候发它 |
|---|---|---|---|
| `ProviderResponseStartEvent`（:14） | `"response_start"` | `model: str` | 请求被厂商接受，响应开始 |
| `ProviderRetryEvent`（:23） | `"retry"` | `attempt`、`max_attempts`、`delay_seconds`、`message`、`data?` | 瞬时失败（429/超时…），适配器决定重试 |
| `ProviderTextDeltaEvent`（:36） | `"text_delta"` | `delta: str` | 正文的一个流式文本碎片 |
| `ProviderThinkingDeltaEvent`（:45） | `"thinking_delta"` | `delta: str` | 思考/推理内容的一个碎片 |
| `ProviderToolCallEvent`（:54） | `"tool_call"` | `tool_call: ToolCall` | 一个**完整**的工具调用（不是碎片） |
| `ProviderResponseEndEvent`（:63） | `"response_end"` | `message: AssistantMessage`、`finish_reason?` | 响应完成，附完整成品消息 |
| `ProviderErrorEvent`（:73） | `"error"` | `message: str`、`data?` | 不可恢复的错误 |

文件里的排列顺序（start → retry → 两种 delta → tool_call → end → error）就是**一次响应的生命周期顺序**——语义排序即文档。

### 3.2 两套事件：ProviderEvent vs AgentEvent（重要！）

系列第 3 篇讲的 `tau_agent/events.py` 也是事件模块，别混淆。它们是**上下游的两套语言**：

| | `tau_ai/events.py`（本篇） | `tau_agent/events.py`（第 3 篇） |
|---|---|---|
| 视角 | **厂商**视角：一次 HTTP 流式响应发生了什么 | **Agent**视角：一次代理任务发生了什么 |
| 事件数 | 7 种 | 14 种（AgentStart/TurnStart/MessageDelta/ToolExecution…） |
| 联合别名 | `ProviderEvent`（:83-91） | `AgentEvent`（:119） |
| 生产者 | 5 个厂商适配器 | loop |
| 典型事件 | `ProviderTextDeltaEvent`（HTTP 层的文本碎片） | `MessageDeltaEvent`（"当前 assistant 消息长了新内容"） |
| 消费者 | loop | harness → CLI/TUI |

中间的翻译官是 loop：`loop.py:76` 调用 `provider.stream_response(...)` 拿到 `ProviderEvent` 流，然后 `loop.py:83-101` 用一串 `isinstance` 逐个识别并翻译成 `AgentEvent`。例如厂商层的 `ProviderTextDeltaEvent` 会被累积进消息缓冲，Agent 层则发出 `MessageDeltaEvent`（带"消息进行到哪了"的上下文）；厂商层的 `ProviderRetryEvent` 在 Agent 层翻译成 `RetryEvent` + 轮次事件。**两层各说各的语言，loop 是词典**。

### 3.3 判别联合：`type` 字段 + `Literal` + PEP 695

```python
type ProviderEvent = (                       # events.py:83-91
    ProviderResponseStartEvent
    | ProviderRetryEvent
    | ProviderTextDeltaEvent
    | ProviderThinkingDeltaEvent
    | ProviderToolCallEvent
    | ProviderResponseEndEvent
    | ProviderErrorEvent
)
```

三个语法点：

1. **`type X = ...`（PEP 695，Python 3.12+）**：新的类型别名语法。等价于旧写法 `ProviderEvent = Union[...]`，但 `type` 语句声明的是"纯类型别名"，延迟求值、不会被运行时执行。运行时 `ProviderEvent` 这个名字甚至不存在于模块命名空间——它只活在类型检查器的世界里；
2. **每个事件都有 `type: Literal["..."] = "..."`**：`Literal` 把字段取值钉死到一个字符串；默认值就是这个字符串本身。所以拿到任何一个事件对象，`event.type` 立刻告诉你它是什么——**判别字段（discriminator）**。序列化成 JSON 后依然保留这个字段，反序列化方靠它决定实例化哪个类（pydantic 的 discriminated union 就靠它加速分派）；
3. **为什么不用继承？** 一个 `ProviderEvent` 基类 + 7 个子类也能实现多态，但：序列化/反序列化要额外处理类名注册；字段校验分散；"这股流里可能出现哪几种消息"在类型系统里反而说不清。判别联合把答案直接写在类型别名里，JSON 友好、校验集中（每个类自带 `extra="forbid"`），这正是 messages 篇讲 `AgentMessage` 联合时的同一取舍。

### 3.4 `extra="forbid"`：拒绝字段漂移

每个类的 `model_config = ConfigDict(extra="forbid")` 表示：**构造/反序列化时出现类里没定义的字段就直接报错**（pydantic 默认是忽略未知字段）。为什么这么严？事件要经历"厂商 JSON → 适配器 → loop → session JSONL 落盘 → 恢复重放"的漫长旅程。如果中途某版代码往事件里塞了个新字段，宽松模式下它会**悄悄**穿过序列化往返；一旦下游按旧格式解析，字段丢失、行为不一致，bug 藏得更深。`forbid` 把"格式漂移"从静默数据损坏变成当场报错——**错误前置**。

### 3.5 错误即事件

`ProviderErrorEvent` 的存在宣告了一个架构决定：**厂商层的错误走数据流，不走异常**。整个 `tau_ai` 契约层没有一个自定义异常类——错误和"文本碎片"一样，是流里的一个普通事件，可以序列化、可以落盘、可以在 UI 上渲染成一条红色消息。下游（loop）拿到它决定是否终止本轮；上层（session）把它写进会话历史。

异常只在一个地方出现：**配置解析**（`env.py` 的 `RuntimeError`，第 10 篇讲）。分工逻辑：配置错误发生在"还没开始流"的阶段，抛异常拦下来最直接；流开始之后的错误，中断流再抛异常会撕毁已产出的事件序列——不如把错误作为流里的**最后一个事件**温柔送达。

## 4. `fake.py`（43 行）—— Protocol 的"活证据"

```python
class FakeProvider:
    """A provider that replays predefined event streams.

    Each call to `stream_response` consumes the next scripted stream. This gives
    agent-loop tests deterministic model behavior without network access.
    """
```

`FakeProvider` 是测试专用厂商：**不联网、按剧本回放事件**。它没有继承任何东西——上文说过，这正是 Protocol 结构匹配的用武之地。可以说 `fake.py` 是 `provider.py` 的"活证据"：34 行协议定义的形状，43 行就能给出一个完全合格的实现。

### 4.1 `__init__`（`fake.py:20-22`）：剧本 + 监视器

```python
def __init__(self, streams: Iterable[Iterable[ProviderEvent]]) -> None:
    self._streams = [list(stream) for stream in streams]
    self.calls: list[tuple[str, str, list[AgentMessage], list[AgentTool]]] = []
```

两件家当：

1. **`self._streams`：剧本列表**。调用方传入"每次调用应回放的事件流"的序列，构造时用列表推导式把每个流**物化成列表**（迭代器只能消费一次，先复制成列表才能反复/安全地取用）。比如测试想模拟"第一轮模型要求读文件、第二轮给出最终回答"，就传入两个流；
2. **`self.calls`：调用记录**。每次 `stream_response` 被调用，实参四元组 `(model, system, messages, tools)` 就被追加进来。这是测试替身里的 **spy（监视器）**模式——不但控制输出，还记录输入，测试末尾可以断言"loop 确实把这两条历史发给了厂商"。

### 4.2 `stream_response`（`fake.py:24-43`）：记账 → 取剧本 → 闭包生成器

```python
def stream_response(self, *, model, system, messages, tools, signal=None):
    """Replay the next scripted stream."""
    self.calls.append((model, system, list(messages), list(tools)))   # ① 记账
    stream = self._streams.pop(0) if self._streams else []            # ② 取下一份剧本

    async def iterator() -> AsyncIterator[ProviderEvent]:             # ③ 闭包生成器
        for event in stream:
            if signal is not None and signal.is_cancelled():
                return
            yield event

    return iterator()                                                  # ④ 交出"遥控器"
```

- **① 防御性浅拷贝**：`list(messages)` 复制列表本身（浅拷贝——消息对象仍共享，但"调用方事后往自己的列表里追加"影响不到已记录的快照）。`calls` 里的记录从此是调用那一刻的照片；
- **② 耗尽后返空流而不是报错**：`pop(0)` 从剧本列表头取一份（剧本按顺序消费，第一次调用回放第一份）；剧本用完了返回**空列表**——静默给出"模型什么都没说"的响应。这让"多跑了一轮循环"的测试得到可预测的空行为而不是异常崩溃（这是测试替身的取巧，不是生产代码的榜样——生产代码遇到意外状态应该大声失败）；
- **③ 闭包 async generator**：`iterator` 是定义在方法体内的异步生成器函数，它"打包带走"了外层的 `stream` 和 `signal`（harness 篇第 7 节讲过闭包的打包机制）。每次 `yield event` 之间检查取消牌——**协作式取消在事件之间轮询**：已 yield 出去的事件不会撤回，取消后不再产出新事件、安静收尾；
- **④ 同步方法返回异步迭代器**：`stream_response` 本身是 `def`，调用它**立刻**完成记账和取剧本并返回生成器对象，函数体（for 循环）要等第一次 `async for` 才启动。这与五个真实厂商的形态完全同构——真实厂商也是同步方法里搭好请求参数，返回内部 `async def iterator()`。**Fake 与真实的调用侧行为一致，测试结论才能平移到生产**。

### 4.3 可运行实验：亲手跑一次 FakeProvider

```python
import asyncio
from tau_ai import FakeProvider, ProviderResponseStartEvent, ProviderTextDeltaEvent, ProviderResponseEndEvent
from tau_agent.messages import AssistantMessage

async def main():
    fake = FakeProvider([
        [   # 第一份剧本
            ProviderResponseStartEvent(model="fake-1"),
            ProviderTextDeltaEvent(delta="你好"),
            ProviderTextDeltaEvent(delta="，世界"),
            ProviderResponseEndEvent(
                message=AssistantMessage(content="你好，世界"),
                finish_reason="stop",
            ),
        ],
    ])
    print("调用前 calls:", fake.calls)          # []

    events = fake.stream_response(model="fake-1", system="", messages=[], tools=[])
    print("调用后立刻:", fake.calls)             # 已记账！但 for 循环还没跑
    async for event in events:
        print(event.type, getattr(event, "delta", ""))

asyncio.run(main())
# 输出:
# 调用前 calls: []
# 调用后立刻: [('fake-1', '', [], [])]      ← 记账发生在调用瞬间
# response_start
# text_delta 你好
# text_delta ，世界
# response_end
```

对照 harness 篇的"同步前厅 + 异步车间"：记账是前厅（调用瞬间完成），事件产出是车间（迭代才启动）——一个 43 行的文件把整个包最重要的调用约定演示完毕。

## 5. 串起来：契约层的一次完整数据流

把四个文件接回真实链路（以 `tests/test_agent_loop.py` 的测试和未来第 10-13 篇的真实厂商为参照）：

```
调用方 (loop.py:76)
   │  provider.stream_response(model=…, messages=…, tools=…, signal=…)
   ▼
┌─ 契约层 ────────────────────────────────────────┐
│ ModelProvider 协议 ── 结构匹配 ──► 某个实现        │
│   (provider.py:21)      (anthropic/google/fake…)  │
│       │                                          │
│       ▼ 产出                                     │
│ 7 种 ProviderEvent (events.py)                    │
│   response_start → text_delta×N → … → response_end│
└──────────────┬───────────────────────────────────┘
               ▼
        loop.py:83-101 isinstance 翻译
               ▼
        14 种 AgentEvent (tau_agent/events.py)
               ▼
        harness 转播 → CLI/TUI 渲染
```

时刻表演算（用户在 TUI 发一句话，模型流式回答"你好"）：

| 时刻 | 发生什么 | 谁触发 |
|---|---|---|
| T0 | harness.prompt → loop 启动，调用 `provider.stream_response(...)` | loop.py:76 |
| T1 | 实现（真实厂商或 Fake）返回异步迭代器，**尚未联网/尚未产出** | provider.py 契约 |
| T2 | `async for` 拉取 → `response_start` | 实现 yield |
| T3 | `text_delta("你")`、`text_delta("好")` 逐个到达 | 实现 yield |
| T4 | `response_end(message=AssistantMessage("你好"))` 附完整成品 | 实现 yield |
| T5 | loop 逐个把 ProviderEvent 翻译成 AgentEvent 往上传 | loop.py:83-101 |
| T6 | 若用户中途按 Esc：signal 立牌 → 实现在下一次 yield 前看到 → 静默收尾 | CancellationToken 协作 |

## 值得记住的 Python 知识点小结

- **`typing.Protocol`**：只声明方法形状的接口；实现类零继承、按形状匹配，是鸭子类型的静态检查版。
- **`@runtime_checkable` 的缺席**：不加它，Protocol 不能用于 `isinstance`——纯静态约束，运行时零开销零检查。
- **`...`（Ellipsis）**：内置常量，接口方法体的惯用占位符，语义是"这里故意是空的"。
- **强制关键字参数 `*`**：多字符串参数的方法签名必备，调用点自文档、防传错序。
- **门面模块 / re-export**：`__init__.py` 只进货不上架自制商品，外界与内部文件布局解耦。
- **`__all__` 白名单**：约束 `import *`、给 IDE 和 lint 一份"故意导出"清单。
- **包级急加载 + SDK 惰性导入**：自家模块 import 时全加载，第三方 SDK 的 import 放方法内部按需加载。
- **判别联合**：`type: Literal[...]` 判别字段 + `type X = A | B` 联合别名（PEP 695），JSON 友好、校验集中，替代继承式多态。
- **`extra="forbid"`**：pydantic 拒绝未知字段，把格式漂移从静默损坏变成当场报错。
- **错误即事件**：流式过程中的错误是数据流里的普通事件；异常只用于"还没开始流"的配置错误。
- **测试替身 = 剧本（回放）+ 监视器（记录调用）**：`FakeProvider` 的 `_streams` 与 `calls` 二件套。
- **闭包 async generator**：同步方法内定义 `async def iterator()` 并返回其调用结果——"同步前厅、异步车间"的最小样板。
- **防御性浅拷贝**：记录/保存列表时 `list(...)` 拍快照，防调用方事后改动串账。

收个尾。`tau_ai` 契约层一共 232 行，却是整个厂商层的"宪法"：`provider.py` 规定谁能上岗（形状），`events.py` 规定产出什么（7 种事件），`fake.py` 证明这套契约足够简单（43 行即可合规上岗），`__init__.py` 把它们整理成一张对外的名片。读懂本篇，第 10 篇的基础设施（配置、HTTP、重试）和第 11-13 篇的五个厂商适配器，都只是在这部宪法下"干具体的活"而已。
