# `AgentHarness._run()` × `run_agent_loop()` 运行机制详解（面向 Python 初学者）

> 系列第 14 篇。相关前篇见 [harness.py 详解](./harness-module-explained.md)、[loop.py 详解](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)。
> 本文聚焦两个方法如何**协作**：`src/tau_agent/harness.py:199` 的 `_run()` 与 `src/tau_agent/loop.py:37` 的 `run_agent_loop()`。日期：2026-10-23。
> 续篇：[消费者如何驱动运行：`async for`、`__anext__()` 与两级拉取链](./harness-run-async-iteration-explained.md)。
> 配套交互动画：[harness-run-animation.html](./harness-run-animation.html)（浏览器打开，可播放/逐步执行）。

## 一、总览：一台发动机，一个驾驶员

这两个方法是一对分工明确的搭档：

| | `run_agent_loop`（loop.py:37） | `AgentHarness._run`（harness.py:199） |
|---|---|---|
| 角色 | **纯执行引擎**（无状态） | **有状态运行包装器** |
| 负责 | while 回合循环、调 provider、翻译事件、执行工具、决定继续/停止 | 取消令牌生命周期、事件广播、用户消息事件延迟注入、transcript 修复、运行标志 |
| 状态 | 不持有任何状态（transcript 由调用方传入并"借"给它改） | 持有 `_messages`、两个队列、listeners、`_running` |

对应架构原则：`AgentHarness = 可复用大脑`，loop 是可独立测试的引擎，TUI 只是事件消费者之一。loop 保持"纯"，所以能用 fake provider / fake tool 做确定性测试；harness 管"脏活"（状态、队列、修复），两者通过**传引用 + 回调**解耦。

## 二、前置关键：一切从"惰性"开始

先看 `prompt()`（harness.py:183）：

```python
def prompt(self, content: str) -> AsyncIterator[AgentEvent]:   # 注意：不是 async def！
    ...
    message = UserMessage(content=content)
    self._messages.append(message)           # ← 这行同步立即执行
    return self._run(prompt_message=message) # ← 只是"创建"生成器，函数体一行没跑
```

**调用 `prompt()` 不会发起任何模型请求**。它同步做了三件事就返回：

1. `_ensure_not_running()` — 已在运行则抛 `RuntimeError`（提示改用 `steer()`/`follow_up()`）。
2. `_append_interrupted_tool_results()` — 修复上次中断留下的"有 tool_call 无 tool_result"的残缺 transcript。
3. 把用户消息 append 进 `_messages`（**注意：消息已进入 transcript，但它的"事件"被扣住了**，见第四节）。

只有当调用方开始 `async for event in harness.prompt(...)` 时，`_run` 的函数体才真正开始执行——异步生成器是**拉模型**（pull），没人拉就不动。

## 三、`_run` 逐段讲解（harness.py:199-230）

### 第 1 段：创建本次运行的"命脉"（200-202 行）

```python
signal = SimpleCancellationToken()
self._current_signal = signal
pending_prompt_event = prompt_message
```

- **每次 run 一个全新的取消令牌**，挂到 `self._current_signal`。之后外部调 `harness.cancel()`（134 行）就是设置这个令牌——只影响当前这次运行，不会污染下一次。
- `pending_prompt_event` 暂存用户消息，等一个特定时机补发事件（下面第 3 段）。

### 第 2 段：把状态"借"给纯循环（204-215 行）

```python
async for event in run_agent_loop(
    ...
    messages=self._messages,        # ← 传的是 list 引用！
    signal=signal,
    get_steering_messages=self._drain_steering_messages,   # ← 回调注入
    get_follow_up_messages=self._drain_follow_up_messages,
    get_queue_update=self.queue_update_event,
):
```

两个精妙设计：

