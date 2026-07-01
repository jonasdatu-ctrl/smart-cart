---
name: opsx-explore
description: Kick off a unit of work by investigating the problem before touching code. Use when the user says "explore X", "look into X", "opsx explore", or at the start of any non-trivial change to gather context, map affected files, and surface risks and open questions. Produces an exploration note under .opsx/active/<slug>/.
---

# opsx: explore

Stage 1 of the opsx workflow: **explore → propose → apply → archive**.

Goal: understand the task well enough to write a trustworthy proposal. Do NOT edit source files in this stage — this is read-only investigation.

## Steps

1. **Name the work.** Derive a short kebab-case `<slug>` from the task (e.g. `cart-free-shipping-bar`). Create `.opsx/active/<slug>/` if it doesn't exist.
2. **Gather context.** Read the relevant files (this repo is a Shopify theme — `.liquid` sections/snippets, settings, assets). Use search to find every place the affected behavior lives. Prefer the dedicated Read/Grep tools over dumping whole files to the shell.
3. **Map impact.** List the files/sections that would change and anything downstream that depends on them (shared classes, settings schema keys, JS hooks).
4. **Surface risks & unknowns.** Note edge cases, things that could break (raw Liquid blocks, cart AJAX behavior, existing class name collisions), and any questions only the user can answer.
5. **Write the note** to `.opsx/active/<slug>/explore.md` using the template below.
6. **Report** a concise summary to the user and offer to run `/opsx-propose <slug>` next. If there are blocking questions, ask them now.

## explore.md template

```markdown
# Explore: <title>
- slug: <slug>
- date: <YYYY-MM-DD>
- status: explored

## Task
<what the user actually wants, in your words>

## Findings
- <file:line references and what lives there>

## Affected surface
- <files / sections / settings that would change>

## Risks & edge cases
- <...>

## Open questions
- <blocking questions for the user, or "none">
```

Keep it tight. The value is accurate file references and honest risks, not length.
