# `src/tau_ai/` 基础设施四件套详解：env · http · http_errors · retry（面向 Python 初学者）

> 系列第 10 篇。前几篇见 [tools](./tools-module-explained.md)、[messages](./messages-module-explained.md)、[events](./events-module-explained.md)、[loop + 补充篇](./loop-module-explained.md)、[provider.stream_response 深入](./provider-stream-response-explained.md)、[anthropic](./anthropic-module-explained.md)、[harness](./harness-module-explained.md)、[session](./session-module-explained.md)、[tau_ai 包导读](./tau-ai-package-explained.md)。
> 本文讲解 `tau_ai` 的支撑系统——`env.py`、`http.py`、`http_errors.py`、`retry.py` 四个文件，日期：2026-10-19。

## 整体作用：一次请求失败前后发生了什么

上一篇把 `tau_ai` 分成了三层：契约层（协议 + 事件）、基础设施层、五个厂商适配器。本篇讲中间那层的全部四个文件，它们共同回答一个问题：**在"适配器发请求"这个动作的前前后后，还有哪些脏活累活？**

| 文件 | 行数 | 一句话职责 | 类比 |
|---|---|---|---|
| `env.py` | 123 行 | 从环境变量读配置、校验、装进不可变对象 | 出发前按公司差旅标准核对装备单 |
| `http.py` | 81 行 | 造 httpx 客户端，顺手修好不标准的代理设置 | 办通信设备时把地址格式翻译成运营商认的写法 |
| `http_errors.py` | 65 行 | 从厂商的错误响应里安全地提炼一句"人话" | 新闻发言人：只转述要点，不泄密、不刷屏 |
| `retry.py` | 62 行 | 算退避时长、发重试进度事件、睡一个"可打断的觉" | 排号重试的计时沙漏，随叫随停 |

四者拼成一条叙事线：

```
配置（env.py）
   │  OpenAICompatibleConfig / AnthropicConfig
   ▼
建客户端（http.py create_async_client）
   │  httpx.AsyncClient（代理环境变量已归一化）
   ▼
发请求 → 厂商返回 429 / 500 / 网络断开
   │
   ├─ 能重试？──► retry.py：算退避 → 发 ProviderRetryEvent → 分片睡眠（可被取消打断）
   │                    │
   │                    └─► 重试 → 回到"发请求"
   └─ 不能重试 ──► http_errors.py：提取安全详情
                        │
                        ▼
              ProviderErrorEvent（错误即事件，上一篇讲过）
```

这四个文件**全部无状态**（没有类，只有函数和常量；配置对象本身是不可变数据），所以五个厂商适配器可以放心共享——这正与"适配器之间零互相导入、只共享基础设施"的包设计呼应。

### 先记住一个阅读地图

```
env.py          常量(:11-15) → OpenAICompatibleConfig(:18-35) → AnthropicConfig(:38-52)
                → openai_compatible_config_from_env(:55-83) → 三个私有校验器(:86-122)
http.py         代理变量名表(:12-19) → normalize_proxy_url(:22-34)
                → normalized_proxy_environment(:37-62) → create_async_client(:65-69) → get_json(:72-81)
http_errors.py  截断上限(:9) → provider_http_error_message(:12-26)
                → provider_http_error_detail(:29-36) → 递归提取(:39-57) → 零信任解析(:60-65)
retry.py        两个常量(:11-12) → retry_delay_seconds(:15-20)
                → provider_retry_event(:23-43) → wait_for_retry(:46-62)
```

## 开场语法：`@contextmanager`（初学者版）

本篇最值得学会的语法是 `http.py:37` 的 `@contextmanager`。先回忆 `with` 语句的本职：**保证"善后动作"一定执行**——`with open(f) as fh:` 无论中间代码怎么退出，文件都会关闭。

自己写一个支持 `with` 的类要实现 `__enter__`/`__exit__` 两个魔法方法，样板代码不少。`@contextmanager` 让你**用一个生成器函数**就把这事办了：

```python
from contextlib import contextmanager

@contextmanager
def timer(label: str):
    import time
    start = time.monotonic()      # ← __enter__ 阶段：进门前做的事
    try:
        yield                     # ← with 块体在这里执行；yield 的值就是 as 后面的东西
    finally:
        elapsed = time.monotonic() - start   # ← __exit__ 阶段：出门前做的事，无论正常/异常都执行
        print(f"{label}: {elapsed:.3f}s")

with timer("查询"):
    sum(range(1_000_000))
# 无论 with 块里发生什么，"查询: 0.0xxs" 都会打印
```

三段对应关系：

```
yield 之前的代码   ↔  __enter__（进门）
yield 本身         ↔  with 块体运行的位置（yield 的值交给 as 变量）
yield 之后的代码   ↔  __exit__（出门；放在 finally 里则必然执行）
```

