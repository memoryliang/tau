# `src/tau_agent/events.py` 代码详解（面向 Python 初学者）

> 系列第 3 篇。前几篇见 [tools-module-explained.md](./tools-module-explained.md)、[messages-module-explained.md](./messages-module-explained.md)。
> 本文讲解 Agent 层的事件流类型，日期：2026-08-18。

## 整体作用：事件 vs 消息，一字之差

`events.py:1` 的文档字符串是 *"Events emitted by Tau's portable agent layer"*——Agent 层**发出的事件**。

先分清上一篇的主角和这一篇的主角，这是理解整个架构的关键：

| | **消息**（messages.py） | **事件**（events.py） |
|---|---|---|
| 是什么 | 对话记录里的**一句话** | 运行过程的**一条直播信号** |
| 给谁看 | **AI 模型**（作为上下文，每轮都重发） | **用户界面 / 程序**（实时展示，不发回模型） |
| 生命周期 | 永久保存在会话历史里 | 即发即弃，用完就没 |
| 例子 | "帮我看看 main.py"（用户消息） | "正文新增了两个字：'来看'"（文本增量） |

一个类比：**消息是会议纪要，事件是会议直播**。纪要（消息）决定模型"知道什么"；直播（事件）让终端 UI 能实时打出文字、显示"正在调用工具……"这些动态效果。

## 1. 统一的代码模式

文件里 14 个事件类**长得几乎一样**，模式如下：

```python
class TurnStartEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    type: Literal["turn_start"] = "turn_start"   # ← 每个 class 的差异就在这里
    turn: int                                      # ← 以及各自的负载字段
```

和 `messages.py` 里的判别联合完全同构，只是这次判别字段从 `role` 换成了 `type`。看到 `type: Literal["xxx"]` 就知道这是事件家族的"标签"。所以不逐个抄代码，按**功能分组**讲每个事件的用途。

## 2. 会话与轮次事件

- **`AgentStartEvent` / `AgentEndEvent`**（`events.py:14-23`）：整次 Agent 运行的开始和结束，没有负载字段——纯粹的时间戳记号（"开播"/"下播"）。
- **`TurnStartEvent` / `TurnEndEvent`**（`events.py:26-37`）：一轮的开始和结束，带 `turn: int`（轮次编号，从 0 数起）。**一轮（turn）= 向模型请求一次回复 + 执行它要求的全部工具**。工具结果发回模型后就进入下一轮。

## 3. `QueueUpdateEvent`（`events.py:51-56`）—— 排队消息通知

```python
class QueueUpdateEvent(BaseModel):
    model_config = ConfigDict(extra="forbid")

    type: Literal["queue_update"] = "queue_update"
    steering: tuple[str, ...] = ()
    follow_up: tuple[str, ...] = ()
```

用户在 Agent 运行中又打了新消息时，这些消息不会打断当前执行，而是排队：`steering`（转向）= 下一轮就注入、用于改变方向的消息；`follow_up`（追加）= 当前任务完全结束后再处理的后续任务。这个事件就是告诉 UI"队列现在是这个状态"。

**一个值得注意的 Python 细节**：这里的默认值直接写 `= ()`（空元组），而不用 `default_factory`——为什么这次不怕共享陷阱？因为**元组是不可变的（immutable）**。共享一个永远改不了的东西没有危害；`list`/`dict` 出问题是因为它们可变，一个实例改了会殃及所有实例。选 `tuple` 而不是 `list` 正是为了这份安全感。

## 4. `RetryEvent`（`events.py:40-48`）—— 重试通知

```python
    attempt: int          # 第几次尝试
    max_attempts: int     # 最多试几次
    delay_seconds: float  # 这次等多久再重试（退避时间）
    message: str          # 为什么失败（如网络超时）
```

调用 AI 厂商 API 失败（限流、网络抖动）时按指数退避重试，UI 可以显示"第 2/5 次尝试，5 秒后重试……"。`float` 说明延迟可以是小数秒。

## 5. 流式消息事件（核心一组）

四个事件构成 **"开始 → 增量…… → 结束"** 的三段式：

| 事件 | 字段 | 含义 |
|---|---|---|
| `MessageStartEvent`（:59） | `message_role` | 一条消息开始生成（默认 `"assistant"`） |
| `MessageDeltaEvent`（:66） | `delta: str` | **正文**新到的一小块文字 |
| `ThinkingDeltaEvent`（:73） | `delta: str` | **思考过程**新到的一小块（推理模型的"草稿"） |
| `MessageEndEvent`（:80） | `message: AgentMessage` | 消息完成，附上**完整成品** |

