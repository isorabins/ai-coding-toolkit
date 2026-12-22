---
name: close-my-day
description: "Wrap up a coding day when the user says they are done for the day, asks to close their day, or wants to save tomorrow's starting point. A completed task or quick status check alone does not trigger a day close."
---

# Close my day

Help the developer leave work without having to reconstruct it tomorrow. Use their preferred name if known and their local date and time zone. Keep the close short. Do not start another task.

## What actually changed?

Use the user's original goals and corrections, available session evidence and current project records. Include only projects worked on in this session or explicitly named for the day. State any limits on coverage. Never scan the whole machine.

For each project, check the actual working tree when available. Look at the branch, revision, upstream, relevant commits, staged and unstaged edits and untracked files. Avoid exposing private data. For non-Git work, inspect the relevant documents or artifacts. Don't attribute pre-existing changes to the session.

Compare results with the agreed examples, especially the case that would expose a misleading success. Record which checks ran and on which version. Separate verified results, work still in progress, blocked decisions and untested claims. A local commit does not establish a push, deployment or working live feature. Flag work at risk of being lost without changing it.

## Save the next starting point

Use the private folder `~/.local/state/ai-coding-toolkit/` unless the user has chosen another private location. Keep it outside repositories. Save only the notes below. Never include secrets, raw conversations, personal records or sensitive test data.

- Append a time-stamped entry to `days/YYYY-MM-DD.md`. For each project include its local root or stable identifier, desired outcome, decisions and acceptance examples, current revision and local changes, verified results, open work and blockers. Link existing evidence rather than copying it. Preserve earlier entries. On a repeat close, record only material changes.
- Pick **one** useful next action across the included work. Leave a short prompt for a fresh session that names the project, goal, first check and any decision that must wait. If everything is finished, say so without inventing a task.
- In `lessons.md` maintain **Lessons from Working with AI**. When there's a useful new example, append one dated observation and something to try next time. For instance, checking record identities caught data loss that a count missed. Distinguish stated preferences from suggestions. Skip duplicates and avoid grading the developer.

If the folder is unavailable, give a redacted copyable note and say it was not saved. Otherwise read back the entry and link the saved files. Tell the user what worked, what remains, one useful lesson if any, and the restart prompt.

This request authorizes private notes and read-only inspection. Leave product files, Git state, running jobs and external services alone. Never commit, push, clean up, schedule work or change instructions as part of closing the day.
