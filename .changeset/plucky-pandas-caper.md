---
type: Fixed
pr: 211
---
**`gsd-tools` path resolution now falls back to global install** — workflows check `$HOME/.claude/get-shit-done/bin/gsd-tools.cjs` when the local project path does not exist, so a global `~/.claude` install works without a redundant per-project install.
