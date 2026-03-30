# Codex Hooks Best Practice

How to use hooks in Codex without making your repo harder to adopt.

## What They Are

Hooks let Codex run logic at specific moments in the session lifecycle.

In this repository, the current hook setup uses:

- [`.codex/config.toml`](../.codex/config.toml) for `notify`
- [`.codex/hooks.json`](../.codex/hooks.json) for session hooks
- [`.codex/hooks/scripts/hooks.py`](../.codex/hooks/scripts/hooks.py) as the shared handler
- [`.codex/hooks/config/hooks-config.json`](../.codex/hooks/config/hooks-config.json) for enable and disable flags

## Why Hooks Help

Hooks are useful when they improve the developer experience every session.

Good examples:

- start-of-session context
- end-of-turn notifications
- lightweight logging
- workflow reminders

Hooks are not valuable just because they are clever.

## Smallest Useful Setup

The smallest useful hook setup is one that solves a real annoyance.

This repo currently uses three hook paths:

1. `agent-turn-complete`
2. `SessionStart`
3. `Stop`

That is a reasonable size for an example repo because it shows the pattern without becoming unmanageable.

## When Hooks Are Worth It

Use hooks when:

- the event happens often
- the response is lightweight
- the behavior is easy to explain
- the benefit is obvious to most contributors

Avoid hooks when:

- they add hidden magic
- they are expensive or slow
- they depend on one contributor's machine
- the same outcome could be achieved more simply in docs

## Good Hook Design

Strong hook design usually means:

- one script entry point
- clear config toggles
- graceful failure
- easy local overrides
- documented prerequisites

This repo already follows several of those patterns:

- shared handler: [`.codex/hooks/scripts/hooks.py`](../.codex/hooks/scripts/hooks.py)
- shared config: [`.codex/hooks/config/hooks-config.json`](../.codex/hooks/config/hooks-config.json)
- documented setup: [`.codex/hooks/HOOKS-README.md`](../.codex/hooks/HOOKS-README.md)

## A Good Open-Source Hook Pattern

For open-source repos, hooks should be:

- optional in spirit
- easy to disable
- safe if prerequisites are missing
- documented before they are impressive

The best hook experience is one where a user immediately understands:

- what fired
- why it fired
- how to turn it off

## Config Layering

This repository uses a healthy pattern:

1. shared repo config in `hooks-config.json`
2. optional personal override in `hooks-config.local.json`

That keeps the committed behavior understandable while still letting contributors customize noise levels.

## SessionStart Hooks

Session-start hooks are powerful because they can shape the session from the beginning.

Use them carefully.

They are best for:

- lightweight context injection
- environment reminders
- branch and workspace awareness

They are bad for:

- huge context dumps
- unstable command output
- noisy or surprising behavior

## Notification Hooks

Notification hooks are one of the safest patterns.

They are easy to justify because they improve ergonomics without changing repo behavior much.

This makes them a strong first feature for an adoption-focused best-practice repo.

## Logging Hooks

Logging can help with debugging and observability, but it should stay lightweight and documented.

If logging is enabled, users should know:

- where logs go
- what gets logged
- how to disable it

## Common Mistakes

### 1. Making hooks mandatory in practice

If the repo feels broken without sound files or local tooling, adoption suffers.

### 2. Hiding logic in the hook script

Users should not have to reverse-engineer the script to trust the setup.

### 3. Doing too much at session start

SessionStart hooks should orient the session, not flood it.

### 4. Forgetting portability

Cross-platform behavior matters a lot in open-source repos.

## Recommended Adoption Order

For users adopting hooks from this repo:

1. start with notification hooks
2. add start and stop hooks only if useful
3. add logging only when debugging or auditing matters
4. keep local overrides out of shared git history

## Verification Checklist

Before shipping hooks in a public repo, ask:

1. Do users know what each hook does?
2. Can each hook fail safely?
3. Are prerequisites documented?
4. Can noisy behavior be disabled easily?
5. Are the hooks valuable enough to justify their complexity?

## In This Repo

Related files:

- [`.codex/config.toml`](../.codex/config.toml)
- [`.codex/hooks.json`](../.codex/hooks.json)
- [`.codex/hooks/HOOKS-README.md`](../.codex/hooks/HOOKS-README.md)
- [`.codex/hooks/config/hooks-config.json`](../.codex/hooks/config/hooks-config.json)
- [`.codex/hooks/scripts/hooks.py`](../.codex/hooks/scripts/hooks.py)

## Sources

- [Codex Docs](https://platform.openai.com/docs/codex)
- [Docs MCP](https://platform.openai.com/docs/docs-mcp)
