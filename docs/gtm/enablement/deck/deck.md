<!-- After editing this file, regenerate the deck: cd docs/gtm/enablement/deck && python build_deck.py -->
# Directing Claude
@layout: title
- Building Software You Don't Have to Babysit
@notes:
Welcome the room. Introduce yourself and Harbormill in one line. State the one idea up front:
by the end of these two sessions, this team will be able to install, run, and maintain Claude
Code on their own — no developer background required. Everything today is taught against one
small, deliberately fake example (Contoso Server Health Report) so nothing here ever touches
their real project. This deck shows the exact commands and prompts on-screen — trainees can copy
them straight off the slide. Keep this slide short — it's a title card, not a talk.
---
# You're the director
- "You are the director. Claude is the developer. You don't write code — you tell Claude what you want, check what it did, and keep the notes."
@notes:
Read the sentence on the slide close to verbatim — it's the one idea everything else unpacks.
You never need to read or write code yourself. You describe the outcome you want, in plain
English; Claude does the typing; you check the result and decide whether to keep it. That's
the whole job, today and every day after. Everything in the next two sessions is one piece of
standing that up.
---
# What you'll be able to do
- Install, sign in, and talk to Claude in plain English
- Give Claude a rulebook + memory so it knows your project
- Run the daily loop: talk, plan, build, check, save
- Ship real work as a pull request in Azure DevOps
- Run a saved skill and connect Claude to your live tools
- Know how this survives you being out — or gone
@notes:
This is the destination, stated before the map. By the end of Session 2 every attendee will
have done all of these against the Contoso example — not watched a demo, actually done it on
their own machine. The last bullet is the pitch for the Continuity & Governance section later:
this isn't just "learn a tool," it's "build something that doesn't depend on you."
---
# The 5 pieces
- Rulebook (`CLAUDE.md`) — standing rules Claude reads first
- Memory (2nd brain) — notes that survive between chats
- Skills — saved, reusable job recipes
- Safe sandbox (worktree) — a copy to try things in safely
- Tool connections (MCP) — wired-up access to your real tools
@notes:
Name all five now; don't explain each in depth yet — that's what Modules 1 through 7 are for.
The ask right now is just: can you repeat these five back in your own words? Session 1 builds
the first two (rulebook, memory). Session 2 builds the other three (sandbox, skills, tool
connections). Point out that all five exist to build one thing — a loop, covered near the end —
and that this is also the checkpoint for Module 0 in the written kit.
---
# The words you'll hear (1 of 2)
- Claude Code — talk in English, get software built
- Terminal — a plain text window you type into
- Repo — a folder whose full history is tracked
- Commit — a saved, labeled snapshot
- Pull request (PR) — changes held for review
@notes:
Don't read these aloud word for word — that's what the printed glossary (00-glossary.md) is for,
and every attendee keeps it. Fuller definitions + Windows-admin analogies live there: Claude Code
is like calling the help desk and describing what you need, instead of configuring it yourself by
hand. A terminal is like a PowerShell window. A repo is like a shared network folder that remembers
every version. A commit is like a labeled system checkpoint — "before patch Tuesday." A pull request
is like a change-request ticket — nothing goes live until it's reviewed and approved.
---
# The words you'll hear (2 of 2)
- Branch / worktree — a safe copy to try things in
- `CLAUDE.md` — the rulebook Claude reads first
- Memory (2nd brain) — notes across conversations
- Skill — a saved, reusable job recipe
- MCP — wired-up access to a real tool
@notes:
Second half of the glossary — same rule: point at the printed glossary (00-glossary.md), don't
read these aloud. A branch/worktree is like testing a change on a lab VM before you touch
production. `CLAUDE.md` is like a runbook a new tech reads on day one — except Claude reads it every
single time. Memory is like a ticketing system's notes field that follows the issue across every
future call. A skill is like a saved PowerShell script. MCP is like giving the help desk read access
to your ticketing system, instead of you copy-pasting details into an email.
---
# Meet: Contoso Server Health Report
- A tiny fake IT tool we'll build together today
- Checks a list of Windows servers for low disk space
- Writes one simple report: OK or LOW, per server
- Contoso is Microsoft's own demo-company name — not a real client
- Every hands-on step today uses this same example
@notes:
Set expectations for the whole day: everything hands-on — the plan, the script, the pull
request, the skill — is built against this one small, obviously-fake project. Nothing here is
their real work. That's deliberate: it means this same deck and kit gets reused for the next
client unchanged.
---
# Session 1: Set It Up
@layout: section
@notes:
Section transition. Session 1 is Modules 0 through 3, roughly 45 to 60 minutes, most of it in
Module 1 where install and sign-in issues are most likely to eat time. By the end, every
attendee has a project-aware Claude Code with a working rulebook and memory. The next few slides
carry the exact commands — trainees can copy them off the screen.
---
# Get the tools: two faces, one Claude
- Install once, then talk to Claude two ways
- Chat panel — the friendly, everyday face
- Terminal — the fuller cockpit; where Session 2's commands run
- Same Claude either way — panel by default
@notes:
~20 minutes. The mental model before the commands: one install, two faces. The panel (a chat box
with a plan to approve + side-by-side diffs) is the friendly default; the terminal is where typed
commands live. The next two slides are the actual steps — do them live, slowly, and have the room
follow on their own machines.
---
# Module 1 · Install (in VS Code's terminal)
- Open VS Code → open your project folder (File → Open Folder)
- Open a terminal: Terminal → New Terminal (or Ctrl+`)
- It opens in PowerShell — that's what we want. Paste and Enter:
```
irm https://claude.ai/install.ps1 | iex
```
- Then CLOSE & REOPEN the terminal → puts `claude` on PATH
@notes:
Do the install inside VS Code's own terminal so everything stays in one window. PowerShell is the
default and the only shell this deck uses — don't offer the room a choice of shells, it's a decision
they can't make and it costs time. If someone is already standardised on Git Bash, their line is
`curl -fsSL https://claude.ai/install.sh | bash` (needs Git for Windows) and everything after is
identical. The close-and-reopen step is not optional: the installer adds `claude` to PATH and the
terminal only sees it after a restart — skipping it is the #1 reason "claude isn't recognized." Don't
work around a PowerShell script-execution policy live; that's an IT question. Confirm the Enterprise
sign-in method (SSO vs. a console key) with the Claude admin before the session.
---
# Module 1 · Sign in + the two faces
- Start Claude & sign in (Enterprise account):
```
claude
```
- Face A — chat panel: Extensions → "Claude Code" by Anthropic → Install; type Hello
- Face B — terminal: the prompt + a reply = you're live
- Optional cockpit readout — ask Claude to build it:
```
/statusline show the model, context left, session cost, and git branch
```
@notes:
`claude` opens a browser sign-in the first time. Face A is the chat panel (friendly default); Face B
is the terminal (where git/python/az live in Session 2). The status line is NOT default — /statusline
has Claude write the little script for you. On Windows it may need Git Bash/jq; pre-test it on the
demo machine and skip it if it doesn't render — nothing depends on it. Guidance for the room: panel by
default, terminal when a step needs a typed command.
---
# Checkpoint: say hello
- Typed "Hello" to Claude — panel or terminal
- Got a plain-English reply back
- That's the round trip working end to end
@notes:
Don't move on until every attendee has actually done this themselves, not just watched you do
it. If `claude` isn't recognized, closing and reopening the terminal once usually fixes it —
that restart is the whole point of Module 1's last install step.
---
# Get the full toolkit
- Install gave you the app — and memory, free (see it: /memory)
- Add the WORKFLOW: brainstorm → plan → build → make new skills
- Add ready-made SKILLS: research, "what to automate?", and more
- One plugin + one folder — a couple of minutes
@notes:
This is the "download the rest of the setup" step. Memory is built in — nothing to install. The
superpowers plugin is the whole thinking workflow, including creating new skills; context7 gives live
docs. The starter kit's skills folder is the toolbox. ADMIN CHECK FIRST: on managed Enterprise,
plugin installs can be blocked (strictKnownMarketplaces) — confirm a normal user can run
`/plugin install` before the session, or the next slide won't run in the room.
---
# Module 1B · Add the workflow
- Type each line in Claude, let it finish, then the next:
```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
/reload-plugins
```
- superpowers = the thinking workflow · context7 = live docs
@notes:
Type each /plugin line and let it install; /reload-plugins activates them without a restart — the
marketplace line may say it's already added, that's fine. If /plugin is blocked, that's the Enterprise
admin setting (strictKnownMarketplaces) — skip to the next slide, hand out the skills folder, and have
the admin enable superpowers after; the skills work without the plugins. superpowers =
brainstorming/planning/skill-creating; context7 = live library docs.
---
# Module 1B · Install the starter kit
- Download `starter-kit.zip` from the team folder:
```
Teams / SharePoint  →  <your team site>  →  AI Training
```
- Save it to Downloads, then unzip — Extract All, or:
```
Expand-Archive "$HOME\Downloads\starter-kit.zip" "$HOME\Downloads\starter-kit" -Force
```
- Now from YOUR project folder, copy the skills in:
```
Copy-Item "$HOME\Downloads\starter-kit\.claude" . -Recurse -Force
```
- Check it — ask Claude: "What skills do you have available?"
@notes:
FACILITATOR: replace <your team site> on this slide with the real Teams/SharePoint path before you
present — it is the only client-specific value in the deck, and it is left blank on purpose so this
deck stays reusable. Both commands are tested and safe to re-run (copying a second time merges, it does
not nest a .claude inside .claude). SHIP IT AS A ZIP, NOT AN EXPANDED FOLDER: the kit's payload lives
in a dot-folder (.claude), and browser folder-upload commonly skips dot-folders while the SharePoint web
view hides them — upload starter-kit.zip and the whole thing travels intact. The one thing to say out
loud: the SECOND command must run from THEIR project folder — the folder they opened in VS Code — not
from Downloads. Have them check the terminal prompt shows the project path first. If a trainee prefers
the mouse, dragging the .claude folder into the project root in File Explorer is exactly equivalent;
dotted folders are visible in File Explorer, they just sort to the top. If they saved the zip somewhere
other than Downloads, fix the path in the command — that is the only part that varies. Skills are
auto-discovered: no list to edit, no restart.
---
# Give Claude its rulebook
- `CLAUDE.md` — standing rules Claude reads first, every time
- `PROJECT_CONTEXT.md` — the fuller story underneath it
- Model both on the Contoso example, then draft your own
- Read what Claude drafts before accepting it
@notes:
~15 minutes. Show the Contoso example pair first so they see the shape (short rulebook, fuller
context doc it points to) before asking Claude to draft their own. The next slide is the exact
prompt — reading before accepting is the "check what it did" half of the spine, not a formality.
---
# Module 2 · The commands
- Ask Claude to build the pair (type this in the terminal):
```
Create a CLAUDE.md and a PROJECT_CONTEXT.md for a project called
"Contoso Server Health Report" — a small Python tool on Windows that
checks a list of servers for low disk space and writes a daily HTML
report. Source lives in Azure DevOps. Keep it plain.
```
- Read it; fix anything wrong in plain English
- Then, in a NEW message, check it:
```
What are we building?
```
@notes:
The create prompt is a paragraph they type — it doesn't have to match word-for-word, the shape is
what matters. If Claude's draft reads generic, the fix is almost always that the new `CLAUDE.md`
doesn't actually point at the new `PROJECT_CONTEXT.md` yet. "What are we building?" in a fresh
message is the cleanest proof the rulebook is wired up.
---
# Checkpoint: what are we building?
- Ask, in a new message: "What are we building?"
- It answers using your own `PROJECT_CONTEXT.md`
- Correctly, in its own words — not generic, not Contoso's
@notes:
This is the single clearest sign the rulebook is wired up correctly. If the answer describes
something generic, check that `CLAUDE.md` points at `PROJECT_CONTEXT.md`; if it describes the wrong
thing, the files were probably saved in the wrong folder (inside examples/ instead of the root).
---
# Give Claude a memory
- Memory = notes Claude keeps between conversations
- You tell it a fact; Claude saves it — you never hand-edit a file
- `MEMORY.md` is the index, one line per saved fact
- Lives per-project, on your machine
@notes:
~10 minutes. A good first fact to seed: who the backup owner is. That does double duty — a real,
useful memory, and it previews the continuity story that closes the deck. The next slide is the
exact prompt to type.
---
# Module 3 · The commands
- Tell Claude one true, useful fact to remember:
```
Remember that the backup owner is Jordan, and we deploy to a
Windows Server 2022 VM.
```
- See where it saved it:
```
Where did you save that?
```
- Prove it survives — quit, restart `claude`, new chat:
```
What do you remember about us?
```
@notes:
The word "fresh" matters: make everyone actually quit and restart `claude`, not just scroll up in
the same chat. That's the whole point — memory survives closing the laptop and coming back tomorrow.
Memory is per-project, so a different folder looks like a different project, which is why the
checkpoint insists on the same folder.
---
# Checkpoint: a fresh chat remembers
- Close the session entirely, start a brand-new chat
- Ask: "What do you remember about us?"
- Claude answers correctly, unprompted
@notes:
Don't accept scrolling up in the same conversation — memory that only works within one chat isn't
the point. The demo lands when a genuinely new session recalls the fact with no reminder.
---
# Session 1 recap
- 5 pieces, 2 down: rulebook + memory
- Claude now knows your project, and remembers
- Session 2 covers the daily loop, sandbox, skills, tools
- Keep the spine in mind: you check, you decide
@notes:
Quick recap before a break or before Session 2. Reinforce that nothing scary happened: they
installed a tool, told it about their project, and told it one fact to remember. Session 2 is where
it starts producing real, saved, reviewable work.
---
# Session 2: Work With It
@layout: section
@notes:
Section transition. Session 2 is Modules 4 through 7, roughly 60 to 75 minutes, with Module 5
(sandbox + PR) as the long pole — don't rush that checkpoint, it's this session's proof point.
Ends with a real Azure DevOps PR, a skill run, and a live tool connection. Commands are on the
slides — copy them off the screen.
---
# The daily loop
- Talk it out → get a plan → let Claude build it → check it → save it
- Talk it out: describe the outcome, plain English
- Get a plan: what Claude will do, before any code
- Check it: open the result yourself — don't take Claude's word
- Save it: commit + open a PR so the work is on the record
@notes:
~15 minutes. This is the loop they'll repeat for every piece of work, big or small, from here on.
The single most important habit: if Claude jumps straight to code, stop it and say plainly, "don't
write code yet — write the plan first." Next slide is the exact wording.
---
# Module 4 · The commands
- Talk it out — plain English, no code:
```
I want a script that reads a list of servers, checks each one's free
disk space, and writes a simple report I can open. Flag anything low.
```
- Get a plan BEFORE any code:
```
Write a plan for this — don't write the code yet.
```
- Approve the plan, then: "That looks right — go ahead and build it."
@notes:
"Done-criteria" is worth pausing on when the plan comes back — it's the exact check that proves the
work worked, which Claude runs and reports in plain English. Compare their plan to the reference
`sample-plan.md`: same shape (goal, steps, a way to know it worked), not word-for-word identical.
---
# Checkpoint: a plan, before any code
- Claude wrote a plan: goal, steps, how we'll know it worked
- No code written yet — you approved first
- Same shape as the reference `sample-plan.md`
@notes:
The proof of Module 4 is a written plan the trainee read and approved before a line of code existed.
If Claude wrote code first, that's the moment to stop it and re-run the "plan first" ask.
---
# Safe sandbox + save to Azure DevOps
- A worktree = a separate copy on its own branch — safe to break
- Ask Claude, in plain English, to set it up and build inside it
- Save it — Claude commits with a short, clear message
- Share it for review — open a pull request
@notes:
~25 minutes, the longest module. They don't type any `git worktree` commands themselves — asking
Claude in plain English is enough. The next slide shows the save + PR commands; `<branch>` is
whatever branch their sandbox is on — ask Claude "what branch am I on?" if unsure.
---
# Module 5 · The commands
- Ask Claude (plain English) to set up a sandbox and build `disk_report.py`
- Save it — Claude commits:
```
git add -A
git commit -m "feat: disk report v1"
```
- Open a pull request in Azure DevOps (one line):
```
az repos pr create --title "Disk report v1" --source-branch feature/disk-report --target-branch main
```
- …or click "Create Pull Request" in VS Code's Azure Repos panel
@notes:
~25 minutes, the proof-point module. Claude can run these commands itself with your approval — the
trainee doesn't have to type git by hand. If the PR command fails, it's almost always `az login` not
done once on the machine, or the commit didn't land on the sandbox branch first. The VS Code
click-path is the fallback for anyone who dislikes the command.
---
# Checkpoint: a real PR in Azure DevOps
- Confirm the PR exists:
```
az repos pr list
```
- Your work is now a reviewable PR in Azure DevOps
- A reviewer can read and approve it before it goes live
@notes:
This is today's proof point — don't rush past it. `az repos pr list` should show the PR the room
just opened. If it errors, check `az login` (once per machine) and that the commit happened on the
sandbox branch before the PR was opened — ask Claude to verify both in plain English.
---
# Skills = saved runbook recipes
- A skill: the same steps, done the same way, every time
- Example: `add-server-to-health-check`
- Claude follows the same 3 saved steps, in order
- A skill is the recipe for a loop — work that can run itself
@notes:
~15 minutes. Show the skill file first — name, plain description, a short numbered procedure,
nothing more. The point to land: they don't need to know or type the skill's name; describing the
job in plain English is enough for Claude to match it. The last bullet plants the loop payoff a few
slides on: a skill is where a loop starts.
---
# Module 6 · The command
- Ask for the job in plain English — no need to name the skill:
```
Add SVR-CONTOSO-05 to the health check.
```
- Claude runs the skill's 3 saved steps, in order
- Confirm: the new server's row shows up in `report.html`
@notes:
If Claude does the job a different way, ask "did you use the add-server-to-health-check skill?" and
tell it to redo it following that skill exactly. If the new row is missing, recheck the added line
for a typo and re-run — the script only reports what it can read.
---
# Checkpoint: the skill ran its steps
- The new server's row shows up in `report.html`
- Free-GB number and OK/LOW status included
- Same 3 steps, no re-explaining required
@notes:
The win here is repeatability: the same job, done the same way, triggered by a plain-English
sentence — and it would run identically for the backup owner, not just the person who wrote it.
---
# Connect your tools (MCP)
- MCP: a wired-up connection to a real tool
- For this stack: the Azure DevOps MCP server
- Connected once by a facilitator/admin — you confirm it works
- Then Claude reads your real work items, live
@notes:
~15 minutes. Connecting the MCP server itself is a one-time setup a facilitator or IT admin does
ahead of time, like Module 1's sign-in — the room's job is to confirm it works, not configure it
live. Next slide is the two prompts.
---
# Module 7 · The commands
- Confirm the connection:
```
Are you connected to Azure DevOps?
```
- Ask for real, live data:
```
What work items are assigned to me?
```
- Claude answers from Azure Boards — not a guess, not memory
@notes:
This is the moment that lands hardest for a non-technical room: a plain-English question returns
their own real, live data with no clicking through the Azure DevOps UI. If the answer looks like the
wrong project, ask Claude which Azure DevOps project it's connected to.
---
# Checkpoint: Claude reads your real work items
- A plain-English question
- A real, current list from Azure Boards
- You never opened Azure DevOps yourself
@notes:
If Claude says it has no tool for that, the MCP server isn't connected for this project yet — that's
the one-time admin step, not something the trainee fixes. A permission error means their Azure AD
account lacks access to that Boards project — a normal access request to IT.
---
# Microsoft-stack cheat-sheet
- Same workflow as GitHub — three name swaps
- Pull requests → Azure Repos:
```
az repos pr create        az repos pr list
```
- Issues → Azure Boards:
```
az boards work-item show --id <id>
```
- CI/CD: GitHub Actions → Azure Pipelines
- One-time setup, once per machine:
```
az login
az extension add --name azure-devops
```
@notes:
This is the reference slide for the whole Microsoft translation — it's also in
microsoft-stack-translation.md as a printed cheat-sheet. The message: nothing about the Claude
workflow changes on a Microsoft stack; only three tool names swap. Don't teach Azure PaaS deployment
here — that's out of scope; the swaps are Repos, Boards, and Pipelines.
---
# The point: a loop that runs without you
- The five pieces build toward one thing: a loop
- A loop = a repeating job Claude does the same way every time
- You ran it by hand today: talk → plan → build → check → save
- A skill saves those steps; a schedule runs them without you
- Contoso already is one — the report runs every morning on its own
@notes:
~2 minutes, concept only — the destination, not a hands-on step, and deliberately not "go set up
unattended automation" today for a non-technical room. The through-line: everything they installed
exists to turn repeating work into something that eventually runs itself. A skill (Module 6) is where
a loop starts; putting it on a schedule — like the Contoso report's daily Task Scheduler run — is the
loop running without them. This is what Harbormill means by a "Loop."
---
# Session 2 recap
- All 5 pieces are now standing
- You ran the full loop: talk, plan, build, check, save
- Real output today: a PR, a skill run, a live tool connection
- Next: how this survives you being out
@notes:
Recap before moving into Continuity & Governance. Everything from here is stakeholder-facing —
if a security or leadership attendee is joining only for this part, this is a natural point for
them to join the room.
---
# Continuity & Governance
@layout: section
@notes:
~15 minutes, standalone. This section doesn't assume the audience sat through Sessions 1–2 — it
stands alone for a security or leadership reader who was never in the room. If replaying this
separately, the doc and the repo evidence behind it are enough on their own.
---
# The bus-factor problem
- Bus factor: how many people leaving stalls the work?
- If the answer is one, that person is the whole system
- The normal risk with internally-built tools, Claude or not
- The risk isn't the script — it's what only lives in one head
@notes:
~2 minutes. Land this plainly: one engineer writes a script, understands its quirks, and keeps
the rest in their head — why a step exists, what to check before changing it. The script is fine.
It's everything around it that was never written down that a governance review correctly flags as a
single point of failure.
---
# How the method answers it
- Bus factor → knowledge lives in the repo, not a head
- Backup owner → same steps work, no coding background needed
- Runbook stays current → the wiki + skills ARE the runbook
- Deploy unaided → Azure DevOps + skills/PowerShell + a proof test
- Decisions on record → specs, plans, PR descriptions
- Secrets stay safe → `.gitignore` + scan + read-only keys + a rule
@notes:
~5 minutes. Every one of these six pairings names something Sessions 1–2 already produced —
nothing new to build. The whole answer to bus factor in one line: move the knowledge out of a
head and into the repo, where it survives whoever wrote it.
---
# The proof: deploy from source, unaided
- Deploy from source to a clean Windows box, runbook only
- No verbal help from whoever built it
- All the way through → the runbook is sufficient
- They get stuck → a gap found safely, on a test machine
- Run it whenever the runbook changes, and before any handover
@notes:
~4 minutes. A concern-to-artifact table is a claim; this is the test that backs it. Hand a clean
machine, the repo URL, and this kit to the backup owner — or someone who was never in the room — and
see how far they get with no "just ask me." Getting stuck isn't a failure of the person; it's a gap
in the written runbook, fixed at that step, then re-tested.
---
# Secrets & safety, in one place
- Rule: secrets never live in a tracked file
- Repo: `.gitignore` + a pre-commit secret-scan hook
- `CLAUDE.md`: a rule to never write a key to tracked files
- Tool connections: read-only wherever possible
- Runtime: Windows Credential Manager / DPAPI
@notes:
~2 minutes. One rule, repeated everywhere it applies. The pre-commit hook catches a mistake before
it exists anywhere shared. Read-only keys mean a leaked key can't write or delete anything, even in
the worst case.
---
# The one-slide governance summary
- A documented, repeatable method — not one engineer's head
- A named backup owner can run the same method
- The runbook is current by construction — the same doc used daily
- Tested, not assumed: deployed from source on a clean machine
- Secrets stay out of tracked source, always
@notes:
~2 minutes, read close to verbatim — this slide is written to stand on its own for a stakeholder who
reads nothing else in this deck. In short: the knowledge this project depends on is captured in
artifacts that outlive any one person, and that claim has been proven with a test, not taken on
trust.
---
# Your first week cheat sheet
- The daily loop, in five words: talk, plan, build, check, save
- Three commands you'll actually type — or ask Claude to
- Where things live: your memory folder, your skills folder
- When stuck, ask Claude — five questions that unstick you
@notes:
Point at the printed one-page cheat sheet every attendee keeps (first-week-cheat-sheet.md) — this
slide is the same content, condensed. It's a glance card for their first week of real use, not a
teaching doc.
---
# Where to get help / what's next
- Full glossary + full command cheat-sheet: always in this kit
- Setup guide + workflow runbook: a lasting reference
- Harbormill available for the deploy-from-source test
- Next: run the loop on your own first real piece of work
@notes:
Set the expectation that this kit doesn't expire after today — every document stays as a leave-behind
reference. Suggest a concrete next step: pick one small, real, low-stakes piece of work and run the
full loop on it within the week, while it's fresh.
---
# Close
- You are the director. Claude is the developer.
- You checked what it did. You kept the notes.
- The knowledge lives in the repo now — not in one head.
- Questions?
@notes:
Close on the spine one more time — it's the whole kit in one sentence, worth hearing a third time.
Open the floor for questions, and remind them the docs and the Contoso example stay with them after
this session ends.
