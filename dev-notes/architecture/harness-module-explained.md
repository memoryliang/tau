# `src/tau_agent/harness.py` 代码详解（面向 Python 初学者）

> 系列第 7 篇。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)、[anthropic](./anthropic-module-explained.md)。
> 本文讲解 Agent 的"有状态管家" `AgentHarness`,日期:2026-10-13。

## 整体作用

`harness.py:1` 的文档字符串是 *"Stateful reusable agent harness built on the pure loop"*——**建立在纯循环之上的、有状态的、可复用的 Agent 躯干**。

上一篇 loop 篇强调过:`run_agent_loop` 是"纯"的——**自己不保存任何状态**,对话历史是调用方传进来的列表,循环只往里追加,跑完一轮就忘。这个设计让它好测试、好嵌入,但也意味着:总得有**另一个角色**替你保管对话记录、记住"现在跑没跑"、接住用户在运行中插进来的新消息。这个角色就是 `AgentHarness`。

一个类比:**loop 是发动机,harness 是整辆车**。

| | **loop**（loop.py，第 4 篇） | **harness**（harness.py，本篇） |
|---|---|---|
| 类比 | 发动机：点火就转，转完就停 | 整辆车：油箱、导航、仪表盘、钥匙 |
| 状态 | **无状态**（历史由调用方传入） | **有状态**：持有转录、队列、订阅者、运行标志 |
| 生命周期 | 每次运行新建一个生成器，用完即弃 | 长期存活，一次会话从头用到尾 |
| 谁调用谁 | 被 harness 调用 | 被 CLI / TUI / `CodingSession` 调用 |
| 关心 UI 吗 | 不关心 | 也不关心（这是 `tau_agent` 层的铁律） |

整个文件一共 4 个组成部分，分工如下：

```
AgentHarnessConfig        配置单（model、system、tools、队列模式）
SimpleCancellationToken   取消令牌（一个安全的"停止"按钮）
QueuedMessages            队列快照（排队消息的只读照片）
AgentHarness              主角：把上面三样 + 对话历史 + 事件订阅捏在一起
```

数据流全景图（后文所有讲解都挂在这张图上）：

```
  调用方（CLI / TUI / CodingSession / 你自己的程序）
      │  prompt("…") / continue_() / steer() / follow_up() / cancel()
      ▼
┌─────────────────────────────────────────────┐
│               AgentHarness                 │
│  _messages           对话历史（账本）          │
│  _steering_queue     转向消息队列              │
│  _follow_up_queue    追加消息队列              │
│  _listeners          事件订阅者名单            │
│  _running            "正在运行"标志            │
│  _current_signal     本届取消令牌              │
└──────────────┬──────────────────────────────┘
               │ 每次运行：把账本 + 工具 + 三个回调交给 loop
               ▼
┌─────────────────────────────────────────────┐
│      run_agent_loop（loop.py，无状态）        │
│   反复问模型 → 执行工具 → 不断 yield 事件       │
└───────┬─────────────────────────┬───────────┘
        ▼                         ▼
  ModelProvider               AgentTool 执行
（厂商流式 API，第 5/6 篇）   （读文件/跑命令，第 1 篇）
               ▲
               │ 事件反向流出：AgentStart → Delta → … → AgentEnd
      调用方 async for 逐个消费、实时渲染
```

类文档字符串（`harness.py:63-68`）是一份**架构宣言**：

> The harness owns the transcript and delegates execution to `run_agent_loop`. It remains independent of CLI, Rich, Textual, session files, and coding-agent resource loading.

翻译：harness 拥有对话记录（转录），把执行委托给循环；它**不认识** CLI、Rich、Textual、会话文件、coding-agent 的资源加载。这正是 `index.md` 里"`tau_agent` 层必须保持可移植"这条边界在代码层的落点——上层（`tau_coding`）怎么换皮，这个文件一行不用改。

## 1. 模块头与导入（`harness.py:1-19`）

```python
"""Stateful reusable agent harness built on the pure loop."""

from __future__ import annotations

from collections import deque
from collections.abc import AsyncIterator, Awaitable, Callable, Sequence
from contextlib import suppress
from dataclasses import dataclass, field
from inspect import isawaitable
from typing import Literal

from tau_agent.events import AgentEvent, MessageEndEvent, MessageStartEvent, QueueUpdateEvent
from tau_agent.loop import run_agent_loop
from tau_agent.messages import AgentMessage, AssistantMessage, ToolResultMessage, UserMessage
from tau_agent.tools import AgentTool
from tau_ai.provider import ModelProvider

EventListener = Callable[[AgentEvent], Awaitable[None] | None]
QueueMode = Literal["one_at_a_time", "all"]
```

短短 19 行把本文件要用到的**全部新语法**都列队完毕——`deque`、`suppress`、`isawaitable`、`Literal`，每一个都会在后文对应的位置细讲。先看分组：

| 导入 | 来源 | 干什么用 | 对应前作 |
|---|---|---|---|
| `deque` | 标准库 `collections` | 双端队列，装排队消息 | 本篇第 13 节细讲 |
| `AsyncIterator` 等 4 个 | `collections.abc` | 类型标注 | loop 篇第 1 节 |
| `suppress` | 标准库 `contextlib` | "忽略这个异常" | 本篇第 7 节细讲 |
| `dataclass`, `field` | 标准库 `dataclasses` | 数据类装饰器 | 本篇第 2/3 节细讲 |
| `isawaitable` | 标准库 `inspect` | 判断"能不能 await" | 本篇第 11 节细讲 |
| `Literal` | 标准库 `typing` | 限定取值范围 | events 篇多次出现 |
| `AgentEvent` 等 | `tau_agent.events` | 事件类型 | 第 3 篇 |
| `run_agent_loop` | `tau_agent.loop` | 无状态主循环 | 第 4 篇 |
| 4 个消息类 | `tau_agent.messages` | 转录消息模型 | 第 2 篇 |
| `AgentTool` | `tau_agent.tools` | 工具声明 | 第 1 篇 |
| `ModelProvider` | `tau_ai.provider` | 厂商协议 | 第 5/6 篇 |

注意导入顺序本身就是架构的镜子：标准库在前、项目内在后，且 `tau_ai`（厂商层）只出现在最后一行——harness 认识厂商协议，但从不认识任何**具体厂商**（Anthropic/OpenAI 的名字在本文件中一次都没出现）。

### 细讲：两个类型别名（初学者版）

`harness.py:18-19` 定义了两个"小名"：

```python
EventListener = Callable[[AgentEvent], Awaitable[None] | None]
QueueMode = Literal["one_at_a_time", "all"]
```

**类型别名**就是给复杂类型起个短名字，后面写 `EventListener` 比每次写右边那一长串可读多了。运行时它就是个普通变量，没有任何魔法。

**`EventListener` 逐符号拆解：**

```
Callable[ [AgentEvent] , Awaitable[None] | None ]
          ─────┬─────   ─────────┬──────────
      第一个方括号：入参类型     逗号后：返回值类型
```

- 入参：一个 `AgentEvent`（14 种事件之一，第 3 篇）；
- 返回值：`Awaitable[None] | None`——**"可等待对象"或者"什么都没有"**。

这一句 `| None` 是关键设计：它允许**两种监听器**同时存在——

```python
def sync_listener(event):          # 同步监听器：普通函数，返回 None
    print(event.type)

async def async_listener(event):   # 异步监听器：协程函数，返回可等待对象
    await save_to_db(event)
```

第 11 节会看到 harness 如何用 `isawaitable` 在运行时分流这两者。

**`QueueMode`**：`Literal["one_at_a_time", "all"]` 表示"这个值只能是这两个字符串之一"。和枚举（`enum.Enum`）比：

| | `Literal` | `Enum` |
|---|---|---|
| 本质 | 受限的**字符串** | 独立的常量对象 |
| 运行时 | 就是普通的 `"all"` | 是 `QueueMode.ALL` 这样的实例 |
| 序列化 | 天然是字符串，直接进 JSON | 要额外转换 |
| 适用 | 取值少、就是纯标签 | 取值多、想绑定方法或防拼写 |

