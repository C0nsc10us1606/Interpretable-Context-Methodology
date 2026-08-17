# Machine Context

This computer uses Interpretable Context Methodology. This file is a router. Do not load identity, conventions, or workspace files unless the current task needs them.

## Where things live

| What | Path | Load when |
|------|------|-----------|
| Domain map | `~/CONTEXT.md` | The task is not already inside a project or ICM workspace |
| Identity | `~/identity/` | Writing as me, brand or voice decisions, personal defaults |
| Protocol | `~/.icm/` | Running or building an ICM workspace |
| Conventions | `~/.icm/_core/CONVENTIONS.md` | Creating or changing workspaces |
| Global folder guide | `~/.icm/_core/global-folder.md` | Installing or repairing this tree |

## Rules

1. If a descendant directory has an ICM workspace `CLAUDE.md`, follow that workspace. Do not also load sibling workspaces.
2. Paths in backticks are pointers. Do not @-import them from this file.
3. Identity has one home: `~/identity/`. Do not copy it into project repos.
4. Stop the context tree at `$HOME`. Do not add `CLAUDE.md` at `/`.
5. Other people's clones keep their own `CLAUDE.md`. My identity arrives through this file, as a pointer, not as pasted rules.

## Triggers

| Keyword | Action |
|---------|--------|
| `icm` | Read `~/CONTEXT.md` and route |
| `who-am-i` | Read `~/identity/CONTEXT.md`, then only the files that table names |
