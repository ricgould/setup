# setup

Personal baseline for reusable AI agent rules and skills. Kept simple, modular, public, and work-safe across **Antigravity**, **Claude Code**, and **Claude Enterprise**.

## Structure

- [`rules/`](rules/) — **Always-on** modular rules (split by concern)
  - [`rules/voice.md`](rules/voice.md) — Tone, brevity, `Before → After` diffs, and dictation gate
  - [`rules/learning.md`](rules/learning.md) — Show-don't-tell explanations, plain English, and hover-only glossary tooltips
  - [`rules/guardrails.md`](rules/guardrails.md) — Public/work-safe hygiene, cross-tool standard, and decision gates
- [`skills/`](skills/) — **On-demand** playbooks (shared `SKILL.md` standard)
  - [`skills/design/SKILL.md`](skills/design/SKILL.md) — Warm technical-manual visual system, semantic tokens, layout rules, and charts
  - [`skills/invert/SKILL.md`](skills/invert/SKILL.md) — Flip a goal, plan, or instruction backwards to avoid stupidity first
  - [`skills/root-cause/SKILL.md`](skills/root-cause/SKILL.md) — Iterative "Why?" root cause analysis (`/root-cause`) with branching, evidence tags, and reverse-check
  - [`skills/voice-compress/SKILL.md`](skills/voice-compress/SKILL.md) — Compress dictated or multi-thread prompts into a 5-second Action Receipt
  - [`skills/show-me/SKILL.md`](skills/show-me/SKILL.md) — Turn abstract or unclear AI responses into concrete visual explanations using design, voice, and learning rules

## How to Wire Across Tools

| Tool | Always-On Rules (`rules/*.md`) | On-Demand Skills (`skills/*`) |
| :--- | :--- | :--- |
| **Antigravity** | Symlink or copy `rules/*.md` into `.agents/rules/` (project) or `~/.gemini/config/`. | Symlink or copy `skills/*` into `.agents/skills/`. |
| **Claude Code** | Symlink or copy `rules/*.md` into `~/.claude/rules/` (global) or `.claude/rules/` (project), or import them via `@/path/to/setup/rules/voice.md` in `~/.claude/CLAUDE.md`. | Symlink or copy `skills/*` into `~/.claude/skills/` (global) or `.claude/skills/` (project). |
| **Claude Enterprise (Web)** | Paste the rule files you want into **Profile Preferences** or **Project Instructions**. | Upload each `skills/<name>/` folder under **Customize → Skills**. |
