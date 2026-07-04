# agent-plugins

True agent **plugins** — agents, commands, hooks, MCP — organized by **agent-harness compatibility**.

Portable skills do **not** live here; they live in [`tomdale/skills`](https://github.com/tomdale/skills) as plain `SKILL.md` files, consumed cross-agent via the `skills` CLI. This repo is only for things that need harness-specific wiring.

## Tiers
| Dir | Compatibility | Manifest(s) |
|---|---|---|
| `universal/` | Both Claude Code and Codex | both `.claude-plugin/` **and** `.codex-plugin/` (shared `skills/`+`agents/` content, per-harness wiring) |
| `claude/` | Claude Code only | `.claude-plugin/` |
| `codex/` | Codex only (`mcpServers`, `apps`, `ui`) | `.codex-plugin/` |

## Discovery
- **Claude:** `.claude-plugin/marketplace.json` lists `universal/*` + `claude/*` → `claude plugin marketplace add tomdale/agent-plugins`.
- **Codex:** `.agents/plugins/marketplace.json` lists `universal/*` + `codex/*`.

## Placement rule
Needs only a `SKILL.md`? → it belongs in `tomdale/skills`, not here.
Needs agents/commands and works for both harnesses? → `universal/`.
Uses a harness-exclusive feature? → `claude/` or `codex/`.
