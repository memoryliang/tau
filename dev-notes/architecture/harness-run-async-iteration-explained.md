# 消费者如何驱动运行：`async for`、`__anext__()` 与两级拉取链（面向 Python 初学者）

> 系列第 15 篇。前篇：[`AgentHarness._run()` × `run_agent_loop()` 运行机制详解](./harness-run-loop-explained.md)。
> 本文回答三个连贯的问题：`events = [event async for event in harness.prompt("Hi")]` 是什么意思？没看到 `__anext__()`，到底什么时候"拉"？值是怎么从 `run_agent_loop` 一路冒泡到推导式的？日期：2026-10-24。

## 一、起点一行代码：异步列表推导式

`tests/test_agent_harness.py:35` 的这行：

```python
events = [event async for event in harness.prompt("Hi")]
```

是**异步列表推导式**（async list comprehension），完全等价于显式写法（同文件 196-198 行就是这么写的）：

```python
events = []
async for event in harness.prompt("Hi"):   # 异步迭代
    events.append(event)
```

对比普通推导式：

```python
[x for x in iterable]           # 同步：for 循环收数据
[event async for event in ait]  # 异步：async for 循环收数据
```

`async for` 和普通 `for` 的区别在于：它迭代的是**异步可迭代对象**，每取下一个元素调的是 `__anext__()`（而不是 `__next__()`），而这个调用本身是可 `await` 的——每次取元素时，事件循环都可以去跑别的任务。

三个值得注意的点：

1. **它必须待在 `async def` 里**。所以这些测试都标了 `@pytest.mark.anyio`——pytest 负责把测试函数丢进事件循环跑，推导式才能用 `async for`。
2. **这行跑完 = 这次 run 彻底结束**。列表推导式会把生成器**拉到耗尽**为止：`AgentEndEvent` 已消费、`_run` 的 `finally` 已执行、`_running` 已回到 `False`。所以紧接着断言 `harness.messages == (...)` 是安全的——transcript 已经定稿。
3. **它是"只录不放"的收集器，中途无法干预**。见下面三种消费模式的分工。

### 测试文件里的三种消费模式

差别只在于"谁在什么时候调 `__anext__`、调几次、中间插不插你的代码"：

```python
# 模式①（35 行）：列表推导式 —— 只要全部结果，跑完再说
events = [event async for event in harness.prompt("Hi")]

# 模式②（197 行）：显式 async for —— 边收边反应
async for event in harness.prompt("Hi"):
    events.append(event)
    if event.type == "message_delta":
        harness.cancel()          # ← 能在运行中途插手：取消

# 模式③（255 行）：先拿生成器引用 —— 能中途关闭
stream = harness.prompt("Read README.md")
async for event in stream:
    if event.type == "tool_execution_start":
        await stream.aclose()     # ← 模拟 UI 直接关掉这次运行
```

| 写法 | `__anext__` 由谁调 | 能中途插手吗 |
|---|---|---|
| `[e async for e in harness.prompt("Hi")]` | 推导式自动调，拉到底 | 不能（循环体只有 append） |
| `async for e in ...:` + 循环体 | 同上 | 能——循环体每次拉完执行一次 |
| `gen = harness.prompt(...)` 后手动 `await gen.__anext__()` | **你自己**调 | 完全能，节奏完全由你控制 |

## 二、`__anext__()` 藏在哪：`async for` 是编译器给的糖

源码里看不到 `__anext__()`，是因为**它由编译器隐式生成**。你写：

```python
async for event in harness.prompt("Hi"):
    收集(event)
```

编译器实际生成的等价物：

```python
_ait = harness.prompt("Hi").__aiter__()      # ① 调一次 __aiter__()
while True:                                   #    （异步生成器返回它自己）
    try:
        event = await _ait.__anext__()        # ② 隐式的 await __anext__() ← "拉"就在这
    except StopAsyncIteration:                # ③ 生成器耗尽的信号
        break                                 #    → 正常结束循环
    收集(event)
```

