---
name: git-auto-commit
description: >-
  Automatically analyze working directory changes, split them into atomic commits,
  generate Conventional Commit messages, and commit to the local git repository.
  Use this skill whenever the user wants to commit code, auto commit, submit changes,
  提交代码, 自动提交, git提交, 暂存并提交, stage and commit, batch commit,
  or asks to "commit everything" / "把改动提交了" / "帮我提交一下".
  Also use when the user has made multiple unrelated changes and wants them committed properly,
  or when the user says things like "commit my work", "save my progress to git",
  "把这些改动分开提交". Even if the user doesn't explicitly mention atomic commits,
  this skill should be used for any local git commit operation to ensure quality.
user-invocable: true
argument-hint: '[optional: description of what was changed, or which files to commit]'
---

# Git Auto Commit

自动分析工作目录变更，按原子性原则拆分为独立提交，生成符合 Conventional Commits 规范的提交信息，并执行本地 git commit。

## 核心理念

好的版本历史是一本可读的变更日志。每条提交应该表达一个完整且独立的意图——这就是原子性。原子提交让 `git log`、`git bisect`、`git revert` 都变得可靠，也让代码审查者能逐条理解变更脉络。

本 skill 的目标不只是"把代码提交了"，而是帮助用户建立高质量的提交历史。

## When to Use

- 用户想提交代码到本地 git 仓库
- 用户做了一批修改，希望自动拆分成合理的提交
- 用户说"帮我提交"、"commit 一下"、"把改动提交了"
- 用户完成了一个功能或修复，想保存进度
- 用户希望确保提交信息规范
- 用户希望一次操作完成 stage + commit

## Procedure

### Step 1: 收集变更信息

首先执行以下命令获取当前仓库状态：

```bash
git status
```

```bash
git diff
```

```bash
git diff --cached
```

如果当前仓库还没有任何提交（例如刚执行完 `git init`），将它视为**空仓库 / unborn HEAD** 场景：

- 可以用 `git rev-parse --verify HEAD` 判断；若命令失败，说明当前还没有首个提交
- `git log --oneline -20` 可能失败，此时跳过提交风格比对，并在后续提交信息中直接使用清晰、具体的 Conventional Commit 风格标题
- 不要假设 `HEAD` 可被 reset；后续如果需要清空暂存区，要使用适用于 unborn HEAD 的做法，而不是无条件执行 `git reset HEAD`

如果存在未跟踪的新文件，还需查看其内容以判断归属：

```bash
git diff --no-index /dev/null <new-file>
```

同时检查仓库的提交历史风格，以保持一致性：

```bash
git log --oneline -20
```

如果 `git log --oneline -20` 因为仓库尚无提交而失败，将其视为正常情况继续，不要把它当成错误中断流程。

收集到的信息用于后续分析。如果工作目录没有任何变更（working tree clean 且暂存区为空），告知用户并结束。

### Step 2: 审查已暂存的变更

如果 `git diff --cached` 显示暂存区中已有内容，在做任何其他操作之前，先对这些已暂存的变更进行原子性和规范性审查。这一步的意义在于：用户（或工具）可能已经手动 `git add` 了一些文件，但这些暂存内容未必构成一个合理的原子提交。提前拦截比提交后再修正成本低得多。

#### 审查要点

对已暂存内容逐项检查：

1. **单一意图**：暂存的所有文件是否服务于同一个目的？如果混入了不相关的改动（比如同时暂存了一个 bug 修复和一个新功能），则不符合原子性。
2. **完整性**：是否遗漏了应该一起提交的文件？例如功能代码已暂存但配套测试还在工作区中未暂存。
3. **无多余内容**：是否误暂存了不应提交的文件（临时文件、调试代码、IDE 配置等）。

#### 审查结果处理

**如果已暂存的内容符合原子性规范：**

- 优先提交这些已暂存内容——不要 `git reset` 它们
- 直接跳到 Step 4 为其生成 commit message
- 提交完成后，如果工作区中还有未暂存的变更，再回到 Step 3 对剩余变更进行分析和规划

**如果已暂存的内容不符合规范：**

向用户报告问题并建议取消暂存，格式如下：

```
⚠️ 暂存区审查未通过

当前暂存的内容存在以下问题：
- [具体问题描述，例如：暂存区混合了 bug 修复(src/api/handler.ts)和新功能(src/features/export.ts)，不满足单一意图原则]

建议：取消当前暂存 (git reset HEAD)，由本工具重新按原子性原则规划提交。

是否取消暂存并重新规划？
```

