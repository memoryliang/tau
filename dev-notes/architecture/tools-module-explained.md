# `src/tau_agent/tools.py` 代码详解（面向 Python 初学者）

> 本文详细讲解 Tau 项目工具系统核心文件 `src/tau_agent/tools.py`，面向不熟悉 Python 的开发者。
> 日期：2026-08-18

## 整体作用

AI Agent（比如 Claude、GPT）在对话中可以请求调用"工具"（tool）——例如读文件、执行命令、搜索网页。不同 AI 厂商（OpenAI、Anthropic、Gemini……）对工具的表示格式各不相同，这个文件定义了一套**中间格式**，让 Tau 的其余代码只面对这一套格式，由各适配器去负责和厂商格式互转。

文件里一共 5 个类，分工是：

```
ToolCall（模型发出的调用请求）
    │
    ▼
AgentTool（一个可被调用的工具，内含执行器）
    │  调用 executor
    ▼
AgentToolResult（工具执行后的结构化结果）

ToolCancellationToken / ToolExecutor（两个"接口"，起辅助作用）
```

---

## 1. 文件开头的部分（`tools.py:1-11`）

```python
"""Provider-neutral tool definitions and tool execution results."""

from __future__ import annotations
```

- 三引号 `"""..."""` 紧跟在文件开头，叫**模块级 docstring**（文档字符串），是 Python 惯例的文件说明注释。
- `from __future__ import annotations`：让整个文件的**类型注解变成"延迟求值"**。Python 默认会在定义时立即执行类型标注，这行声明让所有标注先当作字符串处理。好处之一是可以直接写 `AgentToolResult` 这种"还没定义完就引用自己/后面类"的类型（`ToolExecutor` 的返回类型就引用了后面才定义的类）。→ **详解见文末附录。**

```python
from collections.abc import Awaitable, Mapping
from dataclasses import dataclass
from typing import Protocol
from pydantic import BaseModel, ConfigDict, Field
from tau_agent.types import JSONValue
```

这是 Python 的 `import`，从标准库和第三方库 `pydantic`（一个数据校验库，后面细讲）引入需要的东西。`JSONValue` 来自本项目 `types.py:6-7`：

```python
type JSONPrimitive = str | int | float | bool | None
type JSONValue = JSONPrimitive | list[JSONValue] | dict[str, JSONValue]
```

这是一个**递归类型别名**，意思是：一个 JSON 值要么是基本类型（字符串/数字/布尔/空），要么是元素全是 JSON 值的列表，要么是值全是 JSON 的字典——正好对应 JSON 数据结构。`|` 表示"或"（联合类型）。`type X = ...` 是 Python 3.12 引入的写法（PEP 695）。

---

## 2. `ToolCancellationToken`（`tools.py:14-19`）—— 取消令牌"接口"

```python
class ToolCancellationToken(Protocol):
    def is_cancelled(self) -> bool:
        ...
```

- `Protocol` 来自 `typing`，是 Python 的**结构化类型**（类似其他语言的 `interface`）。特别之处：一个类**不需要显式声明"我实现了这个接口"**，只要它有一个 `is_cancelled()` 方法返回 `bool`，类型检查器就认为它兼容 `ToolCancellationToken`。这叫"鸭子类型"的静态化。
- 用途：工具执行可能耗时（比如跑一个长命令），外部需要一种方式告诉它"该停下来了"。任何对象只要有 `is_cancelled()` 方法就能当取消信号传进来，这个文件不关心具体实现。
- 方法体只有 `...`（三个点，Python 的占位语句，等价于 `pass`），因为 Protocol 只描述形状，不含实现。

## 3. `ToolExecutor`（`tools.py:22-31`）—— 执行器"接口"

```python
class ToolExecutor(Protocol):
    def __call__(
        self,
        arguments: Mapping[str, JSONValue],
        signal: ToolCancellationToken | None = None,
    ) -> Awaitable[AgentToolResult]:
        ...
```