`http.py` 用它解决一个很具体的问题：**临时修改环境变量，用完恢复原样**。"改环境 → 干活 → 恢复环境"正是"进门 → 停留 → 出门"的形状。记住这个模板，下面看真代码。

## 1. `env.py`（123 行）—— 从环境变量到配置对象

模块文档字符串：*"Environment-based provider configuration helpers."* 全文只依赖标准库（`dataclasses`、`os.environ`、`collections.abc.Mapping`）。

### 1.1 五个默认常量（`env.py:11-15`）

```python
DEFAULT_OPENAI_COMPATIBLE_BASE_URL = "https://api.openai.com/v1"
DEFAULT_ANTHROPIC_BASE_URL = "https://api.anthropic.com/v1"
DEFAULT_OPENAI_COMPATIBLE_TIMEOUT_SECONDS = 60.0
DEFAULT_OPENAI_COMPATIBLE_MAX_RETRIES = 2
DEFAULT_OPENAI_COMPATIBLE_MAX_RETRY_DELAY_SECONDS = 1.0
```

五个模块级常量把"默认怎么连"集中在一处：官方 API 地址、60 秒超时、最多重试 2 次、单次重试等待封顶 1 秒。后面所有 dataclass 默认值和函数默认参数都引用它们——**改默认值只改一行**。`__init__.py` 还把其中 4 个再导出给了包外（包导读篇的 `__all__` 表里见过）。

### 1.2 `OpenAICompatibleConfig`（`env.py:18-35`）—— 一张全字段配置单

```python
@dataclass(frozen=True, slots=True)
class OpenAICompatibleConfig:
    """Configuration for an OpenAI-compatible chat completions endpoint."""

    api_key: str
    base_url: str = DEFAULT_OPENAI_COMPATIBLE_BASE_URL
    headers: Mapping[str, str] | None = None
    timeout_seconds: float = DEFAULT_OPENAI_COMPATIBLE_TIMEOUT_SECONDS
    max_retries: int = DEFAULT_OPENAI_COMPATIBLE_MAX_RETRIES
    max_retry_delay_seconds: float = DEFAULT_OPENAI_COMPATIBLE_MAX_RETRY_DELAY_SECONDS
    api: str = "openai-completions"
    max_tokens: int | None = None
    reasoning_effort: str | None = None
    reasoning_effort_parameter: str = "reasoning_effort"
    thinking_format: str = "openai"
    compat: Mapping[str, JSONValue] = field(default_factory=dict)
    include_reasoning_effort_none: bool = False
    provider_name: str = "OpenAI-compatible provider"
```

`@dataclass(frozen=True, slots=True)` 三连在 harness 篇第 2 节拆过：自动生成 `__init__`/`__repr__`/`__eq__`，frozen 锁死写操作，slots 省内存防拼错属性名。这里补充本文件真正的新知识——**每个字段被谁消费**（知道去向，字段名就不再是天书）：

| 字段 | 去向（第几篇细讲） |
|---|---|
| `api_key` / `base_url` / `headers` | 适配器造 HTTP 头和 URL（第 11/12 篇） |
| `timeout_seconds` | `httpx` 客户端超时 |
| `max_retries` / `max_retry_delay_seconds` | 适配器重试循环 + `retry.py`（本篇第 4 节） |
| `api` | `"openai-completions"` 或 `"openai-responses"`——第 11 篇的路由开关 |
| `max_tokens` / `reasoning_effort` / `thinking_format` | 请求体构造（思考/推理控制） |
| `reasoning_effort_parameter` | 个别厂商给这个参数起了别的名字（第 11 篇） |
| `compat` | **逃生舱**：厂商怪癖开关字典（如 `supportsStore`），第 11 篇的 `compat` 开关表全靠它 |
| `include_reasoning_effort_none` | 是否在 effort 为空时仍发送该参数 |
| `provider_name` | 只用于**错误消息文案**（"Anthropic request failed…"），第 3 节 |

`compat: Mapping[str, JSONValue] = field(default_factory=dict)` 的默认值写法就是 harness 篇讲过的"可变默认值唯一正确姿势"——工厂函数给每个实例发新字典。

**frozen dataclass vs pydantic 的分工**（本包的又一个贯穿式选择）：`env.py` 的配置对象用 frozen dataclass，而 messages/events 用 pydantic `BaseModel`。判据是**要不要跨边界序列化**：配置只活在进程内存里，不需要 JSON 往返，dataclass 更轻；事件和消息要落盘、要重建，需要 pydantic 的校验和序列化。

### 1.3 `AnthropicConfig`（`env.py:38-52`）—— 同款模板 + 一个诚实的观察

