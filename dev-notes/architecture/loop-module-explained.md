# `src/tau_agent/loop.py` 代码详解（面向 Python 初学者）

> 系列第 4 篇。前几篇见 [tools-module-explained.md](./tools-module-explained.md)、[messages-module-explained.md](./messages-module-explained.md)、[events-module-explained.md](./events-module-explained.md)。
> 本文讲解 Agent 主循环，日期：2026-08-18。

## 整体作用

`loop.py:1` 的文档字符串是 *"Pure provider/tool agent loop"*——**纯粹的"厂商 + 工具"主循环**。

一句话概括：**拿着对话历史和工具清单，反复地问模型"下一步干什么"，模型要调工具就调、调完把结果给它、再问，直到模型给出最终回答**。整个过程不断吐出 `AgentEvent`。

```
                    ┌─────────────────────────────────┐
   输入              │        run_agent_loop           │        输出
─────────────►      │                                 │      ─────────────►
provider（厂商）     │   while 一轮又一轮：              │    AsyncIterator[AgentEvent]
model（模型名）      │     1. 流式调模型（async for）     │    （不断 yield 事件）
system（系统提示）   │     2. 模型要工具？→ 执行工具       │
messages（对话历史） │     3. 没有工具调用？→ 结束         │    副作用：
tools（工具清单）    │                                 │    messages 列表被追加
signal（取消信号）   └─────────────────────────────────┘    （历史在增长）
```

**"Pure"（纯粹）** 的含义：循环自己**不保存任何状态**。对话历史 `messages` 是调用方传进来的列表，循环只往里 `append`（`loop.py:52-55` 的文档字符串专门解释了这一点）——循环是"无状态的加工流水线"，管账的是调用方（harness）。

## 1. 函数签名（`loop.py:37-49`）—— 三个新语法

```python
async def run_agent_loop(
    *,
    provider: ModelProvider,
    model: str,
    system: str,
    messages: list[AgentMessage],
    tools: list[AgentTool],
    max_turns: int | None = None,
    signal: CancellationToken | None = None,
    get_steering_messages: Callable[[], Sequence[AgentMessage]] | None = None,
    get_follow_up_messages: Callable[[], Sequence[AgentMessage]] | None = None,
    get_queue_update: Callable[[], QueueUpdateEvent] | None = None,
) -> AsyncIterator[AgentEvent]:
```

**① `*` 单独一个星号**：声明"**之后的参数只能按名字传**"。调用时必须写 `run_agent_loop(provider=p, model="x", ...)`。10 个参数按位置传根本没法读；强制写名字是自文档化。

**② `async def` + 函数体里有 `yield`** = **异步生成器（async generator）**：

- `async def` 定义异步函数；
- 函数体里出现 `yield`，函数就变成**生成器**——调用它不执行函数体，而是返回一个"可以逐步取值"的迭代器；每取一次，函数跑到下一个 `yield` 把值交出来，然后**暂停在原地**，等下次再取。

两者结合：**可以边执行边异步产出的序列**，类型标注 `AsyncIterator[AgentEvent]`。消费方写：

```python
async for event in run_agent_loop(...):
    处理每个事件   # 事件到一个处理一个，不用等整个运行结束
```

模型每吐一个字，循环就 `yield` 一个 `MessageDeltaEvent`，UI 立刻渲染——"直播"的实现基础。

**③ 回调类型的参数**：`get_steering_messages: Callable[[], Sequence[AgentMessage]] | None`。`Callable[[], X]` 读作“可调用、无参数、返回 X”——**回调函数的类型**。为什么用回调而不是直接传队列？循环是“纯粹”的——队列归 harness 所有，循环只在特定时刻**主动来取**，不持有队列引用。这是保持无状态的技巧。

### 细讲：函数签名逐个符号拆解（初学者版）

上一节列了签名里的三个新语法。这里放慢速度，把每个概念从零讲起——假设读者第一次接触类型标注和 async。

#### 第 0 步：剥掉装饰看骨架

刚接触 Python 的人看到这个签名容易被类型标注吓住。第一步：**把所有标注和星号剥掉**，剩下的是一个非常普通的函数定义：

```python
async def run_agent_loop(provider, model, system, messages, tools,
                         max_turns=None, signal=None, get_steering_messages=None,
                         get_follow_up_messages=None, get_queue_update=None):
```

骨架就是“一个函数，10 个参数，其中 5 个有默认值”。其余的 `*`、`provider: ModelProvider`、`-> AsyncIterator[AgentEvent]` 全是**附加在骨架上的“说明书”**。下面逐一拆。

#### 类型标注（type hints）—— 写给人看的说明书

签名里所有 `参数名: 类型` 和结尾的 `-> 类型` 都叫**类型标注**。两个基本规则：

**规则一：`:` 后面声明“这个参数应该是什么类型”，`->` 后面声明“函数返回什么类型”。**

```python
model: str                      # model 应该是字符串
messages: list[AgentMessage]    # messages 是一个列表，里面装的全是 AgentMessage
def ... -> AsyncIterator[AgentEvent]:   # 返回一个“逐个吐出 AgentEvent”的东西
```

**规则二：Python 运行时根本不检查标注。** 传错了类型，程序照跑，不会因此报错（可运行验证）：

```python
def add(a: int, b: int) -> int:
    return a + b

add("foo", "bar")   # 标注说是 int，实际传字符串 → 输出 "foobar"，不报任何错
```

那标注有什么用？给两类“读者”看：

- **人**——读代码的人一眼知道该传什么，比注释更规范；
- **类型检查工具**（本仓库用的 mypy/pyright）——在你**运行之前**静态扫描代码，发现“你把 `str` 传给了要 `int` 的地方”这类错误，相当于把一部分 bug 提前到写代码时就抓住。

一个细节：`list[AgentMessage]` 方括号里的写法叫**泛型标注**——意思是“容器 + 里面装的东西”。这里的 `[]` 不是取下标，是类型层面的“套娃”：`list[X]` = 装 X 的列表，`AsyncIterator[X]` = 吐 X 的迭代器。

> 文件第 3 行的 `from __future__ import annotations` 是配套措施：它让所有标注“延迟解析”，保证旧版本 Python 也能用 `int | None` 这种新写法。看不懂没关系，只要知道它是给标注系统铺路的即可。

#### `*` 单独一个星号 —— 强制按名字传参（补充上面 ①）

`*` 独占一行（`loop.py:38`），声明：**它之后的 10 个参数只能写名字传，不能按位置传**：

```python
def greet(*, name: str) -> str:
    return f"hi {name}"

greet(name="tau")   # ✅ 必须这样
greet("tau")        # ❌ TypeError: greet() takes 0 positional arguments but 1 was given
```

为什么这么设计？10 个参数按位置传，调用处会变成 `run_agent_loop(p, "x", sys, msgs, tls, 5, None, None, None, None)`——没人读得懂第 7 个 `None` 是什么。强制写名字后，每个参数自带说明。顺带还有个保护作用：将来调整参数顺序，所有按名字传的调用代码一个都不用改。

#### `X | None = None` —— 可选参数的三件套

看这一组参数：

```python
max_turns: int | None = None,
signal: CancellationToken | None = None,
```

一行里叠了三件事，拆开看：

| 部分 | 名字 | 意思 |
|---|---|---|
| `int` | 类型 | 正常使用时传整数 |
| `\| None` | 联合类型 | `\|` 读作“或者”——也可以传 `None` |
| `= None` | 默认值 | 不传这个参数时，自动取 `None` |

**`= None` 意味着这些参数是可选的**。对比前 5 个参数（`provider`、`model`、`system`、`messages`、`tools`）没有默认值，是**必填**的——不传直接报错。所以整个签名读起来是：“5 个必填 + 5 个可选”。

`None` 在这里扮演“**没提供这个功能**”的哨兵值。比如 `signal: CancellationToken | None = None` 的意思是：“你可以给我一个取消控制器；不给我（`None`）就代表这次运行不支持取消”。代码里的用法也印证了这一点——`loop.py:68`：

```python
    if signal is not None and signal.is_cancelled():
```

先判断“到底有没有给”，再使用。这是 `X | None` 参数的标准配套写法。

**历史备注**：老代码里同样的意思写作 `Optional[int]`，需要额外 import；`int | None` 是 Python 3.10 起的新写法，读起来更直白。

#### `async def` + `yield` —— 这是个异步生成器（补充上面 ②）

签名最后一个谜团：为什么返回类型是 `AsyncIterator[AgentEvent]`（异步迭代器），而不是一个普通的“结果”？

**两条规则组合的结果：**

1. `async def` 定义**异步函数**——里面的耗时操作（网络请求）可以用 `await` 等待，等待时让出控制权，别的任务可以插空运行；
2. 函数体里只要出现 `yield`，这个函数就变成**生成器**——调用它**不执行任何一行函数体**，而是返回一个“可以逐次取值的对象”；每取一次，函数跑到下一个 `yield` 把值交出来，然后原地冻结，等下次再取。

两个叠在一起 = **异步生成器**：一个“边执行边异步产出”的序列。可运行的最小例子：

```python
import asyncio

async def counter(n: int):          # async def + yield = 异步生成器
    for i in range(n):
        await asyncio.sleep(0.1)    # 模拟等待网络
        yield f"事件{i}"

async def main():
    agen = counter(3)               # 调用：什么都不执行！
    print("刚调用完，函数体一行没跑")
    async for event in agen:        # 第一次取值才启动函数体
        print("收到:", event)

asyncio.run(main())
```

输出：

```
刚调用完，函数体一行没跑
收到: 事件0
收到: 事件1
收到: 事件2
```

用 `async for` 逐个消费——这正是 `run_agent_loop` 的消费方（UI/harness）的写法。每取到一个 `AgentEvent` 就处理一个，不等整个运行结束。模型每吐一个字，循环就 `yield` 一个 `MessageDeltaEvent`，UI 立刻渲染——**“打字机直播效果”的实现根基就在这个签名里**。