1. **`messages` 传引用**。循环在执行中直接 `messages.append(...)`（loop.py:99、213），改的就是 harness 那个 list。无状态的 loop 就这样与有状态的 harness 保持 transcript 同步，不需要返回值传递。
2. **队列用回调"拉取"**。harness 的 steering/follow_up 队列是 `deque`，但 loop 不认识 harness——它只知道"在合适的时机调用 `get_steering_messages()` 拿消息"。控制反转：**循环决定时机，harness 决定内容**。

### 第 3 段：事件的两个出口 + 用户消息延迟注入（216-224 行）

```python
await self._notify(event)   # 出口①：广播给所有 subscribe() 的监听者（如 TUI）
yield event                 # 出口②：交给直接消费者（如 print 模式）
if pending_prompt_event is not None and event.type == "turn_start":
    start = MessageStartEvent(message_role="user")
    end = MessageEndEvent(message=pending_prompt_event)
    ...  # 补发用户消息的 start/end 事件
    pending_prompt_event = None
```

- **每个事件先 notify 再 yield**：listener 永远比直接消费者先看到事件。`_notify`（232 行）用 `list(self._listeners)` 快照遍历（监听者可在回调中安全退订），并兼容同步/异步监听者（`isawaitable`）。
- **延迟注入**：用户消息的**事件**不在 prompt() 时发出，而是等循环吐出**第一个 `turn_start`** 才补发。于是 UI 时间线是：

  ```text
  AgentStartEvent → TurnStartEvent(turn=1) → 【用户气泡出现】→ 助手开始流式输出
  ```

  用户气泡恰好在"智能体开始思考"的瞬间出现，而不是在生成器被创建的瞬间。若循环在第一个 turn_start 前就出错终止（如 `max_turns=0`），用户消息事件就永远不会发出——但消息本身已在 transcript 里。

### 第 4 段：`finally` 清理现场（225-230 行）

```python
finally:
    if signal.is_cancelled():
        self._append_interrupted_tool_results()   # 修复残缺 transcript
    if self._current_signal is signal:            # 防止误清新运行的令牌
        self._current_signal = None
    self._running = False
```

无论正常耗尽、break、异常还是生成器被 `aclose()`，这段都执行：

- **取消时修复 transcript**：若在工具执行中途被取消，循环可能来不及写入 `ToolResultMessage`，留下"assistant 有 tool_call 但历史里没有配对 result"的残缺历史——OpenAI 兼容 provider 会直接拒绝下次请求。修复方法：给每个孤儿 tool_call 补一条 `ok=False, content="Tool call interrupted by user"` 的合成结果（268-298 行）。这也是为什么 `prompt()`/`continue_()` 开头还要再修一次——双保险。
- **`is signal` 守卫**：防御性检查，确保旧运行的清理不会覆盖新运行的令牌。
- `_running = False`，harness 回到空闲。

## 四、`run_agent_loop` 逐段讲解（loop.py:37-166）

### 主干结构

```text
yield AgentStartEvent
while turn <= max_turns:            # 每个 turn = 一次完整的"模型调用→工具执行"周期
    检查取消 → yield TurnStartEvent(turn)
    消费 provider 流，逐事件翻译（见下表）
    ├─ 没有助手消息 → 处理取消/错误 → break
    ├─ 助手消息没有 tool_calls → drain steering → drain follow_up → 有则 turn+=1 继续，无则 break
    └─ 有 tool_calls → 顺序执行工具 → drain steering → turn += 1
else:                               # while 条件自然变假（非 break）才会进来
    yield ErrorEvent("达到 max_turns")
yield AgentEndEvent
```

### 事件翻译层（83-107 行）——tau_ai 与 tau_agent 的解耦点

循环不生产内容，只做**协议转换**，让上层永远看到 provider 无关的事件：

| Provider 事件 | → Agent 事件 | 附带动作 |
|---|---|---|
| `ProviderResponseStartEvent` | `MessageStartEvent` | — |
| `ProviderTextDeltaEvent` | `MessageDeltaEvent` | — |
| `ProviderThinkingDeltaEvent` | `ThinkingDeltaEvent` | — |
| `ProviderRetryEvent` | `RetryEvent` | — |
| `ProviderResponseEndEvent` | `MessageEndEvent` | **`messages.append(assistant_message)`** |
| `ProviderErrorEvent` | `ErrorEvent(recoverable=False)` | 标记 `saw_provider_error` |