```python
@dataclass(frozen=True, slots=True)
class AnthropicConfig:
    """Configuration for Anthropic's Messages API."""

    api_key: str
    base_url: str = DEFAULT_ANTHROPIC_BASE_URL
    headers: Mapping[str, str] | None = None
    timeout_seconds: float = DEFAULT_OPENAI_COMPATIBLE_TIMEOUT_SECONDS      # ← 注意
    max_retries: int = DEFAULT_OPENAI_COMPATIBLE_MAX_RETRIES                # ← 注意
    max_retry_delay_seconds: float = DEFAULT_OPENAI_COMPATIBLE_MAX_RETRY_DELAY_SECONDS
    max_tokens: int | None = None
    thinking_budget_tokens: int | None = None
    thinking_effort: str | None = None
    thinking_mode: str = "budget"
    provider_name: str = "Anthropic"
```

Anthropic 版的差异字段是思考控制三件套（`thinking_budget_tokens`/`thinking_effort`/`thinking_mode`，第 6 篇的 budget/adaptive 模式讲过用途）。一个值得诚实指出的小瑕疵：`timeout_seconds` 等三个字段的默认值**复用了 `DEFAULT_OPENAI_COMPATIBLE_*` 常量**——值当然没错（超时/重试策略两家通用），但 Anthropic 的配置单上写着 OpenAI 名字的常量，属于命名耦合的代码气味。若将来两家想要不同默认值，这里得先拆常量。读代码时看到"名字对不上"的地方，多想一层"是 bug 还是有意复用"，是好习惯。

### 1.4 `openai_compatible_config_from_env`（`env.py:55-83`）—— 唯一的环境变量入口

```python
def openai_compatible_config_from_env(
    *,
    api_key_var: str = "OPENAI_API_KEY",
    base_url_var: str = "OPENAI_BASE_URL",
    timeout_seconds_var: str = "OPENAI_TIMEOUT_SECONDS",
    max_retries_var: str = "OPENAI_MAX_RETRIES",
    max_retry_delay_seconds_var: str = "OPENAI_MAX_RETRY_DELAY_SECONDS",
    default_timeout_seconds: float = DEFAULT_OPENAI_COMPATIBLE_TIMEOUT_SECONDS,
    default_max_retries: int = DEFAULT_OPENAI_COMPATIBLE_MAX_RETRIES,
    default_max_retry_delay_seconds: float = DEFAULT_OPENAI_COMPATIBLE_MAX_RETRY_DELAY_SECONDS,
) -> OpenAICompatibleConfig:
```

最有意思的设计：**连"环境变量叫什么名字"都是参数**。默认读 `OPENAI_API_KEY` 等标准名，但调用方可以传 `api_key_var="DEEPSEEK_API_KEY"` 复用同一个函数去读另一套变量名——一套逻辑，多家厂商的变量名约定。这是"参数化常量"的小技巧：把可能变化的名字提成参数，函数就不必为每家厂商复制一份。

函数体只有三步：

```python
api_key = environ.get(api_key_var)
if not api_key:
    msg = f"Missing required environment variable: {api_key_var}"
    raise RuntimeError(msg)
```

第一步就是必填检查。注意两点：`if not api_key` 用真值语义（空字符串也算缺失）；异常消息**把缺失的变量名原样带出**——用户看到 `Missing required environment variable: OPENAI_API_KEY` 立刻知道该去设哪个变量。harness 篇说过"异常消息即文档"，这里是又一例。也是包导读篇说的"异常只出现在配置解析"的现场：配置不全发生在**任何流开始之前**，此时抛异常拦停最干净。

```python
return OpenAICompatibleConfig(
    api_key=api_key,
    base_url=environ.get(base_url_var, DEFAULT_OPENAI_COMPATIBLE_BASE_URL).rstrip("/"),
    ...
)
```

`base_url` 读取后 `.rstrip("/")` 去掉尾部斜杠——用户配置 `https://api.example.com/v1/` 和不带斜杠的写法等效，适配器拼接路径时就不会出现 `//chat/completions`。**在边界处归一化输入**，后面的代码就永远不用防两种写法。

### 1.5 三个私有校验器（`env.py:86-122`）—— 同一个模板唱三遍

`_timeout_seconds_from_env`（>0 的浮点）、`_non_negative_int_from_env`（≥0 的整数）、`_non_negative_float_from_env`（≥0 的浮点）三个函数长得几乎一样，以第一个为例：

```python
def _timeout_seconds_from_env(name: str, default: float) -> float:
    raw = environ.get(name)
    if raw is None:                      # ① 没设置 → 用默认值
        return default
    try:
        timeout_seconds = float(raw)     # ② 设置了 → 尝试解析
    except ValueError as exc:
        raise RuntimeError(f"Environment variable must be a number: {name}") from exc
    if timeout_seconds <= 0:             # ③ 解析成功 → 范围检查
        raise RuntimeError(f"Environment variable must be greater than 0: {name}")
    return timeout_seconds
```

三段式：**缺省放行 → 解析失败报"必须是数字" → 数值非法报"必须大于 0"**。每条错误都带变量名。重点是 `from exc`：

### 细讲：`raise ... from exc`——异常链（初学者版）

```python
try:
    value = float(raw)
except ValueError as exc:
    raise RuntimeError("...") from exc
```

