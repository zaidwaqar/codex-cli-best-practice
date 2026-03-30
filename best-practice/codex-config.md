# Codex Config Best Practice

How to keep Codex configuration useful, safe, and easy to adopt.

## What It Is

Codex reads configuration from `.codex/config.toml`.

This is where you put durable local behavior that should not live in prompts:

- notifications
- MCP server connections
- shared tool configuration
- workflow defaults that belong to the repository

In this repo, the current live example is:

- [`.codex/config.toml`](../.codex/config.toml)

## Why It Matters

Good config reduces repetitive setup and makes the repository easier to use.

Bad config makes the repo feel fragile, noisy, and overly personal.

The right goal is not "configure everything." The right goal is "configure the few things that improve every session."

## Smallest Useful Setup

A minimal Codex config should do one useful thing well.

In this repository, that smallest useful thing is a notification hook:

```toml
notify = ["python3", ".codex/hooks/scripts/hooks.py"]
```

That is a good starter example because it is:

- short
- understandable
- easy to remove
- easy to test

## What Belongs In `.codex/config.toml`

Good candidates:

- notification hooks
- MCP server setup
- stable repo-level workflow defaults
- behavior that should work for every contributor

Bad candidates:

- highly personal preferences
- brittle machine-specific paths
- noisy experiments
- settings that are hard to understand from the file alone

## Keep Adoption Easy

A public open-source repo should make config easy to copy.

That means:

1. keep examples small
2. explain every non-obvious setting
3. avoid hidden dependencies
4. say what is optional
5. say how to turn it off

If a user cannot safely remove a config block without breaking the repo, the config is too entangled.

## Safe Configuration Principles

### 1. Prefer explicit paths

Make it obvious what file or script is being used.

### 2. Avoid machine-specific assumptions

If a path only works on one machine, document that clearly or avoid it.

### 3. Keep shell commands simple

Short and well-scoped commands are easier to trust and debug.

### 4. Separate shared config from local overrides

Public repo config should be safe for contributors. Personal customization should stay local.

## Config For Open-Source Repos

For an open-source Codex repo, the most useful pattern is:

- keep committed config minimal
- make optional features easy to enable
- document prerequisites clearly
- show the exact files users should copy

This is more important than squeezing every feature into the repo.

## Recommended Structure

For this repository, the cleanest long-term structure is:

- `.codex/config.toml`
  Minimal shared config
- `.codex/hooks.json`
  Hook registration
- `.codex/hooks/`
  Hook implementation and docs
- `best-practice/codex-config.md`
  Why this setup exists and how to adopt it

## Common Mistakes

### 1. Treating config like a dumping ground

If every experiment lands in config, users will stop trusting it.

### 2. Mixing shared behavior with personal taste

A public repo should not force everyone into one contributor's local ergonomics.

### 3. Hiding important behavior in scripts without documentation

If the config points to a script, the script should be documented and discoverable.

### 4. Over-configuring too early

A small config that people actually use is better than a powerful config no one understands.

## Adoption Path

If a user wants to adopt this repo's config ideas, the recommended order is:

1. copy `AGENTS.md` ideas first
2. add a minimal `.codex/config.toml`
3. add hooks only if they solve a real problem
4. add MCP servers only when there is a repeated need

That order keeps the repo approachable.

## Verification Checklist

Before publishing or sharing Codex config, ask:

1. Can a new user understand every line?
2. Are prerequisites documented?
3. Is the config still useful if optional features are removed?
4. Does the config improve every session or only rare ones?
5. Can users adopt it in under fifteen minutes?

## In This Repo

Related files:

- [`.codex/config.toml`](../.codex/config.toml)
- [`.codex/hooks.json`](../.codex/hooks.json)
- [`.codex/hooks/HOOKS-README.md`](../.codex/hooks/HOOKS-README.md)
- [AGENTS.md](../AGENTS.md)

## Sources

- [Codex Docs](https://platform.openai.com/docs/codex)
- [Docs MCP](https://platform.openai.com/docs/docs-mcp)
