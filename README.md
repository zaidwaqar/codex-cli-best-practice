# codex-cli-best-practice

Practical best practices for using Codex in real repositories.

This repository is designed to be easy to adopt, clear to read, and useful in day-to-day development work. It focuses on the parts of Codex that help teams ship better code:

- `AGENTS.md`
- local Codex configuration
- hooks
- review workflows
- verification habits

The goal is not to collect prompt tricks. The goal is to give developers a clean starting point they can copy into their own repos.

## What Is In This Repo

- [AGENTS.md](AGENTS.md)
  A short, practical collaboration contract for Codex.
- [best-practice/codex-agents.md](best-practice/codex-agents.md)
  How to write a strong `AGENTS.md`.
- [best-practice/codex-config.md](best-practice/codex-config.md)
  How to keep `.codex/config.toml` useful and safe.
- [best-practice/codex-hooks.md](best-practice/codex-hooks.md)
  How to use hooks without making the repo harder to adopt.
- [best-practice/codex-review.md](best-practice/codex-review.md)
  How to use Codex for review that developers actually trust.
- [best-practice/codex-verification.md](best-practice/codex-verification.md)
  How to reduce false confidence and verify changes honestly.
- [`.codex/config.toml`](.codex/config.toml)
  Minimal shared Codex config.
- [`.codex/hooks.json`](.codex/hooks.json)
  Hook registration for session lifecycle hooks.
- [`.codex/hooks/HOOKS-README.md`](.codex/hooks/HOOKS-README.md)
  Detailed setup and adoption notes for the included hooks.

## Start Here

If you want to adopt this repo quickly, use this order:

1. Read [AGENTS.md](AGENTS.md)
2. Read [best-practice/codex-agents.md](best-practice/codex-agents.md)
3. Copy [`.codex/config.toml`](.codex/config.toml) if you want the minimal shared config
4. Read [best-practice/codex-hooks.md](best-practice/codex-hooks.md) before enabling hooks
5. Read [best-practice/codex-review.md](best-practice/codex-review.md) and [best-practice/codex-verification.md](best-practice/codex-verification.md) to improve day-to-day usage

## Design Principles

- Prefer workflows over prompt hacks.
- Prefer verification over confidence.
- Prefer examples that solve real developer problems.
- Prefer small reusable building blocks over giant instruction files.
- Prefer explicit tradeoffs over vague claims.

## Smallest Useful Adoption

If you want the smallest useful setup, copy only:

- [AGENTS.md](AGENTS.md)
- [`.codex/config.toml`](.codex/config.toml)

Then add hooks later if they solve a real problem for you.

## Hooks Included

This repo includes a simple hook setup for:

- `agent-turn-complete`
- `SessionStart`
- `Stop`

The hook system is designed to be understandable, optional, and easy to disable.

## Open-Source Goal

This repository is meant to feel welcoming to outside developers. That means:

- docs should stand on their own
- setup should be copyable
- examples should stay small
- optional features should be clearly marked

## Sources

- [Codex Docs](https://platform.openai.com/docs/codex)
- [Docs MCP](https://platform.openai.com/docs/docs-mcp)

## License

[MIT](LICENSE)