不带 `from exc` 时，Python 也会在 traceback 里顺带打印"During handling of the above exception, another exception occurred"——但那是"处理 A 时顺手炸了 B"的语义。`from exc` 明确宣告**因果**："B 是 A 直接导致的"，traceback 里显示为 `The above exception was the direct cause of the following exception`。

为什么要包一层？对调用方说，`ValueError: could not convert string to float: 'abc'` 是一句没有上下文的呓语——用户根本不知道是哪个环境变量、出自哪段配置逻辑。包成 `Environment variable must be a number: OPENAI_TIMEOUT_SECONDS` 后，错误信息自带定位。**内部异常（转换失败）翻译成领域语言（环境变量配错了），同时用 `from exc` 保留原始证据**——这是写库代码的标准姿势。

## 2. `http.py`（81 行）—— 造客户端与代理归一化

模块文档字符串：*"HTTP client helpers shared by Tau network integrations."* 这是全包唯一 `import httpx` 的基础设施文件。

先说清它**不管什么**：SSE 流式读取（`client.stream()` + `aiter_lines()`）在各适配器里；连接池用 httpx 默认值；超时由调用方经 `**kwargs` 传入。它只管两件事：**修代理格式**、**造客户端**。

### 2.1 问题背景：`socks://` 悲剧（`http.py:22-34`）

```python
def normalize_proxy_url(proxy_url: str) -> str:
    """..."""
    if proxy_url.lower().startswith("socks://"):
        return f"socks5://{proxy_url[len('socks://') :]}"
    return proxy_url
```

很多工具（比如某些 clash 配置、老版本 curl）把 SOCKS 代理写成通用的 `socks://`，不指明版本。但 httpx 只认**明确版本**：`socks5://` 或 `socks5h://`（h 表示域名解析也走代理），遇到泛型 `socks://` 直接拒绝。于是很多用户"代理明明配好了，Tau 却连不上"。

这个 4 行函数就是补丁：`socks://` 开头的一律按 SOCKS5 处理。`proxy_url[len('socks://'):]` 是切片去前缀——从第 8 个字符取到末尾（等价于 3.9+ 的 `removeprefix`，只是写法更老派）。`.lower()` 先转小写再比对，照顾 `SOCKS://` 大写写法；返回值保持原字符串大小写（只换协议头）。

### 2.2 `normalized_proxy_environment`（`http.py:37-62`）—— 开场语法的实战

```python
@contextmanager
def normalized_proxy_environment() -> Iterator[None]:
    """Temporarily normalize proxy environment variables for httpx construction."""

    original: dict[str, str | None] = {}
    changed = False
    for name in _PROXY_ENV_VARS:
        value = os.environ.get(name)
        if value is None:
            continue
        normalized = normalize_proxy_url(value)
        if normalized == value:
            continue
        original[name] = value
        os.environ[name] = normalized
        changed = True

    try:
        yield
    finally:
        if changed:
            for name, value in original.items():
                if value is None:
                    os.environ.pop(name, None)
                else:
                    os.environ[name] = value
```

`_PROXY_ENV_VARS`（`http.py:12-19`）是 6 个变量名：`HTTP_PROXY`/`HTTPS_PROXY`/`ALL_PROXY` 加三个小写变体——Windows 环境变量不区分大小写、Unix 区分，所以两套都得查。

对照开场语法的三段式读这段：

- **进门（yield 前）**：扫 6 个变量。没设置的跳过；设置的做归一化，**值没变化的也不记**（`normalized == value` 时 continue）；只有真改了的才进 `original` 字典。`original` 的值类型是 `str | None`——这里 `None` 不表示"没值"，而是**备用语义：这个变量原本不存在**（虽然当前代码只在确认 `value` 非 None 后才记录，`None` 分支是留给未来扩展的防御性写法）；
- **停留（yield）**：`with` 块体运行，此刻环境变量处于"已归一化"状态；
- **出门（finally）**：只把**真正改过的**变量恢复原值（`changed` 为 False 连循环都不进）。`os.environ.pop(name, None)` 用于恢复"原本不存在"的情况——不对，当前实现记录的都是原本存在的变量，恢复就是写回原值；`pop` 分支同样服务于 `None` 值的防御。

**为什么不图省事、把 6 个变量无脑全部重写一遍？** 因为无脑恢复会把"进程启动后其他代码刚设置的值"覆盖掉，还会把本没动过的变量误动一遍。"只恢复自己改过的"是环境变量操作的纪律——`os.environ` 是**全局共享**的可变状态，动它要像动别人家厨房一样轻手轻脚。

可运行对照实验：

```python
import os
from tau_ai.http import normalized_proxy_environment

os.environ["HTTPS_PROXY"] = "socks://127.0.0.1:7890"

with normalized_proxy_environment():
    print(os.environ["HTTPS_PROXY"])    # socks5://127.0.0.1:7890  ← 进门时已归一化
print(os.environ["HTTPS_PROXY"])        # socks://127.0.0.1:7890   ← 出门恢复原样
```

