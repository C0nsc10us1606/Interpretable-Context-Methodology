# Global Folder: ICM at Machine Scale

How to install this repo so context exists from `$HOME` down to whatever directory you opened -- without stuffing a whole-life prompt into every session.

This is Pattern 16. Read [`CONVENTIONS.md`](CONVENTIONS.md) for the rule. This file is the how.

---

## Why not just paste this repo into ~/.claude

`~/.claude/CLAUDE.md` loads on every Claude Code session. Cursor User Rules do the same. If those files hold identity, every workspace, and the conventions, you have rebuilt the 30,000-token dump ICM exists to avoid.

`$HOME` is also the wrong git root. It already holds secrets, downloads, and other people's clones. This repo stays a clone. Home stays a tree of thin routers.

---

## What you are building

```
~/.claude/CLAUDE.md          Layer 0 adapter. Always loaded. Router only.
~/CONTEXT.md                 Layer 1. Read when the task is not already inside a workspace.
~/identity/                  Layer 3. Who you are. Private. One home.
  CONTEXT.md
  who.md
  voice.md
  tools.md
~/.icm/                      This repo. Protocol + product workspaces.
~/work/CLAUDE.md             Domain router. Add when the folder exists.
~/personal/CLAUDE.md         Same idea.
~/code/some-repo/CLAUDE.md   Project Layer 0. Theirs, or yours. Not a copy of identity.
```

Claude Code already walks from the working directory up the tree and concatenates every `CLAUDE.md` it finds, after loading `~/.claude/CLAUDE.md`. Open `~/work/acme/api` and the agent sees machine -> work -> acme, in that order. Closer files are read last.

Cursor does not walk `$HOME`. Put the same Layer 0 router in Cursor User Rules. Project `CLAUDE.md` files still apply when that folder is the workspace.

---

## Install

Copy-ready files are in [`templates/global-folder/`](templates/global-folder/).

1. Clone this repo to `~/.icm` (or any stable path; then fix the paths in the router).
2. Copy `templates/global-folder/user-claude.md` to `~/.claude/CLAUDE.md`. If that file already exists, merge the router in. Do not delete your existing prefs.
3. Copy `templates/global-folder/home-context.md` to `~/CONTEXT.md`.
4. Copy `identity-context.md`, `who.md`, `voice.md`, and `tools.md` into `~/identity/` (rename `identity-context.md` to `CONTEXT.md`). Replace every `{{PLACEHOLDER}}`. This is the only setup pass at machine scale: who you are, how you sound, which tools you use.
5. Paste `templates/global-folder/user-claude.md` into Cursor User Rules (Settings -> Rules). Same text. One canonical source.
6. Grant agents read access to the protocol and identity folders from other projects. Claude Code:

```json
{
  "permissions": {
    "additionalDirectories": ["~/.icm", "~/identity"]
  }
}
```

7. Add domain routers lazily. When you create `~/work`, copy `templates/global-folder/domain-claude.md` there and fill the routing table.

Do not also install a fat `~/CLAUDE.md`. `~/.claude/CLAUDE.md` already loads everywhere. A second copy under home doubles the tokens for every session in your home directory.

Skip `CLAUDE.md` at `/`. On Windows, `~` is `%USERPROFILE%`.

---

## What loads when

| You opened | Auto-loaded | Read on demand |
|------------|-------------|----------------|
| `~/.icm/workspaces/script-to-animation` | `~/.claude/CLAUDE.md`, `~/.icm/CLAUDE.md`, workspace `CLAUDE.md` | Stage files the workspace names |
| `~/work/acme` | `~/.claude/CLAUDE.md`, `~/work/CLAUDE.md`, project `CLAUDE.md` if any | `~/identity/` only if the task needs you, not just the code |
| Someone else's clone in `~/code/foo` | `~/.claude/CLAUDE.md`, their `CLAUDE.md` | `~/identity/` never, unless you are writing as yourself |

Paths in the Layer 0 router are wrapped in backticks on purpose. Claude Code treats `@path` as an import and loads that file at launch. Backticks keep the path as a pointer.

---

## Identity stays out of the clone

`~/identity/` is not inside `~/.icm`. A `git pull` on the protocol cannot commit who you are. If you want identity versioned, give it its own private repo.

Do not copy `voice.md` into project repos. Point at `~/identity/voice.md`. The moment two files both claim to be your voice, they drift (Pattern 5).

---

## Product workspaces stay product workspaces

`cd ~/.icm/workspaces/script-to-animation` and type `setup` still works. Life domains (`~/work`, `~/personal`) are not ICM pipelines. They are routers that send you into a pipeline or into a repo.

`~/CONTEXT.md` is the map across both: which ICM workspace to open, and which domain folder you are in.

---

## Verify

In Claude Code, run `/context` and confirm `~/.claude/CLAUDE.md` is listed under memory files. Confirm `~/identity/who.md` is not listed until you open it.

From a project that is not this repo, ask the agent where identity lives. It should answer `~/identity/` without having the file contents in context.

Type `status` only after you `cd` into a workspace. Machine scale has no pipeline to scan.
