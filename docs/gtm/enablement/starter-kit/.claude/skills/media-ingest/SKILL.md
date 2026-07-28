---
name: media-ingest
description: "Turn any media that plays — a webinar, a cohort session, an expiring share, a recorded call — into a verified transcript. Use for 'transcribe this video', 'ingest this session/webinar', 'we have no transcript for X', or when a share has downloads disabled. Works on anything that plays: it records audio off playback, never the video stream."
---

# Media Ingest

Closes the one missing hop in the media→knowledge path: media that plays, but has
no transcript and no download.

**Interface:** media that plays → a *verified* transcript at a path you name.
This skill stops at a good transcript; what happens to it next is the project's business.

> **Deployment:** this skill can live project-local (`.claude/skills/media-ingest/`) or
> in your global `~/.claude/skills/media-ingest/` so every project can reach it. If you keep
> both, keep them byte-identical — fix one and re-copy, or they will drift. The transcription
> script ships in `scripts/` beside this file.

## Scope

Machine-level capability — the hard-won parts below (virtual-cable routing, the Stereo Mix
dead end, the −60 dB signal gate) are facts about **your machine's audio stack**, true in
every project once you have set it up.

## Why it works

It never touches the video stream, so downloads-disabled and DRM are irrelevant.
**If it plays, it captures.** The cost is that capture is real-time — a 33-minute
session takes 33 minutes.

## Steps

### 1. Identify the asset

Use a browser automation tool (e.g. the Claude-in-Chrome tools): `navigate` to the share,
then read the page for title and duration, and a `screenshot` of the player to identify
speakers and on-screen slides.

Note the expiry if shown — these shares are often time-limited (e.g. ~9 days), which
makes capture the clock-bound step. Say so.

**Never imply you watched it.** Until step 5 produces a transcript, you have a
title, a duration, and a screenshot. State that plainly.

**A hidden/background automation tab cannot play video — don't try, and don't debug it.**
A background browser tab runs `visibilityState: "hidden"`, and Chrome will not load media in
a hidden tab: the player mounts, shows a spinner, reports `readyState: 0` / `networkState: 2`
forever, and `currentTime` never advances. Clicking play "works" and changes nothing. Verify
with a JS eval: `document.visibilityState` — if it's `hidden`, stop.

This costs you nothing, because **the capture never needed that tab.** ffmpeg records the
*audio device*, so the video plays in the user's own visible tab and the automation tab is
only ever for identifying the asset (title, duration, speaker, slides). Some players also
report `duration: null`; read the duration off the UI instead (switch the time format from
Timecode to Standard if the player offers it).

Some players expose a direct asset URL in the DOM (e.g. a CDN encode URL).
**Do not fetch it.** Downloads are disabled on these shares deliberately; capturing off
playback is the sanctioned path precisely so you don't circumvent that.

### 2. Route audio (manual — the user must do this)

Windows: route **just the source app**, not the whole system, so notifications and
chat pings stay out of the recording:

> Settings → System → Sound → Volume mixer → *the app* → Output device → **CABLE Input**

Install [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) if absent. To hear it
while capturing, tick **Listen** on CABLE Output.

**Stereo Mix can be a trap on some hardware — don't spend hours on it.** On some laptop audio
stacks (for example certain Conexant/Realtek drivers), Stereo Mix is enumerated in both
DirectShow and WASAPI and the Sound panel shows it enabled with jack info, but it never
opens: dshow reports `could not find output pin`, WASAPI returns `AUDCLNT_E_DEVICE_IN_USE`
(`0x8889000a`) at every sample rate and channel count. When that happens it is a phantom
endpoint — use VB-Cable instead.

### 3. Capture

**Start ffmpeg first, then have the user seek to 0:00 and play.** In that order — audio
already playing when capture starts is audio you have permanently lost, and you cannot
tell from the file. Run for the full duration **plus generous margin** (40 min for a 35-min
talk): trailing silence is trimmed for free in step 4, a missing head is not recoverable
without another real-time pass.

```bash
ffmpeg -thread_queue_size 1024 -f dshow \
  -i "audio=CABLE Output (VB-Audio Virtual Cable)" \
  -t <seconds> -c:a pcm_s16le out.wav
```

Run this in the background and let it finish — capture is real-time. List devices
with `ffmpeg -list_devices true -f dshow -i dummy` if the name doesn't match.

Ask the user to keep other audio quiet for the duration: this captures everything the
app sends to CABLE Input, so a notification chime lands in the transcript.

### 4. Verify signal — this is a gate, not a suggestion

A silent take is **indistinguishable from a good one** until it transcribes to
nothing, 30 minutes later, having spent money.

```bash
ffmpeg -i out.wav -af volumedetect -f null -
```

Typical readings:

| Result | `mean_volume` | Verdict |
|---|---|---|
| Dead capture (silence) | **≈ −91 dB** (and `max_volume` == `mean_volume`) | Routing is wrong. Go back to step 2. |
| Real speech | **≈ −21 to −25 dB** | Proceed. |