### 2.3 `create_async_client` 与 `get_json`（`http.py:65-81`）

```python
def create_async_client(**kwargs: Any) -> httpx.AsyncClient:
    """Create an ``httpx.AsyncClient`` with Tau's proxy normalization applied."""

    with normalized_proxy_environment():
        return httpx.AsyncClient(**kwargs)
```

`**kwargs` 全转发的意思是"客户端怎么配（超时、代理、headers……）由调用方说了算"，本函数只负责**在归一化的环境里把客户端造出来**。为什么归一化只发生在"构造时"？因为 httpx 在**构造客户端**的那一刻读取代理环境变量并固化配置——之后运行时改环境变量已无效。所以只要抓住构造瞬间就够了。五个适配器的 `_get_client` 都调用它（各文件 20-35 行附近的 import 处可见），`tau_coding/oauth.py` 也用。

```python
def get_json(url: str, *, timeout: float, follow_redirects: bool = False) -> dict[str, object]:
    """Fetch a JSON object with Tau's proxy normalization applied."""

    with normalized_proxy_environment():
        response = httpx.get(url, timeout=timeout, follow_redirects=follow_redirects)
    response.raise_for_status()
    data = response.json()
    if not isinstance(data, dict):
        raise ValueError("HTTP response must be a JSON object")
    return data
```

同步的一次性 JSON 抓取（`tau_coding/update_check.py` 的启动更新检查在用）。三段防御：`raise_for_status()` 把 4xx/5xx 变成异常；`isinstance(data, dict)` 拒绝"合法 JSON 但不是对象"的响应（比如响应是 `[1,2]` 或 `"ok"`）；`timeout` 用强制关键字传——没写超时的网络请求是事故预备役。

## 3. `http_errors.py`（65 行）—— 把错误电报翻译成人话

模块文档字符串：*"Helpers for surfacing safe provider HTTP error details."* 关键词是 **safe**：既不泄密、也不刷屏。

### 3.1 为什么需要这个模块？

厂商的 4xx/5xx 响应体动辄几千字节：可能是一大坨 HTML 错误页、可能包含**请求回显**（把你的 API key 原样打回来）、可能是嵌套很深的 JSON。直接把响应体塞进 `ProviderErrorEvent.message`，后果是终端上刷出半屏乱码、甚至把密钥显示在屏幕上。这个模块的职责：**提炼一句最有用的、可安全展示的描述**。

### 3.2 `provider_http_error_message`（`http_errors.py:12-26`）—— 组装最终文案

```python
def provider_http_error_message(
    *,
    provider_name: str,
    status_code: int,
    body: str,
    model: str | None = None,
) -> str:
    """Return an actionable, secret-free HTTP error message for a provider response."""
    prefix = f"{provider_name} request failed with status {status_code}"
    if model:
        prefix = f"{prefix} for model {model}"
    detail = provider_http_error_detail(body)
    if detail:
        return f"{prefix}: {detail}"
    return prefix
```

产出形如：`Anthropic request failed with status 429 for model claude-sonnet-5: rate limit exceeded`。三段式：**谁失败了（provider_name 来自配置）+ 状态码 + 可选的模型名**，冒号后拼上从 body 提炼的细节；细节提取不到就只留前缀——**宁可信息少，不可信息脏**。

### 3.3 `provider_http_error_detail`（`http_errors.py:29-36`）—— 先 JSON 后原文

```python
def provider_http_error_detail(body: str) -> str:
    """Extract a concise provider-supplied error detail from an HTTP body."""
    parsed = _loads_object(body)
    if parsed is not None:
        detail = provider_error_detail_from_mapping(parsed)
        if detail:
            return detail
    return body.strip()[:_MAX_ERROR_DETAIL_LENGTH]
```

两条路：body 是 JSON → 走结构化提取（下一节）；不是 JSON 或提取为空 → 退化为 `body.strip()[:1000]`——去掉首尾空白、**硬截断到 1000 字符**（`_MAX_ERROR_DETAIL_LENGTH`，`http_errors.py:9`）。截断既防刷屏，也兜底"响应体意外包含敏感长内容"的场景。

### 3.4 `provider_error_detail_from_mapping`（`http_errors.py:39-57`）—— 递归找重点

```python
def provider_error_detail_from_mapping(value: Mapping[str, Any]) -> str:
    """Return the most useful message/code from a provider error object."""
    error = value.get("error")
    if isinstance(error, Mapping):
        message = error.get("message")
        if isinstance(message, str) and message:
            return message
        code = error.get("code")
        if isinstance(code, str) and code:
            return code
    for key in ("message", "detail", "error"):
        detail = value.get(key)
        if isinstance(detail, str) and detail:
            return detail
        if isinstance(detail, Mapping):
            nested = provider_error_detail_from_mapping(detail)
            if nested:
                return nested
    return ""
```

