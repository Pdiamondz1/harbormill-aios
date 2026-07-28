# Setup Guide — Session 1: Set It Up (Modules 0–3)

This is the hands-on reference for your first live session. By the end, Claude Code will be
installed on your machine, signed in, and aware of your project — with a working memory that
survives you closing your laptop and coming back tomorrow.

No prior coding experience is assumed. If a term below feels unfamiliar, check
[`00-glossary.md`](00-glossary.md) first — it defines every term this guide uses, with a
Windows-admin analogy for each.

Every worked example in this guide uses the same small, deliberately fake project — the
**Contoso Server Health Report** — so nothing here ever touches a real client's details. See
[`examples/contoso-server-health/`](examples/contoso-server-health/) for the finished files this
guide asks you to model your own on.

**Estimated time:** ~45–60 minutes, most of it in Module 1 (installing and signing in once).

---

## Module 0 — What you're about to do

**What / why.** Before touching a keyboard, get the one idea that makes everything else make
sense:

> You are the director. Claude is the developer. You don't write code — you tell Claude what you
> want, check what it did, and keep the notes.

You never need to read or write code. You describe the outcome you want, in plain English;
Claude does the typing; you check the result and decide whether to keep it. Every module from
here on is one piece of standing that up.

Claude Code, set up the Harbormill way, is **five pieces** working together. This guide (Modules
1–3) sets up the first two; Session 2 (`workflow-runbook.md`) covers the rest:

1. **Rulebook** (`CLAUDE.md`) — the standing rules Claude reads before doing anything: what the
   project is, what it's built on, what it must never do. **Module 2.**
2. **Memory (2nd brain)** — notes Claude keeps between conversations, so it remembers decisions
   and people without being reminded every time. **Module 3.**
3. **Skills** — saved, reusable instructions for a job you'll want done the same way every time.
   Session 2.
4. **Safe sandbox** (branch / worktree) — a separate copy of the project to try changes in,
   without touching the version everyone else relies on. Session 2.
5. **Tool connections** (MCP) — wired-up access to your real tools, so Claude can read and act on
   them directly. Session 2.

If any of those five words is new to you, that's fine — that's what
[`00-glossary.md`](00-glossary.md) is for.

**What the five pieces are *for*.** They aren't five ends in themselves — they exist to build one
thing: a **loop**. A loop is a repeating job Claude does the same way every time, that eventually
runs *without you*. You'll run the loop by hand all through these sessions (Module 4 names its five
steps); a skill (Module 6) saves those steps; putting a saved job on a schedule is that same loop
with you stepped out. That last part is the whole reason to set any of this up — and it's what
Harbormill means by a "loop." Everything from here builds toward it.

**✅ Checkpoint:** before moving on, you should be able to name the 5 pieces above in your own
words, and repeat the spine sentence back without looking. If you can't yet, re-read this module —
everything else builds on it.

---

## Module 1 — Get the tools on your machine

