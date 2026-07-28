# Your Project — agent guide

This is the rulebook Claude Code reads first in this repo. It tells the assistant what the
project is, how it's built, the rules to follow, and where things live. Keep it short and
current — it is loaded into every session.

**Project context:** the canonical identity, purpose, and who-uses-it live in
@PROJECT_CONTEXT.md (auto-imported). Read it before making assumptions about the project.

## Stack

*(Replace this with your real stack.)* For example:

- Language / framework: `<e.g. React 18 + TypeScript, or Python + FastAPI>`
- Data / backend: `<e.g. Postgres, your API, a spreadsheet, files on disk>`
- Where the code lives: `<your source directories>`

## Commands (the gate — run before claiming done)

*(Replace with your real commands.)* For example:

```bash
<your dev/run command>
<your typecheck command>
<your lint command>
<your test command>
<your build command>
```

If a task changes code, run the relevant checks above before saying it's finished.

## Rules

- **Follow the config/data seams; don't fork the shared engine.** Customize through
  configuration and data, not by rewriting core logic, unless that is the explicit task.
- **The knowledge wiki (`docs/wiki/`) is the durable memory.** Chat is ephemeral; lasting
  knowledge goes into wiki pages via the `wiki-ops` skill.
- **Flag contradictions; never silently overwrite.** When new information conflicts with an
  existing wiki page or doc, surface it for a human — don't quietly resolve it.
- **The autonomous loop skills write only to `docs/wiki/` (or their own report folders).**
  They never edit app code, schema, access control, or auth. Anything else is a human-gated
  change.
- **No metered/cloud spend from the loop skills.** They run in your local Claude Code session.
- **Match the existing style.** Follow the conventions already in the codebase rather than
  introducing new ones.

## Where things live

- **Project context:** `PROJECT_CONTEXT.md` — identity, purpose, who uses it.
- **Knowledge wiki:** `docs/wiki/` — structured pages (`sources/`, `entities/`, `concepts/`,
  `analyses/`), plus `index.md`, `memory.md`, `log.md`. Schema in `docs/KNOWLEDGE_WIKI.md`.
- **Skills** (`.claude/skills/` — auto-discovered by Claude Code):
  - `autoresearch` — autonomous research loop that grows the wiki (web + repo → verified pages).
  - `wiki-ops` — ingest sources into the wiki, query it, and lint it for health.
  - `loop-audit` — audit your workspace for repeating work and recommend what to automate next.
  - `wiki-gardener` — autonomous maintenance loop that keeps the wiki internally consistent.
  - `validator-forge` — find which capability can become the "rule that decides done" for a loop.
  - `loop-verify` — independent, fresh-context scoring of a loop's output (no self-grading).
  - `media-ingest` — turn any media that plays (webinar, recorded call, expiring share) into a
    verified transcript.
