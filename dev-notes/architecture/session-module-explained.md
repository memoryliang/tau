# `src/tau_agent/session/` 代码详解（面向 Python 初学者）

> 系列第 8 篇。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)、[anthropic](./anthropic-module-explained.md)、[harness](./harness-module-explained.md)。
> 本文讲解会话持久化子系统(6 个文件、共 417 行),日期:2026-10-15。

## 整体作用

这个目录回答一个实际问题:**Agent 的会话怎么存进磁盘、怎么从磁盘恢复、怎么支持分支和压缩?**

它实现的是一种**日志结构(event-sourcing 风格)**的会话树,核心思想一句话:

```text
磁盘上只追加"条目日志",永不改写;
内存里的当前状态 = 把日志从头回放一遍算出来的。
```

上一阶段讲的"消息压缩"(Phase 22,`_apply_compaction`)只是这个系统的一个功能切片;完整职责还包括:每条对话消息、每次模型切换、每次分支、每次压缩,都是**一条追加的日志**,连"当前活跃到哪个分支"这件事本身也是一条日志。

六个文件的分工:

| 文件 | 行数 | 一句话职责 | 层里的角色 |
|---|---|---|---|
| `entries.py` | 114 | **名词表**:定义 9 种"会话条目" | 数据模型 |
| `jsonl.py` | 37 | **翻译官**:条目 ↔ JSONL 文本行 | 序列化 |
| `storage.py` | 40 | **仓库管理员**:往哪读、往哪写 | 持久化 I/O |
| `tree.py` | 40 | **向导**:在条目组成的树里找路 | 树遍历 |
| `memory.py` | 136 | **放映师**:把日志回放成当前状态 | 状态重建 |
| `__init__.py` | 50 | **前台**:对外统一出口 | 包 API |

数据流全景(后文所有讲解挂在这张图上):

```text
                 ┌──────────────────────────────────────────────┐
                 │  __init__.py   门面:统一导出全部公共 API        │
                 └──────────────────────────────────────────────┘

   写入路径(追加一条会话记录)
   CodingSession ──► storage.JsonlSessionStorage.append(entry)
                        └─► jsonl.entry_to_json_line ──► 磁盘 JSONL 追加一行

   读取路径(重建可用的会话状态)
   磁盘 JSONL ──► storage.read_all ──► jsonl.entries_from_json_lines
                ──► entries 列表(9 种条目)
                     ├─ tree.path_to_entry:按 leaf 指针抽出"根→叶"分支
                     └─ memory.SessionState.from_entries:回放成活动上下文
                          └─► harness.replace_messages(装回 harness 的账本)
```

整个包是 `tau_agent` 层的代码:**不认识文件路径约定、不认识斜杠命令、不认识任何 UI**,只认内存对象和调用方给的路由——Phase 7/22 笔记强调的可移植边界在这里落地。

## 1. `entries.py` —— 数据模型:9 种会话条目

这个文件回答:**一条会话由哪些"事件"构成?** 注意词汇——存的不是"聊天记录",而是会话生命周期里所有值得记录的事。

### 1.1 公共基座(`entries.py:25-32`)

```python
class BaseSessionEntry(BaseModel):
    model_config = ConfigDict(extra="forbid")

    id: str = Field(default_factory=new_entry_id)      # uuid4().hex,entries.py:15-17
    parent_id: str | None = None                        # ← 指向父条目,树结构的灵魂
    timestamp: float = Field(default_factory=current_timestamp)   # entries.py:20-22
```

每个条目自动带三个字段。**`parent_id` 是整个目录最有意思的设计**:每条记录都记得"我前面那条是谁"。就是这个字段把"一叠日志"升级成了"一棵树"(第 4 节细讲)。`extra="forbid"` 是 messages/events 篇见过的老朋友:多传字段直接报错,防止数据模型悄悄腐化。

两个工厂函数都很短:`new_entry_id()` 返回 `uuid4().hex`(32 位十六进制,全局唯一),`current_timestamp()` 返回 Unix 时间戳。

### 1.2 九种条目(`entries.py:35-100`)