本项目里 `queue_mode` 只是二选一的开关标签，`Literal` 足够轻便——events 篇的事件 `type` 字段也是同样的取舍。

### 细讲：`from __future__ import annotations`（初学者版）

loop 篇第 1 节提过它，这里再给一句最小解释：它让文件里**所有类型标注延迟解析**（先当字符串存起来，需要时才求值）。好处是旧版本 Python 也能安全使用 `int | None`、`list[X]` 这些较新的标注写法。本文件标注密集（`deque[AgentMessage]`、`SimpleCancellationToken | None`……），这行导入是给它们统一铺路的。它必须写在文件所有其他导入之前（`harness.py:3`），否则语法报错。

## 2. `QueuedMessages`（`harness.py:22-32`）—— 队列快照

```python
@dataclass(frozen=True, slots=True)
class QueuedMessages:
    """Snapshot of harness-owned queued user messages."""

    steering: tuple[AgentMessage, ...] = ()
    follow_up: tuple[AgentMessage, ...] = ()

    @property
    def count(self) -> int:
        """Return the total queued message count."""
        return len(self.steering) + len(self.follow_up)
```

文档字符串里的 **snapshot（快照）** 是理解这个类的钥匙：它不是队列本身，而是队列**某一瞬间的照片**。harness 内部的队列一直在变（用户不停插消息、loop 不停取走），但外部拿到 `QueuedMessages` 的那一刻起，手里这张"照片"就**永远不变**了——之后队列再怎么动，不影响已拿到的对象。

为什么要这样？因为查询方（比如 TUI 想在输入框上方显示"还有 2 条排队消息"徽标）拿到快照后可以慢慢用，不必担心读的时候数据被改了一半。**"内部可变，出口不可变"**是并发/异步编程里反复出现的模式。

### 细讲：`@dataclass` 三连（初学者版）

`@dataclass(frozen=True, slots=True)` 一行压了三个机制，逐个拆：

**① `@dataclass` 本身**。写一个类只为了装几个字段时，`__init__`、`__repr__`、`__eq__` 都是体力活样板代码：

```python
class Point:                       # 手写版
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"
    def __eq__(self, other):
        return (self.x, self.y) == (other.x, other.y)
```

`@dataclass` 帮你**自动生成**这三个方法——你只声明字段：

```python
from dataclasses import dataclass

@dataclass
class Point:
    x: int
    y: int

p = Point(1, 2)          # 自动生成的 __init__，按字段名传参
print(p)                 # Point(x=1, y=2)   ← 自动生成的 __repr__
print(p == Point(1, 2))  # True              ← 自动生成的 __eq__（逐字段比较）
```

messages/events/tools 三篇里的 Pydantic `BaseModel` 是"加强版 dataclass"（多了运行时校验和序列化）；纯 `dataclass` 更轻，不需要校验时用它们。

**② `frozen=True`（冻结）**：生成的 `__init__` 会把字段存成只读，任何赋值都抛异常：

```python
@dataclass(frozen=True)
class FrozenPoint:
    x: int

p = FrozenPoint(1)
p.x = 99    # ❌ FrozenInstanceError: cannot assign to field 'x'
```

`QueuedMessages` 选 frozen 正是为了兑现"快照"承诺——**用类型系统强制"照片不可 P 图"**。

**③ `slots=True`**：让 Python 为该类生成固定的"字段槽位表"（`__slots__`），放弃每个实例自带的 `__dict__` 动态字典。两个效果：实例更省内存、属性访问略快；副作用是**不能再给实例临时塞新属性**，而且拼错字段名会立刻报错而不是悄悄创建：

```python
@dataclass(slots=True)
class Point:
    x: int

p = Point(1)
p.y = 2    # ❌ AttributeError: 'Point' object has no attribute 'y'
           #    （没有 slots 的普通类会默默创建 p.y，bug 从此藏身）
```

本文件两个 dataclass 都加了 `slots=True`——这类"配置/快照"小对象会被频繁创建，省内存是实打实的。

**④ `tuple[AgentMessage, ...] = ()` 默认值**。为什么这里直接写 `= ()` 而不用 `default_factory`？events 篇第 3 节讲过：因为**元组不可变**，所有实例共享同一个空元组毫无危害；`list`/`dict` 才需要工厂函数。第 3 节马上会见到需要工厂的反例。

**⑤ `@property count`**：把方法伪装成属性——调用方写 `snap.count` 而不是 `snap.count()`。语义上"排队总数"是个**派生值**（由两个字段算出来），用 property 表达"这是个属性，不是动作"很贴切。第 5 节还会系统讲 `@property`。

## 3. `AgentHarnessConfig`（`harness.py:35-44`）—— 配置单

```python
@dataclass(slots=True)
class AgentHarnessConfig:
    """Configuration for an `AgentHarness`."""

    provider: ModelProvider
    model: str
    system: str
    tools: list[AgentTool] = field(default_factory=list)
    max_turns: int | None = None
    queue_mode: QueueMode = "one_at_a_time"
```

和 `QueuedMessages` 对比，只加了 `slots` 没 `frozen`——配置允许修改（虽然 harness 自己从不改它，只读）。字段不多，但每个都有明确去向：

| 字段 | 类型 | 去向（谁最终消费它） |
|---|---|---|
| `provider` | `ModelProvider` | `run_agent_loop(provider=…)` → 厂商流式调用（`harness.py:205`） |
| `model` | `str` | `run_agent_loop(model=…)` → 指定模型名 |
| `system` | `str` | `run_agent_loop(system=…)` → 系统提示词 |
| `tools` | `list[AgentTool]` | `run_agent_loop(tools=…)` → 工具清单 |
| `max_turns` | `int \| None` | `run_agent_loop(max_turns=…)` → 轮数上限（`None` = 不限） |
| `queue_mode` | `QueueMode` | 不传给 loop！只被本文件的 `_drain_queue`（`harness.py:253`）使用 |

注意最后一行：**`queue_mode` 是 harness 自己的私有参数**，loop 对队列模式一无所知——loop 只管"敲门要消息"，一次给一条还是全给，是 harness 的事。职责切分得很干净。

### 细讲：可变默认值陷阱与 `default_factory`（初学者版）

`harness.py:42` 是 Python 著名陷阱的"标准正确写法"：

```python
tools: list[AgentTool] = field(default_factory=list)
```

先看**错误写法**会怎样：

```python
def add_item(item, bag=[]):        # ❌ 经典陷阱：默认列表在函数定义时创建一次
    bag.append(item)               #    之后所有调用共享同一个列表！
    return bag

print(add_item("a"))    # ['a']
print(add_item("b"))    # ['a', 'b']  ← "b" 混进了上一次的袋子
```

默认值**只在 `def` 执行那一刻创建一次**，之后每次调用复用同一个对象——可变默认值（list/dict/set）因此成为 Python 的头号坑之一，官方甚至有专门的术语 "mutable default argument"。

dataclass 字段同理，但 dataclass **主动帮你拦了**：

```python
from dataclasses import dataclass, field

@dataclass
class Bad:
    items: list = []        # ❌ ValueError: mutable default <class 'list'>
                            #    for field items is not allowed
```

正确姿势就是 `default_factory=list`：**传一个"每次造默认值时调用一下"的工厂函数**，每个实例都拿到崭新的列表：

```python
@dataclass
class Good:
    items: list = field(default_factory=list)   # ✅ 每个实例独立的新列表

a, b = Good(), Good()
a.items.append("x")
print(b.items)    # []  ← b 没被殃及
```

`list` 不带括号传的是**函数本身**（工厂），`field` 在生成 `__init__` 时遇到 `default_factory` 就调用它一次。顺带一提，`AgentHarness.__init__` 的 `messages: Sequence[AgentMessage] = ()`（`harness.py:74`）用空元组做默认值，理由同第 2 节——不可变，共享无害。

## 4. `SimpleCancellationToken`（`harness.py:47-59`）—— 协作式取消