一个容易混淆的点：**因为有 `yield`，返回标注才是 `AsyncIterator[...]`**。如果函数体没有 `yield`（只是普通 `async def`），要拿结果得写 `await run_agent_loop(...)`；有了 `yield`，调用直接得到迭代器，用 `async for` 消费。签名和函数体是互相印证的。

#### `Callable[[], Sequence[AgentMessage]]` —— 回调函数的类型（补充上面 ③）

最唬人的一个。拆开看：

```
Callable[ [ 参数类型列表 ] , 返回类型 ]
          ↑                ↑
     第一个方括号：入参     逗号后面：返回值
```

- `Callable[[], X]`：**无参数**（第一个方括号里是空的）、返回 X 的函数；
- `Callable[[int], X]`：接受一个 int、返回 X；
- `Callable[[int, str], X]`：接受 (int, str)、返回 X。

所以 `get_steering_messages: Callable[[], Sequence[AgentMessage]] | None` 整句读作：“**传给我一个函数，它不需要参数，调用后返回一串 AgentMessage；也可以不传（None）**”。可运行的迷你演示：

```python
from collections.abc import Callable, Sequence

def call_it(fn: Callable[[], Sequence[int]]) -> None:
    print("回调返回:", fn())

call_it(lambda: [1, 2, 3])    # lambda 是匿名函数：无参数，返回 [1,2,3]
# 输出：回调返回: [1, 2, 3]
```

为什么传“函数”而不是直接传消息列表？上面 ③ 讲过：循环要保持纯粹、不持有队列——**队列归 harness 所有，循环只在特定时刻主动“敲门问一句”：现在有排队的消息吗？** 有就拿走，没有就继续。回调就是这次敲门。

#### 容易忽略的细节：为什么回调返回 `Sequence` 而参数用 `list`？

签名里其实混用了两种“列表类型”：

- `messages: list[AgentMessage]` —— 循环要往这个列表里 `append`（`loop.py:101`），需要**可写**的列表；
- `Callable[[], Sequence[AgentMessage]]` —— `Sequence` 是 `list` 的“只读视角”：只承诺“能遍历、能取下标”，不承诺能改。回调的提供方（harness）用内部什么结构都行，循环保证**只读不写**。

类型标注在这里传递的是**设计意图**：“我需要写权限”（`list`）vs“我只看不动”（`Sequence`）。这是读懂别人代码时很值得学会的一层信号。

#### 整段签名的一句话翻译

把所有语法拆完后，这个签名用人话读就是：

> 定义一个异步生成器函数 `run_agent_loop`：必须给它厂商对象、模型名、系统提示、对话历史、工具清单这 5 样；可选地给它轮数上限、取消信号，以及三个“来问我要排队消息”的回调。所有参数必须写名字传。它不返回一个最终结果，而是返回一个可以逐个取值的事件流——每取一次，拿到一个 `AgentEvent`。

## 2. 开场三件事（`loop.py:57-65`）

```python
    yield AgentStartEvent()                      # 直播开播

    if max_turns is not None and max_turns < 1:  # 参数校验
        yield ErrorEvent(message="max_turns must be at least 1", recoverable=False)
        yield AgentEndEvent()
        return                                   # 生成器里的 return = 直播结束

    tool_by_name = {tool.name: tool for tool in tools}   # 字典推导式
    turn = 1
```

- 生成器里的 `return`：立即结束函数。注意即便报错也先补发 `AgentEndEvent`——保证消费者永远看到"开始…结束"成对出现，UI 不会卡在"运行中"。
- **`{tool.name: tool for tool in tools}` 是字典推导式（dict comprehension）**：一行把工具列表变成 `{名字: 工具对象}` 的查找表，后面用 `tool_by_name.get(name)` 秒查。等价于：

  ```python
  tool_by_name = {}
  for tool in tools:
      tool_by_name[tool.name] = tool
  ```

## 3. 主循环与罕见的 `while/else`（`loop.py:67, 160-164`）

```python
    while max_turns is None or turn <= max_turns:
        ...（循环体，内部各种 break）
    else:
        yield ErrorEvent(
            message=f"Agent loop stopped after reaching max_turns={max_turns}",
            recoverable=True,
        )
```

**`while ... else` 是 Python 少见特性**：**`else` 块在循环条件变为假、正常退出时执行；通过 `break` 跳出的不算**。（容易和 if/else 混淆——这里 else 更像 "nobreak"。）

作者利用它实现了精巧设计：循环体里所有"正常终止"（取消、出错、任务完成）都走 `break`；**唯一**能让条件变假的情况是轮数超过 `max_turns`——于是 `else` 块恰好只在"达到轮数上限"时执行。条件表达式（`max_turns is None or ...`）还兼顾了"不限轮数"的情形。

## 4. 每一轮：消费厂商的流（`loop.py:72-107`）

```python
        yield TurnStartEvent(turn=turn)
        assistant_message: AssistantMessage | None = None
        saw_provider_error = False

        async for provider_event in provider.stream_response(
            model=model, system=system, messages=messages, tools=tools, signal=signal,
        ):
            if isinstance(provider_event, ProviderResponseStartEvent):
                yield MessageStartEvent()
            elif isinstance(provider_event, ProviderTextDeltaEvent):
                yield MessageDeltaEvent(delta=provider_event.delta)
            ...
```

**`async for`**：异步版的 for——每次取值可能涉及等待（网络），`async for` 允许"等数据时不阻塞"。`provider.stream_response(...)` 是厂商层（`tau_ai` 包）的异步生成器，吐出**厂商层事件**（`ProviderXxxEvent`）。

中间的 `isinstance` 链是**适配器模式的现场**：逐个判断厂商事件类型，翻译成中立事件再 `yield` 出去：

| 厂商事件 | 翻译成 | 对应关系 |
|---|---|---|
| `ProviderResponseStartEvent` | `MessageStartEvent()` | 消息开始（`loop.py:83-84`） |
| `ProviderTextDeltaEvent` | `MessageDeltaEvent(delta=...)` | 正文增量 |
| `ProviderThinkingDeltaEvent` | `ThinkingDeltaEvent(delta=...)` | 思考增量 |
| `ProviderRetryEvent` | `RetryEvent(...)` | 重试 |
| `ProviderResponseEndEvent` | `MessageEndEvent(message=...)` | 消息完成 |
| `ProviderErrorEvent` | `ErrorEvent(...)` | 出错 |

`isinstance(x, 类)` 判断"x 是不是这个类的实例"——处理判别联合的标准手段之一。

**最关键的两行在 `loop.py:97-99`**：

```python
            elif isinstance(provider_event, ProviderResponseEndEvent):
                assistant_message = provider_event.message
                messages.append(assistant_message)      # ← 历史在此增长！
                yield MessageEndEvent(message=assistant_message)
```

厂商层在响应结束时给出拼装好的 `AssistantMessage`，循环把它**追加进调用方的 `messages` 列表**——"对话历史自己长大"的时刻。下一轮传的就是更新后的历史，模型因此能"看见"自己之前说过的话。

`loop.py:101-102` 的 `saw_provider_error = True` 只是立标记：流里出了错也先把流消费完，回头再处理（`loop.py:115-116` 出错跳出大循环）。

## 5. 三岔路口（`loop.py:109-159`）

模型响应结束后，循环面对三种情况：

### 情况 A：连助手消息都没有（`loop.py:109-118`）

流结束了却没拿到消息——要么用户取消了（发取消错误、`break`），要么厂商流异常（报错、`break`）。运行到此为止。

### 情况 B：有消息、但没有工具调用 = **最终答案**（`loop.py:120-142`）

```python
        if not assistant_message.tool_calls:
            yield TurnEndEvent(turn=turn)
            queue_events = _drain_queued_messages(messages, get_steering_messages, get_queue_update)
            if queue_events:
                ... continue    # 有排队的"转向"消息 → 再来一轮
            queue_events = _drain_queued_messages(messages, get_follow_up_messages, get_queue_update)
            if queue_events:
                ... continue    # 有排队的"追加"任务 → 再来一轮
            break               # 队列空 → 任务真正完成，结束
```

`if not 列表`：Python 里空列表是"假值"——判空不用写 `len(...) == 0`。

**先查 steering 再查 follow_up**：用户中途插的"纠正方向"消息优先于"顺便再干一件事"的追加任务。两个队列都空才 `break`。

#### 细讲：情况 B 的三分支控制流（初学者版）

上面是压缩版。这里是 `loop.py:120-142` 的完整真实代码与逐段拆解——**也是全文唯一出现 `continue` 的地方**。Python 循环的三个控制动作在此集齐：`continue`（跳过本轮剩余代码、回循环顶部）、`break`（彻底跳出循环）、自然走完（回到循环顶部）。

**走到这里的前提**（情况 A 已排除异常流）：

- `assistant_message` 不是 `None`——厂商流正常结束、拿到了完整回复；
- `assistant_message.tool_calls` 是**空列表**——模型没有要求调任何工具，这一轮是纯文本回答。

完整代码（这次一行不省）：

```python
        if not assistant_message.tool_calls:                 # :120 空列表是假值 → 进入本分支
            yield TurnEndEvent(turn=turn)                    # :121 先宣布“本轮结束”
            queue_events = _drain_queued_messages(           # :122-126 第 1 次敲门
                messages,
                get_steering_messages,                       #        问的是“转向”队列
                get_queue_update,
            )
            if queue_events:                                 # :127 元组非空 = 真值
                for queue_event in queue_events:             # :128-129 逐个转发事件
                    yield queue_event
                turn += 1                                    # :130 轮数 +1
                continue                                     # :131 出口①：回 while 顶部
            queue_events = _drain_queued_messages(           # :132-136 第 2 次敲门
                messages,
                get_follow_up_messages,                      #        问的是“追加”队列
                get_queue_update,
            )
            if queue_events:                                 # :137
                for queue_event in queue_events:             # :138-139
                    yield queue_event
                turn += 1                                    # :140
                continue                                     # :141 出口②：回 while 顶部
            break                                            # :142 出口③：任务真正完成
```