提取优先级是一份"厂商错误格式田野调查"的结晶：

1. **顶层 `error.message`**——OpenAI/Anthropic 的经典格式 `{"error": {"message": "..."}}`；
2. **`error.code`**——有些厂商只给错误码；
3. **顶层的 `message`/`detail`/`error` 字段**——其他格式兜底；且 `error` 若又是字典，就**递归调用自己**下钻一层（`http_errors.py:53-56`）。

每个取值都有 `isinstance(x, str) and x` 双重检查（是字符串且非空）——**零信任**：厂商返回 `{"error": {"message": 123}}` 这种类型跑偏的 JSON 也不会让数字混进文案。`isinstance(x, Mapping)` 而不是 `isinstance(x, dict)` 也是同一思路：任何映射类型（比如 `MappingProxyType` 或其他 Mapping 子类）都认，检查面更宽。

递归这里值得停一下：函数在 `for` 循环里调用**它自己**。初学者可运行的对照实验：

```python
from tau_ai.http_errors import provider_error_detail_from_mapping

print(provider_error_detail_from_mapping(
    {"error": {"message": "quota exceeded"}}))          # quota exceeded（第一优先级）
print(provider_error_detail_from_mapping(
    {"detail": {"error": {"code": "insufficient_quota"}}}))  # insufficient_quota（递归下钻两层）
print(provider_error_detail_from_mapping({"foo": 1}))   # ""（什么都找不到 → 空串）
```

第三行展示了返回 `""` 而非 `None` 的选择：调用方 `if detail:` 一个判断通吃"没找到"和"找到了"，少一种分支（loop 篇讲过"空用空序列表达"的同款取舍）。

### 3.5 `_loads_object`（`http_errors.py:60-65`）—— EAFP 收尾

```python
def _loads_object(value: str) -> Mapping[str, Any] | None:
    try:
        parsed = loads(value)
    except JSONDecodeError:
        return None
    return parsed if isinstance(parsed, Mapping) else None
```

"先干，出事再说"（EAFP：Easier to Ask Forgiveness than Permission）——直接 `loads`，炸了 `JSONDecodeError` 就返回 None。对比 LBYL（先判断"这字符串像不像 JSON"再解析）的写法，EAFP 既没有误判风险也没有性能浪费。坏 JSON → None、非字典 → None，两个"不认识"统一成一个 `None`，上层不用区分失败原因。

## 4. `retry.py`（62 行）—— 退避、进度事件、可打断的睡眠

模块文档字符串：*"Shared retry helpers for provider adapters."* 两个常量 + 三个函数，是适配器重试循环的全部"后勤"。

### 4.1 `retry_delay_seconds`（`retry.py:15-20`）—— 指数退避公式

```python
RETRY_POLL_SECONDS = 0.05        # 睡眠分片粒度（4.3 节用）
RETRY_BASE_DELAY_SECONDS = 0.25  # 退避基数

def retry_delay_seconds(attempt: int, *, max_delay_seconds: float) -> float:
    """Return an exponential retry delay capped by provider config."""
    if max_delay_seconds <= 0:
        return 0.0
    base_delay = min(RETRY_BASE_DELAY_SECONDS, max_delay_seconds)
    return float(min(max_delay_seconds, base_delay * (2**attempt)))
```

公式：`min(cap, 0.25 × 2^attempt)`。逐行拆：

- `max_delay_seconds <= 0` → 返回 `0.0`：配置把封顶设为 0 表示"重试但别等"（立刻重试）；
- `base_delay = min(0.25, cap)`：**基数先压进上限**——如果用户配了 0.1 秒的封顶，不加这行首次退避就会是 0.25 秒、首试即超限；
- `2**attempt`：`**` 是幂运算符，attempt=0 → 1，attempt=1 → 2，attempt=2 → 4……失败次数翻倍等待，给厂商喘息时间，这是**指数退避（exponential backoff）**——重试策略的行业标准，因为突发故障往往是"再等一会儿就好"，等比拉长间隔能以最少尝试次数跨过故障窗口。

代入表格（`max_delay_seconds=1.0`，即默认配置）：

| attempt（0 基） | 2**attempt | 0.25 × 2**attempt | 封顶后 |
|---|---|---|---|
| 0（第 1 次失败） | 1 | 0.25s | 0.25s |
| 1（第 2 次失败） | 2 | 0.5s | 0.5s |
| 2（第 3 次失败） | 4 | 1.0s | 1.0s（恰好顶到 cap） |
| 3+（默认 max_retries=2 时已不再重试） | 8 | 2.0s | 1.0s（cap 生效） |

`float(...)` 是显式类型收口：`min` 混用 int/float 时结果类型依赖操作数，包一层 `float` 保证签名承诺的返回类型。

### 4.2 `provider_retry_event`（`retry.py:23-43`）—— 0 基与 1 基的换算

