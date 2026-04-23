# Worklog Agent — Claude Code Context

## Purpose

Auto-log Jira worklogs for active-sprint tickets that passed PR stage. The
premise: estimates are already agreed on the ticket — the gap is that the
human forgets to log. So the agent logs the `originalEstimate` on tickets
that have moved past PR with no existing worklog. It never guesses actual
hours.

## Deployment model

Cloud-only. Runs as a **Claude Code routine** on a cron schedule, using the
**Atlassian MCP connector** for all Jira interactions. No local code, no
Node, no state file.

The routine is created via https://claude.ai/code/routines — configure once,
it runs unattended.

## Repo layout

- `routines/daily-worklog.md` — canonical prompt. Paste into the routine's
  Instructions field. Any behavior change (statuses, thresholds, comment
  text) happens by editing this file and re-pasting.
- `SETUP.md` — how to deploy end-to-end.
- `README.md` — overview.

## The prompt's structure (`routines/daily-worklog.md`)

- STEP 1 — JQL search of active sprint, fields `summary,status,timetracking,worklog,parent`
- STEP 2 — filter: status in allow-list, `originalEstimateSeconds > 0`, no worklog by current user
- STEP 3 — sanity check: abort if >10 candidates or >40h total
- STEP 4 — post worklog with `timeSpent = originalEstimate`
- STEP 5 — concise report

## Allow-listed statuses

Inside STEP 2(a):

- `PR RAISED`
- `IN PR REVIEW`
- `WAITING FOR QA DEPLOYMENT`
- `READY FOR QA`
- `VERIFIED IN QA ENVR`
- `VERIFIED IN STG`
- `GO LIVE`
- `Done`

If the team introduces a new status, update the list and re-paste the
prompt into the routine.

## Safety rules

- Never post a worklog without `originalEstimate` set.
- Never hardcode any user-level identifier (email, accountId) — use the
  MCP-resolved identity via `currentUser()`.
- Threshold gate (>10 tickets or >40h) must remain in the prompt to
  prevent runaway logging after an unusual sprint.
- The routine has no undo. Bad runs must be reversed manually in Jira UI.

## When user asks for changes

Most edits happen in `routines/daily-worklog.md`:

- **Add/remove a trigger status** → edit STEP 2(a) list.
- **Change the comment template** → edit STEP 4 `comment:` line.
- **Tighten/loosen thresholds** → edit STEP 3 numbers.
- **Ignore a specific project** → add a project filter to the JQL in STEP 1.

After editing, remind the user to re-paste the prompt into the routine's
Instructions field at https://claude.ai/code/routines — the file in this
repo does not auto-sync.

## What this repo is NOT

- Not a Node project. Previously had a `worklog.js` CLI fallback; removed
  in favor of the cloud-only path.
- Not stateful. Every run queries Jira fresh. Deduplication happens by
  checking existing worklogs on each ticket.
