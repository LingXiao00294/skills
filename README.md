# Skills

AI 编码助手（Claude Code、Codex、Cursor 等）的 Skill 集合仓库，用于集中管理、迭代和复用 Skill 定义。

## 目录结构

```
.
├── skills/                    # 本仓库维护的 skills
│   ├── skill-creator/         # 创建、优化和评测 skill
│   ├── git-auto-commit/       # 原子化 git 提交 + Conventional Commits
│   ├── ruff-ty-lint/          # Python 自动 lint / format / type check
│   ├── python-pep-docstring/  # PEP 257 风格 docstring 编写与补全
│   ├── pythonic-porting/      # 其他语言 → 地道 Python 的迁移
│   ├── docx-anthropic/        # DOCX 文档创建与编辑（Anthropic 版）
│   ├── docx-minimax/          # DOCX 文档创建与编辑（MiniMax 版）
│   └── docx-openai/           # DOCX 文档创建与编辑（OpenAI 版）
├── skills_anthropic/          # Anthropic 官方 skills 上游
├── skills_minmax/             # MiniMax 官方 skills 上游
├── skills_openai/             # OpenAI 官方 skills 上游
└── README.md
```

## Skill 清单

### skill-creator
创建新 skill、改进已有 skill、编写评测并对比迭代效果。

`skills/skill-creator/`

### git-auto-commit
分析工作区改动，按原子性拆分为多个提交，生成 Conventional Commits 格式的提交信息。

`skills/git-auto-commit/`

### ruff-ty-lint
Python 代码生成或修改后自动执行 ruff lint、ruff format 和 ty type check，发现问题时持续修复。

`skills/ruff-ty-lint/`

### python-pep-docstring
为 Python 模块、类、函数、方法编写或修正 docstring，遵循 PEP 257 并保持项目风格一致。

`skills/python-pep-docstring/`

### pythonic-porting
将 Java、JavaScript、TypeScript、Go、C++、C# 等语言代码迁移为地道 Python，用切片、生成器、推导式等替代源语言模式。

`skills/pythonic-porting/`

### docx-anthropic
基于 Anthropic Claude 的 DOCX 文档创建、编辑、审阅与格式校验。

`skills/docx-anthropic/`

### docx-minimax
基于 MiniMax 的 DOCX 文档创建、模板应用与内容编辑，支持中英文排版。

`skills/docx-minimax/`

### docx-openai
基于 OpenAI 模型的 DOCX 文档生成与渲染。

`skills/docx-openai/`

## Skill 目录规范

每个 skill 目录通常包含：

- `SKILL.md` — skill 元数据和主说明（触发条件、适用场景、执行流程）
- `references/` — 按需加载的参考文档
- `scripts/` — 可执行脚本或自动化工具
- `assets/` — 模板、静态资源
- `agents/` — 子代理说明

## 使用方式

1. 每个 skill 放在独立目录，保持自包含
2. 触发条件和执行流程写入 `SKILL.md`
3. 超出主文档承载能力的内容拆到 `references/`
4. 稳定可复用的自动化步骤沉淀到 `scripts/`

## 维护原则

- Skill 描述清晰优先：明确触发时机和解决的问题
- 提交保持原子性，便于审查和回滚
- 新增 skill 时沿用现有目录组织方式
