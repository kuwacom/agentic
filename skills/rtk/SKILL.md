---
name: rtk
description: Reference for rtk, a proxy that compresses command output to save tokens. Use when git, search, test, build, gh, docker, or package manager output is long, when rtk output looks truncated or wrong, or to check which commands rtk supports.
---

# rtk

Prefix a command with `rtk` to get compressed output. Unsupported commands pass through unchanged.

## Commands

| Area | Examples |
|---|---|
| Git | `rtk git status`, `rtk git diff`, `rtk git log` |
| Files and search | `rtk ls <path>`, `rtk read <file>`, `rtk grep <pattern>`, `rtk find <pattern>`, `rtk diff <file>` |
| Tests (failures only) | `rtk pytest tests/`, `rtk cargo test`, `rtk test <cmd>` |
| Build and lint (errors only) | `rtk tsc`, `rtk lint`, `rtk cargo build`, `rtk prettier --check`, `rtk mypy`, `rtk ruff check` |
| Summaries | `rtk err <cmd>`, `rtk log <file>`, `rtk json <file>`, `rtk summary <cmd>`, `rtk deps`, `rtk env` |
| GitHub | `rtk gh pr view <n>`, `rtk gh run list`, `rtk gh issue list` |
| Infrastructure | `rtk docker ps`, `rtk docker logs <c>`, `rtk kubectl get` |
| Packages | `rtk pip list`, `rtk pnpm install`, `rtk npm run <script>` |

## Usage

- Prefix every segment of a chain: `rtk git add . && rtk git commit -m "msg"`
- Do not prefix PowerShell cmdlets
- Check support: `rtk rewrite "<command>"` prints the rewritten command, or nothing if unsupported
- Show savings: `rtk gain`

## When to skip rtk

- The cause may be in the omitted output
- The output is piped, parsed, or counted
- A full log is needed as evidence

Use `rtk proxy <cmd>` to run without filtering while still tracking usage.
