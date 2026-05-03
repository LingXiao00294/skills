---
name: ruff-ty-lint
description: >-
  Automatically run ruff (lint + format) and ty (type check) on Python code after
  generating or modifying it, then fix any reported errors. Use this skill whenever
  Python code is generated, edited, refactored, or created — even if the user doesn't
  explicitly ask for linting or type checking. This includes scenarios like "写个Python脚本",
  "帮我改一下这个函数", "重构这段代码", "generate a FastAPI endpoint", "create a CLI tool",
  "fix this bug", or any task that produces or modifies .py files. The skill ensures every
  piece of Python code leaving your hands is clean, formatted, and type-safe. Also trigger
  when the user explicitly asks to "lint", "检查代码", "format", "格式化", "type check",
  "类型检查", "run ruff", "run ty", or "代码检查".
---

# Ruff & ty Auto-Lint

After generating or modifying Python code, automatically run ruff and ty to ensure the code
is lint-clean, properly formatted, and type-correct. If issues are found, fix them and
re-check until all checks pass.

## Why This Matters

Catching lint errors, formatting inconsistencies, and type issues immediately — rather than
after the user tries to run the code — saves significant back-and-forth. The user expects
code that works out of the box, and these tools catch the most common problems before they
become runtime surprises.

## Workflow

### Phase 1: Check Modified Files

After generating or editing Python files, run the checks on those specific files first.
This gives fast, targeted feedback on the code you just touched.

**Step 1 — Detect configuration**

Check if a `pyproject.toml` exists in the project root. If it does, ruff and ty will
automatically pick up any `[tool.ruff]` or `[tool.ty]` sections — no extra flags needed.
If there's no `pyproject.toml`, just use default settings.

**Step 2 — Run ruff check with auto-fix**

First, try safe fixes:

```bash
ruff check --fix <files-or-directories>
```

If issues remain after `--fix`, escalate to unsafe fixes:

```bash
ruff check --fix --unsafe-fixes <files-or-directories>
```

Unsafe fixes can change semantics (e.g., removing apparently-unused variables that are
actually referenced via `locals()`, or rewriting `dict()` calls that rely on subclass
behavior). After applying `--unsafe-fixes`, immediately review the diff to check whether
any change is risky — look for removed variables/imports that might be used dynamically,
altered control flow, or changed API signatures. If a fix looks dangerous, revert that
specific change and fix the issue manually instead.

If issues still remain after both rounds, read the error messages and fix them manually
in the code, then rerun `ruff check` to confirm they're resolved.

**Step 3 — Run ruff format**

```bash
ruff format <files-or-directories>
```

This reformats the code to be consistent. It's idempotent, so running it is always safe.

**Step 4 — Run ty for type checking**

```bash
ty check <files-or-directories>
```

Review any type errors reported. Fix them in the source code — common fixes include adding
type annotations, correcting argument types, handling Optional values, or fixing import
paths. After fixing, rerun `ty check` to confirm the errors are gone.

**Step 5 — Verification loop**

After all manual fixes, run the full sequence one more time on the modified files:

```bash
ruff check <files>
ruff format --check <files>
ty check <files>
```

If any step still reports issues, fix and repeat. The goal is zero errors across all three
tools before moving on.

### Phase 2: Check Entire Project

Once the modified files are clean, run the same checks across the whole project to ensure
nothing was inadvertently broken and the codebase stays consistent.

```bash
ruff check --fix .
ruff format .
ty check .
```

Fix all issues found — whether pre-existing or caused by your changes. For project-wide
checks, only use `--fix` (safe fixes). Do not escalate to `--unsafe-fixes` on code you
didn't write — the risk of breaking unfamiliar code is too high. If safe fixes don't
resolve an issue, fix it manually instead. The `--unsafe-fixes` escalation is reserved
for files you generated or modified in Phase 1, where you have full context on the changes.

## Error Handling

- **ruff not installed**: If `ruff` is not found, inform the user and suggest
  `pip install ruff` or `uv pip install ruff`. Don't silently skip the check.
- **ty not installed**: Same — suggest `pip install ty` or `uv pip install ty`.
- **Persistent unfixable errors**: If after 3 rounds of manual fixes an error persists,
  report it to the user with the full error message and your analysis, rather than looping
  indefinitely.
- **Unsafe fix review**: After applying `--unsafe-fixes`, always diff the changes. Revert
  any fix that removes symbols used dynamically (`locals()`, `globals()`, `getattr`),
  changes public API signatures, or alters control flow. Fix those issues by hand instead.
- **Configuration conflicts**: If `pyproject.toml` has settings that cause unexpected ruff
  or ty behavior, mention this to the user so they can adjust their config.

## Example

After generating a new Python module `src/utils/parser.py`:

```
1. ruff check --fix src/utils/parser.py
   → Fixed 2 issues (removed unused import, added trailing newline)
   → 1 remaining: F841 local variable 'config' assigned but never used

2. ruff check --fix --unsafe-fixes src/utils/parser.py
   → Fixed F841 by removing 'config = load_config()'
   → Review diff: load_config() has side effects → revert, keep the variable
   → Manually fix: prefix with underscore → _config = load_config()
   → Rerun ruff check → clean

3. ruff format src/utils/parser.py
   → 1 file reformatted

4. ty check src/utils/parser.py
   → error: Argument of type "str | None" is not assignable to parameter "name" of type "str"
   → Fix: add a None check before the call, rerun → clean

5. Full project check:
   ruff check --fix .  → clean
   ruff format .       → clean
   ty check .          → clean

All checks pass. ✓
```