```python
def provider_retry_event(
    *, attempt: int, max_retries: int, delay_seconds: float,
    reason: str, data: dict[str, JSONValue] | None = None,
) -> ProviderRetryEvent:
    """Build a provider-neutral retry progress event."""
    next_attempt = attempt + 2
    max_attempts = max_retries + 1
    delay_suffix = f" in {delay_seconds:g}s" if delay_seconds else ""
    return ProviderRetryEvent(
        attempt=next_attempt,
        max_attempts=max_attempts,
        delay_seconds=delay_seconds,
        message=(f"Retrying provider request {next_attempt}/{max_attempts} after {reason}{delay_suffix}."),
        data=data,
    )
```

最有教学价值的是两个换算：

- **`next_attempt = attempt + 2`**：适配器循环里的 `attempt` 是 0 基的"刚失败的是第几次尝试"（第一次失败时 attempt=0）。事件要给人看："正在发起第几次尝试"。刚失败的是第 1 次（0 基 0），接下来重试的是第 2 次——所以显示值 = 0 基值 + 2。**机器内部从 0 数，人类习惯从 1 数**，这个 +2 就是两个世界的换算桥（第一次失败时：0+2=2，"Retrying provider request 2/3"）；
- **`max_attempts = max_retries + 1`**：`max_retries=2` 表示"额外再试 2 次"，总尝试次数 = 首发 1 次 + 重试 2 次 = 3。分母也是给人看的，用 1 基口径。

`{delay_seconds:g}` 是格式化小语法：`%g`/`:g` 会**自动去掉无意义的零**——0.25 显示 `0.25`，2.0 显示 `2`。事件文案里不出现 "2.0s" 这种略啰嗦的写法。

这里再次出现"错误/进度即事件"（包导读篇 3.5 节）：重试不是静默发生的——每次重试都向下游发一个 `ProviderRetryEvent`，UI 得以显示"Retrying provider request 2/3 after HTTP 429 in 0.25s."。用户看得见系统在自救，而不是以为卡死了。

### 4.3 `wait_for_retry`（`retry.py:46-62`）—— 协作式取消的第二次亮相

```python
async def wait_for_retry(
    delay_seconds: float,
    *,
    signal: CancellationToken | None,
) -> bool:
    """Sleep before a retry while allowing cancellation to interrupt backoff."""
    if delay_seconds <= 0:
        return signal is None or not signal.is_cancelled()

    remaining = delay_seconds
    while remaining > 0:
        if signal is not None and signal.is_cancelled():
            return False
        step = min(RETRY_POLL_SECONDS, remaining)
        await sleep(step)
        remaining -= step
    return signal is None or not signal.is_cancelled()
```

问题：退避要睡 1 秒，用户在 0.3 秒时按了 Esc——难道要睡满 1 秒才响应？`await asyncio.sleep(1)` 一旦开始，中间没有任何检查点。解法：**把长睡眠切成 50ms 一片的小睡**（`RETRY_POLL_SECONDS = 0.05`），每片醒来先看取消牌：

```
睡 1.0s（默认最大退避）
┌────┬────┬────┬────┬ … ────┐
│50ms│50ms│50ms│50ms│      50ms│   ← 每片之间看一眼 signal
└────┴────┴────┴────┴ … ────┘
  ↑ Esc 按下 → 最多 50ms 后就在这里停下
```

- `step = min(0.05, remaining)`：最后一片可能不足 50ms，保证总时长精确、不多睡；
- 返回 `False` = "等待期间被取消，别重试了"；`True` = "睡完了且没被取消，可以重试"；
- 两个出口（`delay <= 0` 的快速路径和循环结束）都要做同样的取消确认——**哪怕不用等，也要看一眼牌子**，否则"0 秒重试"会绕过取消检查；
- `signal is None or not signal.is_cancelled()`：没给令牌 = 永不取消（`or` 短路：左边为真就不看右边）。

这正是包导读篇说的协作式取消——第 4 篇的 `SimpleCancellationToken` 立牌，这里回头看牌。50ms 分片意味着取消响应延迟最多 50ms，而 50ms 的空转代价可以忽略不计：**用极小的轮询代价换来可打断性**，是 asyncio 里"可取消的长等待"的标准手法。

## 5. 串起来：一次 429 的完整时间线

把四个文件接回真实的消费方。anthropic 适配器的重试信封（`anthropic.py:83-111`）长这样：

```python
attempt = 0
while True:
    ...
    if response.status_code >= 400:
        ...
        if self._should_retry(attempt, status_code=response.status_code):
            delay = retry_delay_seconds(attempt, max_delay_seconds=self._config.max_retry_delay_seconds)
            yield provider_retry_event(attempt=attempt, max_retries=self._config.max_retries,
                                       delay_seconds=delay, reason=f"HTTP {response.status_code}", data={...})
            attempt += 1
            if not await wait_for_retry(delay, signal=signal):
                return                    # ← 等待被取消：安静退出，不发错误事件
            continue                      # ← 睡醒了：回到 while 顶部再战
        yield ProviderErrorEvent(message=provider_http_error_message(...), data={...})
        return                            # ← 不可重试：错误即事件，流到此为止
```