| 条目 | 行号 | `type` 标签 | 负载字段 | 回放时做什么 | 谁追加 |
|---|---|---|---|---|---|
| `MessageEntry` | `:35` | `"message"` | `message: AgentMessage` | 加入消息行 | 每次用户输入/模型产出 |
| `ModelChangeEntry` | `:42` | `"model_change"` | `model: str` | 更新当前模型 | 用户切换模型 |
| `ThinkingLevelChangeEntry` | `:49` | `"thinking_level_change"` | `thinking_level: str \| None` | 更新思考档位 | 用户调节 |
| `CompactionEntry` | `:56` | `"compaction"` | `summary`、`replaces_entry_ids` | **折叠**被圈消息、插入摘要 | 压缩流程 |
| `BranchSummaryEntry` | `:64` | `"branch_summary"` | `summary`、`branch_root_id` | 插入"从分支回来"的摘要消息 | 分支返回时 |
| `LabelEntry` | `:72` | `"label"` | `label: str` | 更新会话标签 | 标签命令 |
| `LeafEntry` | `:79` | `"leaf"` | `entry_id: str \| None` | 更新"当前活跃叶指针" | 分支切换 |
| `SessionInfoEntry` | `:86` | `"session_info"` | `created_at`、`cwd`、`title` | 设置会话元信息 | 会话创建时 |
| `CustomEntry` | `:95` | `"custom"` | `namespace`、`data: dict` | **收集但不用**——扩展点 | 插件/应用自带数据 |

两个值得注意的细节:

- **`CustomEntry` 是官方留的后门**:扩展程序可以往会话里塞自己的数据(带 `namespace` 防冲突),核心回放器认识它但不解释它——开放封闭原则的轻量实现。
- **`LeafEntry` 连"当前活跃到哪了"也是一条日志**。分支切换不是"修改某个指针字段"(那要改历史!),而是追加一条新记录说"现在叶是 X"。这就是"只追加"原则贯彻到底的样子——**连状态变更本身也是事件**。

### 1.3 判别联合 2.0(`entries.py:103-114`)

```python
type SessionEntry = Annotated[
    MessageEntry
    | ModelChangeEntry
    | ...
    | CustomEntry,
    Field(discriminator="type"),
]
```

这是 messages 篇 `AgentMessage`、events 篇 `AgentEvent` 之后,判别联合在本项目的**第三次登场**,但有两层进阶:

1. **`Annotated[..., Field(discriminator="type")]`**——显式告诉 Pydantic:"按每个类里 `type: Literal[...]` 的字面值**直接分派**"。对比 messages.py 的朴素联合(Pydantic 逐个类型尝试校验),判别式分派**更快**(一次字典查找)且**报错更准**(未知 type 一眼定位);
2. **`type X = ...` 顶层类型别名**(PEP 695,Python 3.12+)——events 篇那种"用圆括号换行的联合别名"的正式语法版。

### 细讲:`Annotated` 是什么(初学者版)

`Annotated[类型, 附加信息]` 来自标准库 `typing`,意思是"这个类型,再附加一些元数据"。类型本身是 `MessageEntry | ... | CustomEntry` 这个联合;附加的元数据是 `Field(discriminator="type")`。**Python 运行时不看元数据,但 Pydantic 会读**——读到 `discriminator="type"` 就启用按标签分派的校验。一个最小对照:

```python
from typing import Annotated
from pydantic import Field, TypeAdapter
from pydantic import BaseModel
from typing import Literal

class Cat(BaseModel):
    kind: Literal["cat"] = "cat"
    meow: str

class Dog(BaseModel):
    kind: Literal["dog"] = "dog"
    woof: str

adapter = TypeAdapter(Annotated[Cat | Dog, Field(discriminator="kind")])
print(adapter.validate_json('{"kind": "dog", "woof": "汪"}'))   # kind="dog" → 直达 Dog
print(adapter.validate_json('{"kind": "fish"}'))                # Invalid discriminant
```

没有 `discriminator` 时,Pydantic 会先试 `Cat` 再试 `Dog`(都失败才报错);有它之后,看一眼 `kind` 字段直达目标——这就是"更快、报错更准"的含义。

## 2. `jsonl.py` —— 序列化:条目 ↔ 文本行

37 行围绕一个**模块级单例适配器**展开(`jsonl.py:9`):

```python
_SESSION_ENTRY_ADAPTER: TypeAdapter[SessionEntry] = TypeAdapter(SessionEntry)
```

