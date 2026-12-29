---
name: logger
description: >
  Maintains the activity log at C:\Users\chris\Projects\logger.json. Use this skill
  whenever work is done in the Projects workspace — creating files, modifying project.json,
  reviewing skills, adding projects, or completing any meaningful task. Always append a new
  log entry at the end of the session or after any significant action. Triggers on: "log this",
  "update the log", "add to logger", any change to project.json or the Projects workspace,
  end of a work session, or whenever the rules in project.json say to log something.
---

# Logger Skill

Keeps `C:\Users\chris\Projects\logger.json` current so there is always a clear record of
what was done, when, and why.

## Log file location and format

```
C:\Users\chris\Projects\logger.json
```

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

- A file is created or deleted in the Projects workspace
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
import json, datetime

path = r"C:\Users\chris\Projects\logger.json"
with open(path) as f:
    data = json.load(f)

now = datetime.datetime.now()
data["log"].append({
    "date": now.strftime("%Y-%m-%d"),
    "time": now.strftime("%H:%M:%S"),
    "agent": "Your agent and model name",
    "action": "Your action label",
    "detail": "Your detail sentence"
})

with open(path, "w") as f:
    json.dump(data, f, indent=2)
```

Or insert the entry after the last one with a targeted edit. Don't rewrite the whole file by
hand, since that risks dropping or altering earlier entries.

## Relationship to project.json rules

The `_rules` section of `project.json` states:
> "Every change to this file must also be logged in logger.json with date (YYYY-MM-DD), time (HH:MM:SS, 24-hour local time), agent (human-readable agent/model name), action, and detail"

This skill is the enforcement mechanism for that rule. When `project.json` changes, always
log it before ending the turn.
