# setup

Personal baseline for reusable AI agent rules and skills. Kept simple, public, and work-safe so it works across **Antigravity**, **Claude Code**, and **Claude Enterprise**.

## Structure

- [`AGENTS.md`](AGENTS.md) — **Always on:** voice, brevity, learning preferences, cross-tool standard, and public-repo guardrails
- [`skills/`](skills/) — **On demand** (loaded only when triggered via the shared `SKILL.md` standard)
  - [`skills/design/SKILL.md`](skills/design/SKILL.md) — Warm technical-manual visual system, semantic tokens, layout rules, and charts
  - [`skills/voice-compress/SKILL.md`](skills/voice-compress/SKILL.md) — Compress dictated or multi-thread prompts into a 5-second Action Receipt

## How to Use

| Tool | Always-On Rules (`AGENTS.md`) | On-Demand Skills (`skills/*`) |
| :--- | :--- | :--- |
| **Antigravity** | Reads `AGENTS.md` natively at repo root. | Auto-discovers `.agents/skills/*/SKILL.md` (or symlink `skills/`). |
| **Claude Code** | Reads `AGENTS.md` natively (v2.1.277+ when no `CLAUDE.md` is present). For global `~/.claude/CLAUDE.md` or older/Bedrock builds, add a 1-line `@/path/to/setup/AGENTS.md` import. | Copy or symlink `skills/*` into `~/.claude/skills/` (global) or `.claude/skills/` (project). |
| **Claude Enterprise (Web)** | Paste `AGENTS.md` into **Profile Preferences** or **Project Instructions**. | Upload each `skills/<name>/` folder under **Customize → Skills**. |