逐段拆解：

**第 1 段：`yield TurnEndEvent(turn=turn)`（:121）。** 为什么先发它？事件顺序要符合 UI 的时间线：本轮模型的回答到此为止（转圈动画停）→ 排队的用户消息“出现”在对话里 → 下一轮开始。三段各有配套事件，顺序不能乱。

**第 2 段：第一次 drain + `if queue_events:`（:122-131）。** `_drain_queued_messages` 正是签名一节讲的“敲门”回调的调用现场：问 harness“转向队列里有用户插的话吗？”返回值是**元组**——有货返回装满事件的元组，没货返回空元组 `()`。`if queue_events:` 利用元组真值判空（空元组是假值），不用写 `len(...) == 0`。有货的话：`for` 逐个 `yield` 转发给消费方（UI 上你中途打的字就此“出现”在对话里），然后：

- `turn += 1`——**增强赋值**，等价于 `turn = turn + 1`。为什么要 +1？回到 while 顶部后，`TurnStartEvent(turn=turn)` 的编号和 `max_turns` 的判断都靠它；
- `continue`——**新关键字**。动作是：**跳过本轮循环体剩余的所有代码，直接回到 `while` 条件处重新判断**。“剩余代码”指什么？第 142 行的 `break`，以及第 144 行起整个工具执行分支——`continue` 一执行，那些全部不会到达。

**第 3 段：第二次 drain（:132-141）。** 只有转向队列为空才会执行到这里——同样套路，问的是“追加”队列。**先 steering 后 follow_up 的顺序就是优先级**：纠偏比新任务优先。

**第 4 段：`break`（:142）。** 两次敲门都没货 → 没有更多输入 → 任务真正完成。`break` 跳出 while 大循环（不经过 else 块），直达 `loop.py:166` 的 `yield AgentEndEvent()`。

`break` 与 `continue` 对比（初学者最容易混的一对）：

| | `break` | `continue` |
|---|---|---|
| 跳到哪 | 循环**外**（while 之后第一行） | 循环**顶部**（重新判断条件） |
| 循环还继续吗 | 永不 | 条件为真就来下一轮 |
| 对 `while/else` 的 else | 不执行 else | 条件为假自然退出时**会**执行 else |

三种出口汇总：

| 出口 | 触发条件 | 后果 |
|---|---|---|
| ① `continue`（:131） | 转向队列有货 | 插话进历史 → 下一轮模型先回应插话 |
| ② `continue`（:141） | 转向空 + 追加队列有货 | 新任务进历史 → 下一轮接着干新活 |
| ③ `break`（:142） | 两个队列全空 | 运行结束，发 `AgentEndEvent` |

控制流图：

```
if not assistant_message.tool_calls:          # 模型纯文本回答
    │
    ├─ yield TurnEndEvent(turn)
    │
    ├─ drain(steering) ──有货─► yield 队列事件 ─► turn += 1 ─► continue ──┐
    │        │空                                                         │
    │        ▼                                                           │
    ├─ drain(follow_up) ─有货─► yield 队列事件 ─► turn += 1 ─► continue ──┤
    │        │空                                                         │
    │        ▼                                                           │
    └─ break（两个队列都空 → 运行结束，跳去发 AgentEndEvent）                │
                                                                         ▼
                                                 while 条件重新判断 → 下一轮开始
```

可运行的骨架演示（把三分支原样抽出来，三个场景各跑一遍）：

```python
def drain(queue, name):
    """模拟 _drain_queued_messages：有货→事件元组（真值），没货→空元组（假值）"""
    if not queue:
        print(f"   [drain:{name}] 队列空 → 返回 ()（假值）")
        return ()
    item = queue.pop(0)
    print(f"   [drain:{name}] 取到 {item!r} → 返回事件元组（真值）")
    return (f"MessageStart({item})", f"MessageEnd({item})")

def check_queues(steering, follow_up):
    tool_calls = []                                # 模型这轮没要求调工具
    if not tool_calls:                             # 空列表是假值 → 进入情况 B
        events = drain(steering, "steering")
        if events:
            return "continue"                      # 出口①
        events = drain(follow_up, "follow_up")
        if events:
            return "continue"                      # 出口②
        return "break"                             # 出口③

print("=== 场景 1：用户中途插话（steering 有货）===")
steering, follow_up = ["改成英文写"], []
for turn in (1, 2, 3):
    print(f" [while] 第 {turn} 轮")
    if check_queues(steering, follow_up) == "break":
        break

print("=== 场景 2：没有插话，但有追加任务 ===")
steering, follow_up = [], ["顺便把测试也跑了"]
for turn in (1, 2, 3):
    print(f" [while] 第 {turn} 轮")
    if check_queues(steering, follow_up) == "break":
        break

print("=== 场景 3：两个队列都空 ===")
steering, follow_up = [], []
for turn in (1, 2, 3):
    print(f" [while] 第 {turn} 轮")
    if check_queues(steering, follow_up) == "break":
        break
```

输出（注意三个场景的轮数不同——正是三种出口的差别）：

```
=== 场景 1：用户中途插话（steering 有货）===
 [while] 第 1 轮
   [drain:steering] 取到 '改成英文写' → 返回事件元组（真值）
 [while] 第 2 轮
   [drain:steering] 队列空 → 返回 ()（假值）
   [drain:follow_up] 队列空 → 返回 ()（假值）
=== 场景 2：没有插话，但有追加任务 ===
 [while] 第 1 轮
   [drain:steering] 队列空 → 返回 ()（假值）
   [drain:follow_up] 取到 '顺便把测试也跑了' → 返回事件元组（真值）
 [while] 第 2 轮
   [drain:steering] 队列空 → 返回 ()（假值）
   [drain:follow_up] 队列空 → 返回 ()（假值）
=== 场景 3：两个队列都空 ===
 [while] 第 1 轮
   [drain:steering] 队列空 → 返回 ()（假值）
   [drain:follow_up] 队列空 → 返回 ()（假值）
```

**一个值得注意的语义：“最终答案”未必最终。** 情况 B 更准确的描述是“模型给出了一轮**不含工具调用**的回答”。运行是否就此结束，不取决于模型说了什么，而取决于**队列里还有没有排队的输入**——loop 并不理解“任务完成”的语义，它只看“还有没有活”。用户在模型回答期间插了一句“等等，改成英文”，这句话就会让同一个分支再来一轮。这就是为什么 `:142` 的 `break` 要等两次敲门都扑空才执行。

**与情况 C（工具分支）的对照：**

| | 情况 B（:120-142） | 情况 C（:144-159） |
|---|---|---|
| 查 steering 队列 | ✅ | ✅ |
| 查 follow_up 队列 | ✅ | ❌（追加任务等当前任务彻底完成再说） |
| 队列全空时 | `break`——运行结束 | 不 `break`：工具结果刚写进历史，**必须**再问一轮模型 |
| `turn += 1` | 只在有排队消息时 | 无条件 |

情况 C 永远不可能在当轮结束——工具结果刚 `append` 进 `messages`，必须发给模型消化。这是两个分支最本质的分工：**情况 B 是“可能的终点”，情况 C 是“必然的继续”**。

### 情况 C：模型要求调工具（`loop.py:144-159`）

```python
        async for tool_event in _execute_tool_calls(assistant_message.tool_calls, ...):
            yield tool_event        # 转发工具执行事件

        yield TurnEndEvent(turn=turn)
        for queue_event in _drain_queued_messages(messages, get_steering_messages, get_queue_update):
            yield queue_event       # 工具执行期间用户插的话，下一轮生效
        turn += 1                   # 回到 while 顶部 → 带着工具结果再问模型
```

注意工具执行完后**只查 steering 不查 follow_up**（与情况 B 不同）：转向消息是"纠偏"，越早生效越好；追加任务等当前任务彻底完成（情况 B）再说。

## 6. `_execute_tool_calls`（`loop.py:190-214`）—— 逐个执行工具

```python
    for index, tool_call in enumerate(tool_calls):
        if signal is not None and signal.is_cancelled():
            for cancelled_tool_call in tool_calls[index:]:
                result = _cancelled_tool_result(cancelled_tool_call)
                messages.append(_tool_result_message(result))
                yield ToolExecutionEndEvent(result=result)
            yield ErrorEvent(message="Agent run cancelled", recoverable=True)
            return
```

- **`enumerate(列表)`**：同时拿下标和元素，每次循环得到 `(0, 第一个)`、`(1, 第二个)`……
- **`tool_calls[index:]` 是切片（slicing）**：取列表从 `index` 到末尾的**子列表**。取消发生在第 2 个工具之前时，把第 2 个及之后**所有没执行的工具**都补一个"已取消"结果。
- 为什么取消还要补结果？AI 厂商 API 有硬性约束：**每个工具调用请求都必须有配对的结果消息**，缺了下次请求直接报错。所以哪怕取消，也要给每个未执行的调用伪造 `ToolResultMessage` 塞进历史，保证记录始终合法。

正常路径（`loop.py:205-214`）：

```python
        yield ToolExecutionStartEvent(tool_call=tool_call)

        tool = tool_by_name.get(tool_call.name)
        if tool is None:
            result = _unknown_tool_result(tool_call)        # 模型幻觉了一个不存在的工具
        else:
            result = await _execute_tool(tool, tool_call, signal)

        messages.append(_tool_result_message(result))       # 结果写入历史
        yield ToolExecutionEndEvent(result=result)
```

- `dict.get(key)`：查字典，**查不到返回 `None` 而不是报错**（`dict[key]` 查不到会抛异常）。
- **模型会"幻觉"出不存在的工具名**——真实会发生的。这里不崩溃，而是构造 `ok=False, "Unknown tool: xxx"` 的结果回给模型，让它自我纠正。与 AI 协作的核心心法：**错误也是喂给模型的养料**。
- 工具**顺序执行**（for 循环里逐个 `await`），不并行——简单、可预测。

### 细讲：`_execute_tool_calls` 逐段拆解（初学者版）

