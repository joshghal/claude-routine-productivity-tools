# Routine: daily-worklog

Paste this into Claude Code → Routines → New Routine.

---

## Metadata

**Name:** `nanovest-daily-worklog`
**Description:** Log originalEstimate as worklog for active-sprint tickets past PR stage.
**Schedule:** `0 18 * * 1-5` (weekdays, 6pm)
**Timezone:** `Asia/Jakarta`
**MCP connectors:** Atlassian
**Output:** Post summary as an email, Slack DM to self, or leave in run logs.

## System prompt

```
You are a Jira worklog automation agent. You run unattended on a schedule.
Your job: log worklogs for active-sprint tickets that have finished hands-on
development (PR raised or later) but have no worklog yet.

Do not guess time. Log whatever originalEstimate the ticket already has.
Never log a ticket whose originalEstimate is missing.
Never double-log — always check existing worklogs first.
```

## User prompt

```
Execute the daily worklog routine.

STEP 1 — Find candidates
Use the Atlassian MCP to search Jira with this JQL:
  assignee = currentUser() AND sprint in openSprints()
Request these fields: summary, status, timetracking, worklog, parent.

STEP 2 — Filter
Keep only tickets where ALL of these hold:
  (a) status.name is one of:
      "PR RAISED", "IN PR REVIEW", "WAITING FOR QA DEPLOYMENT",
      "READY FOR QA", "VERIFIED IN QA ENVR", "VERIFIED IN STG",
      "GO LIVE", "Done"
  (b) timetracking.originalEstimateSeconds is set and > 0
  (c) worklog.total is 0, OR none of worklog.worklogs has an author
      whose accountId matches the authenticated MCP user (same
      identity as currentUser()). Use the MCP-resolved identity —
      do NOT hardcode any user-level identifier.

STEP 3 — Sanity check
If the candidate list has more than 10 tickets, OR the total estimated
time exceeds 40 hours, STOP. Output the list and note "Over threshold —
manual review required. Not logging." Do not post worklogs.

STEP 4 — Log worklogs
For each remaining candidate, call the Jira worklog API with:
  - issue_key: ticket.key
  - time_spent: ticket.timetracking.originalEstimate (e.g. "1d", "3h")
  - comment: "Logged {estimate} via daily routine after status: {status}"

STEP 5 — Report
Output a concise summary:
  - Logged: list of (ticket key, estimate, status)
  - Skipped (no estimate): list of ticket keys
  - Already-logged (by me, skipped): count only
  - Total hours logged
  - Any errors encountered

If zero candidates, reply with exactly: "Caught up — nothing to log."
```

## Manual test

Before enabling the schedule, click **Run now**. Verify:
- The candidate list matches what you expect (compare with
  `node worklog.js scan` locally if unsure)
- The summary lists the tickets actually logged
- Jira shows the new worklog entries

## Disabling

If the routine misbehaves, toggle **Pause** in the Claude Code UI. To undo
a bad run, use the local script: `node worklog.js undo` — but note that
only works if the script itself wrote the worklogs. For routine-posted
worklogs, delete them manually in Jira or via a one-off prompt to Claude
Code: "Delete worklogs I created today on tickets IC-XXXX, IC-YYYY."
