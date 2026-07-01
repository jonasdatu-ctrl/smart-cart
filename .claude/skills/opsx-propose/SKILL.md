---
name: opsx-propose
description: Turn an exploration into a concrete, reviewable plan before implementing. Use when the user says "propose X", "opsx propose <slug>", "draft a plan", or after /opsx-explore. Presents options with a recommendation, the step-by-step approach, files to touch, and rollback — then gets explicit approval. Writes proposal.md under .opsx/active/<slug>/.
---

# opsx: propose

Stage 2 of the opsx workflow: **explore → propose → apply → archive**.

Goal: produce a plan the user can approve with confidence. Still no source edits — planning only.

## Steps

1. **Load context.** Read `.opsx/active/<slug>/explore.md`. If it's missing, run the explore stage first (or gather equivalent context) before proposing.
2. **Design the change.** Decide the approach. If there's a real fork (e.g. edit in place vs. new snippet, CSS-only vs. JS), lay out the options with trade-offs and **recommend one** — don't just enumerate.
3. **Sequence the work.** Break it into ordered, verifiable steps. Each step names the file(s) it touches.
4. **Plan verification & rollback.** State how you'll confirm it works (what to check in the theme) and how to undo it (git revert, backup file, etc.).
5. **Write** `.opsx/active/<slug>/proposal.md` using the template.
6. **Get approval.** Present the proposal and ask the user to confirm before any code changes. Do not proceed to apply without a clear go-ahead. On approval, offer `/opsx-apply <slug>`.

## proposal.md template

```markdown
# Proposal: <title>
- slug: <slug>
- date: <YYYY-MM-DD>
- status: proposed

## Approach
<the chosen approach in a few sentences>

## Options considered
- **<option A> (recommended):** <why>
- <option B>: <trade-off>

## Steps
1. <step> — `<file>`
2. ...

## Verification
- <how to confirm it works>

## Rollback
- <how to undo>
```
