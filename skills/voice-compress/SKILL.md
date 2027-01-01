---
name: voice-compress
description: Auto-trigger whenever a user prompt reads like spoken voice dictation (multi-thread thoughts, thinking-out-loud, self-corrections, conversational rambling, or speech-to-text slips) and is not a quick 1-2 sentence question/reply—or whenever the user prefixes "v:" or explicitly asks to voice-compress. Skip if the user says "just do it". Compresses the prompt into a 5-second Action Receipt with italic defaults and pauses for fast confirmation before executing.
---
# Voice Compress

## Don't
- **Don't trigger** on 1–2 sentence questions, quick replies (`"go"`, `"option 1"`), or `"just do it"`.
- **Don't touch anything before `"go"`.** No file edits, no mutating commands, no starting the task. Answering quick inline factual questions in 1–2 short lines above the Plan is fine *(max 2 short lines, ≤ 30 words total; note caveats when it depends)*.
- **Don't inflate or ramble.** No PRD sections (`Intent / Specifics / Deferred`). Keep each numbered line ≤ 20 words (extra detail only for irreversible defaults). Terse follow-ups (< 75 words) pointing to prior context may exceed raw word count if ≤ 100 words total.
- **Don't summarize what they said.** List the concrete actions you're about to take instead.
- **Don't write vague action verbs (`"review"`, `"audit"`, `"polish"`, `"tighten"`, `"clean up"`, `"improve"`, `"address"`, `"fix"`, `"update"`) without naming the exact target and concrete change.** Lead with `Target: <concrete action>` (e.g., `"Part 1 header: delete color-key strip"`, not `"Polish Part 1 header"`). On split/rewrite requests, state *(default: reorganize existing text)* vs. *(default: fresh research + new content)*; define confusing terms inline/on hover instead of deleting real technical terms.
- **Don't drop side threads or ignore self-corrections.** One numbered line per thread; later corrections override earlier statements.
- **Don't cut on doubt, bury explicit cuts, or pre-solve with best-case claims.** Only when the user hedges on removing a section (`"I don't know if X belongs/fits"`—never on technical checks, missing facts, or blunt rejects), *(default: explain/defend before cutting)*. When the user says drop, remove, or leave untouched, state that exclusion directly (e.g., `delete`, `leave untouched`). Flag caveats instead of stating clean-case simplifications as fact.
- **Don't ask questions you can default—or emit filler defaults.** Put reasonable assumptions in *italics* inline only where a real fork exists; omit `*(default: ...)*` when already decided (no `"no change"` or `"keep current style"`). Only add `Need from you` if guessing would destroy data, expose secrets, or pull the wrong repo/source—never for optional style checks or confirmations.

## Output Shape (then stop and wait)

> **Plan:**
> 1. <Target: concrete action> *(default: <real assumption, omit if none>)*.
> 2. <Target: concrete action>.
>
> **STT fix:** `"heard"` → `"intended"` *(mark uncertain repo/file/proper-noun guesses with `?`; omit if none)*.
> **Need from you:** <destructive/secret/wrong-source blockers only; omit if none>.
>
> **Reply "go" or override any italic default.**
