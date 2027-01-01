---
name: show-me
description: Use when the user asks to be shown instead of told ("show me", "show-me", "/show-me", "don't tell me, show me", "show me what you mean", "re-explain visually") or signals that a prior AI response was too abstract, prose-heavy, or not clicking. Replaces text explanations with a concrete visual explanation of the actual work using the design skill and voice/learning rules. Do not trigger on literal file or command lookups (e.g., "show me package.json", "show me git log").
---
# Show Me

Show what you are saying visually instead of explaining it in prose. Use the actual files, values, and states from the conversation—not toy examples.

Load and follow [`../design/SKILL.md`](../design/SKILL.md) (the `design` skill), [`../../rules/voice.md`](../../rules/voice.md), and [`../../rules/learning.md`](../../rules/learning.md). Pick the sharpest visual format and render it immediately without asking which format to use or repeating the visual in chat.