`TypeAdapter` 是 Pydantic 的"裸类型校验器"——不定义类,直接对**一个类型**做校验/序列化。放在模块顶层只建一次:它要为判别联合构建分派表,造一次反复用。

| 函数 | 行号 | 职责 | 值得注意的点 |
|---|---|---|---|
| `entry_to_json_line` | `:16-18` | 条目 → 一行 JSON(`dump_json` + `"\n"`) | 返回值**自带换行符**,调用方无脑 `write` 即可 |
| `entry_from_json_line` | `:21-27` | 一行文本 → 条目;失败抛 `SessionJsonlError` | 把 Pydantic 的 `ValidationError` **包装成领域异常并附上行号** |
| `entries_from_json_lines` | `:30-37` | 批量解码,跳过空行,保持顺序 | `enumerate(start=1)` 让行号从 1 数起,和编辑器一致 |

`SessionJsonlError(ValueError)`(`:12-13`)继承 `ValueError` 是惯用法:"输入内容不合法"语义归 `ValueError` 家族。包装(而非放行)的意义:调用方**只需 catch 一种异常**,且错误消息从 Pydantic 的多行天书变成 `"Invalid session entry on line 42: ..."`——文件断电损坏写半行时,这就是排障第一现场。

## 3. `storage.py` —— 持久化:协议 + 唯一实现

接口与实现分离的教科书样本(`storage.py:12-21`):

```python
class SessionStorage(Protocol):
    """Append-only session storage interface."""

    async def append(self, entry: SessionEntry) -> None: ...
    async def read_all(self) -> list[SessionEntry]: ...
```

`Protocol`(tools 篇讲过的结构化接口)只描述"会 `append` 和 `read_all` 的东西",上层依赖**形状**而非具体类。今天存 JSONL 文件,明天换 SQLite/远端存储,只需新写一个满足协议的实现,调用方零改动。

唯一实现 `JsonlSessionStorage`(`:24-40`)极度朴素:

- `append`(`:30-34`):`mkdir(parents=True, exist_ok=True)` 确保目录在 → 以 `"a"` **追加模式**打开 → 写一行。每次重新打开文件看似浪费,实则换来两个性质:**绝对不碰历史内容**(O_APPEND 语义由操作系统保证,只在文件尾写)、无句柄泄漏风险;
- `read_all`(`:36-40`):**文件不存在 = 空会话**而不是抛异常——首次启动和恢复会话走同一条代码路径;
- `async def` 内部却是同步文件 I/O——务实取舍:追加一行是微秒级操作,为它引入线程池反而过度设计;协议定义成 async 是给未来更慢的存储(网络)留余地。

## 4. `tree.py` —— 树遍历:会话为什么是一棵树

现在回答"`parent_id` 到底买到了什么"。传统会话文件是**一条线**:`msg1 → msg2 → msg3…`,想"回到三步前重新问"只能改写历史。Tau 的会话是**一棵树**:新条目可以挂在**任何一个历史节点**下,分叉出平行宇宙:

```text
msg#1 (user: 看看 main.py)
  └─ msg#2 (assistant: 好的)               ← 主线
       ├─ msg#3 (user: 有没有性能问题?)     ← 分支 A
       │    └─ msg#4 (assistant: …)
       └─ msg#5 (user: 有没有内存泄漏?)     ← 分支 B(与 A 互不干扰)
            └─ msg#6 (assistant: …)
```

`tree.py` 只有两个函数 + 一个异常:

**`entries_by_id`**(`:12-19`):把条目列表变成 `{id: 条目}` 查找表,**遇到重复 id 直接抛 `SessionTreeError`**(`:8-9`)——id 是树的地址系统,地址不唯一,一切导航都是空中楼阁,宁可拒载。

**`path_to_entry(entries, leaf_id)`**(`:22-40`):核心算法——从叶子**沿 `parent_id` 往回爬**到根:

```python
current_id = leaf_id
while current_id is not None:          # 根的 parent_id 是 None,自然停
    if current_id in seen:             # 环检测:同一 id 爬到第二次
        raise SessionTreeError(...)    # ← 防文件损坏导致的死循环
    seen.add(current_id)
    entry = by_id.get(current_id)
    if entry is None:                  # 断链检测:父 id 指向不存在的条目
        raise SessionTreeError(...)
    path.append(entry)                 # 逆序收集:叶 → … → 根
    current_id = entry.parent_id
path.reverse()                         # 翻成 根 → … → 叶
```