```python
class SimpleCancellationToken:
    """Small cancellation token used by the harness and loop."""

    def __init__(self) -> None:
        self._cancelled = False

    def cancel(self) -> None:
        """Request cancellation."""
        self._cancelled = True

    def is_cancelled(self) -> bool:
        """Return whether cancellation has been requested."""
        return self._cancelled
```

全部代码就这么多：一个布尔标志 + 一读一写两个方法。但它代表了一个重要概念——**协作式取消（cooperative cancellation）**。

### 细讲：为什么"取消"只是一个标志位？（初学者版）

新手常以为"取消一个正在运行的任务"等于"把它的进程杀掉"。在 asyncio 世界里这样做有几个问题：

1. **杀得太粗暴**：工具可能正在写文件、发请求，硬中断会留下烂摊子；
2. **时机不受控**：`asyncio.Task.cancel()` 会在下一个 `await` 点抛 `CancelledError`，但纯 CPU 计算的代码段根本不经过 await，杀不掉；
3. **状态无法收尾**：调用方没有机会"把话说完"——比如给被打断的工具调用补一个失败结果（这正是本篇第 14 节的主角）。

协作式取消换了思路：**不杀，只立牌子**。

```
cancel() 被调用                loop / 工具在安全检查点主动回头查看
     │                              │
     ▼                              ▼
牌子立起来：_cancelled = True    if signal.is_cancelled(): 收尾、退出
（一瞬间完成，绝不阻塞）         （由执行者自己选择最安全的退出方式）
```

牌子立起来之后**谁负责看到它、什么时候看到**，全由执行者决定。`run_agent_loop` 在三处检查这个牌子（loop 篇讲过）：每轮开头、一次流结束后、每个工具调用前——所以取消的生效位置是"下一个检查点"，最多延迟一点点，但换来的是**干净的退出和完整的收尾**。

这个类还体现一个设计细节：`_cancelled` 私有，外部**只能**通过 `cancel()` 置真、通过 `is_cancelled()` 读取——**单向阀门**。没有任何办法把牌子放回去（不存在 `uncancel()`）。一次运行只有一个方向：跑着 → 被要求停 → 停。

最后是类型关系：`tools.py` 里定义了 `ToolCancellationToken` 协议（Protocol），只要求一个 `is_cancelled()` 方法。`SimpleCancellationToken` 没有继承它、也没有注册它，**仅凭"长着一模一样的方法"就满足协议**——Python 鸭子类型（"不看你是谁，只看你会什么"）+ 结构化类型检查的又一次应用。loop 篇追问三讲过同一件事在 `ModelProvider` 上的版本。

## 5. `AgentHarness` 的构造与属性（`harness.py:62-114`）

主角登场。先看类文档字符串（`harness.py:63-68`）——"可复用的有状态 Agent 大脑"，独立性宣言在"整体作用"一节已翻译过。然后是构造函数：

```python
    def __init__(
        self,
        config: AgentHarnessConfig,
        *,
        messages: Sequence[AgentMessage] = (),
    ) -> None:
        self._config = config
        self._messages = list(messages)
        self._listeners: list[EventListener] = []
        self._current_signal: SimpleCancellationToken | None = None
        self._running = False
        self._steering_queue: deque[AgentMessage] = deque()
        self._follow_up_queue: deque[AgentMessage] = deque()
```

7 个私有字段就是 harness 的**全部家当**，一张表看清各自的角色：

| 字段 | 初始值 | 角色 |
|---|---|---|
| `_config` | 传入的配置 | 每次运行时读的"设置单" |
| `_messages` | `list(messages)` | **账本**：对话转录，真正发给模型的历史 |
| `_listeners` | `[]` | 事件订阅者名单（第 7 节） |
| `_current_signal` | `None` | 本届运行的取消令牌（第 8 节） |
| `_running` | `False` | "正在运行"标志（第 10 节） |
| `_steering_queue` | `deque()` | 转向消息队列（第 9/13 节） |
| `_follow_up_queue` | `deque()` | 追加消息队列（第 9/13 节） |

注意 `harness.py:70-75` 签名里的两个细节：

- `*` 单独占一行——`messages` 只能按名字传（`AgentHarness(config, messages=[...])`），loop 篇第 1 节讲过的强制关键字参数；
- `self._messages = list(messages)`——**不是直接引用**传入的序列，而是复制一份新列表。构造完之后，外部那个序列怎么改都影响不到 harness 的账本。

### `messages` 属性（`harness.py:84-87`）—— 出口也是拷贝

```python
    @property
    def messages(self) -> tuple[AgentMessage, ...]:
        """Return an immutable snapshot of the current transcript."""
        return tuple(self._messages)
```

内部是 `list`，出口是 `tuple`——和第 2 节的快照思想一脉相承。

### 细讲：为什么要拷贝？—— 别名问题（初学者版）

Python 里变量不是"盒子"，而是"贴在对象上的标签"。把内部列表直接给出去，外部拿到的是**同一个对象**（别名）：

```python
class Shelf:
    def __init__(self):
        self._books = ["a", "b"]

    def books_bad(self):        # ❌ 返回内部引用
        return self._books

    def books_good(self):       # ✅ 返回拷贝
        return tuple(self._books)

s = Shelf()
snapshot = s.books_bad()
snapshot.append("c")            # 外部"顺手"改了一下
print(s._books)                 # ['a', 'b', 'c']  ← 内部状态被污染了！
```

harness 的 `_messages` 是**即将发给模型的完整历史**，被外部悄悄塞一条脏消息，轻则回答跑偏，重则请求被厂商拒绝。`tuple(...)` 出口 + `list(...)` 入口，进出两道门都做了隔离。这个模式在文件里出现了四次：`messages`、`queued_messages`、`clear_queues`、`queue_update_event`。

### 其余属性（`harness.py:89-114`）

```python
    @property
    def config(self) -> AgentHarnessConfig:
        """Return the harness configuration."""
        return self._config

    @property
    def is_running(self) -> bool:
        """Return whether a prompt or continuation is currently active."""
        return self._running

    @property
    def queued_messages(self) -> QueuedMessages:
        """Return a snapshot of queued steering and follow-up messages."""
        return QueuedMessages(
            steering=tuple(self._steering_queue),
            follow_up=tuple(self._follow_up_queue),
        )

    @property
    def pending_message_count(self) -> int:
        """Return the total queued message count."""
        return self.queued_messages.count

    def has_queued_messages(self) -> bool:
        """Return whether either queue has pending messages."""
        return bool(self._steering_queue or self._follow_up_queue)
```

- `config`：直接交出配置对象本身（没拷贝）——约定俗成配置视为"构造后不变"，拷贝反而浪费；
- `is_running`：把 `_running` 以只读方式暴露，外部**只能看不能改**——若 `_running` 是公开字段，调用方一句 `harness._running = True` 就能绕过所有状态检查；
- `queued_messages`：现做一张 `QueuedMessages` 快照照片（deque → tuple 各拷一次）；
- `pending_message_count`：委托给快照的 `count` property——小代码也能层层复用；
- `has_queued_messages`：注意 `bool(self._steering_queue or self._follow_up_queue)` 用了 Python 的**真值语义**——空 `deque` 是假值，非空是真值，等价于 `len(a) > 0 or len(b) > 0` 但更 Python 味。

顺带回答一个疑问：`is_running`、`pending_message_count` 是 property（属性不加括号），`has_queued_messages` 却是普通方法（要加括号）。社区惯例：**property 给"轻量的读"，方法名给"有动作含义或可能有开销的查询"**。本文件一律遵循。

## 6. 转录管理（`harness.py:116-122`）

```python
    def append_message(self, message: AgentMessage) -> None:
        """Append an existing message, useful for restoring session state."""
        self._messages.append(message)

    def replace_messages(self, messages: Sequence[AgentMessage]) -> None:
        """Replace the transcript, useful after durable context reconstruction."""
        self._messages = list(messages)
```

两个方法让调用方**从外面改账本**。harness 自己跑 loop 时往 `_messages` 追加 assistant/tool 消息，这两方法服务的是**运行之外**的场景：