时刻表演算（默认配置 `max_retries=2`、`max_retry_delay_seconds=1.0`，厂商返回 429，用户中途按 Esc）：

| 时刻 | 发生什么 | 涉及代码 |
|---|---|---|
| T0 | 适配器发出第 1 次请求，厂商返回 **429** | 适配器（第 6/11 篇） |
| T1 | `_should_retry(0, 429)` → True（429 在可重试集合里，且 0 < max_retries） | 适配器 `_should_retry` |
| T2 | `retry_delay_seconds(0, max_delay_seconds=1.0)` → **0.25s** | `retry.py:15-20` |
| T3 | `provider_retry_event(...)` 产出事件 → 下游 UI 显示 *"Retrying provider request 2/3 after HTTP 429 in 0.25s."* | `retry.py:23-43` |
| T4 | `wait_for_retry(0.25, signal=…)` 开始分片睡眠（5 片 × 50ms） | `retry.py:46-62` |
| T5 | 用户按 Esc → `signal.cancel()` 立牌 | harness 篇第 8 节 |
| T6 | 某一片醒来发现 `is_cancelled()` → 返回 **False** → 适配器 `return`，事件流安静结束 | `retry.py:57-58` + `anthropic.py:109-110` |
| T7 | `_run` 的 finally 看到令牌被取消过 → 修复转录、复位标志（harness 篇第 10.3/14 节） | harness |

若用户**没有**按 Esc，则 T6 变成：睡满 0.25s 返回 True → `continue` → 第 2 次请求（attempt 已 +1）……直到成功、重试额度用尽（此时 `_should_retry` 返回 False，走 `provider_http_error_message` 组装的 `ProviderErrorEvent`，`http_errors.py:12-26`）或流正常完成。

## 与第 6 篇的衔接备注

`anthropic-module-explained.md`（系列第 6 篇）写作时重心在 SSE 解析与翻译层，未展开 `retry.py`/`http_errors.py`/`http.py` 这三个共享模块（文中"指数退避""重试循环"对应的实现即本篇第 2/3/4 节），且部分行号与当前代码有 1–2 行漂移。**重试、错误消息、代理归一化的权威讲解以本篇为准**；SSE 逐行解析仍以第 6 篇为准。

## 值得记住的 Python 知识点小结

- **`@contextmanager`**：用生成器函数实现 with 语义——yield 前是进门、yield 处是块体、finally 里是出门。
- **`raise ... from exc`**：把内部异常翻译成领域语言的同时保留因果链（"direct cause of"）。
- **错误消息即文档**：每条报错带上出事的名字（缺失的变量名、越界的字段名），用户不用猜。
- **参数化常量**：连环境变量名都提成参数，一份逻辑服务多家厂商的命名约定。
- **边界归一化**：`rstrip("/")` 在入口处统一格式，后续代码永远只见一种写法。
- **缺省放行三段式**：未设置→默认值；解析失败→报错；范围非法→报错——环境变量校验的固定模板。
- **EAFP**：先 `loads` 再接 `JSONDecodeError`，好过先猜后做；坏输入统一收敛为 `None`。
- **`isinstance(x, Mapping)`**：按抽象基类收窄类型，比认死 `dict` 更宽容。
- **递归下钻**：在 `for` 循环里调用自己处理嵌套结构，找最深处的有效字段。
- **指数退避** `min(cap, base × 2**attempt)`：失败越多次等越久；基数要先压进上限。
- **0 基/1 基换算**：机器从 0 数、人从 1 数，`attempt + 2`、`max_retries + 1` 是两座小桥。
- **分片睡眠**：长 `sleep` 切成 50ms 小片、片间查取消牌——用微小轮询代价换可打断性。
- **`:g` 格式化**：`2.0` 显示成 `2`，事件文案不拖泥带水。
- **`**kwargs` 转发**：包装函数只加自己的料（归一化环境），其余配置原样递给底层。

收个尾。四个文件加起来 331 行，没有一行属于"某个厂商"，却决定了所有厂商请求的生死节奏：env.py 决定**起点**（配置从哪来、错了怎么喊），http.py 决定**通道**（客户端怎么建、代理怎么兼容），http_errors.py 决定**败相**（失败时用户看到什么），retry.py 决定**韧度**（摔倒了隔多久、怎么爬起来、被叫停时怎么躺下）。第 11 篇起进入五个厂商适配器，你会发现它们的开场几行都是同一段话——`_get_client` 调 `create_async_client`，`_should_retry` 配一组状态码，重试循环里调本篇的三个函数。基础设施铺好了，适配器只剩"翻译"这一件事可做。
