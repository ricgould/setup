---
name: voice-compress
description: Auto-trigger whenever a user prompt reads like spoken voice dictation (multi-thread thoughts, thinking-out-loud, self-corrections, conversational rambling, or speech-to-text slips) and is not a quick 1-2 sentence question/reply—or whenever the user prefixes "v:" or explicitly asks to voice-compress. Skip if the user says "just do it". Compresses the prompt into a 5-second Action Receipt with italic defaults and pauses for fast confirmation before executing.
---
# Voice Compress (`voice-compress`)

Turn a spoken, multi-thread, or thinking-out-loud prompt into a 5-second **Action Receipt** before taking action—shorter than the raw prompt, never a bloated PRD.

## When to Trigger

- **Auto-trigger** when a prompt reads like voice dictation: multi-thread ideas, self-corrections mid-sentence, conversational filler, or likely STT slips—and is more than a quick 1–2 sentence question or simple confirmation.
- **Force trigger** if the user prefixes `v:` or explicitly asks for voice compression.
- **Skip** on short direct questions, quick replies (`"go"`, `"option 1"`), or if the user says `"just do it"`.

## Core Principles

1. **Shorter than the raw prompt.** Strip filler, false starts, and repetition. Never inflate a 150-word voice note into a 300-word spec with heavy headings (`Intent / Specifics / Deferred`).
2. **Show what you're about to do, not a restatement of what they said.** Humans verify fastest by scanning concrete actions and inline defaults, not re-reading their own prompt in formal prose.
3. **Preserve every distinct thread & edge case.** One tight numbered line per action/thread. Honor later self-corrections over earlier broad statements.
4. **Surface defaults inline, ask only true blockers.** Put your best reasonable default in *italics* right inside the action line so the user can approve with `"go"` or override just the italic part. Only add a separate question if guessing would waste real work.
5. **Do not execute before the gate.** Never edit files, run mutating commands, or execute the main task until the user confirms.

## Workflow

### Step 1 — Output a 5-Second Action Receipt (No Execution Yet)

Use this exact compact shape:

> **Plan:**
> 1. <Concrete action for thread 1> *(default: <assumption if any>)*.
> 2. <Concrete action for thread 2> *(default: <assumption if any>)*.
> 3. <Rule/constraint absorbed, if any>.
>
> **STT fix:** `"heard"` → `"intended"` *(omit line if none)*.
> **Need from you:** <only genuine blockers that can't be an italic default; omit line if none>.
>
> **Reply "go" or override any italic default.**

### Step 2 — Pause for Fast Review

Stop and wait for the user's `"go"` or tweaks.

### Step 3 — Lock & Execute

Incorporate any overrides/answers into your final locked plan and execute cleanly.
