# `src/tau_agent/messages.py` 代码详解（面向 Python 初学者）

> 系列第 2 篇。第 1 篇见 [tools-module-explained.md](./tools-module-explained.md)。
> 本文讲解对话记录（transcript）消息模型，日期：2026-08-18。

## 整体作用

`messages.py:1` 的文档字符串是 *"Provider-neutral transcript message models"*——**transcript（对话记录）**的消息模型。它回答的问题是：**一段 AI 对话的历史，用什么数据结构表示？**

和 `tools.py` 一样是中立格式（不偏向任何厂商）。一段典型对话的记录长这样：

```
UserMessage        "帮我看看 main.py 有没有 bug"
    │
AssistantMessage   "我来看看这个文件"        ← content
    │              tool_calls: [ToolCall(id="c1", name="read_file", ...)]
    │                                          ↑ 就是 tools.py 里的 ToolCall
    │
ToolResultMessage  tool_call_id="c1"          ← 靠 id 配对回上面的调用
    │              content="文件内容……"
    │
AssistantMessage   "我发现了两个问题……"        ← 模型看到工具结果后继续回答
    │              tool_calls: []              ← 不再调用工具
```

对话历史就是 `list[AgentMessage]`——这三种消息按时间排成的列表，每一轮都完整发给 AI 模型作为上下文。

---

## 1. 文件头（`messages.py:1-10`）

```python
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field
from tau_agent.tools import ToolCall
```

和 `tools.py` 几乎一样的结构，唯一的新面孔是 `Literal`（马上讲）。注意第三行：它**导入并复用了** `ToolCall`——这两个文件是直接的上下游关系。

## 2. `UserMessage`（`messages.py:13-19`）—— 用户消息

```python
class UserMessage(BaseModel):
    model_config = ConfigDict(extra="forbid")

    role: Literal["user"] = "user"
    content: str
```

核心新概念是 **`Literal`（字面量类型）**：

- `role: Literal["user"]` 表示：`role` 这个字段的值**只能恰好是字符串 `"user"`**。传 `"User"`、`"assistant"` 或任何其他值，Pydantic 校验都会直接报错。
- 它配合后面的 `= "user"` 默认值使用：类型限定"只能是 user"，默认值让你构造时**不用写这个字段**——`UserMessage(content="你好")` 就够了，`role` 自动填 `"user"`。

**为什么要这么做？** 三个消息类都有 `role` 字段，取值分别是 `"user"` / `"assistant"` / `"tool"`。这个字段相当于消息的**"标签"（tag）**——拿到一条消息时，看 `role` 就知道它是哪种、有哪些字段可用。这种设计模式叫**判别联合（discriminated union）**：多种类型共用一个"判别字段"来区分彼此。其他语言里你可能在 TypeScript 的 union 类型、Rust 的 enum 中见过类似思想。

- `content: str`：必填、无默认值——用户消息必须有内容。

## 3. `AssistantMessage`（`messages.py:22-29`）—— 助手消息

```python
class AssistantMessage(BaseModel):
    model_config = ConfigDict(extra="forbid")

    role: Literal["assistant"] = "assistant"
    content: str = ""
    tool_calls: list[ToolCall] = Field(default_factory=list)
```

两个值得注意的默认值：

- `content: str = ""`：**允许为空**。什么时候助手会"只调用工具不说话"？很常见——模型决定直接执行动作，比如只发出一个 `read_file` 请求而不附带任何文字。如果没有工具调用，`content` 就是给用户看的正文回答。
- `tool_calls: list[ToolCall] = Field(default_factory=list)`：助手消息可以**同时挂多个工具调用请求**（比如一口气要读三个文件）。`list[ToolCall]` 表示元素是 `ToolCall` 对象的列表。`Field(default_factory=list)` 和 `tools.py` 里的 `default_factory=dict` 是同一个陷阱的规避：Python 的可变默认值（列表/字典）会被所有实例共享，`default_factory` 保证每个实例拿到独立的新空列表。