字节码是铁证（CPython 3.12 下 `dis.dis` 一个含 `async for` 的函数）：

```text
GET_AITER      ← 编译器替你调了 __aiter__()
GET_ANEXT      ← 编译器替你调了 __anext__()，且自带隐式 await（配合 SEND/END_SEND）
END_ASYNC_FOR  ← 捕获 StopAsyncIteration 后从这里正常退出
```

这和同步世界的规矩一模一样——**协议方法从不显式出现，由语法结构代为调用**：

| 语法 | 幕后调用的协议方法 |
|---|---|
| `for x in obj` | `__iter__` / `__next__` |
| `async for x in obj` | `__aiter__` / `__anext__`（自带隐式 await） |
| `with obj` | `__enter__` / `__exit__` |
| `len(obj)` | `__len__` |

## 三、验证实验：手动拉和 `async for` 完全等价

下面这个脚本（仓库根目录 `uv run python - <<'EOF'` 运行）故意把两种方式混着用——前 3 个事件手动拉，剩下丢给 `async for`：

```python
import asyncio

async def main():
    from tau_agent.harness import AgentHarness, AgentHarnessConfig
    from tau_agent.messages import AssistantMessage
    from tau_ai import FakeProvider, ProviderResponseStartEvent, ProviderResponseEndEvent

    assistant = AssistantMessage(content="Hello")
    provider = FakeProvider([[ProviderResponseStartEvent(model="fake"),
                              ProviderResponseEndEvent(message=assistant)]])
    harness = AgentHarness(AgentHarnessConfig(provider=provider, model="fake", system="You are Tau."))

    gen = harness.prompt("Hi")
    print("1) prompt() 刚返回，还没拉任何东西：")
    print("   gen 的类型        :", type(gen).__name__)
    print("   有 __anext__ 方法 :", hasattr(gen, "__anext__"))
    print("   harness.is_running:", harness.is_running, "← prompt() 同步置位，但循环体一行没跑")

    print("2) 手动调 await gen.__anext__()  ← async for 在幕后干的就是这个：")
    for i in (1, 2, 3):
        ev = await gen.__anext__()
        print(f"   手动第 {i} 次拉 → {ev.type}")

    print("3) 剩下的交给 async for（它内部就是不断 await gen.__anext__()）：")
    async for e in gen:
        print(f"   async for 拉到 → {e.type}")

    print("4) 跑完后 harness.is_running =", harness.is_running)

asyncio.run(main())
```

实际输出：

```text
1) prompt() 刚返回，还没拉任何东西：
   gen 的类型        : async_generator
   有 __anext__ 方法 : True
   harness.is_running: True ← prompt() 同步置位，但循环体一行没跑
2) 手动调 await gen.__anext__()  ← async for 在幕后干的就是这个：
   手动第 1 次拉 → agent_start
   手动第 2 次拉 → turn_start
   手动第 3 次拉 → message_start
3) 剩下的交给 async for（它内部就是不断 await gen.__anext__()）：
   async for 拉到 → message_end
   async for 拉到 → message_start
   async for 拉到 → message_end
   async for 拉到 → turn_end
   async for 拉到 → agent_end
4) 跑完后 harness.is_running = False
```

事件流严丝合缝地接上了——`async for` 没有任何魔法，它就是"自动挡的 `__anext__` 循环 + 自动挡的 `StopAsyncIteration` 捕获"。

顺带注意输出第 1 节那个知名坑：`prompt()` 返回后 `is_running` 就已经是 `True`（同步置位），如果生成器从来没人迭代，它会永远停在 `True`。

## 四、时间线：每一次"拉"发生在哪一拍

