# Setup Guide

Deploys as a Claude Code cloud routine. Needs Claude Pro ($20/mo) and the
Atlassian MCP connector.

## 1. Connect Atlassian

1. Go to https://claude.ai/customize/connectors
2. Find **Atlassian** → Connect → complete OAuth to your Jira site
3. Confirm it shows the tool count (should be 7+ interactive tools)

## 2. Create the routine

1. Go to https://claude.ai/code/routines → **New routine**
2. **Name:** e.g. `Jira Work Logger`
3. **Schedule:** `0 11 * * 1-5` (UTC) — weekdays at 18:00 Asia/Jakarta. Adjust
   the hour field for your timezone: `hour_UTC = hour_local - UTC_offset`.
4. **Connectors:** enable **Atlassian**
5. **Instructions:** paste the full prompt from
   [`routines/daily-worklog.md`](routines/daily-worklog.md)
6. Save — leave **Enabled** off for the first run

## 3. Verify with a manual run

Click **Run now** once. Expected output shape:

```
Logged:
  <KEY>  <estimate>  <status>
  ...
Skipped (no estimate): ...
Already-logged by me (skipped): <count>
Total hours logged: <N>h
Errors: None.
```

Open a few of the logged tickets in Jira and confirm the worklog entries
appear with the "Logged ... via daily routine ..." comment.

## 4. Enable the schedule

Flip the **Enabled** toggle on. Done.

## Tweaks

### Different trigger statuses

Edit the status list in `routines/daily-worklog.md` → STEP 2(a). Paste the
updated prompt back into the routine's Instructions.

### Different schedule

Update the cron in the routine's Schedule field. Minimum interval is 1h.

### Safer thresholds

STEP 3 stops at >10 tickets or >40h. Tighten or loosen by editing those
numbers in the prompt.

## Debugging

### Run says "no Atlassian/Jira MCP tools available"

The routine lost its MCP attachment. Open the routine → Connectors section →
re-enable Atlassian → save → Run now.

### Logged the wrong amount

The prompt logs `originalEstimate`. If that's off in Jira, the worklog is
off. Fix the estimate on the ticket, delete the wrong worklog in Jira UI,
re-run.

### Double-logged

The prompt checks existing worklogs by the MCP-resolved user before
posting, so double-logging shouldn't happen. If it does, delete the
duplicate in Jira UI manually.

### Status name mismatch

If the team renames a status, the routine will silently skip those tickets.
Run once manually and inspect the "Skipped" list. Add missing status names
to STEP 2(a) in the prompt.

## Deleting the routine

Claude Code routines must be deleted from the web UI:
https://claude.ai/code/routines → open → trash icon.