| 方法 | 场景 | 实际消费者 |
|---|---|---|
| `append_message` | 从磁盘恢复会话：把 JSONL 里的一条条历史消息重新装回 harness | `CodingSession`（`src/tau_coding/session.py`）恢复/分支会话时 |
| `replace_messages` | 整本账换新：上下文压缩（compaction）后用精简版历史替换原全文 | 同上，压缩回放流程 |

为什么 harness 不自己读会话文件？因为"文件、路径、磁盘"属于 coding-agent 的资源世界，类文档字符串（`harness.py:67`）明确宣布与 session files 绝交——**harness 只认内存里的消息对象，持久化是上层的事**。这条边界让 harness 可以被嵌进任何环境（Web 服务、IDE 插件、测试）而不拖家带口。

## 7. `subscribe`（`harness.py:124-132`）—— 观察者模式

```python
    def subscribe(self, listener: EventListener) -> Callable[[], None]:
        """Subscribe to streamed events and return an unsubscribe callback."""
        self._listeners.append(listener)

        def unsubscribe() -> None:
            with suppress(ValueError):
                self._listeners.remove(listener)

        return unsubscribe
```

这是**观察者模式（observer pattern）**：事件源维护一份订阅者名单，事件发生时挨个通知。与主流消费方式（直接 `async for` 迭代 `prompt()` 返回的事件流）相比，`subscribe` 是第二种接入方式——**不迭代也能收到每一场直播**：

```
                      ┌── 订阅者 A（async for 主流）
  事件 ──► _notify ───┼── 订阅者 B（subscribe 注册的监听器）
                      └── 订阅者 C（……）
```

适用差异：迭代是"这一场直播我要全程跟着看"（消费者还掌控节奏——你不拉，生成器不走）；subscribe 是"后台悄悄帮我记一份"（旁听者，不影响主流程节奏）。生产代码里 `CodingSession` 走的是迭代路线（拿到事件还要逐条写 JSONL）；`subscribe` 目前主要服务于测试断言和未来扩展（比如挂一个遥测监听器）。

### 细讲：闭包—— `unsubscribe` 怎么"记住"listener 的？（初学者版）

`subscribe` 每次调用都会**现造一个新函数** `unsubscribe` 并返回。奇怪的是，这个函数体内并没有 `listener` 这个参数，它怎么知道该移除谁？

```python
def make_counter():
    count = 0
    def increase():
        nonlocal count
        count += 1
        return count
    return increase

a = make_counter()
b = make_counter()
print(a(), a(), a())   # 1 2 3
print(b())             # 1    ← b 有自己独立的 count，互不干扰
```

内层函数引用了外层作用域的变量时，Python 会把那个变量**连同函数一起打包带走**（这个打包体叫**闭包，closure**）——即使外层函数早已返回，变量依然活着。`unsubscribe` 打包带走了 `listener`，所以每个退订函数天生知道自己负责移除哪一个。

可运行的对照验证：

```python
def subscribe(listener):
    def unsubscribe():
        print(f"移除 {listener}")
    return unsubscribe

off_a = subscribe("监听器A")    # 现造一个"专门移除 A"的函数
off_b = subscribe("监听器B")    # 另一个，专门移除 B
off_a()    # 移除 监听器A
off_a()    # 移除 监听器A   ← 调多少次都只针对 A
off_b()    # 移除 监听器B
```

返回"退订函数"是前端和 Python 库里常见的**资源管理惯例**：谁订阅，谁拿着退订凭证，不想要了随时调用，订阅者自己不用暴露"移除某个监听器"的公共 API。

### 细讲：`with suppress(ValueError)`（初学者版）

`harness.py:129` 里的 `suppress` 来自标准库 `contextlib`。`list.remove(x)` 在 x 不存在时抛 `ValueError`。不处理的话，等价写法是：

```python
try:
    self._listeners.remove(listener)
except ValueError:
    pass
```

`with suppress(ValueError):` 一行表达同样的意思——"这个异常？预料之中，吞掉"。可读性更好的是它的**声明性**：读者一眼看出"作者明确知道这里会发生 ValueError 并决定无视"，而不是误读成忘了写异常处理。

为什么这里会出现"移除不存在的监听器"？因为退订函数可能被**调用多次**（调用方存了凭证、又在清理逻辑里重复调用），或者监听器已被其他途径移除。吞掉 ValueError 让退订成为**幂等操作**（做一次和做多次效果一样）——幂等是清理类 API 的美德。

## 8. `cancel`（`harness.py:134-137`）

```python
    def cancel(self) -> None:
        """Request cancellation for the currently running prompt, if any."""
        if self._current_signal is not None:
            self._current_signal.cancel()
```

harness 的取消按钮：把请求转交给**本届**取消令牌。三个要点：

1. **委托而非实现**——harness 自己不判断"循环跑到哪了"，它只立牌子，第 4 节的协作式机制负责剩下的事；
2. `is not None` 判断——没在运行（`_current_signal` 为 `None`）时静默跳过，取消一个"没在跑的东西"不算错误；
3. `if any:` 的文档字符串也点明了语义："if any"——**取消的粒度是"当前这次运行"**。

一次取消的完整旅程（把第 4、8、10、14 节提前串一下）：

```
TUI 按 Esc ──► session.cancel() ──► harness.cancel() ──► signal.cancel()
                                                                │ 牌子立起
   loop 在下一个检查点看到 is_cancelled() ◄─────────────────────┘
      │ 停止拉流、剩余工具调用标记取消、发 ErrorEvent(recoverable=True)
      ▼
   _run 的 finally：信号牌还在 → 补齐被中断工具的合成结果（第 14 节）
      → 清 _current_signal → _running = False
```

## 9. 消息排队 API（`harness.py:139-181`）

这一节处理 harness 最有产品味的功能：**Agent 正在跑的时候，用户又打了字，怎么办？** 打断太粗暴，丢弃太伤人——排队。四个入队方法 + 两个弹出方法 + 一个清空方法 + 一个状态方法：

```python
    def steer(self, content: str) -> QueueUpdateEvent:
        """Queue a steering message for the active or next run."""
        return self.steer_message(UserMessage(content=content))

    def steer_message(self, message: AgentMessage) -> QueueUpdateEvent:
        """Queue a message to inject after the current turn/tool batch."""
        self._steering_queue.append(message)
        return self.queue_update_event()

    def follow_up(self, content: str) -> QueueUpdateEvent:
        """Queue a follow-up message for when the active run would stop."""
        return self.follow_up_message(UserMessage(content=content))

    def follow_up_message(self, message: AgentMessage) -> QueueUpdateEvent:
        """Queue a message to inject when the current run would otherwise stop."""
        self._follow_up_queue.append(message)
        return self.queue_update_event()
```

每对方法里，前者是**便利版**（传个字符串，内部包成 `UserMessage`），后者是**完整版**（接受任意 `AgentMessage`，给恢复会话等高级场景留口子）。实现都只有两步：`append` 进对应队列 → 返回一张队列快照事件。

**steer 和 follow_up 的区别全在文档字符串的时机词里：**

| | `steer`（转向） | `follow_up`（追加） |
|---|---|---|
| 注入时机 | **本轮 / 本批工具结束后**，下一轮就开始生效 | 当前任务**本来要停下时**才生效 |
| 用户意图 | "方向不对，现在就纠偏" | "这事干完了，接着干那件" |
| loop 侧检查点 | 每轮结束、每批工具后都来问（`loop.py:169-187`） | 仅当模型给出**没有工具调用的最终回答**时才来问 |
| 类比 | 导航上中途改道 | 到站后追加下一程 |

loop 篇详细讲过 loop 侧的行为：转向消息注入后 loop **继续本轮循环**；follow_up 消息注入后 loop **不结束、继续跑**。harness 侧只负责把消息存进对的队列——"什么时候取"完全由 loop 的检查点决定。

**为什么两个方法都返回 `QueueUpdateEvent`？** 调用方（TUI）入队后立刻要刷新"排队中"徽标；把快照作为返回值直接递到手上，调用方不必再调一次 `queued_messages` 查询。`queue_update_event`（`harness.py:176-181`）负责做这张快照：