### 两个分岔口

**分岔①：模型给出最终回答，没有工具调用**（120-142 行）——这是 steering 和 follow_up 语义差异所在：

```python
drain steering  → 有？turn += 1, continue   # 有新指令，模型必须再响应一轮
drain follow_up → 有？turn += 1, continue   # 本该停了，但用户排了队，续一程
都空 → break                                 # 真正结束
```

**分岔②：有工具调用**（144-159 行）——进入 `_execute_tool_calls`（190 行），**顺序**执行每个工具调用：

```text
对每个 tool_call:
    检查取消 → 取消则给剩余所有 tool_call 补合成结果 + ErrorEvent + return
    yield ToolExecutionStartEvent
    工具不存在  → "Unknown tool" 错误结果（让模型自己纠正）
    await tool.execute(arguments, signal) → 异常被捕获转为 ok=False 结果（工具是隔离边界）
    ToolResultMessage append 进 messages
    yield ToolExecutionEndEvent
之后 drain steering（注意：此处【不】drain follow_up！）
turn += 1
```

注意不对称性：**工具批次后只注入 steering**（模型必须看到工具结果+插话才能继续），**follow_up 只在"本该停止"时才注入**——两者语义不同。

### 一个容易忽略的 Python 细节：`while...else`（160-164 行）

`else` 只在**循环条件自然变假**时执行（不是 `break` 退出）。所以 `max_turns` 的报错只在回合数耗尽时出现。注意此时工具结果可能已经写入 transcript，但**模型本轮没机会看到它们**——这正是 `continue_()` 存在的原因：不带新消息地续跑。

## 五、完整实例：一次真实的运行

场景：用户问"读取 README.md 并总结"，工具执行期间又插话。**transcript 的演变**：

| 时刻 | `self._messages` 内容 |
|---|---|
| `prompt()` 调用后 | `[User("读取 README.md 并总结")]` |
| turn 1 流结束 | `[..., Assistant(tool_calls=[read_file])]` ← loop append |
| 工具执行后 | `[..., ToolResult("# Tau …", ok=True)]` ← loop append |
| drain steering 后 | `[..., User("顺便告诉我行数")]` ← 队列出队后 append |
| turn 2 流结束 | `[..., Assistant("Tau 是极简编码代理…（共120行）")]` |

**完整时序图**（`═>` 是事件流经的路径：loop → `_notify` 广播 → yield 给调用方）：

```text
UI/调用方            AgentHarness._run           run_agent_loop            Provider / Tools
    │                      │                          │                        │
    │ prompt("读取README…") │  同步: append User 消息,   │                        │
    │─────────────────────>│  返回生成器(未执行!)        │                        │
    │ async for event in …  │                          │                        │
    │─────────────────────>│ 函数体启动, 创建 signal     │                        │
    │                      │──run_agent_loop(消息引用+回调)─>                    │
    │<══ AgentStartEvent ══│<════ notify+yield ════════│                        │
    │<══ TurnStart(1) ═════│<═════════════════════════│                        │
    │<══ MsgStart(user)+MsgEnd(user) ══ (_run 延迟注入) │                        │
    │                      │                          │──stream_response(整个transcript)─>│
    │                      │                          │<─ ProviderStart/Delta… ─│
    │<══ MsgStart + Delta×N ══│<═ 翻译: Provider事件→Agent事件 │                  │
    │                      │                          │<─ ResponseEnd(完整消息) ──│
    │                      │      loop 直接 append Assistant(tool_calls) 进 messages    │
    │<══ MsgEnd(assistant) ══│<════════════════════════│                        │
    │                      │                          │── ToolExecutionStart ──>│
    │                      │                          │<─ AgentToolResult ──────│
    │                      │      append ToolResultMessage 进 messages          │
    │<══ ToolExecEnd ══════│<═════════════════════════│                        │
    │<══ TurnEnd(1) ═══════│<═════════════════════════│                        │
    │                      │   ← 用户此刻调了 harness.steer("顺便告诉我行数")       │
    │                      │   get_steering_messages() 回调被触发 → 出队 1 条      │
    │                      │           append UserMessage 进 messages           │
    │<══ MsgStart/End(user) + QueueUpdate ══│<═════│                        │
    │                      │                    turn = 2 → while 继续           │
    │                      │                          │──stream_response #2 ──>│
    │                      │   模型这次看到: 问题+工具调用+工具结果+插话                │
    │<══ MsgStart + Delta×N + MsgEnd(纯文本) ═════════│                        │
    │<══ TurnEnd(2) ═══════│<═════════════════════════│                        │
    │                      │   drain steering(空) → drain follow_up(空) → break │
    │<══ AgentEndEvent ════│<═════════════════════════│                        │
    │                      │ finally: _running=False   │                        │
```

