---
name: pythonic-porting
description: >-
  Port, translate, or rewrite code from other languages into idiomatic Python while
  preserving the original behavior. Use this skill whenever the user wants to convert
  Java, JavaScript, TypeScript, C, C++, C#, Go, Rust, PHP, Kotlin, or similar code to
  Python and expects the result to feel native to Python rather than mechanically copied
  from the source language. Trigger on requests like "转成 Python", "翻译成 Python",
  "rewrite this in Python", "port this Java code", "用 Python 改写", "pythonic 重写",
  or when the user wants slices, generators, comprehensions, context managers, standard
  library utilities, or other Python-specific constructs used in place of source-language
  loops, indexing, or boilerplate.
argument-hint: '[optional: source language, file, or conversion goal]'
---

# Pythonic Porting

把其他语言的实现迁移到 Python 时，核心目标不是逐行保留原写法，而是在不改变可观察行为的前提下，把结果改写成更符合 Python 习惯、更易维护、通常也更高效的实现。

## Why This Matters

机械翻译最常见的问题，是把源语言的循环、索引、状态变量和样板控制流原封不动搬到 Python。这样虽然“看起来对上了”，但结果通常不够 Pythonic，可读性差，也错过了 Python 自带的表达能力和标准库优势。

好的迁移应该保留语义，而不是保留表面结构。调用方在意的是行为一致、边界正确、错误路径合理，而不是 Python 代码里还残留着 Java 或 C++ 的影子。

## When to Use

- 用户要求把其他语言代码转成 Python
- 用户要求“按 Python 风格重写”现有跨语言移植结果
- 用户明确提到希望使用切片、生成器、推导式、上下文管理器或标准库工具
- 当前 Python 代码明显带有源语言迁移痕迹，例如过度索引循环、手工状态累加、样板资源管理

## Workflow

### Step 1: Recover Behavior Before Rewriting Syntax

先理解源代码在做什么，再决定 Python 里应该怎么写：

- 识别输入、输出、副作用和异常路径
- 区分核心算法与源语言特有样板
- 记录必须保持的边界行为，例如空输入、溢出语义、顺序稳定性、短路行为、可变状态
- 如果源代码里有资源管理、锁、流式处理、惰性求值、回调或并发语义，优先确认这些语义，而不是急着翻译语法

如果行为本身不清楚，继续读上下文；不要靠猜测做“看起来像 Python”的改写。

### Step 2: Translate Intent, Not Surface Form

迁移时默认优先保留这些东西：

- 可观察行为
- 数据流和状态转换的真实语义
- 重要复杂度约束
- 调用约定和错误约定

迁移时默认不保留这些东西，除非它们本身就是需求的一部分：

- 源语言的循环外形
- 多余的索引变量
- 手工 temporary 变量链
- 源语言风格的 getter/setter 样板
- 为了规避源语言限制而写出的冗长控制流

目标是让结果像“本来就是 Python 写的”，而不是“另一门语言的 Python 口音版本”。

### Step 3: Prefer Pythonic Constructs When They Clarify Intent

看到下面这些模式时，优先考虑 Python 的原生表达方式：

- 简单映射或过滤循环，可改为列表、集合、字典推导式或生成器表达式
- 基于区间和子序列的处理，可改用切片而不是手工索引递增
- 只在遍历时需要下标时，优先用 `enumerate()` 而不是 `range(len(...))`
- 成对遍历多个序列时，优先用 `zip()`
- 布尔聚合和求和类逻辑，优先用 `any()`、`all()`、`sum()`、`min()`、`max()`
- 字符串累加循环，优先改为 `''.join(...)`
- 显式 contains 循环，优先考虑集合或字典查找
- 手工资源关闭或异常清理，优先改为 `with` 上下文管理器
- 仅按需消费结果时，优先考虑生成器，而不是先构造完整列表

但不要为了“更像 Python”而堆叠炫技语法。表达更清楚才是首要目标。

### Step 4: Use the Standard Library Before Rebuilding Utilities

如果 Python 标准库已经提供了稳定工具，优先用它，而不是照搬源语言辅助逻辑：

- 计数和分组：`collections.Counter`、`defaultdict`
- 双端队列和队列语义：`deque`
- 堆和优先队列：`heapq`
- 有序插入和二分：`bisect`
- 迭代器拼装：`itertools`
- 路径处理：`pathlib`
- 缓存：`functools.lru_cache`
- 数据载体：`dataclasses`
- 文本和模式匹配：`re`

只有当标准库方案会损害可读性、约束不匹配，或原需求明确禁止时，才手写替代实现。