**定位与调用关系。** 模型在情况 C 里说"帮我调工具"之后，执行者就是本函数。主循环这样消费它（`loop.py:144-150`）：

```python
        async for tool_event in _execute_tool_calls(
            assistant_message.tool_calls,   # 模型要求的工具调用清单
            tool_by_name,                   # loop.py:64 建好的 {名字: 工具} 查找表
            messages,                       # 对话历史（它要往里写）
            signal,                         # 取消信号
        ):
            yield tool_event                # 转发：它吐什么，主循环就转发什么
```

一句话：**拿着模型的工具调用清单，逐个执行，保证每个调用都拿到配对结果写进历史，同时吐出 Start/End 事件流**。

**签名解剖：同一个文件里的两种 async 形态。**

```python
async def _execute_tool_calls(
    tool_calls: list[ToolCall],
    tool_by_name: Mapping[str, AgentTool],      # ← 新类型！
    messages: list[AgentMessage],
    signal: CancellationToken | None,
) -> AsyncIterator[AgentEvent]:
```

- **`Mapping[str, AgentTool]` 是本段唯一的新类型。** 它和 `Sequence` 是一对：`Sequence` 是 list 的"只读视角"，`Mapping` 是 dict 的"只读视角"。`loop.py:64` 实际造出来的是 dict，但传给本函数时声明成 `Mapping`——本函数只用 `.get()` 查询，保证**只读不写**。这是"`list` vs `Sequence` 传递设计意图"的字典版重演。
- **`async def` + `yield` = 异步生成器**（已学过）。有意思的对照在隔壁函数：

| | `_execute_tool_calls`（:190） | `_execute_tool`（:217） |
|---|---|---|
| 函数体 | 有 `yield` | 没有 `yield` |
| 形态 | **异步生成器**：吐一串事件 | **协程**：`await` 后返回**一个** `AgentToolResult` |
| 消费方式 | `async for` | `result = await ...` |

两个形态在同一个模块里各司其职——"执行一个工具"天然是"要一个结果"（协程），"执行一串工具"天然是"流式吐进度"（生成器）。签名与函数形态互相印证，和 `run_agent_loop` 是同一个道理。

**结构总览：一个 for 循环，两种路径。**

```
for index, tool_call in enumerate(tool_calls):
    ├─ 检查点：signal 被取消？
    │     └─ 是 → 给剩下所有工具补"已取消"结果 → 发 ErrorEvent → return（出口一）
    │
    └─ 正常路径（5 步）：
          ① yield ToolExecutionStartEvent        先宣布
          ② tool_by_name.get(name)               查表（None = 幻觉工具）
          ③ None → 伪造失败结果 / 否则 await 执行  （异常在 _execute_tool 被隔离）
          ④ messages.append(配对结果)             写入历史
          ⑤ yield ToolExecutionEndEvent          再报完成
```

**取消路径的三个细节：**

1. **检查点是周期性的，不是一次性的。** `signal.is_cancelled()` 写在 for 循环**内部**——每执行完一个工具、下一轮开始前都查一次。为什么不在函数开头查一次？用户可能在第 1 个和第 2 个工具**之间**按停止。但也要认清边界：**工具执行过程中**无法被这个机制打断（`await execute_tool(...)` 一旦开始就得等它完）——这是**协作式取消**：真正能让长工具中途停下的，是工具自己收到的 `signal` 参数（`tool.execute(..., signal=signal)`），循环里的检查只负责"工具之间"的空档。
2. **切片补结果**（上面讲过）：`tool_calls[index:]` 取出当前及之后所有未执行的工具，逐个伪造 `ok=False` 的结果写进历史。注意演示输出里的一个细节——**没执行的工具有 End 没有 Start**：它们从未开始过，只补了一个终态。
3. **`return` 的语义 + 一个容易忽略的真实行为。** 生成器里的 `return` = 流结束，主循环的 `async for`（:144）正常退出。取消路径发了**一次** `ErrorEvent("Agent run cancelled")`，但这不是全文唯一一次——回到主循环后：`yield TurnEndEvent` → 查 steering 队列 → `turn += 1` → **while 顶部的 `loop.py:68` 再次检查 signal** → 又发一条 `ErrorEvent("Agent run cancelled")` → `break`。所以一次取消，消费方会看到**两条**取消错误事件。这不是 bug，是**两道保险**：内层管"这批工具的账"（补结果），外层管"整个运行的账"（终止循环）。

**四条路，一个不变式。** 执行单个工具时，四种可能的结果：

| 路径 | 触发 | 写进历史的结果 |
|---|---|---|
| 正常完成 | `await _execute_tool(...)` 返回 | 工具的真实输出 |
| 幻觉工具 | `tool_by_name.get()` 返回 `None` | 伪造 `ok=False, "Unknown tool: xxx"`（喂给模型自我纠正） |
| 工具内部崩溃 | `_execute_tool` 的 try/except 兜住 | `ok=False, content=str(exc)`（异常变数据，循环不倒） |
| 用户取消 | 检查点命中 | 伪造"已取消"结果 |

四条路殊途同归：**每个 `tool_call` 恰好得到一条 `ToolResultMessage` 进历史**。这就是本函数守护的核心不变式——**配对不变式**。厂商 API 按这个配对关系校验历史，少一条、多一条、顺序错都会让下一轮请求直接报错。

**为什么逐个 `await`（顺序执行），不并行？** `await` 写在 for 循环里，天然一次一个：read 跑完 → grep 才开始。完全可以并发（`asyncio.gather`），但这里刻意不——**简单、可预测**：事件顺序稳定（UI 不闪乱）、历史追加顺序确定（配对关系直观）、单个工具的失败不影响其他。工具往往有副作用（写文件、跑命令），并行反而引入竞态。这类场景正确性和可调试性优先于性能。

**转发模式与一个语法冷知识。** 主循环消费它的方式是 `async for tool_event in ...: yield tool_event`——**生成器套生成器，主循环当转发站**（harness 转发 loop，loop 转发工具执行器，三层同构）。Python 有 `yield from` 专门干这个，为什么不用？可运行验证：

```python
# async 生成器里：
yield from sub()     # SyntaxError: 'yield from' inside async function
# 普通生成器里：
yield from sub()     # ✅ 合法，等价于 for x in sub(): yield x
```

**`yield from` 只支持同步生成器，异步生成器里是语法错误**——所以 `async for x in sub: yield x` 这个"手动转发"就是异步世界的标准写法，`loop.py:144-150` 正是它的教科书案例。

**可运行的完整演示**（镜像真实结构：协程 + 生成器两个函数，三个场景对应上面四条路径里的三条）：

```python
import asyncio

class Start:
    def __init__(self, tool_call): self.tool_call = tool_call
    def __repr__(self): return f"Start({self.tool_call})"

class End:
    def __init__(self, result): self.result = result
    def __repr__(self): return f"End({self.result!r})"

class Error:
    def __init__(self, message): self.message = message
    def __repr__(self): return f"Error({self.message!r})"

class Token:
    def __init__(self): self._cancelled = False
    def is_cancelled(self): return self._cancelled
    def cancel(self): self._cancelled = True

async def execute_tool(name, signal):            # 对应 _execute_tool：协程，返回一个值
    try:
        await asyncio.sleep(0.05)                # 模拟工具干活
        if name == "read":
            signal.cancel()                      # 模拟：用户在 read 执行期间按了停止
        if name == "boom":
            raise RuntimeError("磁盘满了")
        return f"{name} 执行成功"
    except Exception as exc:                     # 隔离墙：异常变数据
        return f"工具内部异常: {exc}"

async def execute_tool_calls(tool_calls, tool_by_name, messages, signal):
    for index, tool_call in enumerate(tool_calls):
        if signal is not None and signal.is_cancelled():   # 检查点：每个工具前
            for cancelled in tool_calls[index:]:           # 没执行的全部补"已取消"
                messages.append(f"ToolResult({cancelled}: 已取消)")
                yield End(f"{cancelled} → 已取消")          # 注意：有 End 没有 Start
            yield Error("Agent run cancelled")
            return                                         # 生成器的 return = 流结束
        yield Start(tool_call)                             # ① 先宣布
        if tool_call not in tool_by_name:                  # ② 查表：幻觉工具
            result = f"Unknown tool: {tool_call}"
        else:
            result = await execute_tool(tool_call, signal) # ③ await 协程拿结果
        messages.append(f"ToolResult({tool_call}: {result})")  # ④ 配对结果必进历史
        yield End(result)                                  # ⑤ 再报完成

async def run(title, tool_calls, tool_by_name, signal):
    print(f"=== {title} ===")
    history = []
    async for e in execute_tool_calls(tool_calls, tool_by_name, history, signal):
        print("  事件:", e)
    print("  历史:", history)
    print()

async def main():
    await run("场景1：正常 + 幻觉工具", ["ls", "bad_tool"], {"ls": "T"}, Token())
    await run("场景2：工具内部抛异常", ["boom"], {"boom": "T"}, Token())
    await run("场景3：read 执行期间用户取消", ["read", "grep", "write"],
              {t: "T" for t in ("read", "grep", "write")}, Token())

asyncio.run(main())
```

输出：

```
=== 场景1：正常 + 幻觉工具 ===
  事件: Start(ls)
  事件: End('ls 执行成功')
  事件: Start(bad_tool)
  事件: End('Unknown tool: bad_tool')
  历史: ['ToolResult(ls: ls 执行成功)', 'ToolResult(bad_tool: Unknown tool: bad_tool)']

=== 场景2：工具内部抛异常 ===
  事件: Start(boom)
  事件: End('工具内部异常: 磁盘满了')
  历史: ['ToolResult(boom: 工具内部异常: 磁盘满了)']

=== 场景3：read 执行期间用户取消 ===
  事件: Start(read)
  事件: End('read 执行成功')
  事件: End('grep → 已取消')
  事件: End('write → 已取消')
  事件: Error('Agent run cancelled')
  历史: ['ToolResult(read: read 执行成功)', 'ToolResult(grep: 已取消)', 'ToolResult(write: 已取消)']
```