```python
    def queue_update_event(self) -> QueueUpdateEvent:
        """Return the current queue state as a portable agent event."""
        return QueueUpdateEvent(
            steering=tuple(message.content for message in self._steering_queue),
            follow_up=tuple(message.content for message in self._follow_up_queue),
        )
```

一个值得注意的细节：事件里装的是 `message.content` **字符串**，不是完整消息对象——第 3 篇讲过 `QueueUpdateEvent` 只有 `tuple[str, ...]` 字段。事件是发给 UI 的直播信号，UI 只需要显示"排队了什么文字"；把完整消息对象到处搬运既浪费又容易被误改。**"信号归信号，账本归账本"**。

再看弹出与清空（`harness.py:157-174`）：

```python
    def clear_queues(self) -> QueuedMessages:
        """Clear all queued messages and return the cleared snapshot."""
        snapshot = self.queued_messages
        self._steering_queue.clear()
        self._follow_up_queue.clear()
        return snapshot

    def pop_latest_follow_up(self) -> AgentMessage | None:
        """Remove and return the most recently queued follow-up message."""
        if not self._follow_up_queue:
            return None
        return self._follow_up_queue.pop()

    def pop_latest_steering(self) -> AgentMessage | None:
        """Remove and return the most recently queued steering message."""
        if not self._steering_queue:
            return None
        return self._steering_queue.pop()
```

- `clear_queues` **先拍照、后清空**：把清掉的内容还给调用方（"你刚取消排队的 2 条消息是这些"），顺序反了就什么都拿不到了；
- `pop_latest_*` 用 `deque.pop()`——**从右端弹出**，右端是最新入队的（`append` 也加在右端）。场景：用户排队后又反悔，撤回最后一条还没处理的消息。注意和第 13 节的 `popleft()`（从左端取最旧的）对照：**消费走左（先来先服务），撤回走右（后来先撤）**。

## 10. 核心：`prompt` / `continue_` / `_run`（`harness.py:183-230`）

现在是全文件的心脏。`prompt` 负责开启一次运行，`_run` 负责这次运行的全程转播。

### 10.1 `prompt`（`harness.py:183-190`）

```python
    def prompt(self, content: str) -> AsyncIterator[AgentEvent]:
        """Append a user message and run the agent loop."""
        self._ensure_not_running()
        self._append_interrupted_tool_results()
        self._running = True
        message = UserMessage(content=content)
        self._messages.append(message)
        return self._run(prompt_message=message)
```

短短 6 行干了 5 件事，逐行过：

| 行 | 动作 | 为什么 |
|---|---|---|
| `harness.py:185` | `_ensure_not_running()` | 单飞检查：正在跑就立刻 `RuntimeError`（第 12 节） |
| `harness.py:186` | `_append_interrupted_tool_results()` | 先修复上次可能留下的"半截转录"（第 14 节） |
| `harness.py:187` | `_running = True` | 立刻点亮"运行中"标志 |
| `harness.py:188-189` | 造 `UserMessage` 并追加进账本 | 用户的这句话从此进入历史，之后每轮都会发给模型 |
| `harness.py:190` | `return self._run(prompt_message=message)` | 交出转播权 |

最关键的认知点藏在最后一行：**`prompt` 是普通同步函数**（`def`，不是 `async def`），调用它**并不等于开始运行**。它只是做完了记账，然后返回一个"还没启动的转播器"。真正的运行要等调用方 `async for` 去拉。

### 细讲：同步前厅 + 异步车间（初学者版）

上一节末尾的认知点值得单独展开，因为它解释了 `prompt` 为什么长这样。

回顾 loop 篇补充篇"追问一"：**异步生成器是惰性的**——调用 `self._run(...)` 只创建生成器对象，函数体一行都不执行；第一次 `async for` 拉取时函数体才启动。这带来一个问题：如果 `_ensure_not_running`、`_running = True`、追加用户消息这些**记账动作**写在 `_run` 生成器体内，它们会被推迟到"第一次迭代时"才发生。后果：

1. 调用方 `h = harness.prompt("hi")` 之后立刻查 `h.is_running`，会得到 **False**（函数体还没跑）——状态和现实脱节；
2. 两次 `prompt()` 之间没有任何 `await`，若记账被推迟，两次调用可能都通过了"没在运行"的检查，重复开跑。

所以正确的切分是：

```
prompt()        ← 同步前厅：调用瞬间同步完成所有记账（检查、修复、点亮标志、追加消息）
   │  return 交出一个"未启动的异步生成器"
   ▼
_run()          ← 异步车间：被 async for 拉动后才启动，负责真正的转播
```

用同步生成器做个最小对照实验（异步同理）：

```python
def runner():
    print("  [车间] 函数体启动")     # 迟早才执行的"车间"部分
    yield "事件A"

def prompt():
    print("  [前厅] 记账：点亮运行标志")   # 调用瞬间立刻执行的"前厅"部分
    return runner()

gen = prompt()
# 输出：[前厅] 记账：点亮运行标志     ← 调用瞬间，前厅已跑完
# （车间一行没跑）

for event in gen:
    print("  收到", event)
# 输出：[车间] 函数体启动             ← 第一次迭代才启动
#       收到 事件A
```

loop 篇讲过测试替身 `fake.py` 用 `def` + 内层 `async def` 实现同样的两段式；harness 这里更直观——**`prompt` 是前厅，`_run` 是车间**。函数注释虽没写，结构本身就是答案。

### 10.2 `continue_`（`harness.py:192-197`）

```python
    def continue_(self) -> AsyncIterator[AgentEvent]:
        """Continue the agent loop without appending a new user message."""
        self._ensure_not_running()
        self._append_interrupted_tool_results()
        self._running = True
        return self._run()
```

和 `prompt` 逐行相同，**只少一件事：不追加新的用户消息**。名字末尾的下划线（`continue_`）是因为 `continue` 是 Python 关键字，不能用作标识符，加下划线"让路"——同类命名还有 `class_`、`import_`。

使用场景在消费者 `CodingSession` 里能看到两处（`src/tau_coding/session.py:1274`）：上下文超限被厂商拒绝后，压缩/裁剪完历史，用 `continue_()` 原地重跑；以及恢复一次被中断的运行。"继续"和"新输入"是两种不同的语义动作，分两个方法表达。

### 10.3 `_run`（`harness.py:199-230`）—— 转播流水线

```python
    async def _run(self, *, prompt_message: UserMessage | None = None) -> AsyncIterator[AgentEvent]:
        signal = SimpleCancellationToken()
        self._current_signal = signal
        pending_prompt_event = prompt_message
        try:
            async for event in run_agent_loop(
                provider=self._config.provider,
                model=self._config.model,
                system=self._config.system,
                messages=self._messages,
                tools=self._config.tools,
                max_turns=self._config.max_turns,
                signal=signal,
                get_steering_messages=self._drain_steering_messages,
                get_follow_up_messages=self._drain_follow_up_messages,
                get_queue_update=self.queue_update_event,
            ):
                await self._notify(event)
                yield event
                if pending_prompt_event is not None and event.type == "turn_start":
                    start = MessageStartEvent(message_role="user")
                    end = MessageEndEvent(message=pending_prompt_event)
                    for prompt_event in (start, end):
                        await self._notify(prompt_event)
                        yield prompt_event
                    pending_prompt_event = None
        finally:
            if signal.is_cancelled():
                self._append_interrupted_tool_results()
            if self._current_signal is signal:
                self._current_signal = None
            self._running = False
```

逐块拆。

**① 开场三件套（`harness.py:200-202`）**。每次运行现场造一个**新的**取消令牌（每届运行一个，互不干扰——上届的取消不应波及下届）；把它挂到 `self._current_signal` 上，这样第 8 节的 `cancel()` 才有东西可按；`pending_prompt_event` 暂存"待补发用户消息事件"的任务（下面 ③ 详说）。

**② `async for` 的参数表（`harness.py:204-215`）**。前 6 个参数来自配置和账本，一眼即懂；后 3 个是**回调注入**——注意传的是**方法本身**（不带括号！）。`self._drain_steering_messages` 是"绑定方法"（bound method）：它打包了"调用 `self._drain_steering_messages()`"这个动作，交给 loop 后，loop 在合适的时机"敲门"调用它。loop 篇追问三讲过这套依赖注入：**loop 保持无状态，队列归 harness 所有，loop 只在检查点来拉**。

