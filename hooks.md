# Hooks

This repository keeps hook scripts in `hooks/`. The only configuration
example is `configs/codex/hooks.example.json`; Claude Code entries are
shown below.

| Hook | When it runs | What it does |
|---|---|---|
| `block-sensitive-file-access.sh` | Claude Code `PreToolUse` (matcher `*`) | Denies tool calls that appear to target a sensitive file such as `.env` or `.dev.vars`, in every permission mode. Template files such as `.env.example` are allowed. |
| `format-after-edit.cjs` | Claude Code `PostToolUse` for `Edit\|Write` | Formats the edited file when the project root has Prettier in `node_modules`. Only files inside the session's working directory are formatted. |
| `check-file-length-stop.sh` | `Stop` (Claude Code and Codex) | Checks changed and untracked text files against the configured line limit and asks before refactoring oversized files. |

All three are registered in the personal Claude Code setup. The
remaining file in `hooks/`, `file-length-policy.sh`, is not a hook; the
file-length checker loads it.

## File-length bundle

Keep these two files in the same directory:

- `hooks/check-file-length-stop.sh` runs the check.
- `hooks/file-length-policy.sh` defines the line limit and exclusions.

Register only `check-file-length-stop.sh` as a hook. It loads the policy
file itself. The default threshold is 320 physical lines. A finding is
a prompt to review the file before deciding whether to split it.

## Line endings

`.gitattributes` sets `*.sh text eol=lf`, so Bash scripts keep LF line
endings on checkout. Git Bash cannot run scripts with CRLF endings.

## Claude Code setup on Windows

For personal use, merge these entries into the `hooks` object of
`%USERPROFILE%\.claude\settings.json`; for project-only use, merge them
into `.claude/settings.json` in that project. Replace
`C:/path/to/coding-agents` with your clone's location, preserve existing
hooks, and avoid registering the same script twice.

```json
"PreToolUse": [
  { "matcher": "*", "hooks": [{ "type": "command", "timeout": 15,
    "command": "\"C:/Program Files/Git/bin/bash.exe\" \"C:/path/to/coding-agents/hooks/block-sensitive-file-access.sh\"" }] }
],
"PostToolUse": [
  { "matcher": "Edit|Write", "hooks": [{ "type": "command", "timeout": 30,
    "command": "\"C:/Program Files/nodejs/node.exe\" \"C:/path/to/coding-agents/hooks/format-after-edit.cjs\"" }] }
],
"Stop": [
  { "hooks": [{ "type": "command", "timeout": 20,
    "statusMessage": "Checking changed file lengths",
    "command": "\"C:/Program Files/Git/bin/bash.exe\" \"C:/path/to/coding-agents/hooks/check-file-length-stop.sh\"" }] }
]
```

The `.sh` scripts need Git Bash and Node.js; the file-length checker also
needs Git. The formatter runs directly with Node.js.

## Codex setup on Windows

1. Open `configs/codex/hooks.example.json`.
2. In `commandWindows`, set the full paths to Git Bash and the checker
   in your local clone of `coding-agents`.
3. Ensure Git and Node.js are available to the hook process.
4. For personal use, merge the `Stop` entry into your Codex user
   `hooks.json`, normally under `%USERPROFILE%\.codex\`. Preserve any
   existing hooks and avoid registering the same checker twice.
5. Open `/hooks` in Codex CLI, or Settings > Hooks in the desktop app,
   and review the new hook.

The example points directly to your clone on Windows. Keep the clone
at that location or update the command after moving it.

## Verification

- Sensitive-file guard: reading a dummy `.env` should fail with a
  `PreToolUse` hook error; `.env.example` should be readable.
- Formatter: in a project with local Prettier, write unformatted
  JavaScript and confirm it is reformatted.
- File-length checker: use a disposable Git repository with a changed,
  non-excluded source file. At 320 lines the checker should allow the
  turn to finish. At 321 lines it should report the file without
  editing it.
