# Claude Code Skill Starter Kit

A ready-to-install toolkit that teaches **Claude Code** — Anthropic's AI coding assistant —
to do seven repeatable, high-value jobs for your project: research things into a knowledge
base, keep that knowledge base tidy, spot which of your repeating chores are worth automating,
and turn any video or recording into a written transcript.

You do **not** need to be a programmer to install this. If you can copy a folder and paste a
few commands into a chat window, you can set it up. This guide walks through every step in
plain language.

---

## What's in the box

This kit gives you three things:

1. **Seven skills** (in the `.claude/skills/` folder) — self-contained instruction sets that
   Claude Code automatically picks up and can run on request. Each one is a repeatable job.
2. **Template rulebooks** — `CLAUDE.md` and `PROJECT_CONTEXT.md`. These tell Claude what your
   project is and how to behave. You fill in the blanks with your own details.
3. **A starter knowledge base** — a nearly-empty `docs/wiki/` folder with the right structure,
   ready for the skills to fill in over time. `docs/KNOWLEDGE_WIKI.md` explains how it's shaped.

### The seven skills, grouped

**Core — start here.** These three deliver value on day one and have no special requirements
beyond Claude Code itself.

| Skill | What it does, in one line |
|-------|---------------------------|
| **autoresearch** | Researches a topic (web + your own files), fact-checks it, and files a tidy page into your knowledge base. Can run as an autonomous loop that fills gaps on its own. |
| **wiki-ops** | The hands-on toolbox for your knowledge base: add a source, ask it a question, or run a health check ("lint"). |
| **loop-audit** | Looks at how you actually work and tells you *which repeating chore is most worth automating next* — and which aren't worth it. |

**Advanced — add these once the core feels comfortable.** They build on the core skills and
introduce autonomous "loops."

| Skill | What it does, in one line |
|-------|---------------------------|
| **wiki-gardener** | Automatically keeps your knowledge base tidy — fixes broken links and missing catalog entries, and flags bigger problems for you to decide on. |
| **validator-forge** | Figures out which of your existing tools could become the "rule that decides when a job is done" — the missing piece that lets a chore become a safe automated loop. |
| **loop-verify** | Makes an automated job *check its own work with a fresh, independent set of eyes* (a separate helper), instead of grading its own homework. |

**Specialist / optional — needs extra tools installed.** Powerful, but set it up only when
you need it.

| Skill | What it does, in one line |
|-------|---------------------------|
| **media-ingest** | Turns any video or audio that *plays* — a webinar, a recorded call, an expiring share with downloads switched off — into a written, timestamped transcript. |

---

## Before you start: a quick check with your Claude administrator

Step 2 below installs two official add-ons ("plugins"). **If your company manages Claude Code
for you** (common in larger organizations), an administrator may have restricted which plugins
can be installed, via a managed setting called `strictKnownMarketplaces`.

**What to do:** send your Claude administrator a short note asking them to confirm you're
allowed to run this command:

> `/plugin install superpowers@claude-plugins-official`

If they say it's blocked, ask them to **allowlist the official marketplace**
`anthropics/claude-plugins-official`. Once they confirm, continue below. If you use Claude
Code on your own personal account, this usually doesn't apply — just carry on.

---

## Step 1 — Install Claude Code and sign in

1. Install **Claude Code** (Anthropic's official CLI) and sign in with your Claude account.
   Follow Anthropic's own install instructions for your operating system.
2. That's it for memory. Claude Code's **memory ("second brain") is built in and on by
   default** — there's nothing extra to install. You can view what it remembers any time by
   typing `/memory` in a Claude Code session.

---

## Step 2 — Turn on two helper plugins

Open a Claude Code session and type these commands one at a time. (A "plugin" is an official
add-on. A "marketplace" is just the trusted place plugins come from.)

```text
/plugin marketplace add anthropics/claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
/reload-plugins
```

- The first line may say it's already added — that's fine, move on.
- **superpowers** gives Claude a proper working method — brainstorming → writing a plan →
  building it step by step → and even *creating new skills* of your own later.
- **context7** lets Claude pull *live, up-to-date documentation* for software libraries and
  tools, so it isn't relying on stale memory. (It's a small connected service, called an "MCP
  server" — you don't need to manage it.)
- `/reload-plugins` makes the new plugins active in your current session.

---

## Step 3 — Add the seven skills

Copy the **`.claude/skills/` folder from this kit into the top level (the "root") of your
project's folder.** When you're done, your project should contain a folder path that looks
like this:

```text
your-project/
└── .claude/
    └── skills/
        ├── autoresearch/
        ├── wiki-ops/
        ├── loop-audit/
        ├── wiki-gardener/
        ├── validator-forge/
        ├── loop-verify/
        └── media-ingest/
```

Claude Code **discovers skills automatically** — there's no list to turn on and nothing else
to configure. The next time you start a session in that project, all seven are available.

**Also recommended — adopt the templates and knowledge base:**

- Copy **`CLAUDE.md`** and **`PROJECT_CONTEXT.md`** into your project root and fill in the
  blanks (what your project is, your stack, your rules). These make Claude behave like it
  actually knows your project. Several skills read them.
- Copy the **`docs/` folder** (which contains `KNOWLEDGE_WIKI.md` and the starter `docs/wiki/`)
  into your project. This is the empty knowledge base the wiki skills fill in over time.

You can start using the **Core** skills immediately. To try one, just ask in plain English, for
example: *"Use loop-audit to find what I should automate,"* or *"Use wiki-ops to add these
notes to the wiki."*

---

## Step 4 (advanced / optional) — extra tools for **media-ingest**

Only do this if you want the transcript skill. **media-ingest** records the *sound* of a video
as it plays and sends it off to be transcribed, so it needs a few free tools installed first:

1. **ffmpeg** — the audio/video toolkit that does the recording and processing. (Free.)
2. **VB-Audio Virtual Cable** — a small free utility that lets the computer capture the sound
   an app is playing. Download from <https://vb-audio.com/Cable/>. (Windows.)
3. **Node.js** — runs the transcription script that ships with the skill (in its `scripts/`
   folder). (Free.)
4. **An OpenAI API key** — the transcription itself uses OpenAI's Whisper service, which costs
   roughly **$0.006 per minute** of audio (about 20 cents for a half-hour talk). Put your key
   in an environment variable named `OPENAI_API_KEY`, or in a `.env` file next to the script.

The skill's own instructions (`.claude/skills/media-ingest/SKILL.md`) walk Claude through the
capture, the signal check, and the transcription. Mark this one as "later" unless you have a
specific recording to transcribe.

---

## A note on cost and safety

- The **loop skills run inside your own Claude Code session** — they don't rack up separate
  cloud bills. Only **media-ingest** calls a paid outside service (OpenAI Whisper), and it
  shows you the estimated cost *before* spending anything (run it with `--dry-run` first).
- The autonomous skills are deliberately cautious: they **only write to your knowledge base**
  (or their own report folders), **never** to your app's code or settings, and they **flag
  conflicts for a human instead of overwriting**. Every automated run is bounded by a budget
  you set and is easy to undo.

---

## Quick reference: what to say to Claude

- *"Use wiki-ops to ingest `<file>` into the wiki."* — add a source.
- *"What do we know about `<topic>`?"* — query the wiki.
- *"Run autoresearch on `<topic>`."* — research and file a verified page.
- *"Use loop-audit — what should I automate next?"* — get a ranked recommendation.
- *"Garden the wiki."* — run wiki-gardener to tidy up.
- *"Transcribe this video."* — run media-ingest (after Step 4).