**③ 事件中转流水线（`harness.py:216-217`）**：

```
loop yield 事件 ──► await self._notify(event)   （广播给订阅者）
                    yield event                 （交付给 async for 的调用方）
```

harness 对每个事件做**且仅做**两件事：先广播、再转发。它不修改、不过滤、不加工——转播员不是编辑。`_notify` 的细节第 11 节讲。

**④ `pending_prompt_event` 补发用户消息事件（`harness.py:218-224`）**。这是全文件最精巧的一段，值得放慢。

问题：用户消息是 **harness** 在 `prompt()` 里追加进账本的，而 loop 只对**自己产出**的 assistant/tool 消息发 `MessageStartEvent`/`MessageEndEvent`（loop 篇讲过它的 yield 点）。也就是说，如果不补，事件流里**永远不会有"用户发了这句话"的记录**——UI 上用户的气泡就显示不出来。

解法：harness 记着这笔"欠账"（`pending_prompt_event`），在事件流里**第一个 `turn_start`** 出现时，一次性补发两件套：

```python
start = MessageStartEvent(message_role="user")     # "用户消息开始"
end = MessageEndEvent(message=pending_prompt_event) # "用户消息结束"（附完整成品）
```

细看这三行的讲究：

- **为什么等 `turn_start` 才补，而不是 `_run` 一启动就补？** 对照第 3 篇的事件时间线，loop 开场先发 `AgentStartEvent`，再发 `TurnStartEvent(turn=0)`。补发点选在 `turn_start` 之后，事件顺序就是"运行开始 → 第 0 轮开始 → 用户消息 → 模型流式输出"，与 loop 自身的时间线严丝合缝；用户气泡恰好出现在"模型开始处理这轮"的位置。
- **`event.type == "turn_start"`**：`type` 是每个事件的判别字段（第 3 篇的 `Literal` 标签），做字符串比对即可识别事件种类——不用 `isinstance` 逐类判断，这正是判别联合的好处。
- **`pending_prompt_event = None`**：补完立即清账，保证**只补一次**——第 2、3 轮的 `turn_start` 不会再重复发用户消息事件。
- 一个诚实的边界：若 loop 在任何 `turn_start` 之前就终止（比如参数校验失败直接报错结束），欠账不会补发——用户消息在账本里，但事件流里没有它的出场记录。极端边界，调用方以账本为准即可。

**⑤ `finally` 收尾三件事（`harness.py:225-230`）**：

```python
        finally:
            if signal.is_cancelled():
                self._append_interrupted_tool_results()
            if self._current_signal is signal:
                self._current_signal = None
            self._running = False
```

第一件：本届令牌显示被取消过 → 立刻修复转录（第 14 节细讲修什么）。第二件：只有当"挂在 harness 上的令牌**就是**本届令牌"时才清空——`is` 是**身份比较**（两个名字是否指向同一个对象），不是值比较。这是防御性编程：万一将来出现嵌套/并发运行的复杂情形，后启动的运行覆盖了 `_current_signal`，先结束的运行也不会误清别人的牌子。第三件：熄灭"运行中"标志，harness 回到可接受新 prompt 的状态。

### 细讲：`finally` 遇上生成器—— 为什么"无论怎么退出"都收尾？（初学者版）

`finally` 的标准语义初中级读者都熟：`try` 块无论正常走完、抛异常、还是 `return`/`break` 退出，`finally` 都执行。但生成器多了一种退出方式，值得单独验证——**消费者中途离场**：

```python
def stream():
    try:
        yield "事件A"
        yield "事件B"
        yield "事件C"
    finally:
        print("  [finally] 收尾执行了！")

gen = stream()
print(next(gen))   # 事件A
gen.close()        # 消费者说"剩下的不要了"
                   # 输出：[finally] 收尾执行了！
```

`gen.close()` 会在生成器暂停的 `yield` 处注入一个 `GeneratorExit` 异常，生成器没接住它就会退出——**但 `finally` 照样执行**。对应到真实场景：TUI 用户按 Esc 放弃消费事件流、窗口关闭、外层任务被取消……无论 `_run` 的 `async for` 循环以何种方式中断，`finally` 都会熄灯锁门。这就是 harness 敢把"状态复位"和"转录修复"全押在 `finally` 里的底气。

## 11. `_notify`（`harness.py:232-236`）

```python
    async def _notify(self, event: AgentEvent) -> None:
        for listener in list(self._listeners):
            result = listener(event)
            if isawaitable(result):
                await result
```

四行代码解决两件事。

**第一件：同步/异步监听器统一接待**。第 1 节说过 `EventListener` 的返回类型是 `Awaitable[None] | None`。运行时区分它们的方式：

```python
result = listener(event)     # 同步监听器 → None；异步监听器 → 协程对象
if isawaitable(result):      # "这东西能 await 吗？"
    await result             # 能 → 等它做完
```

`inspect.isawaitable(x)` 判断 x 是否**可以**被 `await`（协程对象、asyncio 的 Task/Future 都算）。为什么不直接 `await result`？因为 `await None` 会直接 `TypeError`——`await` 只接受可等待对象，必须先问一句。可运行的对照：

```python
import asyncio
from inspect import isawaitable

async def main():
    r1 = print("同步监听器被调用")     # 返回 None
    print(isawaitable(r1))            # False → 不 await
    r2 = asyncio.sleep(0)             # 协程对象
    print(isawaitable(r2))            # True  → await 它
    await r2

asyncio.run(main())
```

顺带区分一对容易混淆的函数：`isawaitable(x)` 问"x **能不能** await"；`asyncio.iscoroutine(x)` 问"x 是不是协程对象"（范围更窄）。harness 想要的是前者——凡是能等的都等，管它是协程还是 Task。

**第二件：`for listener in list(self._listeners)` 的拷贝**。为什么不直接遍历 `self._listeners`？因为**监听器回调里可能退订（修改名单）**——而"边遍历边增删正在遍历的列表"是 Python 的经典深坑：

```python
nums = [1, 2, 3, 4]
for n in nums:
    if n == 2:
        nums.remove(n)     # ❌ 遍历中删除元素
print(nums)                # [1, 3, 4]  ← 3 被跳过了！
```

原理：列表内部用"游标位置"遍历，删掉元素后后面的元素整体前移，游标却照常 +1，于是紧随其后的元素被跳过。修法就是先拷贝一份再遍历——`_notify` 和第 14 节的修复逻辑（`tuple(self._messages)`）用了同一招，本文件把这个坑防了两次。

## 12. `_ensure_not_running`（`harness.py:238-242`）

```python
    def _ensure_not_running(self) -> None:
        if self._running:
            raise RuntimeError(
                "AgentHarness is already running; use steer() or follow_up() to queue messages."
            )
```

单飞（single-flight）守卫：同一个 harness **同一时刻只允许一次运行**。为什么这么严格？回看第 5 节的字段表：`_messages`、`_current_signal`、`_running` 都是**单份**的。两个运行并发意味着：

- 两台 loop 同时往一本 `_messages` 里追加，历史交错失真；
- `cancel()` 只有一块取消牌，按给谁？
- 两股事件流从同一个 `yield` 出口交错涌出，UI 无法分辨。

所以这不是保守，而是状态机模型决定了"运行中"只能有一个。想插话？错误消息本身就把出路指明了——**"use steer() or follow_up() to queue messages"**。好的异常消息是 API 文档的一部分：报错的同时教会用户正确的用法。

`RuntimeError` 的选择也合规矩：不是参数错（`ValueError`）、不是类型错（`TypeError`）、不是状态没初始化，而是"**当前状态下这个操作不合法**"——Python 惯例里这类错误归 `RuntimeError`。

## 13. 队列抽取 `_drain_queue`（`harness.py:244-257`）