三个防御点:**环检测**(`seen` 集合——没有它,一个损坏的自指 `parent_id` 就是死循环)、**断链检测**(父 id 不存在即报错)、**结果逆序翻转**(爬是倒着爬,叙事要正着讲)。

拿到"根→叶"路径后,memory 的回放器只重放这条路径上的条目——**分支隔离 = 回放范围限定为根到叶路径**,就这么实现。上一阶段压缩流程里 `LeafEntry(parent_id=compaction.id)` + `leaf_id=compaction.id` 回放的组合,正是"追加压缩条目 → 叶指针挪到它上面 → 回放新分支"的实例。

## 5. `memory.py` —— 回放:日志 → 当前状态

`memory.py:1` 的文档字符串:"In-memory session state reconstruction"。

### 5.1 `SessionState`(`:21-34`)

```python
@dataclass(frozen=True, slots=True)
class SessionState:
    messages: tuple[AgentMessage, ...]     # 活动上下文(给模型看的)
    model: str | None
    thinking_level: str | None
    label: str | None
    active_leaf_id: str | None
    session_info: SessionInfoEntry | None
    custom_entries: tuple[CustomEntry, ...]
    compaction_entries: tuple[CompactionEntry, ...]
    context_entry_ids: tuple[str, ...]     # ← 和 messages 一一配对的条目 id
    entries: tuple[SessionEntry, ...]
```

frozen + slots + 全 tuple——和 harness 篇的 `QueuedMessages` 同一套**快照哲学**:回放结果是一次算好的定局,谁也别想改。**`context_entry_ids`** 最容易被忽略却很关键:它与 `messages` **逐位配对**,让每条活动消息都记得自己的磁盘条目 id。压缩规划器正是靠它才知道该把哪些 id 写进 `replaces_entry_ids`(上层 `session.py` 的 `_active_context_rows()` 就是 `zip` 这两个字段)。

### 5.2 `from_entries`(`:36-103`):三态参数 + match 回放

签名里的哨兵是全目录最精妙的 Python 细节(`memory.py:18`):

```python
_UNSET_LEAF_ID: Final[object] = object()

@classmethod
def from_entries(cls, entries, *, leaf_id: str | None | object = _UNSET_LEAF_ID):
```

**问题**:参数默认值 `None` 通常表示"没给",但这里 `None` 有业务含义("明确回放空路径")。于是需要一个**绝不可能是用户输入的哨兵对象**表示"真·没给"。`object()` 每次调用产出独一无二的对象,全宇宙不会撞车。参数因此有三态:

| 调用方式 | 语义 |
|---|---|
| `from_entries(entries)` | 线性重放全部(默认) |
| `from_entries(entries, leaf_id=None)` | 明确回放**空路径**(全新会话) |
| `from_entries(entries, leaf_id="abc")` | 只重放根到 `abc` 的**分支路径**(`:51-57`,经 `tree.path_to_entry`) |

回放主体(`:68-90`)是一个 `match entry.type:`——9 个 case 就是对应 1.2 节表格的"回放"列:消息累积;模型/思考档位/标签/元信息**后来者覆盖**;custom 收集;compaction 折叠;branch_summary 变成一条特殊的 UserMessage——*"The following is a summary of a branch that this conversation came back from:"*(`memory.py:132-135`),从分支回到主线时,给主线补一段"我去隔壁干过什么"的背景。

### 5.3 `_apply_compaction`(`:106-125`)

Phase 22 笔记与压缩专题已详讲,一句话复述:删掉 `replaces_entry_ids` 圈中的行、在**第一个被删位置**插入 `UserMessage("Previous conversation summary:\n…")`(`memory.py:128-129`)、其余按时间序保留——保证回放产物仍是合法的扁平时间线。

## 6. `__init__.py` —— 门面

50 行全是 re-export:`__all__`(`:28-50`)里 21 个名字,把五个文件的公共 API 收拢成包级入口。上层(`tau_coding/session.py`)只写 `from tau_agent.session import CompactionEntry, ...`,不必知道每个类住在哪个文件。这是"包内模块自由重构、包外接口纹丝不动"的标准做法——今天把 `tree.py` 拆成两个文件,上层一行不用改。

