---
name: opsx-apply
description: Execute an approved proposal — make the actual code changes and verify them. Use when the user says "apply X", "opsx apply <slug>", "implement the plan", or after an approved /opsx-propose. Follows the proposal step by step, edits files, verifies, and records what changed in apply.md under .opsx/active/<slug>/.
---

# opsx: apply

Stage 3 of the opsx workflow: **explore → propose → apply → archive**.

Goal: implement the approved proposal faithfully and confirm it works. This is the only stage that edits source files.

## Steps

1. **Load the plan.** Read `.opsx/active/<slug>/proposal.md`. If it isn't approved yet, stop and get approval — don't apply an unratified plan.
2. **Work the steps in order.** Make edits with the Edit/Write tools. Match the surrounding code's style and idioms (this repo is Shopify Liquid — respect `{%- raw -%}` blocks, existing BEM-ish class prefixes, and settings schema keys).
3. **Stay in scope.** Implement what the proposal says. If reality diverges from the plan, pause and flag it rather than silently expanding scope.
4. **Verify.** Run the checks named in the proposal's Verification section (e.g. `node --check` on embedded JS, visual/behavioral review). Report results honestly — if something failed, say so with the output.
5. **Record** `.opsx/active/<slug>/apply.md` using the template.
6. **Report** what changed and its verification status. Offer `/opsx-archive <slug>` once the work is confirmed. Do NOT commit or push unless the user asks.

## apply.md template

```markdown
# Apply: <title>
- slug: <slug>
- date: <YYYY-MM-DD>
- status: applied

## Changes
- `<file>`: <what changed>

## Verification
- <check> → <result>

## Deviations from proposal
- <anything done differently, or "none">
```