对应的事件流（消费者视角）：

```text
AgentStartEvent
TurnStartEvent(turn=1)
MessageStartEvent(message_role="user")        ← _run 注入，不是 loop 产的
MessageEndEvent(message=UserMessage)          ← _run 注入
MessageStartEvent()                           ┐
MessageDeltaEvent(...) × N                    │ turn 1：流式
MessageEndEvent(AssistantMessage, tool_calls) ┘
ToolExecutionStartEvent(read_file)            ┐ turn 1：工具
ToolExecutionEndEvent(result)                 ┘
TurnEndEvent(turn=1)
MessageStartEvent(user) + MessageEndEvent     ← steering 注入
QueueUpdateEvent(steering=[], follow_up=[])
TurnStartEvent(turn=2)
MessageStart/Delta×N/MessageEnd               ┐ turn 2：最终回答
TurnEndEvent(turn=2)                          ┘
AgentEndEvent
```

## 六、三个边界场景举例

**① steering 与 queue_mode**：模型跑一个 30 秒的工具时，用户连发两条 `steer("A")`、`steer("B")` 进队列。工具批次结束后 drain 一次：`queue_mode="one_at_a_time"`（默认）只弹出 A，B 留在下个工具批次后再注入；`queue_mode="all"` 一次全部注入（`_drain_queue`，250 行）。

**② 中途取消**：用户在 turn 2 流式输出时调 `harness.cancel()` → signal 置位 → provider 流中止 → 循环走"无助手消息+已取消"分支（loop.py:110）发 `ErrorEvent(recoverable=True)` → `finally` 里 `_append_interrupted_tool_results()` 补齐孤儿 tool_call → 下次 `prompt()` 时 transcript 是合法的。

**③ `max_turns=1` 但模型要调工具**：turn 1 执行完工具后 `turn=2 > 1`，while 条件变假 → **`else` 分支** → `ErrorEvent("stopped after reaching max_turns=1")` → `AgentEndEvent`。工具结果已在 transcript 里，但模型没看到——用 `continue_()` 可以不添加新消息地续跑一轮。

## 七、配套动画

[harness-run-animation.html](./harness-run-animation.html) 是一个零依赖的可交互 HTML 动画，完整演示第五节的场景：5 条泳道（调用方 UI / `AgentHarness._run` / `run_agent_loop` / Provider / Tools）+ 实时 transcript 面板 + 消息队列面板 + 事件流面板，支持播放/逐步执行/调速。

动画里重点看三处：

- **第 2 步**：`prompt()` 的惰性——调用时循环体一行没跑。
- **第 7 步**：用户消息事件延迟注入——消息在 prompt() 就进了 transcript，事件却等到第一个 `turn_start` 才补发。
- **第 14-15 步**：steering 在工具批次结束后被 drain 注入，成为 turn 2 的一部分。

浏览器打开方式：

```bash
open dev-notes/architecture/harness-run-animation.html
```