关键点是 `__call__` 这个特殊方法名："像函数一样被调用"这句话值得拆开讲透。

### 背景：Python 里函数也是对象，调用的本质是 `__call__`

```python
def hello(name):
    return f"hi, {name}"

print(hello)          # <function hello at 0x...>  ← hello 是一个"函数对象"
print(hello("tom"))   # hi, tom                    ← 对它加 () 就能调用
```

Python 里 `x()` 这个调用语法，底层机制是：找到 `x` 身上的 `__call__` 方法，执行 `x.__call__(...)`。普通函数天生自带 `__call__`，所以能被调用。

反过来，普通类的实例默认**不可调用**：

```python
class Dog:
    def bark(self):
        return "汪"

d = Dog()
d()          # TypeError: 'Dog' object is not callable
```

### 定义了 `__call__` 的类：实例就能像函数一样被调用

```python
class Greeter:
    def __init__(self, greeting):
        self.greeting = greeting        # 状态存在实例里

    def __call__(self, name):           # 实例被 () 调用时触发
        return f"{self.greeting}, {name}!"

g = Greeter("你好")     # 创建实例（走 __init__）
g("小明")               # 像函数一样调用实例！→ '你好, 小明!'
g("小红")               # → '你好, 小红!'（实例还记着 greeting）
```

`g("小明")` 完全是 `g.__call__("小明")` 的语法糖。价值在于：**实例能在多次调用之间记住自己的状态**（`self.greeting`），这是普通函数做不到的（除非借助全局变量或闭包）。再比如一个计数器：

```python
class Counter:
    def __init__(self):
        self.count = 0

    def __call__(self):
        self.count += 1
        return self.count

c = Counter()
c(), c(), c()    # (1, 2, 3) —— 实例记得自己被调用过几次
```

顺带建立知识框架：`__call__` 属于 Python 的**双下划线特殊方法**家族——`len(x)` 触发 `__len__`、`for` 循环触发 `__iter__`、`with` 语句触发 `__enter__`……它们的共同点是**把某种内置语法挂到你的类上**，`__call__` 挂的是"加括号调用"这个语法。

### 对 `ToolExecutor` 意味着什么：三种写法都合格

`ToolExecutor` 是 `Protocol`（结构化接口），只检查一件事：**能不能用这些参数被调用、返回 `Awaitable[AgentToolResult]`**——至于你是函数还是可调用实例，它不管。三种写法都合格：

```python
# 写法 1：普通异步函数
async def execute(arguments, signal=None):
    ...

# 写法 2：工厂函数返回"闭包"——内层函数能读到外层变量（Tau 的实际做法）
def create_read_tool(cwd):
    async def execute(arguments, signal=None):
        path = cwd / arguments["path"]      # cwd 从外层"带进来了"
        ...
    return AgentTool(name="read", ..., executor=execute)

# 写法 3：带状态的类实例——__call__ 让实例可调用
class ReadTool:
    def __init__(self, cwd):
        self.cwd = cwd

    async def __call__(self, arguments, signal=None):
        path = self.cwd / arguments["path"]
        ...

tool = AgentTool(name="read", ..., executor=ReadTool(cwd))
```

Tau 目前用的是写法 2：每个 `create_xxx_tool` 工厂函数内部定义 `async def execute`，靠**闭包**（内层函数"记住"外层变量）携带 `cwd` 等配置，见 `src/tau_coding/tools.py:251`（read 工具）；仓库里也有写法 3 的实例（`src/tau_coding/provider_runtime.py:139` 的凭据加载类）。所以开头那句"既可以是普通函数，也可以是带状态的类实例"，说的就是 Protocol 把三种写法一网打尽。

参数和返回值：

