# worklog-agent

Auto-log Jira worklogs for active-sprint tickets that passed PR stage. Runs as
a Claude Code routine in Anthropic's cloud — no laptop, no Node, no local
state.

> Built for a Nanovest-style Jira workflow (`PR RAISED` / `IN PR REVIEW` /
> `WAITING FOR QA DEPLOYMENT` / ...). Adjust the status list in
> `routines/daily-worklog.md` for other workflows.

## How it works

1. A Claude Code routine runs on a cron schedule.
2. It queries Jira via the **Atlassian MCP connector** for active-sprint
   tickets assigned to the authenticated user.
3. Filters to tickets that are past PR with an `originalEstimate` and no
   existing worklog by the current user.
4. Posts a worklog equal to `originalEstimate` for each.
5. Reports the summary in the run log.

No code. Just a markdown prompt + MCP.

## Files

- `routines/daily-worklog.md` — the routine prompt (source of truth)
- `SETUP.md` — step-by-step deployment guide
- `CLAUDE.md` — context for Claude Code sessions editing this repo

## Quick deploy

See [`SETUP.md`](SETUP.md) — connect the Atlassian MCP, paste the prompt
from [`routines/daily-worklog.md`](routines/daily-worklog.md), set the cron
(weekdays, 18:00 local = `0 11 * * 1-5` UTC for `Asia/Jakarta`), enable.
