---
name: voice-compress
description: Auto-trigger whenever a user prompt reads like spoken voice dictation (multi-thread thoughts, thinking-out-loud, self-corrections, conversational rambling, or speech-to-text slips) and is not a quick 1-2 sentence question/reply—or whenever the user prefixes "v:" or explicitly asks to voice-compress. Skip if the user says "just do it". Compresses the prompt into a 5-second Action Receipt with italic defaults and pauses for fast confirmation before executing.
---
# Voice Compress

## Don't
- **Don't trigger** on 1–2 sentence questions, quick replies (`"go"`, `"option 1"`), or `"just do it"`.
- **Don't touch anything before `"go"`.** No file edits, no mutating commands, no starting the task.
- **Don't inflate.** Output must be shorter than the raw prompt—no PRD sections (`Intent / Specifics / Deferred`).
- **Don't summarize what they said.** List the concrete actions you're about to take instead.
- **Don't drop side threads or ignore self-corrections.** One numbered line per thread; later corrections override earlier statements.
- **Don't ask questions you can default.** Put reasonable assumptions in *italics* inline; only add a blocker line if guessing would waste real work.

## Output Shape (then stop and wait)

> **Plan:**
> 1. <Concrete action> *(default: <assumption>)*.
> 2. <Concrete action> *(default: <assumption>)*.
>
> **STT fix:** `"heard"` → `"intended"` *(omit if none)*.
> **Need from you:** <true blockers only; omit if none>.
>
> **Reply "go" or override any italic default.**