**Rule: `mean_volume` below ~−60 dB means the capture failed.** Do not transcribe
it. `max_volume` equal to `mean_volume` is the giveaway for true digital silence.

Verify on a short test capture *before* committing to a long one.

**Confirm something was actually playing before you blame the routing.** A silent take has
two causes — wrong routing, or nothing playing — and the dB reading cannot tell them apart.
Check playback first (in the user's tab: is it running? did `currentTime` advance?), *then*
interpret the gate. Sending the user to re-do their audio routing when the real problem was
a paused video wastes their time and your credibility.

**Reconstruct what you actually got with `silencedetect` before transcribing:**

```bash
ffmpeg -i out.wav -af silencedetect=noise=-50dB:d=2 -f null -
```

Speech-end minus the known duration tells you where the recording sits inside the talk. If
speech ends at 1978s on a 2088s video, capture began 110s late and **you are missing the
first 1:50** — say so plainly rather than presenting a partial transcript as complete.

**Trim trailing silence before step 5.** Whisper hallucinates text over long digital
silence, so feeding it dead minutes actively pollutes the transcript (and you pay for it):

```bash
ffmpeg -i out.wav -t <speech_end_seconds> -c copy body.wav
```

### 5. Transcribe

The script ships beside this skill in `scripts/`. Call it by absolute path — cwd varies by
project:

```bash
node <path-to-skill>/scripts/transcribe-media.mjs \
  <file> --prompt "<proper nouns>" [--out <path>]
```

Run `--dry-run` first — it reports duration, chunk plan, and cost, and makes no
network calls. Rate is ~$0.006/min (a 33-min session ≈ $0.20).

`OPENAI_API_KEY` comes from the shell env, or from a `.env` beside the script. Shell wins.
Zero third-party deps — only `node:` builtins, so it runs from any directory with no install
step (it does shell out to `ffmpeg`/`ffprobe`, which must be on PATH).

**Always pass `--out` explicitly.** The default output path is derived from the script's
own location (`__dirname/..`), which resolves inside the skill directory — usually not where
you want the transcript. `--dry-run` prints the resolved path; read it.

**`--prompt` is load-bearing.** Whisper reliably mangles proper nouns (e.g. an unusual
surname transcribed as a common one). Pass every name, product, and bit of jargon you expect:
speakers, companies, your product names. Only the first ~224 tokens are used.

**…but `--prompt` bleeds.** Whisper often echoes the prompt back as the opening
"speech" — especially when the audio starts mid-stream — and will pull names *from your
prompt list* into that echo. A prompt naming both the uploader and the speaker can produce an
opening line attributing the talk to the wrong person. **Treat the first block as suspect**,
check it against the audio's real start, and never source a speaker attribution from it. Pass
only names you expect to actually be said; every extra name is a hallucination target.

**Whisper does not diarize.** A multi-speaker recording returns one unattributed
stream. Attribute speakers from context, and say in the output that attribution is
inferred, not certain. If attribution must be exact, use a service with speaker
labels (e.g. AssemblyAI, Deepgram) instead.

### 6. Hand off

Depends on the project:

- **A project with a wiki** (like this starter kit's `docs/wiki/`) — write the transcript to
  `docs/wiki/raw/external/<slug>.md` and invoke `wiki-ops ingest` on it. `wiki-ops` owns
  everything downstream: source pages, entity/concept updates, cross-refs, `index.md`,
  `log.md`. Do not duplicate it.
- **Any other project** — there is no wiki to feed. Leave the transcript where the
  user asked and stop.

Either way, the provenance note must record: no transcript existed / downloads
disabled, audio captured from playback via a virtual audio cable, transcribed with
`transcribe-media.mjs`, and **speaker attribution inferred from context**.

## Rules

- **Raw third-party transcripts never leave the machine.** Someone else's full text is
  not yours to publish. Do not commit it, do not sync it into a RAG index, do not paste
  it into a durable file.
  - *In a project with a wiki:* keep raw transcripts in `docs/wiki/raw/external/` and make
    sure that path is **both** gitignored **and** excluded from any retrieval/RAG sync you
    run. Both guards are needed: a filesystem-walking sync ignores gitignore, so gitignore
    alone protects nothing.
  - *Elsewhere:* keep it out of the repo. Check what indexes the filesystem before you
    assume gitignore is enough.
- **The durable artifact is the summary, in your own words** — not someone else's
  content verbatim (in a wiki project, that's the `docs/wiki/sources/` page written by
  `wiki-ops`).
- **This is third-party material.** It is input to *your* thinking. Do not
  republish it, and do not turn it into public/marketing copy that resells their
  content. Original insight informed by it is fine; their words as your content is not.
- **Verify before spending.** `--dry-run` for cost, `volumedetect` for signal.

## Prior runs

Log each capture here as you do them — duration, whether downloads were disabled/captions
existed, and the one lesson it produced (a routing pitfall, a gate catch, a prompt-bleed
surprise). Kept so the next run doesn't re-learn the same audio-routing and signal-gate
lessons. Newest first.

- _(none yet — add your first run here)_