- `arguments: Mapping[str, JSONValue]`：工具的参数。`Mapping` 是"只读字典"的抽象类型（比 `dict` 更宽松，接受任何类似字典的东西，比如只读视图）。
- `signal: ToolCancellationToken | None = None`：可选参数，默认 `None`（Python 的空值）。`X | None` 相当于其他语言的 `Optional<X>`。
- 返回 `Awaitable[AgentToolResult]`：`Awaitable` 表示"可以被 `await` 等待的对象"。**异步编程**（async）用于不阻塞线程的并发：耗时操作执行期间，程序可以去干别的事。返回 `Awaitable` 而不是直接返回结果，说明执行器是异步的，调用方要写 `await executor(...)`。

## 4. `ToolCall`（`tools.py:34-44`）—— 模型发出的调用请求

```python
class ToolCall(BaseModel):
    model_config = ConfigDict(extra="forbid")

    id: str
    name: str
    arguments: dict[str, JSONValue] = Field(default_factory=dict)
    thought_signature: str | None = None
```

这个类继承自 `pydantic.BaseModel`。**Pydantic** 是 Python 最流行的数据校验库：继承 `BaseModel` 的类在创建对象时会**自动校验数据类型**——比如你传 `id=123`（数字）给它，会直接报错，而不是留到运行深处才炸。这和 dataclass（下面讲）的主要区别就在这里。

- `model_config = ConfigDict(extra="forbid")`：配置为"禁止多余字段"。如果构造时传了类里没声明的字段，直接报错。这是防御性编程，防止数据里混入意料之外的内容。
- 各字段含义：
  - `id: str` —— 本次工具调用的唯一编号，用于把"请求"和"结果"配对（AI 多轮对话里，结果要靠 id 对回哪次调用）。
  - `name: str` —— 要调用的工具名，如 `"read_file"`。
  - `arguments` —— 参数字典。`Field(default_factory=dict)` 表示默认值是**一个新建的空字典**。为什么不直接写 `= {}`？因为 Python 的默认值只会在函数/类定义时创建一次，所有实例会**共享同一个可变对象**（这是 Python 经典陷阱）；`default_factory=dict` 保证每个实例拿到独立的空字典。
  - `thought_signature` —— 注释说明了用途：Gemini 等厂商要求把一个不透明的"思考签名"原样带回下一轮对话；不使用它的厂商直接忽略。`str | None = None` 表示默认为空。这正是"中间格式"设计的体现——取各家超集。

## 5. `AgentToolResult`（`tools.py:47-58`）—— 工具执行结果

```python
class AgentToolResult(BaseModel):
    model_config = ConfigDict(extra="forbid")

    tool_call_id: str
    name: str
    ok: bool
    content: str
    data: dict[str, JSONValue] | None = None
    details: dict[str, JSONValue] | None = None
    error: str | None = None
```

同样是 Pydantic 模型，字段含义：

| 字段 | 含义 |
|---|---|
| `tool_call_id` | 对应哪次 `ToolCall` 的 `id`，用于配对 |
| `name` | 工具名（回显） |
| `ok` | 成功还是失败 |
| `content` | 返回给 AI 模型看的文本内容（主输出） |
| `data` | 可选的结构化数据（程序内部消费，一般不给模型看） |
| `details` | 可选的附加细节（如调试信息） |
| `error` | 失败时的错误信息，成功时为 `None` |

把 `content`（给模型）和 `data`/`details`（给程序）分开，是为了同时服务两个"读者"。

## 6. `AgentTool`（`tools.py:61-78`）—— 工具本体

```python
@dataclass(frozen=True, slots=True)
class AgentTool:
    name: str
    description: str
    input_schema: Mapping[str, JSONValue]
    executor: ToolExecutor
    prompt_snippet: str | None = None
    prompt_guidelines: tuple[str, ...] = ()
```

`@dataclass(...)` 是**装饰器**（以 `@` 开头，作用于紧随其后的类，自动为类生成 `__init__` 构造方法等样板代码）。有了它，`AgentTool(name="x", description="y", ...)` 这种构造调用就能工作，不用手写 `def __init__(self, name, ...): self.name = name ...`。