三个场景的历史始终**一一配对**——无论成功、幻觉、崩溃还是取消，配对不变式从未被破坏。

**一句话总结：** `_execute_tool_calls` = 一个**异步生成器形式的事件生产者**：for + enumerate 逐个过工具调用清单，每个工具前设取消检查点（命中就切片补"已取消"结果、发错误、return 收摊），正常路径五步走（宣布 → 查表 → 执行/兜错 → 结果入账 → 报完成）；它存在的意义是守护**配对不变式**——无论成功、幻觉、崩溃还是取消，每个工具调用都必须有恰好一条结果消息进历史，否则下一轮模型请求直接违规。

## 7. `_execute_tool`（`loop.py:217-235`）—— 异常隔离墙

```python
async def _execute_tool(tool, tool_call, signal) -> AgentToolResult:
    try:
        result = await tool.execute(tool_call.arguments, signal=signal)
    except Exception as exc:  # noqa: BLE001 - tools are an isolation boundary
        return AgentToolResult(..., ok=False, content=str(exc), error=str(exc))

    if result.tool_call_id != tool_call.id:
        return result.model_copy(update={"tool_call_id": tool_call.id})
    return result
```

- **`try/except Exception as exc`**：捕获**所有**异常，`exc` 是异常对象，`str(exc)` 取文字描述。通常"盲捕所有异常"是坏味道，但这里是对的——工具是隔离边界（注释也这么写），**工具内部崩了不能拖垮整个 Agent 循环**。行尾 `# noqa: BLE001` 告诉代码检查工具 ruff"这行故意盲捕异常，别报警"。
- **`model_copy(update={...})`**（Pydantic v2）：复制对象并替换指定字段。**防御性修正**——执行器返回的 `tool_call_id` 和请求对不上（工具实现有 bug）时，强制改成正确的 id，保证历史配对关系不被破坏。零信任，但不崩溃。
- 函数名前的下划线（`_execute_tool` 等）是 Python 惯例：**下划线开头 = 模块内部私有**。

`_unknown_tool_result`（:238）和 `_cancelled_tool_result`（:249）是两个小工厂函数——参数进来、标准化的失败结果出去。

`_tool_result_message`（:260）见 messages.py 一篇：把执行器返回值转成历史消息，失败时把 `error` 拼进 `content` 确保模型看得见。

## 8. `_drain_queued_messages`（`loop.py:169-187`）—— 取走排队消息

```python
    queued_messages = tuple(get_messages())      # 调回调：现在队列里有什么？
    if not queued_messages:
        return ()

    messages.extend(queued_messages)             # 全部追加进对话历史
    events: list[AgentEvent] = []
    for message in queued_messages:
        events.append(MessageStartEvent(message_role=message.role))
        events.append(MessageEndEvent(message=message))   # 给每条补 start/end 事件
    if get_queue_update is not None:
        events.append(get_queue_update())        # 附加一条队列状态事件
    return tuple(events)
```

普通（非 async）函数。`list.extend(列表)` = 把另一个列表的元素**全部**追加进来（`append` 是整个列表作为一个元素塞进去）。排队消息进入历史后补发 `MessageStartEvent`/`MessageEndEvent`——**UI 上你中途打的字"出现"在对话里，靠的就是这两个事件**。

### 细讲：`_drain_queued_messages` 逐段拆解（初学者版）

**定位与调用点。** 一句话：把 harness 队列里排队的用户消息“倒进”对话历史，并为每条消息配好配套事件，打包成元组交还调用方。"drain" 本意是**排干、倒空**——像把浴缸的水放掉一样把队列取空。全文 3 个调用点：

| 调用点 | 场景 | 传入的 `get_messages` |
|---|---|---|
| `loop.py:122` | 情况 B 第 1 次敲门 | `get_steering_messages`（转向队列） |
| `loop.py:132` | 情况 B 第 2 次敲门 | `get_follow_up_messages`（追加队列） |
| `loop.py:153` | 情况 C 工具执行完后 | `get_steering_messages`（只查转向） |

**签名解剖。**

```python
def _drain_queued_messages(                          # ← 普通 def，不是 async def！
    messages: list[AgentMessage],
    get_messages: Callable[[], Sequence[AgentMessage]] | None,
    get_queue_update: Callable[[], QueueUpdateEvent] | None,
) -> tuple[AgentEvent, ...]:
```

三个值得注意的点：

- **为什么不是 `async def`？** 它的全部工作就是调回调、拼列表——**没有任何需要等待的操作**（不发网络请求、不读文件）。周围的 `run_agent_loop`、`_execute_tool_calls` 都是异步生成器，因为它们要“等”；这个函数不用等，普通函数调用即完成。
- **两个回调参数**是签名一节“敲门”模式的现场：队列归 harness 所有，本函数只在被调用的那一刻敲门问一句。两个回调都是 `X | None` 三件套（可不给）。
- **返回类型 `tuple[AgentEvent, ...]` 里的 `...`**：元组的泛型标注和列表不一样——`tuple[X, ...]` 读作“**任意长度**的 X 元组”（`...` 是 Python 的 Ellipsis 对象，标注里表示“不管多少个”）。对比 `tuple[X, Y]` 是“恰好两个元素”：元组长度也是类型信息的一部分，所以“任意长度”必须显式写 `...`。harness 端的 `QueueUpdateEvent` 里也有同款：`steering: tuple[str, ...]`。

**函数体四阶段。**

```python
    if get_messages is None:                     # 阶段①：守卫一
        return ()
    queued_messages = tuple(get_messages())      # 阶段②：敲门 + 快照
    if not queued_messages:                      # 阶段①：守卫二
        return ()

    messages.extend(queued_messages)             # 阶段③：副作用！历史在此增长
    events: list[AgentEvent] = []                # 阶段④：配事件
    for message in queued_messages:
        events.append(MessageStartEvent(message_role=message.role))
        events.append(MessageEndEvent(message=message))
    if get_queue_update is not None:
        events.append(get_queue_update())        # 队列状态事件（可选）
    return tuple(events)
```

- **阶段①：两个守卫，两个“空手而归”出口。** `X | None` 参数的标准配套写法：先 `is None` 判断再使用。回调没给 → 空元组；回调给了但队列空 → 也空元组。调用方**无法区分**这两种情况，也**不需要**——含义相同：“什么都没发生”。
- **阶段②：`tuple(get_messages())` 是全文关键一行。** 两层动作：`get_messages()` 是敲门——harness 真正把消息**从队列里取走**（拿走就没了，所以叫 drain）；外面套 `tuple(...)` 是把回调返回的 `Sequence` **转成元组快照**——回调返回的可能是 harness 内部结构的引用，转成元组就凝固了一份：长度固定、内容不可变，之后的遍历和判断都基于快照，与 harness 内部后续怎么折腾无关。
- **阶段③：`messages.extend(queued_messages)`——副作用发生地。** 排队消息**从这里起才进入对话历史**，下轮 `stream_response` 请求时模型才能“看见”这些插话。
- **阶段④：配事件。** 每条消息配一对 `MessageStartEvent`（带 `message.role`）+ `MessageEndEvent`（带消息本体）——消费协议要求时间线上每条消息都有首尾括号。最后若提供了 `get_queue_update`，追加一条 `QueueUpdateEvent`（定义在 `events.py:51-56`），里面装的是**取走后还剩**的排队内容（`steering` / `follow_up` 两个 `tuple[str, ...]`），UI 拿它显示“还有 N 条排队中”。

**对面长什么样：harness 端的回调实现**（`harness.py:244-257`）：

```python
    def _drain_steering_messages(self) -> tuple[AgentMessage, ...]:
        return self._drain_queue(self._steering_queue)

    def _drain_queue(self, queue: deque[AgentMessage]) -> tuple[AgentMessage, ...]:
        if not queue:
            return ()
        if self._config.queue_mode == "all":
            messages = tuple(queue)
            queue.clear()                        # 全部取走
            return messages
        return (queue.popleft(),)                # 只取最前面一条
```

- harness 内部队列用的是 **`deque`**（`collections` 里的双端队列）——`popleft()` 从头部取元素是 O(1)；list 的 `pop(0)` 每次要把后面全部元素往前搬，是 O(n)。
- **queue_mode 决定敲门一次拿几条**：`"all"` 全拿走，否则只拿一条（剩下的等下次敲门）——这是 harness 的策略，loop 完全不知情，依赖注入的又一次体现。
- `queue_update_event`（`harness.py:176-181`）则只读不取：把剩余排队内容打包成事件给 UI。

**最关键的设计决策：为什么返回元组，而不是直接 `yield`？** 这个函数完全可以写成生成器逐个 `yield`——但**不能**，因为调用方要这样用它（`loop.py:127`）：

```python
queue_events = _drain_queued_messages(...)
if queue_events:                 # ← 有货才 continue，没货才继续往下判断
```

**生成器对象永远为真**——可运行验证：

```python
def empty_gen():
    yield from ()
print(bool(empty_gen()))    # True  ← 哪怕里面一个值都没有！
print(bool(()))             # False ← 元组才能被真值判断
```

如果返回生成器，`if queue_events:` **永远成立**，“没货就 break” 的逻辑整个失效。生成器的真假和它里面有没有值无关——判断“空不空”必须**先把东西真的算出来**（eager）。所以这里必须老老实实把事件装进 list、转成 tuple 返回。模式概括：**助手负责“算出发生了什么”（事件包），调用方负责“决定怎么反应”（continue/break）+ 转发**——计算与决策分离。顺带：返回 `tuple` 而非 `list` 是类型传递设计意图——元组不可变，等于告诉调用方“这份结果只读，别改”。

**可运行的完整演示**（逐行复刻，用 dict 代替真实的 Pydantic 消息对象）：

