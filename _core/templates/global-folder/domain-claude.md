# {{DOMAIN_NAME}}

Domain router. Follow this when the working directory is inside this folder. If a child directory is an ICM workspace or a project with its own `CLAUDE.md`, follow that child. Do not load sibling domains.

## Folder Map

```
{{DOMAIN_FOLDER}}/
├── CLAUDE.md          (you are here)
└── {{CHILD_FOLDERS}}
```

## Routing

| Task | Go To |
|------|-------|
| {{TASK_1}} | `{{PATH_1}}` |
| {{TASK_2}} | `{{PATH_2}}` |
| Writing as me | `~/identity/CONTEXT.md` |
| Run an ICM pipeline | `~/CONTEXT.md` |

## What to Load

| Task | Load These | Do NOT Load |
|------|-----------|-------------|
| Work in a child project | That project's `CLAUDE.md` | Other children, `~/.icm/workspaces/` |
| Write as me | `~/identity/` files the identity table names | This domain's other projects |