- `name`/`description`：工具名和给 AI 看的工具描述。
- `input_schema`：JSON Schema 格式的参数说明，告诉 AI 这个工具接受什么参数（AI 厂商 API 需要这个来生成正确的调用）。
- `executor`：真正干活的执行器（满足上面 `ToolExecutor` 协议的可调用对象）。**注意它不会被 Pydantic 校验**——`AgentTool` 用 dataclass 是刻意的：executor 是函数/对象而不是纯数据，不适合走数据校验。
- `prompt_snippet`：可选的、要注入系统提示词的片段。
- `prompt_guidelines: tuple[str, ...] = ()`：`tuple[str, ...]` 表示"任意长度的字符串元组"（`...` 代表不定长），默认空元组 `()`。元组（tuple）是 Python 的不可变序列。`frozen=True` 让实例**创建后不可修改**（赋值会报错），防止工具被意外篡改；`slots=True` 是内存/性能优化（每个实例不再携带动态属性字典）。

最后是方法：

```python
    async def execute(
        self,
        arguments: Mapping[str, JSONValue],
        signal: ToolCancellationToken | None = None,
    ) -> AgentToolResult:
        """Execute the tool with provider-neutral JSON-like arguments."""
        return await self.executor(arguments, signal=signal)
```

- `async def` 定义**异步函数**（协程）。调用它不会立即执行，而是返回一个协程对象，需要用 `await` 驱动。
- `self`：类实例方法的第一个参数，指向实例自身（Python 显式写出来）。
- 函数体只有一行：`await self.executor(...)` —— 把参数和取消信号转发给内部的执行器并等待其异步完成。这是一个**薄封装**：外部代码只需 `await tool.execute(args)`，不必直接碰 executor，同时提供了统一的挂载点（以后想加日志、计时、权限检查，改这一处即可）。

---

## 一次完整调用的流程

1. AI 模型返回"我想调用工具 X，参数是 Y"→ 适配层解析成 `ToolCall`（Pydantic 校验）。
2. Agent 主循环按 `ToolCall.name` 找到对应的 `AgentTool`（它带有 `input_schema` 描述、`executor` 执行器）。
3. 调用 `await tool.execute(call.arguments, signal=...)`，内部转发给 executor。
4. executor 返回 `AgentToolResult`（成功时 `ok=True, content=...`；失败时 `ok=False, error=...`）。
5. 结果按 `tool_call_id` 对应回那次请求，转换成对应厂商的格式发回给模型，进入下一轮对话。

## 值得记住的 Python 知识点小结

- **`Protocol`** = 不用显式继承的接口（鸭子类型的静态版）。
- **`BaseModel`（pydantic）** = 带运行时数据校验的数据类，适合"边界数据"（来自模型/API 的数据）。
- **`dataclass`** = 编译期生成样板代码的纯数据容器，适合内部结构。
- **`async/await`** = 异步并发写法，耗时操作不阻塞。
- **`X | None`** = 可空类型；**`Mapping`** = 只读字典抽象。
- **`default_factory=dict`** 规避可变默认值共享陷阱。
- **`from __future__ import annotations`** = 注解延迟成字符串，支持前向引用（详见文末附录）。
- **`__call__`** = 双下划线特殊方法：让实例能像函数一样被调用，实例还能借 `self` 记住状态。

整体看，这个文件是典型的"端口-适配器"风格：核心层只认 `AgentTool`/`ToolCall`/`AgentToolResult` 这套中立类型，各家 AI 厂商的差异被挡在适配层外面。

---

## 附录：详解 `from __future__ import annotations`

文件第 3 行的 `from __future__ import annotations` 是全文最"魔法"的一行，值得单独讲透。

### 先弄清楚：什么是"类型注解"（annotation）

Python 是动态类型语言：变量本身没有固定类型，`x = 1` 之后接着写 `x = "hello"` 也完全合法。**类型注解**是给变量、函数参数、返回值标注"期望是什么类型"的提示，解释器默认不强制检查，主要给人、IDE 和检查工具看：

```python
age: int = 18                    # 变量注解

def greet(name: str) -> str:     # 参数注解 name: str；返回值注解 -> str
    return f"Hello, {name}"
```