```python
from collections import deque

class MessageStartEvent:
    def __init__(self, message_role): self.message_role = message_role
    def __repr__(self): return f"MessageStart(role={self.message_role})"

class MessageEndEvent:
    def __init__(self, message): self.message = message
    def __repr__(self): return f"MessageEnd({self.message!r})"

class QueueUpdateEvent:
    def __init__(self, steering): self.steering = steering
    def __repr__(self): return f"QueueUpdate(steering={self.steering})"

def drain_queued_messages(messages, get_messages, get_queue_update):
    if get_messages is None:
        return ()
    queued_messages = tuple(get_messages())
    if not queued_messages:
        return ()
    messages.extend(queued_messages)
    events = []
    for message in queued_messages:
        events.append(MessageStartEvent(message_role=message["role"]))
        events.append(MessageEndEvent(message=message["content"]))
    if get_queue_update is not None:
        events.append(get_queue_update())
    return tuple(events)

history = []
out = drain_queued_messages(history, None, None)          # 场景1：回调是 None
print("场景1 回调None →", out, "| history =", history)

history = []
out = drain_queued_messages(history, lambda: (), None)    # 场景2：队列空
print("场景2 队列空   →", out, "| history =", history)

history = []                                              # 场景3：队列有 2 条
queue = deque()
queue.append({"role": "user", "content": "改成英文"})
queue.append({"role": "user", "content": "再快一点"})
def take_all():                          # 模拟 harness._drain_queue(queue_mode="all")
    msgs = tuple(queue); queue.clear(); return msgs
out = drain_queued_messages(
    history, take_all,
    lambda: QueueUpdateEvent(steering=tuple(m["content"] for m in queue)),
)
print("场景3 取走2条  →")
for e in out: print("      ", e)
print("       history =", [m["content"] for m in history], "| 队列剩 =", list(queue))
```

输出：

```
场景1 回调None → () | history = []
场景2 队列空   → () | history = []
场景3 取走2条  →
       MessageStart(role=user)
       MessageEnd('改成英文')
       MessageStart(role=user)
       MessageEnd('再快一点')
       QueueUpdate(steering=())
       history = ['改成英文', '再快一点'] | 队列剩 = []
```

场景 3 完整展示了四阶段：敲门取走 2 条 → 历史多出 2 条 → 5 个事件（2 对 start/end + 1 条队列状态，且状态里 `steering=()` 表示取完剩 0 条）。

**一句话总结：** `_drain_queued_messages` = **敲门**（调 harness 回调，把排队消息从 deque 里取走）→ **快照**（`tuple(...)` 凝固一份）→ **入账**（`extend` 进对话历史——副作用发生地）→ **配事件**（每条消息 start/end 成对 + 可选的队列状态）→ **打包返回元组**（必须 eager：调用方要靠真值判断决定 continue 还是 break；生成器永远为真，不能用）。

## 串起来：事件时间线与代码的对应

| 事件 | 产生位置 |
|---|---|
| `AgentStartEvent` | `loop.py:57` |
| `TurnStartEvent` | `loop.py:72` |
| `MessageDeltaEvent` | `loop.py:86`（翻译厂商增量） |
| `MessageEndEvent` | `loop.py:100`（同时 `messages.append`） |
| `ToolExecutionStartEvent` | `loop.py:205` |
| `ToolExecutionEndEvent` | `loop.py:214`（同时写入历史） |
| `TurnEndEvent` | `loop.py:152` 或 `:121` |
| `AgentEndEvent` | `loop.py:166`（无论如何最后必发） |

## 值得记住的 Python 知识点小结

- **类型标注是“说明书”，不是“检查器”**：Python 运行时不检查标注，传错类型照跑不误；它写给人看，也给 mypy/pyright 在运行前静态抓错。`list[X]`、`AsyncIterator[X]` 的 `[]` 是泛型标注（容器 + 装什么），不是取下标。
- **`async def` + `yield` = 异步生成器**，类型是 `AsyncIterator[T]`，用 `async for` 消费——流式处理的标准形态。
- **`async for`**：异步版的 `for`——每次取值内部是 `await`（可能在等网络），等待时让出控制权给事件循环；流耗尽抛 `StopAsyncIteration`，循环正常结束。
- **`yield from` 在异步生成器里是语法错误**（`'yield from' inside async function`）——转发子生成器只能手写 `async for x in sub: yield x`（`loop.py:144-150` 的转发站模式）；同步生成器里 `yield from` 合法。
- **生成器对象永远为真**：`bool(gen)` 恒为 `True`，和里面有没有值无关——判断“空不空”必须先把它算成 tuple/list（eager）再判。这正是 `_drain_queued_messages` 返回元组而非直接 `yield` 的原因。
- **`def` + 内层 `async def iterator()` 返回生成器**：天然分两段——外层在“调用瞬间”同步执行（记账、取剧本），内层惰性吐值；直接 `async def + yield` 整体惰性，没有“调用瞬间”阶段。注意 `async def` **不带** `yield` 是协程，须 `await` 解开，不能直接 `async for`。
- **闭包**：内层函数能直接读写外层函数的局部变量（如 `iterator()` 使用外层的 `stream`、`signal`）。
- **参数列表里的 `*`**：其后所有参数强制按名传递。
- **`X | None = None` 三件套**：`|` 是联合类型（“或者”），加上默认值 `= None` 即“可选参数”；`None` 作“没提供该功能”的哨兵，使用前先 `if x is not None` 判断。老代码里写作 `Optional[X]`。
- **`while/else`**：else 在条件变假（非 break）时执行——本文用它精确捕获"达到轮数上限"。
- **`continue`**：跳过本轮循环体剩余代码，回到循环顶部重新判断条件（`break` 则是彻底跳出循环）。`loop.py:120-142` 的三分支正是“continue → continue → break”三个出口；`turn += 1` 是增强赋值，等价于 `turn = turn + 1`。
- **字典推导式** `{k: v for ...}`、**切片** `lst[i:]`、**`enumerate()`** 同拿下标和元素。
- **`tuple[X, ...]`**：元组的泛型标注——`...`（Ellipsis）表示“任意长度”（`tuple[X, Y]` 则恰好两个元素）；元组连长度都是类型信息的一部分。
- **`dict.get()`** 查不到返回 None；**空容器是假值**（`if not lst:` 判空）。
- **`deque`**（`collections` 双端队列）：`popleft()` 头部取元素 O(1)；list 的 `pop(0)` 要搬动后面全部元素，O(n)。
- **`try/except Exception` + `# noqa`**：在隔离边界处故意宽捕获，把异常变成数据。
- **Pydantic `model_copy(update={...})`**：不可变式地修正个别字段。
- **下划线前缀** = 模块内私有；**回调参数**（`Callable[[], X]`）是无状态组件借用外部状态的手段。
- **参数用 `list`、回调返回 `Sequence`**：类型标注还传递设计意图——`list` 是“我要写权限”（循环要 `append`），`Sequence` 是“只读视角”（承诺只看不动）。字典的同款是 `Mapping`——`_execute_tool_calls` 的 `tool_by_name` 参数只用 `.get()` 查询，声明为 `Mapping` 表示只读。

---

## 细讲：`async for provider_event in provider.stream_response(...)`（`loop.py:76-79`）

第 4 节从主循环视角带过了这一行；这里把它单独拎出来，从零讲清“它是什么、怎么跑起来的”。文末补充篇的三个追问（惰性、调用时机、厂商分派）是它的深入续篇。

### 定位：这行代码是干什么的

整个 `run_agent_loop` 里，之前的 `yield` 都是在向“自己人”（harness/UI）发货；这一行是**唯一步骤真正向外部的 AI 厂商（比如 Anthropic 的服务器）要货**——“喂，模型，这是对话历史，请告诉我下一步说什么”。

放在整体流程里看：

```
yield TurnStartEvent(turn=turn)               ← 向内发货：“第 N 轮开始”
async for ... provider.stream_response(...)   ← ★ 向外要货：调模型（本节主角）
三岔路口：有工具调用？→ 执行工具 → 下一轮再来一次
```

### 语法解剖：一个语句，两半

```python
async for provider_event in provider.stream_response(      ← 迭代部分
    model=model, system=system, messages=messages, tools=tools, signal=signal,
):                                                          ← 调用部分（传 5 个关键字参数）
```

- **下半段**是一次普通的**方法调用**（“在对象上找方法并调用”，见补充篇追问三）：在 `provider` 对象上找名字叫 `stream_response` 的方法并调用，5 个参数全部按名字传；
- **上半段**是**异步迭代**：对调用的返回值逐个取值，每取到一个就存进循环变量 `provider_event`，执行一遍循环体。

### 五个参数：这次“订单”里都有什么

| 参数 | 是什么 | 在厂商 API 请求里的角色 |
|---|---|---|
| `model=model` | 模型名字符串（如 `"claude-sonnet-5"`） | 指定用哪个模型 |
| `system=system` | 系统提示（人设、规则） | 请求体里单独的 `system` 字段 |
| `messages=messages` | **对话历史**（整个列表对象） | 请求正文——模型靠它“看见”之前的所有对话 |
| `tools=tools` | 工具清单 | 告诉模型“你手上有哪些工具可调” |
| `signal=signal` | 取消信号 | 用户按停止键 → 中途掐断 HTTP 流 |

对照真实厂商代码（`anthropic.py:52-58`）——参数**一模一样**，这就是“鸭子类型对上了”：

```python
def stream_response(
    self,
    *,
    model: str,
    system: str,
    messages: list[AgentMessage],
    tools: list[AgentTool],
    signal: CancellationToken | None = None,
) -> AsyncIterator[ProviderEvent]:
```

注意 `self` 不用传（方法调用自动绑定），`*` 声明必须按名传——和 loop 自己的签名是同一种风格。

### 关键认知：调用返回的不是“回答”，是一个异步生成器

新手最容易以为这一行执行完就拿到了模型的回答。**不是**。它拿到的是一个“待取货的生成器对象”——此刻**一个 HTTP 请求都还没发**（惰性，见补充篇追问一/二的 T0/T1/T2 三时刻）。

真实代码的结构能直观看到这一点（`anthropic.py:52-63`）：