等待用户确认。如果用户同意：

- 常规仓库：执行 `git reset HEAD` 清空暂存区，然后进入 Step 3 对全部变更重新分析
- 空仓库 / unborn HEAD：不要执行 `git reset HEAD`；优先使用 `git rm --cached -r .` 清空索引，再按新的提交计划重新 `git add` 目标文件

如果用户坚持按当前暂存内容提交，尊重用户意愿并在提交信息正文中注明。

### Step 3: 分析变更并规划原子提交

这是最关键的步骤。拿到所有变更后，需要将它们按**意图**分组，而不是按文件分组。

#### 原子性判断原则

一个原子提交应该满足：

1. **单一意图**：这次提交在做一件事——新增一个功能、修复一个 bug、重构一处结构、更新一段文档
2. **自洽完整**：提交后代码可编译、可运行、测试可通过（不引入已知的中间破损状态）
3. **可独立理解**：看这条提交的 diff，不需要参考其他提交就能明白发生了什么
4. **可独立回滚**：如果需要 revert 这条提交，不会意外影响其他无关变更

#### 分组策略

按以下逻辑对变更进行分组：

- **功能代码 + 配套测试** → 同一个提交（它们服务于同一个意图）
- **功能代码 + 配套文档更新** → 同一个提交（如果文档是为该功能而更新的）
- **独立的 bug 修复** → 单独提交
- **纯重构（不改变行为）** → 单独提交
- **纯格式化 / lint 修正** → 单独提交（不要和逻辑变更混在一起）
- **依赖更新** → 单独提交
- **配置变更** → 根据是否服务于某个功能决定是单独还是合并
- **不相关的多个功能** → 拆成多个提交

详细的拆分指南见 [atomic commit guide](./references/atomic-commit-guide.md)。

#### 特殊情况处理

- 如果所有变更服务于同一个意图，就做一个提交，不要强行拆分
- 如果用户明确说"合成一个提交"，尊重用户意愿，但在正文中说明包含的子改动
- 如果变更之间有依赖关系（比如先重构再加功能），按依赖顺序排列提交
- 如果同一文件中混入多个意图的改动，优先判断是否真的值得拆分；不要为了追求“更原子”而引入半自动、不可执行的计划

#### 同一文件混合改动的 fallback

这是自动化里最容易失败的场景。默认按以下顺序处理：

1. **优先不拆同一文件**：如果文件内的大多数改动明显服务于一个主意图，就把整个文件归入该提交，并在提交计划里说明原因
2. **拆分收益不高时不要硬拆**：如果拆分只会制造复杂交互，而不会明显提升可读性或可回滚性，就保留为一个更大的原子提交
3. **只有在确有必要且用户愿意配合时，才建议人工拆分**：此时明确告诉用户是哪个文件、哪两类改动冲突、推荐使用 `git add -p` 手动拆分

不要把“需要交互式 patch”当成默认路径。自动化流程的默认目标应是产出一个可执行、可完成的提交计划，而不是把最难的部分留给用户收尾。

### Step 4: 向用户展示提交计划

在执行任何 git 操作之前，先判断这次提交属于哪种风险级别：

- **低风险**：所有变更明显属于一个意图，只需要生成 1 个提交，且不需要 reset 暂存区、不需要人工拆分文件
- **高风险**：需要拆成多个提交，或需要清空/重构暂存区，或遇到同一文件混合改动、命令失败、异常仓库状态

低风险场景可以直接执行提交，然后在结果里回报本次采用的提交信息和依据；不要为了“帮我提交一下”这种明确授权的请求额外增加一轮确认。

高风险场景必须先向用户展示提交计划。格式如下：

```
📋 提交计划（共 N 个提交）

提交 1: feat(auth): implement JWT token validation
  - src/auth/jwt.ts (modified)
  - src/auth/jwt.test.ts (new)
  - src/types/auth.ts (modified)

提交 2: fix(api): return 404 for missing resources
  - src/api/handlers.ts (modified)

提交 3: chore(deps): upgrade express to 4.19
  - package.json (modified)
  - package-lock.json (modified)

是否按此计划提交？
```

等待用户确认后再继续。如果用户要求调整（合并某些提交、修改信息、调整顺序），按用户要求修改计划。

如果低风险场景下你选择直接执行，也要在执行前完成内部检查：

- 这是否确实是单一意图
- 是否不会覆盖用户已有的暂存策略
- 是否不存在需要用户确认的破坏性动作