**为什么要"增量"？** 终端里 AI 回答逐字打出，不是因为网络慢，而是模型确实一个词一个词地生成。厂商 API 以流（streaming）的方式一小块一小块返回，每块到达就发一个 `MessageDeltaEvent`，UI 收到就立刻追加显示——这就是打字机效果的来源。`delta` 就是"这次新增的那一小段"。

**为什么要区分正文增量和思考增量？** 推理模型会先输出一段"思考"（草稿、方案比较）再输出正式回答。两者都是流式文字，但 UI 渲染方式不同——思考通常折叠、灰色显示。分成两个事件让 UI 区别对待。

**为什么 `MessageEndEvent` 要带完整消息？** 增量是零碎的，消费方不应该自己拼接几十个 delta。结束时直接附上拼装好的完整 `AgentMessage`（上一篇的类型），下游要么用增量做实时渲染、要么只等结束拿成品。

从 `loop.py` 可验证这个三段式：`loop.py:84` 在模型响应开始时 `yield MessageStartEvent()`，`loop.py:87-88` 把厂商层的思考增量转成 `ThinkingDeltaEvent`。

## 6. 工具执行事件（又一个三段式）

| 事件 | 字段 | 含义 |
|---|---|---|
| `ToolExecutionStartEvent`（:87） | `tool_call: ToolCall` | 开始执行某工具调用（**内嵌完整的 `ToolCall`**） |
| `ToolExecutionUpdateEvent`（:94） | `tool_call_id`, `message`, `data` | 执行中的进度汇报（长任务的"已完成 60%"之类） |
| `ToolExecutionEndEvent`（:103） | `result: AgentToolResult` | 执行结束（**内嵌完整的 `AgentToolResult`**） |

和消息流一样是 start → (update) → end 三段式。UI 据此显示"正在执行 read_file……"→"执行完毕"。注意两个嵌套：事件里**直接复用**了 `tools.py` 的类型，三个文件完全咬合。

## 7. `ErrorEvent`（`events.py:110-116`）

```python
    message: str
    recoverable: bool = False
```

出错通知。`recoverable` 标记错误是"能继续的"（如某次重试前的失败）还是"致命的"（如配置错误），UI 据此决定是提示一下还是整个停下来。

## 8. `AgentEvent`（`events.py:119-134`）—— 十四合一

```python
type AgentEvent = (
    AgentStartEvent
    | AgentEndEvent
    | TurnStartEvent
    | ...
    | ErrorEvent
)
```

和 `AgentMessage` 一样的联合类型别名，只是成员多到一行放不下——**用一对圆括号括起来就可以换行**（纯语法格式）。从此全项目用 `AgentEvent` 指代"任意一种事件"，主循环就是一个**异步生成器**，不断 `yield` 出 `AgentEvent`。

## 一次运行的完整事件时间线

```
AgentStartEvent                          ┐
│  TurnStartEvent (turn=0)               │
│  │  MessageStartEvent (assistant)      │
│  │  │  ThinkingDeltaEvent × N          │  第一轮：
│  │  │  MessageDeltaEvent × N           │  模型流式输出
│  │  MessageEndEvent (AssistantMessage) │
│  │  ToolExecutionStartEvent (ToolCall) │  执行工具
│  │  ToolExecutionUpdateEvent × N       │
│  │  ToolExecutionEndEvent (Result)     │
│  TurnEndEvent (turn=0)                 │
│  TurnStartEvent (turn=1)               │  第二轮：
│  │  MessageDeltaEvent × N              │  模型看到结果后作答
│  │  MessageEndEvent                    │
│  TurnEndEvent (turn=1)                 │
AgentEndEvent                            ┘
```

## 值得记住的 Python 知识点小结

- **消息 vs 事件**：历史记录（给模型）vs 实时信号（给 UI）——本项目的核心架构分界线。
- **元组默认值安全**（`= ()` 直接写，不用 `default_factory`）：不可变对象共享无危害；可变对象（list/dict）必须用工厂。
- **"start → delta → end"三段式**：流式数据的标准消费模式，结束时带完整成品。
- **多行联合类型**用圆括号包裹即可换行。
- **事件内嵌领域对象**（`ToolCall`、`AgentToolResult`、`AgentMessage`）：Pydantic 模型的字段可以是另一个模型，自动递归校验。
