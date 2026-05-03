---
name: python-pep-docstring
description: >-
  Write, complete, or repair Python docstrings so they follow PEP 257 conventions
  and stay faithful to the code. Use this skill whenever Python modules, classes,
  functions, methods, exceptions, or public APIs are created, edited, refactored,
  or reviewed and the result would benefit from adding or updating docstrings.
  Trigger even when the user only says "补 docstring", "写文档字符串", "document this function",
  "完善 Python 注释", "补 API 文档", or asks for cleanup/refactoring on Python code where
  missing or stale docstrings would leave the work incomplete.
---

# Python PEP Docstring

为 Python 代码编写、补全和修正文档字符串，核心目标是：符合 PEP 257，准确反映实现，并尽量贴合仓库现有的 docstring 风格。

## Why This Matters

docstring 的价值不在于把代码再复述一遍，而在于帮助调用方快速理解行为边界、输入约束、返回语义和错误条件。写错或写空都比不写更糟，因为调用方会相信它。

PEP 257 提供了稳定的基础约定：统一的引号形式、简洁的摘要行、清晰的多行结构，以及对模块、类、函数文档字符串的基本期望。遵守这些规则可以让文档更一致，也更容易被人和工具消费。

## Workflow

### Step 1: Inspect Before Writing

在动手写 docstring 之前，先做最小必要的上下文检查：

- 阅读目标函数、类、模块或方法的实际实现，而不是只看名称
- 查看同文件或同目录中的现有 docstring 风格
- 判断仓库是否已经稳定使用某种方言，例如 Google、NumPy 或 reST
- 区分公开 API 和内部辅助逻辑，避免机械地给所有对象都补文档

如果实现本身含糊不清，不要靠猜测补完文档；先继续读代码，必要时把歧义反馈给用户。

### Step 2: Decide Whether a Docstring Is Needed

默认优先为这些对象写 docstring：

- 公开模块
- 公开类
- 公开函数和方法
- 自定义异常类型
- 语义复杂、带副作用、边界条件多的内部辅助函数

通常可以跳过这些对象，除非仓库已有明确约定或用户明确要求：

- 明显只在局部使用的极小私有辅助函数
- 仅做简单字段透传的样板访问器
- 测试中一次性的内联 helper
- 语义完全由名称和类型注解决定的平凡实现

判断标准不是“能不能写”，而是“写出来后是否真的减少理解成本”。

### Step 3: Follow PEP 257 as the Baseline

无论最终采用哪种细分风格，都先满足这些基础规则：

- 使用三重双引号
- 单行 docstring 足够短时保持单行
- 摘要句放在第一行，简洁、具体，通常以句号结束
- 为函数和方法优先使用命令式摘要，例如 `Return ...`、`Build ...`、`Load ...`
- 多行 docstring 使用“摘要行 + 空行 + 详细说明”的结构
- 多行 docstring 的结束引号单独成行
- 不要重复函数签名，也不要把类型注解原样再抄一遍

好的 docstring 应该解释行为、语义和边界，而不是把参数名翻译成自然语言。

### Step 4: Preserve the Repository's Existing Dialect

PEP 257 解决的是基础约定，不强制参数区块语法。处理时按下面的优先级：

1. 如果仓库已经稳定使用 Google、NumPy 或 reST 风格，延续该风格
2. 如果项目里没有明确方言，且对象语义简单、行为直观，优先写简洁的 PEP 257 风格 prose docstring
3. 如果函数或方法逻辑较复杂，或者调用方无法从名称和签名一眼看出行为，默认优先使用结构化格式：摘要或简短描述后，按需要补 `Args`、`Returns`、`Raises`、`Yields`、`Attributes`

目标是减少风格漂移，而不是把整个仓库硬切到某一种模板。

### Step 4.5: Prefer Structured Sections for Complex Behavior

遇到下面这些情况时，尽量不要只写一小段 prose，而要优先采用结构化区块：

- 参数含义依赖上下文，不是看名字就能明白
- 返回值有多种形态、包含状态信息，或语义不够直观
- 存在显式异常路径、容错分支或权限/状态校验
- 函数有副作用、缓存行为、惰性求值、重试、回退或隐式约束
- 方法会修改对象内部状态，或其前置条件、后置条件并不明显