```python
    def _drain_steering_messages(self) -> tuple[AgentMessage, ...]:
        return self._drain_queue(self._steering_queue)

    def _drain_follow_up_messages(self) -> tuple[AgentMessage, ...]:
        return self._drain_queue(self._follow_up_queue)

    def _drain_queue(self, queue: deque[AgentMessage]) -> tuple[AgentMessage, ...]:
        if not queue:
            return ()
        if self._config.queue_mode == "all":
            messages = tuple(queue)
            queue.clear()
            return messages
        return (queue.popleft(),)
```

三个小方法回答一个问题：**loop 敲门要消息时，一次给多少？**

| `queue_mode` | 行为 | 适用情形 |
|---|---|---|
| `"one_at_a_time"`（默认） | `popleft()` 弹出**最旧的 1 条**，包成单元素元组 | 每条消息单独消化，节奏最稳 |
| `"all"` | 整个队列 `tuple()` 拍照 → `clear()` → 全交出去 | 用户一口气连发几条，没必要分 N 轮逐条喂 |

三个细节：

1. `if not queue: return ()`——空队返回**空元组**而不是 `None`。loop 侧拿到 `()` 做 `if messages:` 判断即可，"空"用空序列表达比用 `None` 少一种分支；
2. `"all"` 分支的 `tuple(queue)` + `clear()` 与 `clear_queues` 一样是**先拍照后清空**；
3. 返回类型又是 `tuple`——这些元组最终会被 loop 追加进 `_messages`，交给出去的东西保持不可变是稳妥习惯。

### 细讲：`deque` —— 为什么不用 list？（初学者版）

`harness.py:5` 导入的 `deque`（读作"deck"，**d**ouble-**e**nded **que**ue，双端队列）来自标准库 `collections`。它和 `list` 都能装东西，核心差异在**两端操作的代价**：

| 操作 | `list` | `deque` |
|---|---|---|
| 尾部加/取（`append` / `pop`） | O(1) | O(1) |
| **头部加/取**（`appendleft` / `popleft`） | **O(n)** ❌ | **O(1)** ✅ |
| 中间随机访问 `q[i]` | O(1) | O(n) ❌（本来就不该这么用它） |

`list` 底层是一块连续内存，`pop(0)` 删掉头元素后**其余全部元素要整体前移一格**——队列越长越慢：

```
list.pop(0)：  [A│B│C│D│E] → 删A → [B│C│D│E│ ]  （B~E 全部搬家，n 次操作）
deque.popleft()：[A│B│C│D│E] → 删A → [B│C│D│E]  （挪一下头指针，1 次操作）
```

排队消息恰恰是"**尾部进、头部出**"的标准队列模式，且队列长度不可控（用户可以连发很多条），`deque.popleft()` 是教科书级选型。而它**不擅长**的随机访问，队列场景根本用不到——选型对味。

`if not queue` 又是真值语义：空 `deque` 为假。`append`（右进）、`popleft`（左出，消费）、`pop`（右出，撤回，第 9 节）、`clear`（清空）——`deque` 的四个动作各就各位。

最后把接线图补全，看回调是怎么接到 loop 上的（`harness.py:212-214`）：

```
harness 侧                          loop 侧（loop.py:169-187 _drain_queued_messages）
────────────                        ────────────────
_drain_steering_messages ─┐
                          ├── 作为回调参数传入 ──► 每轮结束/每批工具后：
_drain_follow_up_messages ─┤                       msgs = get_steering_messages()
                           │                       ← 敲门，harness 当场抽队列
queue_update_event ────────┘                      ……取完再 get_queue_update() 发快照事件
```

harness 把**抽队列的动作**（而不是队列本身）交给 loop，loop 自始至终不知道 `deque` 的存在——第 3 节那行"`queue_mode` 不传给 loop"的呼应点在这里兑现。

## 14. 转录修复 `_append_interrupted_tool_results`（`harness.py:259-298`）

全文件最"实战"的一段，处理一个真实世界的坑。先看公开包装（`harness.py:259-266`）：

```python
    def append_interrupted_tool_results(self) -> int:
        """Repair a transcript left mid-tool-call by an interrupted run.

        Returns the number of synthetic tool results that were appended.
        """
        before_count = len(self._messages)
        self._append_interrupted_tool_results()
        return len(self._messages) - before_count
```

公开方法只是给私有实现套了个**计数器**：修复前后各量一次账本长度，差值就是补了几条。供上层/测试定量验证。真正的逻辑在私有版（`harness.py:268-298`）：

```python
    def _append_interrupted_tool_results(self) -> None:
        """Repair a transcript left mid-tool-call by an interrupted run.

        OpenAI-compatible providers reject a transcript where an assistant tool
        call has no matching tool result anywhere in the submitted history. If
        the UI cancels the worker while a tool is still running, the normal loop
        may not get a chance to append the cancellation result, so repair that
        gap before the next model request.
        """
        returned_ids = {
            message.tool_call_id
            for message in self._messages
            if isinstance(message, ToolResultMessage)
        }
        for message in tuple(self._messages):
            if not isinstance(message, AssistantMessage):
                continue
            for tool_call in message.tool_calls:
                if tool_call.id in returned_ids:
                    continue
                returned_ids.add(tool_call.id)
                content = "Tool call interrupted by user"
                self._messages.append(
                    ToolResultMessage(
                        tool_call_id=tool_call.id,
                        name=tool_call.name,
                        content=content,
                        ok=False,
                        error=content,
                    )
                )
```

### 问题背景：厂商 API 的"配对"硬约束

回忆 messages 篇：assistant 消息可以带 `tool_calls`（"我要调 read_file"），随后必须跟一条 `ToolResultMessage`（"调用结果在此"），两者靠 `tool_call_id` 配对。**OpenAI 兼容厂商把"配对"当成硬性校验**：提交的历史里如果某个 `tool_call` 找不到对应结果，直接拒绝整个请求（HTTP 400）。这是对方服务器定的规矩，绕不过去。

正常流程不会违约——loop 执行完工具就把结果追加进账本，连"被取消"都有兜底（loop 篇讲过：剩余工具调用会被标记合成"已取消"结果）。但 docstring 指出了一个缝隙：**如果 UI 在工具还在跑的时候就放弃/杀掉了任务**，loop 可能来不及走完兜底流程，账本就停在了"assistant 说要调工具，结果永远没来"的半截状态：

```
正常：  … → AssistantMessage(tool_calls=[X]) → ToolResultMessage(X) → 下一轮…
中断：  … → AssistantMessage(tool_calls=[X]) → （没了）❌ 下次请求 400
修复后：… → AssistantMessage(tool_calls=[X]) → ToolResultMessage(X, ok=False,
              error="Tool call interrupted by user") → 合法历史 ✅
```

### 代码走读

**第一遍扫描（`harness.py:277-280`）——建"已回话"名册**：

```python
returned_ids = {
    message.tool_call_id
    for message in self._messages
    if isinstance(message, ToolResultMessage)
}
```

`{... if ...}` 是**集合推导式**（set comprehension）：一遍扫完账本，收集所有已有结果的 `tool_call_id`。为什么必须**先**建全量名册、不能边走边修？因为**结果的顺序无保证**——一条 assistant 的工具结果可能出现在历史**更靠后**的位置（甚至隔了好几条消息），单遍扫描走到孤儿处时还没见过它的结果，会误判成孤儿。先花一遍 O(n) 建好名册，第二遍查询就是 O(1)（集合的哈希查找），整体 O(n)，两遍快过一遍错。

**第二遍扫描（`harness.py:282-288`）——找孤儿**：遍历所有 assistant 消息的每个 `tool_call`，`id` 在名册里的跳过；不在的就是孤儿——**立即** `returned_ids.add(...)` 再合成结果。这个 `add` 看似多余（同一个 id 出现两次的情况罕见），实则保住了**幂等性**：万一历史里真有重复 id，第二条也不会重复修复；而且让"修复方法连跑两遍结果一样"成为不变式——本方法被调用的三个时机（见下）本就可能连续触发，幂等是安全网。

**`for message in tuple(self._messages)`**——又见遍历拷贝！修复过程要往 `self._messages` **append**，直接遍历它自己就是第 11 节演示过的"边遍历边改"深坑。这里不需要担心新 append 的消息被遍历到（新的是 `ToolResultMessage`，`isinstance` 检查会跳过），但拷贝遍历让正确性不依赖这种巧合。

