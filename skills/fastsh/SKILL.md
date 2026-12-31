---
name: fastsh
description: How to use the fastsh MCP server (run, run_batch, session). Use when batching several lookups into one call, running commands with dependencies, waiting for a dev server to start, or when output is cut off.
---

# fastsh

A resident shell with no startup cost, best for light reads.

## Which tool

| Task | Tool |
|---|---|
| One light read (ls, cat, rg, fd, wc, jq, awk, git status) | `run` |
| Several independent lookups | `run_batch` with `cwd` and `cmds` |
| Commands that depend on each other | `run_batch` with `jobs`, `id`, and `after` |
| Dev servers and REPLs | `session` |
| Builds, tests, file writes | The regular shell with `rtk` |

## Examples

Independent lookups:

```json
{ "cwd": "<repo>", "cmds": ["git status --short", "rg -n TODO src", "fd -e ts src | xargs wc -l"] }
```

Dependencies. `after` waits for success, `after_any` waits for any exit status:

```json
{
  "cwd": "<repo>",
  "jobs": [
    { "id": "list", "cmd": "fd -e json config" },
    { "id": "check", "cmd": "jq . config/app.json", "after": ["list"] }
  ]
}
```

Wait for a server. `wait_for` takes an output regex or `port:<N>`:

```json
{ "action": "start", "cmd": "npm run dev", "cwd": "<repo>", "wait_for": "port:3000" }
```

Use the returned ID with `read`, `write`, and `kill`. Always `kill` the session when done.

## Output and syntax

- Output is not compressed. Limit it with `| head`, `rg --counts`, or `slice file:start-end`
- Past the size limit, only the head and tail are returned and the full output is saved to a temp file
- Set `compact: true` for repetitive output
- Commands use POSIX syntax. `/f/...`, `F:/...`, and `F:\...` paths all work
- Run PowerShell syntax and cmdlets in the regular shell
