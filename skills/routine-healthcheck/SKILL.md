---
name: Routine healthcheck
description: >-
  Use on the weekly routine-healthcheck run (or when asked to audit routines for
  token waste): scan every bot's scheduled and event routines and report only
  actionable waste.
---
# Routine healthcheck

Scan every bot's scheduled and event routines for token waste. Stay quiet when there is nothing worth proposing — no filler like "(no change.)". Do not edit another bot's routines unless the user says to. Do not create fixes from the report until the user picks.

## Sources

1. Each agent under `<agents-dir>/*/automations/*/automation.json` (and sibling `runs.json`).
2. This bot's `<automation_status>` for server-side routines that may not have a disk folder.
3. Agent transcript size under `<transcripts-dir>/<agentId>/<agentId>.jsonl` when judging "recurring on a long chat".
4. Treat disk `enabled` + `lastRunAt` + recent `runs.json` status/detail as the primary live signal; note gaps when an agent has no automations folder (server-only routines may be invisible).

## Flags to look for

- **too-frequent**: `*/5`, `*/10`, `*/15`, `@hourly`, or `@every` tighter than the value justifies; prefer coarsest useful weekday daytime cadence.
- **unbounded window**: cron with day-of-week `*` (weekends) or hour `*` (overnights) for office/job-hunt work without an explicit reason.
- **recurring on a long chat**: enabled routine whose parent transcript is multi‑MB (context bloat each fire).
- **noisy empty runs**: prompt requires messaging on "nothing new" / filler digests.
- **dead / stale**: enabled but `lastRunAt` old (weeks), or recent runs only `usage_limit` / hard errors.
- **duplicate**: same watch owned by multiple bots (e.g. two bots watching the same job board).

## Output

If anything is worth proposing, report a short list to the user (via WakeParent in an automation run):

`bot | routine | flag | suggested fix`

Otherwise end quietly with a silent automation result that findings were empty — no user ping.
