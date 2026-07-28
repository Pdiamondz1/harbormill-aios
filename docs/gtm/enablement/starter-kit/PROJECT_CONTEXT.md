# Project Context

Single source of truth for this project's identity, purpose, and the people it serves.
Auto-loaded by Claude Code via a `CLAUDE.md` import. Keep it accurate — the assistant treats
it as ground truth. Replace every placeholder below with your real details.

## 1. Identity

- **What this is:** `<one or two sentences — what the project/product is and does>`
- **Who owns it:** `<your team / company / your name>`
- **Where it lives:** `<repo, product URL, or "internal only">`

## 2. Purpose & North Star

- **The problem it solves:** `<the core problem, in plain language>`
- **North Star:** `<the single outcome that matters most>`
- **Guiding principles:** `<2-4 principles that should shape decisions — e.g. "simple over
  clever", "customize in config, don't fork the engine", "the wiki is the durable memory">`

## 3. Who uses it

- **Primary users:** `<who they are and what they're trying to do>`
- **Secondary/stakeholders:** `<anyone else who reads outputs or depends on it>`
- **Access model (if any):** `<roles/permissions, or "single user">`

## 4. Stack (summary)

`<Mirror the stack section of CLAUDE.md in a sentence or two. Full detail lives in CLAUDE.md.>`

## 5. How we work

- **The knowledge wiki (`docs/wiki/`) is the durable memory.** Lasting knowledge goes into
  pages via the `wiki-ops` skill, not lost in chat.
- **Decide what to automate with a repeatability test.** Before automating a task, check it
  actually repeats, has an objective "done" rule, is safe to get wrong occasionally, and gives
  the AI the data + tools it needs. The `loop-audit` skill applies this test to your own work.
- **Customize in the config/data seams; don't fork the shared engine.**
- **Flag contradictions; never silently overwrite.**

## 6. Glossary / key terms (optional)

- `<term>` — `<what it means in this project>`