```python
def stream_response(self, *, model, ...):       # 普通方法，不是 async def！
    async def iterator() -> AsyncIterator[ProviderEvent]:
        # ...所有真正的工作都在这个内层异步生成器里...
    return iterator()                            # 调用只是把生成器对象递出来
```

要货动作发生在之后 `async for` 的每一次拉取。

### `async for` 和普通 `for` 的区别

| | `for x in ...` | `async for x in ...` |
|---|---|---|
| 消费对象 | 普通迭代器（列表、生成器） | **异步**迭代器 |
| 取值动作 | 同步，立即拿到 | 每次取值内部是 `await`——**可能要等**（网络！） |
| 等待时 | 干等，整个程序卡住 | **让出控制权**，事件循环可以去处理别的任务（UI 不卡、能响应取消） |
| 结束信号 | `StopIteration` | `StopAsyncIteration` |

展开写，`async for` 大约等价于（补充篇追问一给过同款）：

```python
gen = provider.stream_response(...)
while True:
    try:
        provider_event = await gen.__anext__()   # 取货 = await：可能在等网络
    except StopAsyncIteration:
        break                                    # 厂商流耗尽 → 循环结束
    处理(provider_event)
```

### 完整运行流程（可运行的最小复现）

```python
import asyncio

class ProviderTextDeltaEvent:
    def __init__(self, delta): self.delta = delta

class ProviderResponseEndEvent:
    def __init__(self, message): self.message = message

class FakeAnthropicProvider:
    def stream_response(self, *, model, system, messages, tools, signal=None):
        async def iterator():
            print("      [厂商] 拼请求体、发 HTTP POST……")
            await asyncio.sleep(0.3)            # 等网络：首字节到达
            print("      [厂商] 第一个数据块到达")
            yield ProviderTextDeltaEvent("你")
            await asyncio.sleep(0.2)            # 等下一个 chunk
            yield ProviderTextDeltaEvent("好")
            yield ProviderTextDeltaEvent("！")
            yield ProviderResponseEndEvent(message="你好！")
        return iterator()                        # 此刻：一行没执行

async def run_agent_loop(provider):              # 它自己也是异步生成器（有 yield）
    messages = ["用户: 打个招呼"]
    print("  [loop] 执行到 async for，向厂商要第一个事件")
    async for provider_event in provider.stream_response(
        model="claude-x", system="你是助手", messages=messages, tools=[],
    ):
        print(f"  [loop] 拉到 {type(provider_event).__name__}")
        if isinstance(provider_event, ProviderTextDeltaEvent):
            yield f"MessageDeltaEvent(delta={provider_event.delta!r})"   # 翻译转发
    print("  [loop] async for 正常结束 → 走到三岔路口")

async def main():
    agen = run_agent_loop(FakeAnthropicProvider())   # ① 只创建，不执行
    async for event in agen:                          # ② 外层拉动，链条启动
        print(f"[UI] 渲染: {event}")

asyncio.run(main())
```

输出——注意三方**严格交替**，谁也不抢先：

```
  [loop] 执行到 async for，向厂商要第一个事件
      [厂商] 拼请求体、发 HTTP POST……
      [厂商] 第一个数据块到达
  [loop] 拉到 ProviderTextDeltaEvent
[UI] 渲染: MessageDeltaEvent(delta='你')
  [loop] 拉到 ProviderTextDeltaEvent
[UI] 渲染: MessageDeltaEvent(delta='好')
  ...
  [loop] 拉到 ProviderResponseEndEvent
  [loop] async for 正常结束 → 走到三岔路口
```

读法：UI 拉一下 → loop 复活跑一小段 → 它向厂商拉一下 → 厂商复活跑一小段（可能刚发完 HTTP 在等）→ 吐一个事件 → 原路交回。**整条链由最外层的 `async for` 一下一下拉动**——这就是前文说的“拉模型”。

### 每次拉取背后，厂商层真实在干什么

把 Fake 换成真的 Anthropic 适配器，每次拉取对应的真实动作（行号都是 `anthropic.py` 的）：

| 拉取时刻 | 厂商层的真实动作 |
|---|---|
| 第 1 次 | `:65` `_build_messages_payload(...)` 把 model/system/messages/tools 拼成 JSON 请求体 → `:87` `async with client.stream("POST", url, json=payload, ...)` **发出 HTTP POST**，连接挂在那等响应 |
| 响应开始 | `:127` `yield ProviderResponseStartEvent(model=model)` |
| 每到一个文本块 | `:167` `yield ProviderTextDeltaEvent(delta=text)`——SSE 流每到达一个 chunk 就解析并吐一个 |
| 模型在“思考” | `:172` `yield ProviderThinkingDeltaEvent(...)` |
| 出错/要重试 | `:112`、`:230` `yield ProviderErrorEvent(...)`；重试时先吐 RetryEvent、等待、重发请求 |
| 流结束 | `:202` `yield ProviderResponseEndEvent(...)`——带着**拼装好的完整助手消息** |
| 吐完最后一个 | 生成器函数跑完 → 抛 `StopAsyncIteration` → **loop 的 `async for` 正常退出**（不是 break，是“货发完了”） |

所以第 4 节 isinstance 链见到的那 6 种厂商事件，**每一种都对应厂商层一个具体的 yield 位置**——两边是同一条流水线的上下游。

### `async for` 结束后发生了什么

流耗尽退出循环后，两个东西已经就位：

- `provider_event` 保持着最后一个值（`ProviderResponseEndEvent`）；
- `assistant_message` 在 `loop.py:98` 已被赋值为完整消息，并 `append` 进了 `messages`。

代码继续往下走到“三岔路口”（第 5 节）：看 `assistant_message.tool_calls`——模型只说话？那是最终答案。要调工具？执行完进入下一轮，**回到 `loop.py:76` 重新调一次 `stream_response`，产生一个全新的生成器、发一次全新的 HTTP 请求**（带上涨了历史）。

### 一句话总结

> 这一行 = **调用**（把“模型名 + 系统提示 + 对话历史 + 工具清单”打包下订单，拿到一个还没开始动的异步生成器）+ **async for 迭代**（一次一次地拉，每次拉取内部都在 `await` 等网络，厂商每产出一个事件就交出一个；发完抛 `StopAsyncIteration`，循环自然结束）。数据逐滴流过，UI 逐帧渲染，全程没有一层在“傻等”。

### 延伸：为什么厂商的 `stream_response` 不写成 `async def`？

上面「关键认知」一节提过：真实厂商 `anthropic.py:52` 和测试替身 `fake.py:24` 的 `stream_response` 都是**普通 `def`**，只是在内层定义了异步生成器再返回。为什么不用更“顺理成章”的 `async def stream_response` 直接 `yield`？——两种写法都能工作（`async for` 只看返回对象是不是异步迭代器，不看函数怎么声明），差别在于**行为**。

**核心差异：eager（调用瞬间执行）的外层。**

| | 写法 A：`def` + 内层生成器（fake.py 采用） | 写法 B：`async def` + 直接 `yield` |
|---|---|---|
| 调用瞬间 | **外层函数体立刻执行**（记录、取剧本……） | 什么都不执行，只造生成器 |
| 第一次拉取 | 内层 `iterator` 才开始跑 | 函数体从第一行开始跑 |
| 函数体分几段 | **两段**：同步前厅 + 异步车间 | 一段：全是惰性的 |

三种写法的可运行对比实验：

```python
import asyncio

class FakeLike:                                      # 写法 A：fake.py 的写法
    def __init__(self):
        self.calls = []

    def stream_response(self, *, messages):          # 普通 def！
        print("      [外层] 调用瞬间就执行：记录 calls、取剧本")
        self.calls.append(messages)                  # ← eager：立刻入账

        async def iterator():
            print("      [内层] 第一次被拉取才执行")
            yield "事件A"

        return iterator()

class AsyncDefLike:                                  # 写法 B：async def + 直接 yield
    def __init__(self):
        self.calls = []

    async def stream_response(self, *, messages):
        # 下面所有代码都要等第一次拉取才执行，没有“调用瞬间”
        print("      [生成器] 第一次被拉取才执行：现在才记录 calls")
        self.calls.append(messages)
        yield "事件A"

class WrongLike:                                     # 写法 C：async def 无 yield = 协程
    async def stream_response(self, *, messages):
        async def iterator():
            yield "事件A"
        return iterator()

async def main():
    a = FakeLike()
    gen = a.stream_response(messages=["hi"])   # ← 此行立刻打印“外层”
    print(f"   还没迭代，calls 已记录: {a.calls}")
    async for e in gen: pass

    b = AsyncDefLike()
    gen2 = b.stream_response(messages=["hi"])  # ← 零输出：惰性
    print(f"   还没迭代，calls 是: {b.calls}")
    async for e in gen2: pass                   # ← 此时才打印

    c = WrongLike()
    try:
        async for e in c.stream_response(messages=["hi"]): pass
    except TypeError as ex:
        print(f"   直接炸了: {ex}")

asyncio.run(main())
```

输出：

```
── 写法 A（fake.py 实际采用）──
      [外层] 调用瞬间就执行：记录 calls、取剧本
   还没迭代，calls 已记录: [['hi']]
      [内层] 第一次被拉取才执行
── 写法 B（async def + yield）──
   还没迭代，calls 是: []
      [生成器] 第一次被拉取才执行：现在才记录 calls
── 写法 C（async def 无 yield，返回生成器）──
   直接炸了: 'async for' requires an object with __aiter__ method, got coroutine
```

**`fake.py` 为什么需要“调用瞬间”这个阶段？** 看外层仅有的两行（`fake.py:34-35`）：

```python
self.calls.append((model, system, list(messages), list(tools)))   # 行车记录仪
stream = self._streams.pop(0) if self._streams else []            # 消耗下一段剧本
```