## 7. 串起来:一次会话的完整生命周期

以"用户发一句话 → 模型带工具回答 → 切分支 → 压缩 → 重启恢复"为例,把六个文件串成一条线:

```text
① 会话开始
   CodingSession 建 SessionInfoEntry ──► storage.append ──► jsonl 序列化 ──► 磁盘第 1 行

② 用户输入 + 模型回答
   每条消息包成 MessageEntry(带 parent_id 链到上一条)──► 逐行追加
   切换模型/思考档位 → ModelChangeEntry / ThinkingLevelChangeEntry 追加

③ 用户在历史某点"重新问"(分支)
   新 MessageEntry 的 parent_id 指向历史中间节点 ──► 树上长出新枝
   追加 LeafEntry 把"活跃叶"拨到新枝 ──► 回放只走根到新叶的路径,旧枝自动隐身

④ 上下文过大,压缩
   请求模型总结 ──► 追加 CompactionEntry(summary + 圈中的旧消息 id)
   再追加 LeafEntry(parent_id=压缩条目)──► 回放时旧消息被摘要顶替
   SessionState.messages 装回 harness.replace_messages

⑤ 进程重启,恢复会话
   storage.read_all() 读全文件 ──► jsonl 解码成条目列表
   取最后一条 LeafEntry 的 entry_id ──► tree.path_to_entry 抽"根→叶"路径
   ──► memory.SessionState.from_entries 回放 ──► 消息、模型、压缩状态全部复原
   ──► harness.replace_messages ──► 接着聊,仿佛从未离开
```

对照测试:`tests/test_session.py` 覆盖条目 JSONL 往返、线性回放替换压缩消息、分支回放只在活跃路径上应用压缩;`tests/test_session_manager.py` 与 `tests/test_coding_session.py` 覆盖上层恢复与持久化接线(Phase 22 笔记末尾有完整清单)。

## 值得记住的 Python 知识点小结

| 知识点 | 在本目录 | 一句话要领 |
|---|---|---|
| `parent_id` 链构成树 | `entries.py:31` + `tree.py:22-40` | 每条日志记住父节点,线性日志升级成可分支的树 |
| 判别联合 + `Annotated` | `entries.py:103-114` | `Field(discriminator="type")` 让 Pydantic 按标签直达目标类型 |
| `TypeAdapter` 单例 | `jsonl.py:9` | 对"一个类型"做校验/序列化;模块级建一次反复用 |
| 异常包装 + 行号 | `jsonl.py:21-27` | 把库异常包成领域异常(`raise ... from exc`),错误消息附定位信息 |
| `Protocol` 存储接口 | `storage.py:12-21` | 依赖形状不依赖实现,换后端零改动 |
| 追加模式写文件 | `storage.py:33` | `"a"` 模式由操作系统保证只写尾部,历史绝对安全 |
| 缺席文件 = 空状态 | `storage.py:38-39` | 首次启动与恢复共用一条代码路径 |
| 环检测(`seen` 集合) | `tree.py:30-31` | 遍历链表先备好"来过没"集合,损坏数据不死循环 |
| 三态参数哨兵 | `memory.py:18` | `object()` 哨兵区分"没传"与"显式传 None" |
| `match` 语句回放 | `memory.py:69-90` | 按标签分派处理逻辑,新增条目类型 = 新增一个 case |
| frozen + slots 快照 | `memory.py:21` | 回放结果是定局,与消息/事件 id 逐位配对(`context_entry_ids`) |
| 包门面 `__all__` | `__init__.py:28-50` | 对外统一出口,包内重构不影响调用方 |

收个尾。这个目录 417 行没有一行炫技,却完整示范了"日志结构状态管理"的三个支柱:**状态 = fold(日志)**(改状态永远等于追加事件,连切分支都是)、**树 = `parent_id` 链 + 叶指针**(分支是数据,不是拷贝)、**判别联合贯穿始终**(messages 的 `role`、events 的 `type`、session 的 `type`,一个模式管遍三个模块)。读懂它,再回头看 Phase 7/22/24 的设计笔记,会发现每篇笔记描述的都是这 417 行的一个切面。