## 4. `ToolResultMessage`（`messages.py:32-44`）—— 工具结果消息

```python
class ToolResultMessage(BaseModel):
    model_config = ConfigDict(extra="forbid")

    role: Literal["tool"] = "tool"
    tool_call_id: str
    name: str
    content: str
    ok: bool = True
    data: dict[str, JSONValue] | None = None
    details: dict[str, JSONValue] | None = None
    error: str | None = None
```

这些字段和 `AgentToolResult`（`tools.py:47-58`）几乎一模一样。**为什么要有两个这么像的类？**

| | `AgentToolResult`（tools.py） | `ToolResultMessage`（messages.py） |
|---|---|---|
| 身份 | 执行器**返回值**（一次函数调用的结果） | 对话记录里的**一条消息** |
| 生命周期 | 短暂——产生后立刻被主循环消费 | 长久——永久留在会话历史里，每轮都发给模型 |
| `role` 字段 | 没有（它不是消息） | 有 `"tool"`（它是消息大家庭的一员） |

在主循环里有一个转换函数把前者变成后者（`loop.py:260-276`）：

```python
def _tool_result_message(result: AgentToolResult) -> ToolResultMessage:
    ...
    return ToolResultMessage(
        tool_call_id=result.tool_call_id,   # 靠 id 对回 AssistantMessage 里的 ToolCall
        name=result.name,
        content=content,
        ok=result.ok,
        ...
    )
```

顺带注意 `loop.py:263-264` 的小细节：如果工具失败了，错误信息会被拼进 `content`——保证模型**下一轮一定能看到**错误（有些厂商 API 会忽略 `error` 这种附加字段，只取正文）。

`role: Literal["tool"]` 中的 `"tool"` 是个"伪角色"：这条消息的"发言者"不是人也不是 AI，而是工具执行的结果。OpenAI/Anthropic 的 API 里都有对应概念（tool / tool_result 消息），这里是它们的中立版。

`ok: bool = True` 默认为成功——乐观默认，省得成功路径每次都要写。

## 5. `AgentMessage`（`messages.py:47`）—— 三合一别名

```python
type AgentMessage = UserMessage | AssistantMessage | ToolResultMessage
```

这是全文最短也最关键的一行（PEP 695 语法，`types.py` 里也用过）。它定义了一个类型别名：**"一条 `AgentMessage`，就是这三种消息中的任意一种。"**

之后全项目都用 `AgentMessage` 指代对话历史元素，比如主循环的参数（`loop.py:42`）：

```python
messages: list[AgentMessage],
```

意思是"传给我一个列表，里面每个元素是三种消息之一"。Python 会用 `isinstance(msg, UserMessage)` 或 `match msg.role:` 这样的写法来区分具体是哪种——这正是"判别联合"的用法，读 `loop.py` 时会大量见到。

## 与 `tools.py` 的衔接总结

```
tools.py                          messages.py
─────────                         ────────────
ToolCall ────────────────────────→ AssistantMessage.tool_calls
（助手消息携带若干工具调用请求）

AgentToolResult ──主循环转换──→ ToolResultMessage
（执行器返回值）    loop.py:260   （写入对话历史）
```

## 值得记住的 Python 知识点小结

- **`Literal["user"]`** = 只允许特定字面量值的类型，常用来给数据打"标签"。
- **判别联合（discriminated union）** = 多个类共享一个判别字段（这里是 `role`），用一个 `X | Y | Z` 联合类型统一指代。
- **`type 别名 = A | B | C`**（PEP 695，Python 3.12+）给联合类型起名字，随处复用。
- **`Field(default_factory=list)`** 和 `tools.py` 里 `default_factory=dict` 同理——规避可变默认值共享陷阱。
- **字段默认值是策略**：`content=""`、`ok=True`、`tool_calls=[]` 都在表达"最常见的情形不需要显式写"。