```text
拍 0  同步段:  prompt() 返回 async_generator 对象。没人拉它，_run 一行没跑
              （但 is_running 已是 True）

拍 1  第一次拉: async for 一进场就立刻 await gen.__anext__()
              → _run 函数体从第一行开始执行 → 创建 signal → 进入 run_agent_loop
              → yield AgentStartEvent → 在这个 yield 处"冻结"
              → 事件交回给推导式 → event = AgentStartEvent → append 进列表

拍 2  第二次拉: 列表收集完，async for 回到循环头，再 await __anext__()
              → _run 从上次冻结的 yield 处"解冻"，继续跑到下一个 yield
              → TurnStartEvent → 又冻结 → ...

拍 3..N       拉一次 ≡ 推进生成器到下一个 yield，周而复始

拍 N+1 终局拉: __anext__() 不再返回事件，而是抛 StopAsyncIteration
              （对应 loop.py:166 yield 完 AgentEndEvent 后函数走到底）
              → async for 捕获它 → 循环正常结束 → 列表推导式收工
              → _run 的 finally 已执行，is_running 回到 False
```

关键心智模型：**`await gen.__anext__()` 一次 = 把生成器从上个 yield 处推到下个 yield 处**。生成器内部每碰到 `yield`，就把值递出来并冻结自己，控制权回到调用方手里；调用方干完活（append），再用下一次 `__anext__()` 唤醒它。

## 五、修正版模型：两层生成器，两级接力

一个常见的（接近正确的）理解是：*"prompt 只执行了一次，run_agent_loop 遇到 yield 把值返回给 prompt，然后继续调它的 next 方法。"* 方向对了，但有四处需要精修：

| 说法 | 判定 |
|---|---|
| `harness.prompt("Hi")` 只执行了一次 | ✅ prompt() 的函数体同步跑一遍就返回，之后再也不执行 |
| prompt 里面调用了 run_agent_loop | ⚠️ prompt() **没有**调 run_agent_loop，它只是返回 `_run` 生成器。run_agent_loop 是 `_run` 的函数体**第一次被拉的时候**才开始调用的 |
| 遇到 yield，把值返回给了 prompt | ⚠️ 不是给 prompt，是给 **`_run`**——拉 run_agent_loop 的是 `_run` 体内那句 `async for`。`_run` 加工（notify 广播、可能注入用户消息事件）后**自己再 yield 一次**，才到推导式手里 |
| 继续调用 run_agent_loop 的 next 方法 | ⚠️ 是 `__anext__()`（异步版）；且调它的是 `_run` 体内的 `async for`，**不是推导式**——推导式只认识 `_run` 这个生成器 |

正确的图景——**嵌套的两个异步生成器 + 两个独立的 `async for`**：

```text
推导式 (async for)              _run 生成器                       run_agent_loop 生成器
     │                              │                                  │
     │ __anext__() 第 1 次           │                                  │
     │─────────────────────────────>│ _run 函数体从头开始执行              │
     │                              │   signal = SimpleCancellationToken()│
     │                              │   进入 async for:                  │
     │                              │   __anext__() 第 1 次              │
     │                              │─────────────────────────────────>│ 从头执行到
     │                              │                                  │ yield AgentStartEvent
     │                              │<──────── AgentStartEvent ────────│ ★ 内层在此冻结
     │                              │ 解冻, 继续跑:                      │
     │                              │   await self._notify(event)       │
     │                              │   yield event                     │
     │<──────── AgentStartEvent ────│ ★ 外层在此冻结                      │
     │                              │                                  │
     │ append 进列表，然后             │                                  │
     │ __anext__() 第 2 次 …         │ （从上个 yield 处解冻 → 又去拉内层）  │
```

准确表述：

> 推导式每调一次 **`_run.__anext__()`**，`_run` 解冻继续跑；它跑到体内 `async for` 处会去调 **`run_agent_loop.__anext__()`**；内层跑到自己的 `yield` 冻结，值交回 `_run`；`_run` 加工后碰到**自己的 `yield`** 冻结，值才交回推导式。**值要经过两级冻结/解冻才能冒泡上来，不跳级。**

两个补充细节：