### Step 5: Improve Performance Only When It Supports the Port

性能优化应建立在语义正确之上，并且优先选那些同时提升可读性的 Python 写法：

- 用集合查重或成员判断，避免重复线性扫描
- 用生成器串联消费流程，避免不必要的中间列表
- 用推导式和内建函数替代简单 append 循环
- 用切片、解包和内建序列操作替代手工逐元素搬运
- 避免把源语言中的微优化习惯生硬带进 Python

如果“更高性能”的写法明显损害可读性，或者引入不必要的 Python 技巧，优先保留清晰实现。性能优化是服务于 Python 代码质量，不是压过可维护性。

### Step 6: Preserve Python Conventions Around APIs and Data Models

迁移后的 Python 代码还应符合 Python 项目的一般约定：

- 命名采用 snake_case，类名采用 CapWords
- 优先使用异常而不是错误码分支，前提是这不改变外部约定
- 合适时返回迭代器、元组、字典或 dataclass，而不是机械模拟源语言对象接口
- 避免无意义的私有包装层和 ceremony-heavy 设计
- 如果仓库已有类型注解、日志、异常、模块组织约定，遵循现有模式

### Step 7: Validate Against the Source Semantics

完成迁移后，回头检查这些点：

- 空输入、单元素、重复元素、异常输入等边界是否一致
- 返回值类型和语义是否与原逻辑一致
- 副作用和状态变化是否被保留或被明确替换
- 时间复杂度和空间复杂度是否没有意外恶化
- 是否仍有明显“源语言语法痕迹”残留在 Python 中

## Conversion Heuristics

优先考虑这些常见替换：

- `for (int i = 0; i < n; i++)` 风格循环 -> 直接遍历、`enumerate()`、切片或推导式
- 手工构造新数组 -> 列表推导式、生成器表达式或切片
- 手工过滤 -> 推导式或 `filter()`，优先选更清晰的一种
- 手工 reduce/accumulate -> `sum()`、`any()`、`all()`、`max()`、`min()` 或必要时 `functools.reduce`
- 文件/连接显式 open-close -> `with`
- 明显的 POJO/DTO 样板 -> `dataclass`
- getter/setter 驱动的数据对象 -> 直接属性、`property` 或更简单的数据模型

## Quality Bar

提交前快速自检：

- 这段 Python 是否仍然像源语言在“套 Python 语法”
- 是否在不改变行为的前提下消除了明显样板
- 是否优先使用了切片、生成器、推导式、上下文管理器和标准库，而不是手写等价样板
- 是否避免了为了 Pythonic 而过度压缩代码
- 是否保留了项目现有的代码风格和 API 约定

## Output Expectations

处理跨语言转 Python 任务时：

1. 优先保证行为等价，再做 Pythonic 重写
2. 不要机械保留源语言控制流、变量布局和样板结构
3. 只在真正更清楚或更合适时使用 Python 特有语法和标准库
4. 如果存在更符合 Python 习惯且通常更高效的表达，优先采用它
5. 当性能与可读性冲突时，默认优先清晰、自然、易维护的 Python 写法，除非用户明确要求极致性能

## Examples

**Example 1: 用切片和推导式替代手工索引循环**

Input:

```javascript
function everyOther(items) {
  const result = [];
  for (let i = 0; i < items.length; i += 2) {
    result.push(items[i]);
  }
  return result;
}
```

Output:

```python
def every_other(items: list[str]) -> list[str]:
    return items[::2]
```

**Example 2: 用生成器和内建函数替代样板累积逻辑**

Input:

```java
int countPositive(List<Integer> values) {
    int count = 0;
    for (int value : values) {
        if (value > 0) {
            count++;
        }
    }
    return count;
}
```

Output:

```python
def count_positive(values: list[int]) -> int:
    return sum(1 for value in values if value > 0)
```

**Example 3: 用上下文管理器替代显式资源清理**

Input:

```go
func ReadFirstLine(path string) (string, error) {
    file, err := os.Open(path)
    if err != nil {
        return "", err
    }
    defer file.Close()

    scanner := bufio.NewScanner(file)
    if scanner.Scan() {
        return scanner.Text(), nil
    }
    return "", scanner.Err()
}
```

Output:

```python
from pathlib import Path


def read_first_line(path: str) -> str:
    with Path(path).open() as file_obj:
        return file_obj.readline().rstrip("\n")
```

重点不是把每个 `for` 都改成推导式，而是在保持原行为逻辑的前提下，主动消除源语言痕迹，让结果更像自然的 Python。