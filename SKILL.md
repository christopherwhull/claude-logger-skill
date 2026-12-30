---
name: logger
description: >
  Maintains the workspace activity log, logger.json (location set by the CLAUDE_LOGGER_FILE
  environment variable). Use this skill whenever work is done in the workspace — creating files, modifying project.json,
  reviewing skills, adding projects, or completing any meaningful task. Always append a new
  log entry at the end of the session or after any significant action. Triggers on: "log this",
  "update the log", "add to logger", any change to project.json or the workspace,
  end of a work session, or whenever the rules in project.json say to log something.
---

# Logger Skill

Keeps `logger.json` current so there is always a clear record of
what was done, when, and why.

## Log file location

The `CLAUDE_LOGGER_FILE` environment variable holds the full path to the log. If it is not
set, use `logger.json` in the workspace root. If neither exists, ask the user where to keep
the log, then create it with `{ "log": [] }`.

Set the variable once, then restart the terminal, editor or agent:

```powershell
# Windows
[Environment]::SetEnvironmentVariable("CLAUDE_LOGGER_FILE", "$HOME\Projects\logger.json", "User")
```

```bash
# macOS or Linux: add to ~/.bashrc or ~/.zshrc
export CLAUDE_LOGGER_FILE="$HOME/projects/logger.json"
```

Never write the real path into this file, because it is published.

## Log format

```json
{
  "log": [
    {
      "date": "YYYY-MM-DD",
      "time": "HH:MM:SS",
      "agent": "Agent and model name",
      "action": "Short action label",
      "detail": "One sentence describing what was done and any relevant outcome"
    }
  ]
}
```

Always append to the existing `log` array — never overwrite or truncate it.

## When to log

Log an entry for any of the following:

- A file is created or deleted in the workspace
- `project.json` is modified (any field, including skill statuses or rules)
- A skill is reviewed or updated (not merely loaded for use)
- A GitHub repo is cloned or added to `projects[]`
- A research or analysis task is completed
- A session ends with meaningful work done

A single entry per logical action is enough — don't create one entry per file touched if they
are part of the same action.

## Writing a good entry

**date** — today's date in `YYYY-MM-DD` format.

**time** — current local time in 24-hour `HH:MM:SS` format. Historical entries created before `2026-12-28` only carry `date` and must remain untouched (append-only).

**agent** — the human-readable agent and model name, e.g. `"Claude Code (<model>)"`.

**action** — a short label (3–6 words) that names what happened, e.g.:
- `"Created project.json"`
- `"Skill review: dataviz"`
- `"Added _rules to project.json"`
- `"Paused skill review todo list"`

**detail** — one sentence. Say what was done and, if relevant, the outcome or reason. Include
specifics: file names, skill names, counts, statuses. Examples:
- `"Base workspace config created with owner info and GitHub profile"`
- `"Loaded skill, skipped — no chart task selected"`
- `"6 skills marked paused: pdf, pptx, claude-api, skill-creator, built-in-browser, chrome-browser"`

Avoid vague entries like `"Updated files"` — be specific enough that the log makes sense
months later without reading the conversation.

## How to append an entry

Read the current `logger.json`, append the new entry object to the `log` array, then write
the file back. Never reformat or reorder existing entries.

```python
import datetime, json, os

path = os.environ.get("CLAUDE_LOGGER_FILE", "logger.json")  # fallback: run from the workspace root
with open(path, encoding="utf-8") as f:
    data = json.load(f)

now = datetime.datetime.now()
data["log"].append({
    "date": now.strftime("%Y-%m-%d"),
    "time": now.strftime("%H:%M:%S"),
    "agent": "Your agent and model name",
    "action": "Your action label",
    "detail": "Your detail sentence"
})

with open(path, "w", encoding="utf-8") as f:
    json.dump(data, f, indent=2, ensure_ascii=False)
```

Or insert the entry after the last one with a targeted edit. Don't rewrite the whole file by
hand, since that risks dropping or altering earlier entries.

## Relationship to project.json rules

The `_rules` section of `project.json` states:
> "Every change to this file must also be logged in logger.json with date (YYYY-MM-DD), time (HH:MM:SS, 24-hour local time), agent (human-readable agent/model name), action, and detail"

This skill is the enforcement mechanism for that rule. When `project.json` changes, always
log it before ending the turn.