- **为什么不用 `yield from` 直通委托？** 同步生成器有 `yield from` 可以把值原样透传，这里不用恰恰是**故意的**——`_run` 要在中间截获每个事件做加工（`_notify` 广播、把扣住的用户消息事件插队，见前篇第三节），直通就没机会插手了。
- **两层的拉取次数不相等**。数一数 8 事件那个测试：外层拉（推导式→`_run`）**8 次**，对应 8 个事件；内层拉（`_run`→`run_agent_loop`）只有 **6 次**。差的那 2 个（`MessageStart(user)` + `MessageEnd(user)`）是 `_run` 在收到第一个 `turn_start` 之后、**没有再去拉内层**的情况下自己补发的（harness.py:218-224 的延迟注入）。这正说明 `_run` 不是单纯转发管道：它有自己的事件可以插进流里。

## 六、消除"对象"疑虑：`harness.prompt("Hi")` 的返回值**就是** `_run` 的那个对象

一个常见的卡点是：*"prompt 返回的只是 `_run` 的构造对象，可我没看到 `async for ... in _run(...)` 这个对象啊。"* 关键在于：**`async for event in X` 里的 `X` 必须是"对象"，不是"函数"**。Python 在这里只做一件事——求值 `X`，然后在得到的对象上找 `__aiter__` / `__anext__`，它根本不关心这个对象出生自哪个函数。

而 `harness.prompt("Hi")` 求值得到的对象，就是 `_run` 函数创建的那个 async_generator。这不是比喻——**对象自己的 repr 就把出身印在脸上**（真实输出）：

```text
repr(gen)               = <async_generator object AgentHarness._run at 0x10b8f8a40>
                                              ^^^^^^^^^^^^^^^^^ 出身直接印在 repr 里
gen.ag_code.co_qualname = AgentHarness._run    ← 对象内部还存着"出生证明"
有 __aiter__ 吗         : True   ← async for 需要的全部东西
有 __anext__ 吗         : True
```

所以"没有 `async for ... in _run`"是文字上的错觉。把返回值赋给变量再看就一目了然：

```python
_run_gen = harness.prompt("Hi")   # 变量名叫 _run_gen 完全合法
async for event in _run_gen:      # ← 这就是字面意义上的 async for ... in (_run 的对象)
```

验证实验（变量改名不影响迭代）：

```python
renamed = h.prompt("Hello")    # 变量叫 renamed，字面上没有 _run 三个字
n = 0
async for _ in renamed:        # ← 照样能迭代：async for 只看对象，不看变量名
    n += 1
# 输出：改名后的变量照样能迭代：收到 7 个事件
```

那个实验还附带一个**意外的完美教学案例**：第一次运行时，前一个 `gen` 从未被迭代，紧接着第二次调 `prompt()` 直接被拒：

```text
RuntimeError: AgentHarness is already running; use steer() or follow_up() to queue messages.
```

这行真实报错同时证明了三件事：

1. **返回对象 ≠ 执行函数体**——第一个 `gen` 创建后一行 `_run` 代码都没跑过；
2. **运行标志的置位是同步的**——`prompt()` 里 `self._running = True` 立即生效；
3. **没人拉就永远不动**——`_running` 要等 `_run` 被拉到底、`finally` 执行后才复位，没人拉它就永远卡在 `True`，挡住下一次 `prompt()`。

## 七、把"第一次拉"说具体：一个表达式、一条字节码

"消费者第一次拉"不是抽象概念，它就是**执行 `await gen.__anext__()` 这一个表达式**这件事。把异步列表推导式拆成三拍写死，每拍对应一行：

```python
gen = h.prompt("Hi")        # 拍 A：prompt() 同步执行完，_run 冻结在第一行之前
it  = gen.__aiter__()       # 拍 B：async for 进场第一拍（异步生成器返回它自己）
ev  = await it.__anext__()  # 拍 C：★ 这就是"第一次拉"——_run 从 signal=... 开始执行
```

要点：