**What / why.** Claude Code runs **two ways, and you'll use both.** Once it's installed and signed
in, you talk to it inside VS Code either as a **chat panel** (the friendly, everyday face) *or* in a
**terminal** (the fuller cockpit, and where you'll run commands later). Same Claude either way — you
install it once, then meet it in two places. Nothing about VS Code, Windows, or PowerShell changes;
Claude Code sits on top of what you already use.

### Step 1 — Install and sign in (once, inside VS Code)

Do the whole install in VS Code's own terminal — no separate window — so everything stays in one place.

1. **Open VS Code and open your project folder.** **File → Open Folder…** and pick the folder you'll
   work in. This matters: Claude anchors its rulebook and memory to whatever folder is open, so always
   open the project *first*.

2. **Open the built-in terminal.** Menu bar → **Terminal → New Terminal** (or press `` Ctrl+` ``). It
   opens along the bottom of the window and starts in **PowerShell** — the Windows default, and the
   shell this guide uses throughout. You don't need to change it.

   ![screenshot: opening a new terminal panel from VS Code's Terminal menu](screenshots/vscode-terminal-open.png)

3. **Install Claude Code** — paste this line and press Enter:

   ```powershell
   irm https://claude.ai/install.ps1 | iex
   ```

   That downloads and runs Anthropic's own installer — no Administrator rights, nothing to install
   beforehand, done in under two minutes.

   > *Using Git Bash instead?* Only if your team already standardised on it (it needs Git for Windows
   > installed first). The line there is `curl -fsSL https://claude.ai/install.sh | bash`. Everything
   > after this step is identical either way — but if you have no reason to switch, stay in PowerShell.

   ![screenshot: the Claude Code installer running in VS Code's integrated terminal](screenshots/claude-code-installer.png)

4. **Close and reopen the terminal.** Click the terminal's trash-can (🗑) to close it, then `` Ctrl+` ``
   to open a fresh one. This step is required: the installer adds the `claude` command to your PATH,
   and a terminal only picks that up after it restarts. Skipping it is the #1 reason `claude` "isn't
   recognized" in the next step.

5. **Sign in with your Enterprise account.** In the fresh terminal, type `claude` and press Enter. The
   first time, it opens a sign-in prompt in your browser.

   > **Before you sign in:** confirm the exact provisioning method with your Claude admin —
   > Enterprise accounts vary (some use single sign-on, others a console-issued key), so don't
   > guess. Your facilitator will confirm this on the day if it isn't settled yet.

   ![screenshot: the Claude Code sign-in prompt in a browser window](screenshots/claude-code-sign-in.png)

### Step 2 — Face A: the extension (the chat panel)

This is the friendly, everyday face — a chat box, a plan you can approve *before* Claude acts, and a
side-by-side view of every change.

1. Click the **Extensions** icon on the left sidebar (or press `Ctrl+Shift+X`), search **Claude
   Code**, and click **Install** on the one published by **Anthropic** — confirm the publisher, a
   similarly-named community extension is not the same thing.

   ![screenshot: searching "Claude Code" in the VS Code Extensions panel](screenshots/vscode-extensions-search.png)

2. Open the panel and type `Hello` into the **"Ask Claude to edit…"** box. When Claude replies,
   Face A works. This is the face to reach for by default.

### Step 3 — Face B: the terminal (the fuller cockpit)

You've already met Face B — it's the same VS Code terminal you installed and signed in from. A
**terminal** is just a plain text window where you type commands and read typed replies; it's exactly
like the PowerShell windows you already use. You'll lean on it for Session 2's commands, so get
comfortable with it now.

1. **Claude is already running here** from the sign-in step — you'll see the Claude Code prompt (a
   `>` waiting for input) and a line showing the current permission mode. That prompt *is* Face B,
   live. *(If you closed the terminal, press `` Ctrl+` `` and type `claude` to bring it back.)*

2. **Say hello:** type `Hello` and press Enter to confirm it answers here too.

   ![screenshot: a plain "Hello" typed to Claude Code with its reply shown](screenshots/claude-hello-reply.png)

**Optional — add a status line (the cockpit readout).** A fresh install does *not* show a
model/context/cost row at the bottom; that's a small extra you turn on, and the easy way is to have
Claude build it for you. Type:

```text
/statusline show the model, context left, session cost, and git branch
```

Claude writes a tiny status-line script and the one settings entry that points at it, and the row
then appears at the bottom of every session. It's pure polish — it consumes no tokens and nothing
depends on it — so treat it as a nice-to-have, not a required step.

![screenshot: the Claude Code status line in a VS Code terminal — model, context, cost, session](screenshots/claude-terminal-statusline.png)

> **Windows note for facilitators:** `/statusline` may generate a shell script that expects Git Bash
> (and `jq`) on the machine. Pre-test it on the session device; if it doesn't render cleanly, leave it
> off — it's optional polish and the training doesn't hinge on it.

**Which face, when?** Use the **chat panel** for everyday directing — it's the friendlier read, and
it shows you a plan to approve and diffs to check. Drop to the **terminal** when a step needs a typed
command (all of Session 2's `git`, `python`, and `az` steps), or when you want the fuller cockpit —
the status line, `/model` to switch models, and the like. It's one Claude; pick whichever the moment
calls for.

**✅ Checkpoint:** Claude replied to your `Hello` — in the panel, the terminal, or both. That's the
round trip working end to end: you typed plain English, Claude answered in plain English. *(The
cockpit status line is optional polish, above — not part of this checkpoint.)*

### Troubleshooting

- **The install command does nothing, or PowerShell says it can't run scripts.** Some
  organization-managed machines restrict what PowerShell can run. This is a policy setting your
  Claude admin or IT policy owner controls — ask them, don't try to bypass it yourself.
- **Signing in opens a browser page that just spins, or shows an error.** This almost always means
  the account provisioning method doesn't match what you tried (see the callout above). Stop and
  confirm with your Claude admin rather than retrying repeatedly.
- **`claude` isn't recognized as a command.** Close and reopen PowerShell (or VS Code's terminal)
  once after installing — this refreshes the list of commands your terminal knows about.
- **The VS Code extension search shows nothing, or several similarly-named results.** Confirm the
  publisher is **Anthropic** before installing; a similarly-titled community extension is not the
  same thing.
- **The extension opened a chat panel, but you wanted a terminal (or vice-versa).** That's expected —
  the extension's default face *is* the chat panel. For a terminal, use `` Ctrl+` `` (or Terminal →
  New Terminal) and type `claude`; to switch the panel back, there's a "Switch back in Settings" link
  in the panel itself. Both are the same Claude.

---

## Module 1B — Install the full toolkit

**What / why.** Installing Claude Code (Module 1) gives you the app and — for free — its **memory**.
Two more quick steps turn it into the full kit: a **workflow** (so Claude can brainstorm an idea into a
plan, build it in careful steps, and even create its own new skills) and a **skills folder**
(ready-made recipes, like automatic research and a "what should we automate?" audit). All of it
installs in a couple of minutes.

> **Facilitator / admin note — check this BEFORE the session.** On a managed Enterprise account, an
> admin can block plugin installs (a setting called `strictKnownMarketplaces`). Confirm with your
> Claude admin that a normal user can run `/plugin install superpowers@claude-plugins-official` — or
> have them allow the official `anthropics/claude-plugins-official` marketplace. If plugins are
> blocked, step 2 below won't run in the room.

### Do it

1. **Memory is already on** — you don't install it. Claude Code keeps a per-project memory
   automatically (Module 3 uses it). See it any time:

   ```text
   /memory
   ```

2. **Add the workflow + live docs.** In a Claude session, type each line:

   ```text
   /plugin marketplace add anthropics/claude-plugins-official
   /plugin install superpowers@claude-plugins-official
   /plugin install context7@claude-plugins-official
   /reload-plugins
   ```

   `superpowers` is the thinking workflow — brainstorm → plan → build in careful steps → and even
   **create new skills**. `context7` lets Claude read up-to-date documentation for the tools you use.
   *(The first line may say the marketplace is already added — that's fine.)*

3. **Get the starter kit.** Your facilitator hands it to you one of these ways:

   - **From your team's shared folder (most likely)** — open the Teams / SharePoint site your
     facilitator points you at, find the training folder, and download **`starter-kit.zip`**. Save it to
     your **Downloads** folder.
   - **From Azure DevOps** — open the repo in your browser and click **Download as ZIP** (in the
     "⋯" / Clone menu). No git needed. *(Comfortable with git? `git clone <repo-url>` works too.)*
   - **From a zip sent to you** — save the `starter-kit.zip` your facilitator sent (email / a shared
     drive / USB).

   Then unzip it — right-click → **Extract All**, or in the terminal:

   ```powershell
   Expand-Archive "$HOME\Downloads\starter-kit.zip" "$HOME\Downloads\starter-kit" -Force
   ```

   Either way, you end up with a `starter-kit` folder that contains a `.claude\skills` folder.
   *(Saved it somewhere other than Downloads, or under a different name? Change the path in the
   command to match — that's the only part that varies.)*

4. **Copy the skills into your project.** Run this **from your own project folder** — the folder you
   opened in VS Code, not from Downloads. Check the terminal prompt shows your project path first:

   ```powershell
   Copy-Item "$HOME\Downloads\starter-kit\.claude" . -Recurse -Force
   ```

   You should end up with `.claude\skills\…` inside your project. *(Prefer the mouse? Dragging the
   `.claude` folder into your project root in File Explorer does exactly the same thing.)* Running it
   twice is safe — it merges rather than nesting a second `.claude` inside the first. Claude finds the
   skills automatically; there's no list to edit. See
   [`starter-kit/README.md`](starter-kit/README.md) for what each skill does.

**✅ Checkpoint:** ask Claude, in plain English: **"What skills do you have available?"** It lists the
ones you just added — that confirms the toolkit is in place.

### Troubleshooting

- **`/plugin` says it can't add the marketplace, or nothing installs.** Your Enterprise account likely
  restricts plugins — that's the admin setting in the note above. Ask your Claude admin; it isn't
  something you change yourself.
- **Claude doesn't list the new skills.** Confirm the `.claude/skills/` folder is at the *root* of the
  project folder you have open (not inside a sub-folder), then ask again.

---

## Module 2 — Give Claude its rulebook

**What / why.** `CLAUDE.md` is the one file Claude reads before doing anything on your project —
what it's built on, what commands to run, what to never do. `PROJECT_CONTEXT.md` is the fuller
story underneath it (identity, purpose, who it's for) that `CLAUDE.md` points to. Together they're
why Claude answers "what are we building?" correctly instead of guessing.

You won't write these from a blank page. You'll model them on the finished pair already in this
kit — [`examples/contoso-server-health/CLAUDE.md`](examples/contoso-server-health/CLAUDE.md) and
[`examples/contoso-server-health/PROJECT_CONTEXT.md`](examples/contoso-server-health/PROJECT_CONTEXT.md)
— and have Claude draft your own version in the same shape.

### Do it

1. **Skim the example pair once**, just to see the shape — you don't need to memorize anything.
   Notice `CLAUDE.md` is short (stack, commands, rules, where things live) and it points at
   `PROJECT_CONTEXT.md` for the fuller story.

   ![screenshot: the Contoso example's CLAUDE.md open in VS Code's editor](screenshots/vscode-claude-md-example.png)

2. **In your Claude Code terminal, inside your own project's folder**, type this — filling the
   bracket with a couple of true sentences about what you're actually building — and press Enter:

   ```text
   Create a CLAUDE.md and PROJECT_CONTEXT.md for this project, in the same shape as
   examples/contoso-server-health/CLAUDE.md and examples/contoso-server-health/PROJECT_CONTEXT.md
   from the enablement kit. Our project is: [one or two sentences about what you're building].
   ```

3. **Read what Claude drafts before accepting it.** This is the "check what it did" half of the
   spine, not a formality — correct anything wrong in plain English ("change the stack line to
   say PowerShell, not Python"). Claude will redo it and show you the change again.

   ![screenshot: Claude's drafted CLAUDE.md shown for review, with an edit requested in plain English](screenshots/vscode-new-file-claude-md.png)

4. Once both files read correctly, save them.

**✅ Checkpoint:** start a new message and ask Claude, in plain English: **"What are we
building?"** It should answer using the `PROJECT_CONTEXT.md` you just made — correctly describing
*your* project, in its own words, not a generic answer and not Contoso's.

### Troubleshooting

- **Claude answers about Contoso, not your project.** It's reading the example instead of your
  new files — confirm your `CLAUDE.md` and `PROJECT_CONTEXT.md` were saved at the root of your
  own project folder, not inside `examples/`.
- **Claude gives a vague, generic answer.** Check that your new `CLAUDE.md` actually points to
  `PROJECT_CONTEXT.md` — the Contoso example's first section does this with a line like
  `@PROJECT_CONTEXT.md`; your version needs the same line.
- **Nothing seems to have happened after step 2.** Confirm you're inside your project's folder in
  that terminal, and that the session is the same one signed in from Module 1.

---

## Module 3 — Give Claude a memory

**What / why.** Memory is a folder of notes Claude keeps *between* conversations — the "2nd
brain" from the glossary — so it remembers decisions and people without you repeating yourself.
Claude keeps one memory folder per project, on your own machine, under
`~/.claude/projects/<your-project>/memory/`. You never type or compute that path yourself —
Claude finds or creates it automatically based on the folder you're working in.

Inside, you'll find `MEMORY.md` (a short index — one line per saved memory) plus one small file
per topic Claude has been told to remember. This is exactly the shape of the kit's own seed at
[`examples/contoso-server-health/memory-seed/`](examples/contoso-server-health/memory-seed/) — its
`MEMORY.md` indexes two saved memories, one about the project's IT lead and one about a locked
scope decision. Yours will grow the same way, one saved fact at a time.

### Do it

1. **Tell Claude, in plain English, to remember something true and useful.** A decision you've
   made, or who the backup owner is, works well. For example:

   ```text
   Please remember: the backup owner for this project is [name], in case I'm out.
   ```

2. **Claude saves this on its own** — you don't create or format any file by hand. To see what it
   did, ask Claude "where did you save that?" and open the folder it names in VS Code's Explorer.

   ![screenshot: a project's memory folder open in VS Code's file Explorer, showing MEMORY.md](screenshots/vscode-memory-folder.png)

3. **Open `MEMORY.md`** inside that folder — a short index, one line per memory, in the same shape
   as the kit's own example.

**✅ Checkpoint:** close this session entirely and start a brand-new one — a **fresh chat** — from
the same project folder (type `claude` again). Ask it: **"What do you remember about us?"** or
name the specific fact you saved. Claude should answer correctly, without you reminding it first.

![screenshot: a fresh Claude Code session correctly recalling a previously saved memory](screenshots/claude-remembers-checkpoint.png)

### Troubleshooting

- **The fresh chat doesn't recall anything.** Confirm you started the new session from the
  *same* project folder — memory is tied to the folder's path, so a different folder (or a
  different clone of the same project) looks like a different project to Claude.
- **You don't see a `memory` folder yet.** It's only created the first time you actually ask
  Claude to remember something — go back to do-it step 1.
- **Claude creates a new file instead of updating an existing one.** That's normal for a genuinely
  new fact — related but separate decisions get separate files, the same way the Contoso seed has
  one file for its IT lead and a second, different file for its scope decision. Check `MEMORY.md`'s
  index rather than worrying about the file count.

---

## What's next

You now have a project-aware Claude Code with a working rulebook and memory — the first two of
the 5 pieces from Module 0. Session 2 (`workflow-runbook.md`) picks up from here: the daily loop
of talk → plan → build → check → save, skills, the safe sandbox, and connecting Claude to your
real tools.
