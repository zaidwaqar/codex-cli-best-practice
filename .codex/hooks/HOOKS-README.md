# Codex Hooks

This directory contains the scripts, sounds, and configuration for the example Codex hook setup used in this repository.

## Hook Events Overview

This repo includes three hooks across two configuration systems:

| # | Hook | Event Type | Config File | Description |
|---|------|------------|-------------|-------------|
| 1 | `agent-turn-complete` | `agent-turn-complete` | `.codex/config.toml` | Runs when the Codex agent finishes responding |
| 2 | `SessionStart` | `SessionStart` | `.codex/hooks.json` | Runs once at session start and can inject lightweight context |
| 3 | `Stop` | `Stop` | `.codex/hooks.json` | Runs when the session ends |

## Files In This Directory

- `.codex/hooks/scripts/hooks.py`
  Shared hook handler
- `.codex/hooks/config/hooks-config.json`
  Shared enable and disable settings
- `.codex/hooks/config/hooks-config.local.json`
  Optional personal overrides
- `.codex/hooks/sounds/`
  Example sound assets
- `.codex/hooks/logs/`
  Optional log output location

## Prerequisites

Before using these hooks, ensure you have **Python 3** installed.

### Audio Support

The hook script automatically detects a player for your platform:

- macOS: `afplay`
- Linux: tries `paplay`, `aplay`, `ffplay`, or `mpg123`
- Windows: built-in `winsound`

## Configuration Files

### `.codex/config.toml`

Registers the notification hook:

```toml
notify = ["python3", ".codex/hooks/scripts/hooks.py"]
```

### `.codex/hooks.json`

Registers the session lifecycle hooks:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "^startup$",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .codex/hooks/scripts/hooks.py --hook SessionStart",
            "timeout": 10,
            "statusMessage": "Loading project context"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 .codex/hooks/scripts/hooks.py --hook Stop",
            "timeout": 10,
            "statusMessage": "Running session stop hook"
          }
        ]
      }
    ]
  }
}
```

### `.codex/hooks/config/hooks-config.json`

Controls which hooks are enabled:

```json
{
  "disableAgentTurnCompleteHook": false,
  "disableSessionStartHook": false,
  "disableStopHook": false,
  "disableLogging": true
}
```

## Local Overrides

You can create `.codex/hooks/config/hooks-config.local.json` for personal overrides. This file should stay out of git.

Example:

```json
{
  "disableAgentTurnCompleteHook": true,
  "disableSessionStartHook": false,
  "disableStopHook": true,
  "disableLogging": true
}
```

## Logging

When `"disableLogging": false`, hook events are written to:

```text
.codex/hooks/logs/hooks-log.jsonl
```

## Manual Testing

You can test the hooks manually:

```bash
python3 .codex/hooks/scripts/hooks.py '{"type":"agent-turn-complete"}'
python3 .codex/hooks/scripts/hooks.py --hook SessionStart
python3 .codex/hooks/scripts/hooks.py --hook Stop
```

If you want to verify logging, enable it in `.codex/hooks/config/hooks-config.json` and then inspect `.codex/hooks/logs/hooks-log.jsonl`.

## Extending The Hook System

You can extend this example by:

1. adding a new event mapping in `.codex/hooks/scripts/hooks.py`
2. adding matching sound assets in `.codex/hooks/sounds/`
3. adding a new toggle in `hooks-config.json`
4. registering the new hook in `.codex/hooks.json`