- **拍 A → 拍 C 之间没有时间间隔、没有调度器、没有别的任务插手**。它们是同一个执行流里相邻的几条指令；字节码视角下，`GET_AITER` 之后紧接着就是 `GET_ANEXT`。
- 落到具体代码上：`events = [event async for event in harness.prompt("Hi")]`（test_agent_harness.py:35）——第一次拉发生在方括号里的 `async for` 开始迭代的那一拍，也就是 `harness.prompt("Hi")` 求值完成后的**下一个动作**。
- 对比一种真正"延迟触发"的写法（tau **没有**这样做）：

  ```python
  task = asyncio.create_task(collect(harness.prompt("Hi")))  # 交给事件循环稍后调度
  ```

  这才是"过一会儿由别人触发"。tau 的模型里不存在隐式触发：没有谁写 `async for` 或 `await __anext__()`，`_run` 就一行都不跑。
- "不停地迭代"的完整时机表：

  | 第几次 `__anext__` | 什么时候发生 |
  |---|---|
  | 第 1 次 | `async for` 进场，立刻 |
  | 第 2..N 次 | 每轮循环体执行完，回到循环头 |
  | 最后一次 | 抛 `StopAsyncIteration` → 循环正常结束 |

## 八、真实代码的消费现场：四层洋葱，每层一个 `async for`

这个"拉下层 → 加工 → 再 yield 给上层"的模式，在 tau 生产代码里不止两层。完整的洋葱：

```text
L4  tui/app.py:2528        async for event in session.prompt(...)     ← 渲染 UI
L3  session.py:1252        async for event in events:                 ← 持久化/自动命名/诊断日志
                           （session.py:1268 的 yield event 再交出去）
L2  harness.py:204         async for event in run_agent_loop(...)     ← notify/注入 → re-yield
L1  loop.py:76             async for pe in provider.stream_response   ← 事件翻译 → re-yield
L0  provider.stream_response                                            ← HTTP 流（最内层）
```

每一层语法一模一样，差别只是循环体里加的"私货"不同：TUI 加渲染、session 加持久化、harness 加广播和注入、loop 加协议翻译。

其中外层（消费者 ↔ `_run`）和内层（`_run` ↔ `run_agent_loop`）的区别全在角色上：

| | 外层：消费者 ↔ `_run` | 内层：`_run` ↔ `run_agent_loop` |
|---|---|---|
| 谁写的 | 应用代码（TUI/CLI/测试） | harness 作者（harness.py:204） |
| 消费什么 | AgentEvent（最终形态） | 同样是 AgentEvent（中间形态） |
| 循环体干什么 | 渲染/收集，可以 cancel/steer | `_notify` 广播、延迟注入用户消息事件，再 re-yield |
| 生命周期 | 活在消费者帧里 | **活在 `_run` 的帧里**——外层不拉，内层连拉的机会都没有 |

最后是主动轮/从动轮的关系：**只有最外层那个 `async for`（TUI worker 或测试）是发动机**。它每拉一次，L3 才有机会去拉 L2，L2 才去拉 L1，L1 才去拉 L0——整条链在一次 `await` 里层层下探、层层冻结地弹回来。内层的 `async for` 自己永远不会"不停地迭代"，它的节奏完全由外层的拉取节奏决定；把外层 `aclose()` 掉，整条链连带静止。两层是独立的循环，但**不是并行的任务**。TUI 通常把最外层的 `async for` 包在一个后台 task 里跑（app.py:2528），但那只是宿主，拉取机制不变。

## 九、一句话总结

`[event async for event in harness.prompt("Hi")]` = "`harness.prompt("Hi")` 求值得到的对象**就是** `_run` 的生成器（repr 里写着 `AgentHarness._run`）；`async for` 进场后立刻执行第一次 `await gen.__anext__()`（这就是'第一次拉'，`_run` 从此开始跑），此后每轮循环体跑完回到循环头再拉下一次；事件从 `run_agent_loop` 的 yield 冒泡到 `_run`，`_run` 加工后再 yield 冒泡到推导式；生成器耗尽抛 `StopAsyncIteration`，推导式收工，整个 run 完整跑完"。