在这类场景下，推荐的默认组织方式是：

- 第一行写摘要句
- 如有必要，用一个简短描述段说明整体行为和关键约束
- 用 `Args` 写清输入语义，而不是只复述参数名
- 用 `Returns` 说明返回值含义；没有返回值时不要硬写
- 只要异常路径属于调用约定的一部分，就写 `Raises`

这样做的目的不是让 docstring 变长，而是让复杂行为能被快速扫描和可靠理解。

### Step 5: Keep the Docstring Honest

写 docstring 时，始终以实现为准：

- 只记录代码实际会做的事
- 明确说明重要副作用、状态变化、I/O、网络行为或缓存行为
- 返回 `None`、惰性求值、生成器产出、可变参数被就地修改时，要写清楚
- 只有当异常是调用约定的一部分时，才显式记录 `Raises`
- 不要虚构默认值、边界条件或未来计划中的行为
- 代码逻辑变了，docstring 也要同步更新

如果一个 docstring 与实现冲突，优先修正文档，而不是想办法解释冲突。

## Quality Bar

提交前快速自检：

- 摘要句能否单独成立并说明对象用途
- 是否避免了“参数 X”“返回 Y”这类空洞复述
- 是否和函数签名、类型注解、返回路径保持一致
- 多行结构是否包含正确的空行和收尾格式
- 对于复杂或不直观的函数/方法，是否优先使用了带描述段和 `Args`/`Returns`/`Raises` 的结构化格式
- 是否保留了仓库原有的 docstring 方言

## Output Expectations

当你在代码中新增或修改 docstring 时：

1. 只改动与当前任务相关、确实需要修正的 docstring
2. 保持措辞紧凑，避免空泛形容词和营销化语言
3. 如果现有 docstring 方言明确，遵循它；如果没有，则对简单对象使用最小充分的 PEP 257 风格，对复杂对象优先使用结构化格式
4. 当实现含糊或行为无法确认时，继续检查代码，不要补写猜测性的描述
5. 如果用户要求批量补全 docstring，先识别哪些对象真正值得补，而不是机械全覆盖

## Examples

**Example 1: 简单函数使用单行 docstring**

Input:

```python
def slugify(name: str) -> str:
    return name.strip().lower().replace(" ", "-")
```

Output:

```python
def slugify(name: str) -> str:
    """Return a URL-friendly slug for name."""
    return name.strip().lower().replace(" ", "-")
```

**Example 2: 复杂行为优先使用结构化格式**

Input:

```python
def load_profile(user_id: str, include_deleted: bool = False) -> Profile:
    profile = repository.get(user_id)
    if profile.deleted and not include_deleted:
        raise KeyError(user_id)
    return profile
```

Output:

```python
def load_profile(user_id: str, include_deleted: bool = False) -> Profile:
    """Load a profile from the repository.

    Return the stored profile for `user_id`.

    Args:
        user_id: Identifier of the profile to load.
        include_deleted: Whether deleted profiles are allowed to be returned.

    Returns:
        The stored profile.

    Raises:
        KeyError: If the profile is deleted and deleted records are not allowed.
    """
    profile = repository.get(user_id)
    if profile.deleted and not include_deleted:
        raise KeyError(user_id)
    return profile
```

**Example 3: 已有结构化方言时延续项目风格**

Input:

```python
def parse_window(raw: str) -> tuple[int, int]:
    start, end = raw.split(":", maxsplit=1)
    return int(start), int(end)
```

Output:

```python
def parse_window(raw: str) -> tuple[int, int]:
    """Parse a start:end window string.

    Args:
        raw: Window string encoded as `start:end`.

    Returns:
        A pair of inclusive integer bounds.

    Raises:
        ValueError: If `raw` cannot be parsed into two integers.
    """
    start, end = raw.split(":", maxsplit=1)
    return int(start), int(end)
```

这里的重点不是把所有 docstring 都模板化，而是把结构化格式优先用于复杂或不直观的逻辑；当仓库已经这样写时，更要继续保持一致。