### Step 5: 生成 Commit Message

为每个提交生成符合 Conventional Commits 规范的提交信息。

#### 标题行格式

```
type(scope): concise summary
```

#### Type 选择

| Type | 用途 |
|------|------|
| feat | 新增面向用户的功能或能力 |
| fix | 修复 bug 或不正确行为 |
| refactor | 重构内部实现，不改变外部行为 |
| docs | 文档修改 |
| test | 新增或修正测试 |
| style | 格式化、空白、分号等不影响逻辑的修改 |
| chore | 构建、CI、工具链、依赖等维护性工作 |
| perf | 性能优化 |
| ci | CI/CD 配置变更 |
| build | 构建系统或外部依赖变更 |
| revert | 回滚之前的提交 |

#### 标题写作原则

- 以意图和结果为中心，不以操作过程为中心
- 避免空泛词：update、modify、fix stuff、misc changes
- 避免堆砌文件名
- 与仓库已有提交风格保持一致（参考 Step 1 中收集的 git log）
- scope 描述改动的落点模块，跨多模块时可省略

#### 正文写作

以下情况需要写正文：
- 标题不足以解释动机
- 存在设计取舍
- 有兼容性影响或迁移步骤
- 单个提交覆盖多个相关改动

正文应回答：
- **Why**: 为什么要改
- **What**: 具体改了什么（标题未涵盖的部分）
- **Impact**: 影响什么，不影响什么

#### Footer

- `BREAKING CHANGE: <description>` — 当存在不兼容变更时
- `Refs: #123` — 关联 issue
- `Closes: #456` — 关闭 issue

只有事实成立时才添加。如果用户提到了关联的 issue 编号，加入 footer。

### Step 6: 执行提交

按计划依次执行每个提交：

```bash
# 先确保暂存区干净
git reset HEAD

# 对第一个提交的文件进行暂存
git add <file1> <file2> ...

# 提交
git commit -m "type(scope): summary" -m "body if needed" -m "footer if needed"
```

上面的 `git reset HEAD` 仅适用于已有提交历史的常规仓库。若仓库尚无首次提交，不要无条件照抄这一做法。

空仓库 / unborn HEAD 的对应做法是：

```bash
git rm --cached -r .
git add <file1> <file2> ...
```

如果 `git rm --cached -r .` 会误伤用户明确不想动的暂存内容，先停下来说明风险，再让用户决定是否继续。

对于部分文件中只有部分改动属于当前提交的情况，使用 patch 模式：

```bash
git add -p <file>
```

但由于交互式 patch 模式在自动化中不方便操作，它只应作为**用户明确接受人工参与时的后备方案**。默认应优先采用以下策略：

- 把整个文件归入最相关的那个提交
- 调整提交边界，合并为一个更完整的原子提交
- 仅在确实无法避免时，再建议用户手动 `git add -p`

每个提交执行后，验证结果：

```bash
git log --oneline -1
```

### Step 7: 完成总结

所有提交完成后，输出总结：

```
✅ 提交完成（共 N 个提交）

abc1234 feat(auth): implement JWT token validation
def5678 fix(api): return 404 for missing resources
ghi9012 chore(deps): upgrade express to 4.19

当前分支: main
```

## 质量检查清单

每条提交信息生成后，内部检查：

- [ ] 信息是否准确反映实际变更
- [ ] 标题是否足够具体，能区分于仓库中的其他提交
- [ ] type 是否恰当
- [ ] 一个提交是否只做一件事
- [ ] 提交后代码是否处于可工作状态
- [ ] 是否遗漏 breaking change 标注
- [ ] 六个月后看 git log 是否仍能理解这条提交

## 约束

- 不要编造未发生的改动
- 不要在不知道 diff 内容的情况下强行给出具体的提交信息
- 低风险单提交场景下，可以直接提交；高风险场景不要跳过用户确认
- 不要把不相关的改动硬塞进一个提交
- 不要修改用户不打算提交的文件
- 不要执行 `git push`——本 skill 只负责本地提交
- 如果遇到合并冲突或异常状态，停下来告知用户而不是试图自动解决

## 与 git-commit-message skill 的关系

如果工作区中同时存在 `git-commit-message` skill，本 skill 涵盖了它的 commit message 生成能力，并额外提供了变更分析、原子拆分和自动执行 git 命令的完整流程。对于"帮我提交代码"类的请求，应优先使用本 skill。
