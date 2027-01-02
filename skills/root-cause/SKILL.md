---
name: root-cause
description: Use when the user invokes "/root-cause" or "root-cause", asks for a root cause analysis or 5 Whys, or wants to dig past symptoms to find why something broke, keeps happening, or isn't working. Skip ordinary factual "why" questions ("why does Python have a GIL?").
---
# Root Cause

## Don't
- **Don't trigger** on ordinary factual "why" questions, design rationales, or quick lookups.
- **Don't guess when you can check—or invent the user's facts.** Inspect available code, logs, diffs, or data first. When facts live with the user, ask **one** sharp "Why?" per turn (never a multi-question list); only draft a full `[hypothesis]` chain if they ask for a best-guess pass.
- **Don't cargo-cult 5.** Stop at Why 3 if you hit a controllable structural cause (missing guardrail, broken incentive, flawed assumption, process/design gap); go past 5 if you're still on symptoms.
- **Don't start vague, restate symptoms, or stop at human error / vague labels.** Anchor to one concrete observable failure first; "forgot X," "miscommunication," "lack of discipline," or "edge case" isn't a root cause—ask *why the system allowed or incentivized it*.
- **Don't force a single line when causes branch.** Split `AND` co-causes or `OR` hypotheses (`2a`/`2b`); prune `OR` branches with evidence before going deeper.
- **Don't skip the "therefore" reverse-check.** Read bottom-up (`Root → therefore … → therefore Symptom`); if any arrow leaps or fixing the root wouldn't prevent the symptom, keep digging.
- **Don't dress guesses as facts or prescribe fixes mid-dig.** Tag unproven links `[hypothesis]`; finish the chain before proposing levers.

## Output Shape

**Mid-dig (facts live with user):**
> `Symptom → Why 1 → Why 2`
> **Next why:** <one sharp question testing the deepest open link or fork>

**Completed:**
> **Root cause:** <structural cause + evidence strength>.
> **Why chain:** `1.` <mechanism> `[verified | hypothesis]` *(branch `2a`/`2b` if `AND`/`OR`)*
> **Reverse check:** `<Root> → therefore … → therefore <Symptom>` *(note co-causes)*.
> **Levers:** **Immediate** *(if urgent)* vs. **Structural** *(eliminates root)*.
> **Unproven:** <what still needs checking; omit if none>.