注解的好处：IDE 能自动补全、跳转定义；mypy/pyright 等工具能在运行前查出类型错误；代码本身就是文档。Tau 项目从头到尾都在用注解。

### 默认行为：注解会在定义时"立即执行"

关键点（很多初学者不知道）：Python 默认会把注解**当作真正的表达式求值**，在类/函数被定义的那一刻就执行，结果存进对象的 `__annotations__` 属性里。

所以下面这段代码会在 `class Task` 被执行（也就是文件被 import）的那一刻崩溃——**哪怕你从来没有调用过 `run`**：

```python
class Task:
    def run(self) -> AgentToolResult: ...   # AgentToolResult 还没定义
# NameError: name 'AgentToolResult' is not defined
```

因为 Python 要当场把 `AgentToolResult` 当表达式求值，而这个名字还不存在。

这正是 `tools.py` 面临的问题：`ToolExecutor`（第 22 行）的返回类型写了 `Awaitable[AgentToolResult]`，而 `AgentToolResult` 到第 47 行才定义。按默认行为，这个文件连 import 都过不了。

### 这行 import 做了什么：把所有注解变成字符串，延迟求值

在文件开头（docstring 之后、其他 import 之前）加上：

```python
from __future__ import annotations
```

整个文件的**所有**类型注解就不再立即求值，而是原封不动地存成**字符串**，等真正需要时（类型检查器、IDE、某些框架）再解析。这就是"延迟求值"（PEP 563，Postponed Evaluation of Annotations）。

对比效果：

```python
# 没加 future import
def run() -> AgentToolResult: ...
# → 定义时就 NameError，文件 import 失败

# 加了 future import
def run() -> AgentToolResult: ...
# → 正常！注解被存为字符串
print(run.__annotations__)   # {'return': 'AgentToolResult'}   ← 注意是字符串，不是类
```

`from __future__ import X` 叫**未来语句**（future statement）：提前启用某个未来版本才会成为默认的语法行为。这里的 `annotations` 指的就是上面说的"注解延迟求值"。

于是 `tools.py` 的难题迎刃而解：

```python
class ToolExecutor(Protocol):
    def __call__(...) -> Awaitable[AgentToolResult]:   # 只是字符串，不求值
        ...
```

`AgentToolResult` 此刻只是字符串 `"AgentToolResult"`，自然不报错。类型检查器（mypy/pyright）做全文分析时能正确对上它，IDE 的提示也照常工作。

### 不加它还有别的写法吗？

有——把注解手工写成字符串（叫"前向引用"，forward reference）：

```python
def run(self) -> "AgentToolResult": ...   # 手动加引号
```

效果等同，但每个位置都要记得写引号，容易漏。future import 一次声明、全文件生效，更省事。所以现代 Python 项目的普遍做法是**每个文件顶部都加这一行**，几乎零成本地消灭一整类 import 顺序问题（包括 A import B、B 又 import A 的循环引用导致的注解报错）。Tau 项目就是这么做的。

### 使用规则速查

- **位置**：必须是模块 docstring 之后的第一条语句，其他任何 import/代码都不能在它前面，否则 `SyntaxError`。
- **范围**：只作用于当前文件（写在哪个 `.py` 里就只管哪个文件），不影响其他文件。
- **对象**：变量注解、函数参数注解、返回值注解，一视同仁全部变字符串。
- **运行时想要真类型**：用 `typing.get_type_hints(某个类或函数)` 把字符串解析回真正的类型对象。

### 注意事项（什么时候会踩坑）

注解变成字符串后，凡是**在运行时**真正读取注解的工具，都要能解析这些字符串：

