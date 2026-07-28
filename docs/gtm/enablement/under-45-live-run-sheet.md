# Under-45 Live Setup — Run-Sheet (single session, live install)

For when you have **under 45 minutes** and want the room **set up live** — no prework. Goal: every
attendee leaves with Claude Code installed, the **full toolkit** in place (workflow + skills +
memory), a project rulebook, and one saved memory. The daily loop is a **facilitator demo** they
re-run themselves later from the kit — there isn't time to have everyone build hands-on in under 45.

**This is the tightest format.** Live install for a non-technical room is the long pole. Two things
protect the clock:
1. **Confirm the plugin admin-check first** (see prereqs) — a blocked `/plugin` install is the single
   thing that derails the session.
2. **You drive; they follow the low-risk parts.** Don't wait for all six people to finish every step —
   keep moving and catch stragglers at the checkpoints.

## Before the room arrives (prereqs)

- **Plugin install is permitted.** Confirm with the Claude admin that a normal user can run
  `/plugin install superpowers@claude-plugins-official` — a managed `strictKnownMarketplaces` setting
  can block it. **This is the make-or-break prereq.** (Fallback if blocked: skip the plugin step live,
  hand out the skills folder only, and have the admin enable superpowers afterward.)
- **Enterprise sign-in method known** (SSO vs. a console-issued key), confirmed with the Claude admin.
- **The starter kit is staged.** Either an **Azure DevOps repo** they Download-as-ZIP, or a **zip** you
  hand out — and for this live format, pre-place `starter-kit/` on each machine so dropping
  `.claude/skills/` into their project is instant. (See the facilitator guide's "Distributing the
  starter kit.")
- **VS Code installed**, with permission to install extensions.
- **Your machine:** VS Code + a terminal open side by side, the starter kit reachable, deck ready.

## The session (~40 min, live)

| By | Beat | Land it before moving on (✅) |
|---|---|---|
| 0:00 | **Framing** — 3m — director/developer, the spine, "5 pieces + the toolkit" | Room can repeat the spine |
| 0:03 | **Install Claude Code** — 10m — VS Code terminal → PowerShell one-liner → close/reopen → `claude` + sign in | Everyone at a `claude` prompt |
| 0:13 | **Memory is free** — 3m — `/memory`; tell it one true fact; it's saved automatically | Everyone ran `/memory` / saw a saved fact |
| 0:16 | **Install the toolkit** — 7m — `/plugin install superpowers` + `context7`, `/reload-plugins`; copy the `.claude/skills/` folder in | "What skills do you have?" → lists them |
| 0:23 | **Give it a rulebook** — 6m — Claude drafts `CLAUDE.md` + `PROJECT_CONTEXT.md`; read it before accepting | "What are we building?" → right, from their file |
| 0:29 | **The daily loop — DEMO** — 9m — you drive one loop (talk → plan → build → check) on the shared screen; they watch | Room saw a plan approved, then a result checked |
| 0:38 | **Wrap** — 3m — what they now have; run your own loop this week; the kit is the reference | — |
| **~0:41** | ~4 min buffer to the hour's 45 | — |

## Hands-on vs. demo in this format

- **Hands-on (everyone does it):** install Claude Code · memory · the toolkit install · the rulebook.
- **Demo (they watch, re-run later):** the daily loop, the Azure DevOps PR, skills in action — all in
  `setup-guide.md` / `workflow-runbook.md` for their own first week.

## If you fall behind

- The **rulebook** (0:23) can shrink — have Claude draft it and move on; they refine it later.
- The **loop demo** can drop to ~5 min — show talk → plan and stop; the full loop is in the kit.
- **Never cut:** installing Claude Code and installing the toolkit. Those two *are* the point of a
  "setup + toolkit" session — everything else can move to self-serve.

## What "the full toolkit" means here

One install and one folder copy give the room the whole setup:
- **Memory (2nd brain)** — built into Claude Code, on by default (`/memory`). Nothing to download.
- **The workflow + skill-creating** — the `superpowers` plugin (brainstorm → plan → build → create new
  skills). **Live docs** — the `context7` plugin.
- **The skills** — the starter kit's `.claude/skills/` (research, a "what to automate?" audit, and
  more). See `starter-kit/README.md`.
