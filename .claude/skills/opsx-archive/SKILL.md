---
name: opsx-archive
description: Close out a completed unit of work — summarize the outcome and move its artifacts out of the active workspace. Use when the user says "archive X", "opsx archive <slug>", "wrap up", or after /opsx-apply is verified. Writes a summary and moves .opsx/active/<slug>/ to .opsx/archive/<slug>/.
---

# opsx: archive

Stage 4 (final) of the opsx workflow: **explore → propose → apply → archive**.

Goal: leave a clean record and clear the active workspace so the next unit of work starts fresh.

## Steps

1. **Confirm it's done.** Check that `.opsx/active/<slug>/apply.md` exists and the change was verified. If work is unfinished, don't archive — say what's left.
2. **Write the outcome** to `.opsx/active/<slug>/summary.md` using the template — a one-glance record of what was done and how it landed.
3. **Move the folder** from `.opsx/active/<slug>/` to `.opsx/archive/<slug>/` (create `.opsx/archive/` if needed).
4. **Report** the archive location and a one-line outcome. If the user hasn't committed, remind them the artifacts and code changes are still uncommitted (commit/push only if they ask).

## summary.md template

```markdown
# Summary: <title>
- slug: <slug>
- date: <YYYY-MM-DD>
- status: archived
- outcome: shipped | reverted | parked

## What was done
<2-4 sentences>

## Files touched
- `<file>`

## Follow-ups
- <anything deferred, or "none">
```