- **Pydantic 正是这样的工具**（本文的 `ToolCall`/`AgentToolResult` 就靠它校验数据）。Pydantic 在类创建时会解析注解字符串，要求字符串里引用的名字在**本模块的命名空间里找得到**（也就是本文件 import 过）。本文引用的都是 `str`/`dict`/`JSONValue` 这些本文件可见的名字，所以没问题。但如果注解里写了某个**没在本文件 import 的类型**，Pydantic 解析时就会报错——future import 不会替你 import，它只是推迟了报错的时机。
- 同理，注解里引用函数局部变量之类运行时解析不到的名字也会失败（较少见）。

顺带补一句历史：这个特性 2017 年提出（PEP 563），原计划从 Python 3.10 起成为默认行为，后因兼容性问题一再推迟；Python 3.14 最终改用另一套方案（PEP 649 惰性求值）让注解天然"变懒"。Tau 要求 Python ≥ 3.12，所以在 3.12/3.13 上这行 import 仍是必需的，即使将来跑在 3.14+ 上保留它也无害。PEP 649 的具体机制见下一小节。

### 延伸：Python 3.14 的新方案（PEP 649）具体是什么？

PEP 563（本文的 future import）和 PEP 649（3.14 起的默认行为）都想解决"注解别在定义时就求值"，但手段完全不同：

| | PEP 563（future import） | PEP 649（Python 3.14 默认） |
|---|---|---|
| 定义时做的事 | 把注解存成**字符串** | 把注解表达式打包进一个隐藏函数 `__annotate__`，**暂不执行** |
| 什么时候求值 | 永远不自动求值 | 第一次访问 `__annotations__` 时才执行，结果缓存起来 |
| 拿到的注解 | 字符串，要靠 `get_type_hints()` 解析 | **真正的类型对象** |
| 从不访问注解时 | 无额外开销（只是字符串） | 注解表达式**永远不会执行**（省掉求值成本） |
| 引用还没定义的名字 | 定义、访问都不报错（永远是字符串） | 定义时不报错；**访问时**名字若还没定义，则 `NameError` |

3.14 上的效果示例（注意和 PEP 563 的区别：不用加 import，也不用写引号，最后拿到的还是真对象）：

```python
# Python 3.14：不需要 future import，也不需要手写引号
class TaskRunner:
    def run(self) -> AgentToolResult: ...     # AgentToolResult 还没定义 → 定义时不报错

class AgentToolResult:                         # 后面才定义
    ok: bool
    content: str

# 整个模块加载完之后再访问注解：
print(TaskRunner.run.__annotations__)
# {'return': <class 'AgentToolResult'>}   ← 是真正的类对象，不是字符串
```

注意**时机**：如果在这两个类定义之间就去访问 `TaskRunner.run.__annotations__`，此时 `AgentToolResult` 还不存在，会 `NameError`——PEP 649 只是"推迟求值"，不是"凭空补全"。为了应对各种访问时机，3.14 还配套了 PEP 749：标准库新增 `annotationlib` 模块，Pydantic 这类运行时读注解的工具可以按三种格式取注解——真对象（VALUE）、解析不了的名字给占位 ForwardRef（FORWARDREF）、退化为字符串（STRING）——从而在"名字还没定义"的场合也能优雅降级而不是崩溃。

用两句话总结两者关系：

- PEP 649 是"更好的前向引用"：既不提早求值，又能拿到真对象，还免去了字符串解析那一跳。
- `from __future__ import annotations` 在 3.14 上**依然支持、行为不变**（注解仍存为字符串），没有被移除。Tau 这类要兼容 3.12/3.13 的项目继续写它，同一份代码在 3.12～3.14+ 上表现一致。

### 小结

- 注解默认在**定义时立即求值** → 引用后面才定义的类型会让文件 import 失败。
- `from __future__ import annotations` 把全文件注解变成字符串、**延迟到需要时再解析** → 前向引用、循环引用都不再是问题。
- 用法：docstring 之后的第一条语句，全文件生效。
- 代价：运行时读取注解的工具（如 Pydantic）要求字符串里的名字在本文件 import 过。
- **Python 3.14（PEP 649）**：注解默认惰性求值、保留真类型对象；future import 在 3.14 仍受支持，为兼容旧版本继续使用。
