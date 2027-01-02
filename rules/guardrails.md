---
trigger: always_on
description: "Public/work-safe hygiene, cross-tool modular rules/skills standard, and decision gates."
---
# Guardrails & Cross-Tool Standard

Always-on hygiene for keeping this setup public, work-safe, and consistent across tools.

## Public & Work-Safe Guardrails

- **This repository is public and shared across personal and work environments.**
- **Never commit** personal email addresses, Google Drive/Sheet IDs, private repository names, internal company data, API keys, or tokens.
- **Keep skills self-contained and pure Markdown** by default (no hidden network calls or external data logging) so they pass enterprise skill security scanning cleanly.

## Cross-Tool Standard

- **Always-on rules live in `rules/*.md`:** Keep one focused file per concern (`voice.md`, `learning.md`, `guardrails.md`). Never duplicate rule text across tool-specific files.
- **On-demand workflows live in `skills/<name>/SKILL.md`:** Shared open format across Antigravity, Claude Code, and Claude Enterprise.
- **Decision gates:** Never bundle an undecided architecture or layout choice into an urgent cleanup/security task. When a flaw breaks a trade-off comparison, fix the comparison and wait for an explicit pick before modifying repo structure.