**合成结果（`harness.py:289-298`）**：

```python
content = "Tool call interrupted by user"
self._messages.append(
    ToolResultMessage(
        tool_call_id=tool_call.id,   # 与孤儿的 id 严格配对
        name=tool_call.name,
        content=content,
        ok=False,                    # 明确告诉模型：这个调用没成
        error=content,
    )
)
```

补的不是假成功，而是**诚实的失败**：`ok=False` + `error` 写明"被用户打断"。模型下一轮看到这条结果，能理解处境（"用户中断了它，也许该换个方式或询问用户"），而不是对着无结果干等。这体现了 agent 设计的一条原则：**喂给模型的历史要始终真实、自洽**。

### 三个调用时机

| 时机 | 位置 | 角色 |
|---|---|---|
| 下次运行**开始前** | `prompt()` / `continue_()` 开头（`harness.py:186`、`harness.py:195`） | 预防：不管上次怎么断的，先修再跑 |
| 本届运行**结束时** | `_run` 的 `finally`（`harness.py:226-227`），仅当 `signal.is_cancelled()` | 及时：取消后立刻补齐，别过夜 |
| 外部**手动兜底** | 公开的 `append_interrupted_tool_results()`（`harness.py:259`） | 兜底：上层恢复会话后自行调用，还能拿到修复条数 |

三道保险 + 幂等性，多调无害、少调有救——防御性设计的样板。

## 15. 串起来：一次完整交互的时间线

把 14 节内容接回真实消费者。生产链路上 harness 的直接上级是 `CodingSession`（`src/tau_coding/session.py`，TUI 和 CLI 都经由它），关键接线点：

| 接线点 | 位置 | harness 侧 API |
|---|---|---|
| 构造（新建/恢复） | `session.py:310`、`session.py:1366` | `AgentHarness(config, messages=历史)` |
| 发起运行 | session 转发用户输入 | `prompt()` / `continue_()`（溢出重试用，`session.py:1274`） |
| 逐事件持久化 | session 迭代事件流 | 每个含完整消息的事件写一条 JSONL |
| 运行中插话 | `session.py:1234-1243` | `steer()` / `follow_up()`（当 `harness.is_running`） |
| 用户按 Esc | `session.py:657-659` | `cancel()` |
| 队列徽标/会话恢复 | session 多处 | `queue_update_event()` / `clear_queues()` / `append_message` / `replace_messages` |

**主时间线**（用户在 TUI 输入"帮我看看 main.py"）：

```
用户输入 ──► session.prompt("帮我看看 main.py") ──► harness.prompt(...)
                                                      │ 前厅记账（第 10.1 节）
                                                      ▼
                                              async for 开始拉动 _run
loop: AgentStartEvent ──► TurnStartEvent(0)
      └─► harness 补发 user 消息 start/end（第 10.3 节 ④，用户气泡出现）
      MessageDeltaEvent × N ──► TUI 打字机渲染
      MessageEndEvent(assistant) ──► session 写入 JSONL
      ToolExecutionStart/End ──► TUI 显示"正在读取 main.py…"
      （有工具调用 → 下一轮；每轮后 loop 敲门抽转向队列）
loop: 无工具调用的最终回答 ──► 抽 follow_up 队列
      ├─ 空且无转向 ──► TurnEnd ──► AgentEndEvent ──► _run finally 熄灯
      └─ 有 follow_up ──► 注入继续跑（场景 C）
```

**场景 A：运行中转向**。模型正在流式输出时用户敲入"等等，先只看函数签名"：

```
delta 流中 ──► 用户输入 ──► session 判断 is_running ──► harness.steer("…")
              消息进 _steering_queue；返回的 QueueUpdateEvent → TUI 显示"排队中"
本轮消息流结束/工具批次结束 ──► loop 敲门 get_steering_messages()
              ──► _drain_queue 按 queue_mode 抽取 ──► 消息入账本（带 start/end 事件）
              ──► 下一轮：模型带着纠偏指令继续 ──► 方向转过来了
```

**场景 B：取消与修复**。工具还在跑，用户按 Esc：

```
Esc ──► session.cancel() ──► harness.cancel() ──► signal.cancel()（第 8 节）
loop 在检查点看到 is_cancelled() ──> 停流、剩余工具标"已取消"、发 ErrorEvent(recoverable=True)
_run finally：signal 被取消过 ──► _append_interrupted_tool_results()（第 14 节）
              ──► 清 _current_signal ──► _running = False
下次 prompt/continue_ 前还会再修一遍（幂等，多修无害）
```

**场景 C：follow_up 续跑**。任务快完了，用户提前排下一件事：

```
用户敲入"干完后跑一下测试" ──► harness.follow_up("…")（进 _follow_up_queue）
loop：模型给出无工具调用的最终回答 ──> 本来要停了 ──> 敲门 get_follow_up_messages()
      ──> 取到消息 ──> 注入账本（带 user 气泡事件）──> turn 继续涨，任务接着干
      直到某次"想停 + 队列空"才真正 AgentEnd
```

想动手验证以上全部行为，`tests/test_agent_harness.py`（449 行、14 个测试）是最好的教材：覆盖 prompt/continue、subscribe 退订、取消后的转录修复、并发 prompt 被拒、两种 `queue_mode` 的抽取差异、steer/follow_up/pop_latest——每条时间线都有对应测试可对照运行。

## 值得记住的 Python 知识点小结

| 知识点 | 在本文件 | 一句话要领 |
|---|---|---|
| 类型别名 | `harness.py:18-19` | 给复杂类型起小名，`Callable[[入参], 返回]` 方括号两段式 |
| `Literal` | `QueueMode` | 少量字符串标签用 `Literal`，比枚举轻 |
| `@dataclass(frozen=True, slots=True)` | `QueuedMessages` | 自动生成样板方法；frozen 锁写、slots 省内存防拼错 |
| `field(default_factory=list)` | `AgentHarnessConfig` | 可变默认值的唯一正确写法，每个实例独立新对象 |
| `deque` + `popleft` | 两个队列 | 头部操作 O(1)；排队场景完胜 `list.pop(0)` 的 O(n) |
| 协作式取消 | `SimpleCancellationToken` | 不杀任务只立牌子，执行者在检查点自己优雅退出 |
| 同步前厅 + 异步车间 | `prompt` → `_run` | 惰性生成器下，记账必须在普通函数里同步完成 |
| `tuple(...)` 快照出口 | `messages`、`queued_messages` | 内部可变、出口不可变，防外部别名污染 |
| `@property` | 全文件 | 把无参方法伪装成属性，表达"这是读、不是动作" |
| 闭包退订函数 | `subscribe` | 内层函数打包外层变量带走，天然记住"该删谁" |
| `contextlib.suppress` | `subscribe` | 声明式吞掉预期异常，实现幂等清理 |
| `inspect.isawaitable` | `_notify` | 先问"能不能 await"再 await，统一接待同步/异步回调 |
| 遍历前拷贝 | `_notify`、修复逻辑 | 边遍历边增删会跳元素，`list(...)`/`tuple(...)` 先复制一份 |
| `is` 身份比较 | `finally` 清令牌 | 只清"自己那届"的牌子，防御并发错乱 |
| `finally` × 生成器 | `_run` | 消费者中途离场（`GeneratorExit`）也照样收尾 |
| 集合推导式建名册 | 转录修复 | 先 O(n) 建集合，再 O(1) 查询，两遍快过一遍错 |
| 异常消息即文档 | `_ensure_not_running` | 报错同时指明正确用法（"use steer() or follow_up()"） |

收个尾。harness.py 全文没有一行炫技，但它把一个分布式系统课才会讲的命题做进了 299 行：**状态放在哪、谁能改、怎么不被改坏**——账本只有一份且出口全是快照，运行标志只有一个且守卫森严，取消是单向阀门，修复是幂等的。读懂这个文件，再看 `CodingSession` 怎么在上面搭会话持久化（下一阶段的话题），会发现每一层都只是在"管好自己的状态"而已。
