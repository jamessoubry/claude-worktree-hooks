# claude-worktree-hooks

[Claude Code](https://claude.ai/code) `WorktreeCreate` and `WorktreeRemove` hooks for managing git worktrees as isolated agent sandboxes.

When Claude Code creates a worktree (e.g. for a parallel task), these hooks:

- Create the git worktree at `<repo>__worktrees/<branch-name>`
- Reuse an existing worktree if the branch is already checked out
- Symlink `CLAUDE.md` from the main repo into the worktree
- Write a scoped `settings.local.json` inside the worktree (full read/write within the tree only)
- Assign a deterministic dev port based on the branch name hash
- Set the Ghostty tab title to the branch name
- Clean up the worktree on remove (force-removes the directory and optionally deletes the branch)

The scripts have commented-out sections for common patterns: copying env files, copying directories, running `npm install` / `pip install`, killing a dev server on remove, and dropping a per-worktree database.

## Setup

### 1. Copy the scripts

```bash
cp worktree-create.sh ~/.claude/worktree-create.sh
cp worktree-remove.sh ~/.claude/worktree-remove.sh
chmod +x ~/.claude/worktree-create.sh ~/.claude/worktree-remove.sh
```

### 2. Add to Claude Code settings

Add to `~/.claude/settings.json`:

```json
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/worktree-create.sh"
          }
        ]
      }
    ],
    "WorktreeRemove": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/worktree-remove.sh"
          }
        ]
      }
    ]
  }
}
```

### 3. Customize for your stack

Open `worktree-create.sh` and uncomment the relevant sections:

- **`ENV_FILES`** — env files to copy from the main repo (e.g. `.env`, `.env.local`)
- **`COPY_DIRS`** — directories to copy (e.g. `data`, `fixtures`)
- **Install dependencies** — `npm install`, `pip install`, etc.
- **`.env.local`** — generate with a deterministic `DEV_PORT`

Open `worktree-remove.sh` and uncomment cleanup steps as needed.

## How it works

`WorktreeCreate` receives JSON on stdin with a `name` field (the branch/worktree name). It must print the absolute worktree path on stdout — that's how Claude Code knows where to find it. All progress output goes to `/dev/tty`.

`WorktreeRemove` receives JSON on stdin with a `worktree_path` field.

The port hash function (`hash_port`) maps any branch name to a stable port in the 3100–9999 range, so the same branch always gets the same port across worktree create/destroy cycles.

## Requirements

- `jq` — for parsing the JSON input
- `git` — 2.5+ for worktree support
- [Ghostty](https://ghostty.org/) — optional, for the tab title feature (the `printf '\033]0;...'` line is a no-op in other terminals)