- **`calls` 是测试的“行车记录仪”**，而且有测试拿它断言“从没调用过”——`test_coding_session.py:334` 的 `assert provider.calls == []`。这条断言要成立，含义必须是“方法压根没被调用”。若记录是惰性的（写法 B），“调用了但没人迭代”和“压根没调用”看起来一模一样，断言就失去意义。eager 记录保证：**调用 = 立刻入账**。
- **`pop(0)` 是“每次调用消耗一段剧本”**。类文档字符串原话 *"Each call to `stream_response` consumes the next scripted stream"*——each **call**。主循环每轮调一次就取走下一段预设回应，**和谁在什么时候迭代无关**。若 pop 放进惰性体内，“取哪段”就取决于迭代时序，测试会变脆。

`fake.py:1` 的文档字符串说这个类的使命是 *deterministic*（确定性）——eager 外层正是确定性的来源：把“记账”从不可控的迭代时序里解耦出来，钉死在调用瞬间。

**写法 C 为什么不行？** `async def` 不带 `yield` 定义的是**协程**，调用返回协程对象，需要 `await` 才能解开；而 `loop.py:76` 是 `async for ... in provider.stream_response(...)`，没有 `await`——于是 `TypeError: 'async for' requires an object with __aiter__`（写本篇演示时就实际踩过这个坑；写法 C 还会附带一条 `RuntimeWarning: coroutine ... was never awaited`）。协议签名 `-> AsyncIterator[ProviderEvent]` 的契约是：“**调用的返回值**就是异步迭代器”，不是“await 之后才是”。

**两个顺带的知识点：**

- **闭包（closure）**：内层 `iterator()` 直接读取了外层的局部变量 `stream` 和 `signal`——内层函数能“记住”并使用外层函数的变量，这叫闭包。`yield event` 吐的就是外层取好的那段剧本。
- **fake 模仿 real**：真实厂商 `anthropic.py:52-63` 也是一模一样的形状（`def` + 内层 `async def iterator()`）。测试替身刻意长得和真身一样，**替身验证过的行为才能迁移到真身**——这是测试替身设计的基本原则。

**总结：**

| 问题 | 答案 |
|---|---|
| 不写 `async def` 能工作吗？ | 能。`async for` 只看返回对象是不是异步迭代器 |
| `async def + yield` 直接写不行吗？ | 行，但整个函数体惰性——记账和取剧本被推迟到第一次拉取，测试断言和确定性全被破坏 |
| `async def` 不带 `yield` 行吗？ | 不行。那是协程，调用方必须 `await`，`async for` 直接 TypeError |
| `def` + 内层生成器好在哪？ | 天然两段式：**同步前厅**（调用瞬间记账、取剧本）+ **异步车间**（惰性吐事件） |

一句话：**`fake.py` 需要一部分代码“调用瞬间就执行”（记账、取剧本），另一部分“迭代时才执行”（吐事件）。`def` + 内层 `async def iterator()` 正好天然提供这个两段式结构；直接 `async def + yield` 只有一段，做不到。**

## 补充篇：关于 `loop.py:76` 的三个追问

围绕 `async for provider_event in provider.stream_response(...)`（`loop.py:76`）的三个递进问题：生成器何时执行、调用何时发生、厂商代码如何确定与分派。厂商层的完整解读另见 [provider-stream-response-explained.md](./provider-stream-response-explained.md)。

### 追问一：惰性的生成器，函数体什么时候执行？

**调用生成器函数只创建对象，函数体零执行；第一次取值时函数体才启动，且只跑到第一个 `yield` 就冻结**（局部变量、执行位置原样保留）。再取值，从冻结处复活，跑到下一个 `yield` 又冻结。函数跑完后再取值，抛 `StopIteration` / `StopAsyncIteration`，`for` / `async for` 结束。

可运行的最小验证（同步版，异步同理）：

```python
def fake_stream():
    print("  [生成器] 函数体第一次开始执行")
    yield "事件A"
    print("  [生成器] 有人来取下一个值，我从暂停处复活")
    yield "事件B"
    return

gen = fake_stream()   # 此刻不打印任何东西
next(gen)             # 打印"函数体第一次开始执行"，返回 "事件A"
next(gen)             # 打印"从暂停处复活"，返回 "事件B"
next(gen)             # 打印完剩余代码后抛 StopIteration
```

`async for` 是下面代码的语法糖（取货动作要加 `await`，因为取货可能要等网络）：

```python
gen = provider.stream_response(...)          # 调用：只创建对象，零执行
while True:
    try:
        provider_event = await gen.__anext__()   # 第一次取货才启动函数体
    except StopAsyncIteration:
        break
    处理(provider_event)
```

**拉模型（pull model）**：`run_agent_loop` 自己也是生成器，所以整条链（UI → 主循环 → 厂商适配器）没有任何一层"自己主动跑"，全部由最外层的 `async for` 一次次拉动——消费者要多快，生产者就跑多快；没人消费，连第一个 HTTP 请求都不会发出。

### 追问二：`provider.stream_response(...)` 这个调用本身什么时候发生？

分三个时刻，严格分开：

| 时刻 | 发生什么 |
|---|---|
| **T0**：程序调用 `run_agent_loop(...)` | 只创建生成器 A，loop 的 body 一行没跑 |
| **T1**：UI 第 2 次拉动 A，A 复活后**执行推进到 `loop.py:76` 那一行** | **`provider.stream_response(...)` 此刻才真正被调用**——创建生成器 B，仍不发请求 |
| **T2**：`async for` 紧接着第 1 次拉取 B | B 的 body 启动：拼请求体、发 HTTP 请求都在这一刻 |

T1 和 T2 几乎同时发生（同一行代码的连续两步），但概念上是两步：**调用 = 造遥控器，取货 = 按下遥控器**。普通代码里 `f(x)` 什么时候执行？程序跑到那一行的时候。这里规则完全一样——让人迷惑的唯一原因是宿主 `run_agent_loop` 自己也是惰性的，"跑到 loop.py:76"还得靠外层消费者把它拉到那儿。

**另一个重要事实**：`loop.py:76` 在 `while` 大循环里面，**每一轮（turn）都会重新调用一次 `stream_response`，产生一个全新的生成器**。跑 3 轮的任务 = 3 个独立生成器对象、3 次 API 请求，每次都带着已增长的 `messages` 历史。协议签名"一次响应"的语义由此而来：跨轮状态全在 `messages` 列表里传递，生成器用完即弃。

### 追问三：如何确定以及如何调用具体厂商的代码？

`loop.py` 里没有出现过任何厂商的名字，但 `loop.py:76` 执行的确实是具体厂商类里的 `stream_response` 方法体。

**确定厂商：启动时的"工厂 + 依赖注入"链**，离 loop.py 很远：

```
你的配置（~/.tau 的 provider 设置 / 命令行参数）
   │
   ▼ 启动时执行一次
create_model_provider()                     tau_coding/provider_runtime.py:46
   ├─ isinstance(AnthropicProviderConfig)       → AnthropicProvider（:57-65）
   ├─ isinstance(OpenAICodexProviderConfig)     → OpenAICodexProvider（:66-85）
   └─ isinstance(OpenAICompatibleProviderConfig)（:86-97）
        ├─ api == "google-generative-ai"  → GoogleGenerativeAIProvider（:94）
        ├─ api == "mistral-conversations" → MistralConversationsProvider（:96）
        └─ 其他                            → OpenAICompatibleProvider（:97）
   │  得到一个具体厂商对象
   ▼ 注入（作为参数层层下传）
CLI / TUI 创建（cli.py:488、tui/app.py:4329）→ 存入 session（session.py:780）
   → AgentHarness 的 config.provider（session.py:1366-1368）
   → run_agent_loop(provider=...)（harness.py:205）
   → loop.py:76  provider.stream_response(...)
```

工厂里的 `isinstance` 分发是判别联合模式的又一次应用——配置类 `ProviderConfig` 本身就是 Anthropic / Codex / OpenAICompatible 三种之一的联合。**依赖注入**指：`run_agent_loop` 不造、不选、不知道厂商，只声明"我需要一个带 `stream_response` 的东西"（参数 `provider: ModelProvider`），具体是什么由外层启动时决定后塞进来——换模型不用改主循环。

**调用机制：Python 运行时方法查找（动态分派）**。执行到 `provider.stream_response(...)` 那一刻：① 在对象上查找名字 `stream_response`（实例 → 类 → 继承链）；② 找到的是**具体类**里定义的函数（如 `anthropic.py:52`）；③ 绑定 `self` 后执行。与 Java/C++ 编译期确定虚表槽位不同，**Python 完全在调用那一刻按"名字"现找**——鸭子类型的运行时含义：不看你是谁，只看你会不会。

最小验证：

```python
class AnthropicProvider:
    def stream_response(self):
        return "→ AnthropicProvider.stream_response"

class OpenAICompatibleProvider:
    def stream_response(self):
        return "→ OpenAICompatibleProvider.stream_response"

def create_model_provider(config):          # 工厂：启动时决定造谁
    return AnthropicProvider() if config == "anthropic" else OpenAICompatibleProvider()

def run_agent_loop(provider):               # 里面没有厂商名字
    return provider.stream_response()

run_agent_loop(create_model_provider("anthropic"))  # → Anthropic 的代码
run_agent_loop(create_model_provider("openai"))     # → OpenAI 的代码，loop 一行没改
```

**`ModelProvider` Protocol 的真实角色**：只服务于静态类型检查（mypy/pyright 核对"传进来的对象确实有这个签名的方法"），**运行时分派完全不经过它**——删掉 Protocol 定义程序照样跑。三层各司其职：

| 层 | 机制 | 什么时候起作用 |
|---|---|---|
| `ModelProvider` Protocol | 鸭子接口的类型合同 | 写代码/检查时（mypy） |
| `create_model_provider` 工厂 | isinstance 分发 | 启动时（选厂商、造对象） |
| `provider.stream_response` | 动态分派（按名字查找） | 每轮执行时（真正调用厂商代码） |

一行 `async for provider_event in provider.stream_response(...)` 压着三个机制：**依赖注入**决定 `provider` 指向谁，**惰性求值**决定调用与 body 启动的时机，**异步生成器流水线**决定数据如何逐滴流动。
