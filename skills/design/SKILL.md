---
name: design
description: Apply an understated warm technical-manual visual system (cream paper canvas, crisp 1px structure, semantic pine/slate/amber ink accents, neutral workhorse sans + tabular monospace, direct-labeled charts) to analyses, memos, decks, charts, HTML, and styled documents.
---
# Design System

Use this skill to produce analyses, memos, decks, charts, HTML artifacts, and styled documents in an understated warm technical-manual visual system. For writing tone and learning rules, see [`../../rules/voice.md`](../../rules/voice.md) and [`../../rules/learning.md`](../../rules/learning.md).

## 1. Design Tokens (HTML, Slides, Styled Docs)

Copy these tokens verbatim as the starting point for any HTML/CSS deliverable:

```css
:root {
  /* Canvas & surfaces */
  --bg-canvas: #F9F8F4;      /* primary warm off-white */
  --bg-paper: #F3F1EC;       /* secondary paper / bands / table headers */

  /* Ink & structure */
  --ink: #1A1A18;            /* primary deep charcoal */
  --ink-muted: #5C5A54;      /* secondary captions / metadata */
  --border: #2C2B28;         /* crisp 1px primary structural rules */
  --border-subtle: #D4D0C5;  /* interior dividers / chart gridlines */

  /* Semantic ink accents — use consistently by meaning */
  --accent-pine: #1B4D3E;       /* calculation, engine logic, primary active controls */
  --accent-pine-hover: #143D30; /* active pine button hover (cream text) */
  --accent-pine-tint: #E9F0ED;  /* subtle pine active/highlight surface */

  --accent-slate: #2C4257;      /* rendering, UI/visuals, display layers */
  --accent-slate-tint: #EAF0F4; /* subtle slate surface */

  --accent-amber: #8C5A1B;      /* dirty state, volatile triggers, lag, caveats/warnings */
  --accent-amber-tint: #F6EFE2; /* subtle amber surface */

  /* Typography — invisible workhorse sans + tabular mono */
  --font-sans: "IBM Plex Sans", "Helvetica Neue", -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
  --font-mono: "IBM Plex Mono", ui-monospace, SFMono-Regular, Menlo, monospace;

  /* Geometry */
  --radius: 0px;             /* sharp corners — no pills, no drop shadows */
}
```

## 2. Structural Patterns

- **Borders & elevation:** `1px solid var(--border)` on outer frames and primary section bands; `1px solid var(--border-subtle)` on interior splits and table hairlines. Zero drop shadows, zero glassmorphism.
- **Visible grid:** Align content on a clean flush grid with explicit `1px` rules and generous padding (`16px–28px`). Keep every surface—including inline HTML widgets, overlays, tooltips, and popovers—on warm paper rather than host dark themes, inverted dark boxes, or floating white cards.
- **No horizontal clipping:** Avoid wide fixed-width `<pre>` comment columns that clip past the right edge; use responsive wrapping grids for annotated trees and side-by-side comparisons.
- **Interactive animations (walkthroughs):** Default to **paused** with an explicit Play/Pause control, calm step pacing (~5s/step), and fixed column widths (`table-layout: fixed`) so animated tables never jitter.
- **Restrained accent fills:** Reserve solid `--accent-pine` for primary CTA controls; use `1px solid var(--border)` with `--bg-paper` or semantic tint fills for active state pills and badges.
- **Typography hierarchy:**
  - Headings & prose: `--font-sans`, semibold (`600`) for headings with restrained tracking (`-0.015em`) and regular (`400`) for body copy. Let the font disappear behind the content.
  - Data, table headers, labels, metadata, footnotes: `--font-mono`, `font-variant-numeric: tabular-nums`.
- **Tables:** Left-align text, right-align numbers (`tabular-nums`), `1px solid var(--border)` top/bottom rules, `--bg-paper` header row, `--border-subtle` inner hairlines.
- **Callouts (Caveats / Edge Cases / Verdict):** Use clean `1px` full-border boxes with a subtle `--bg-paper` header strip—no thick left-border accent callout bars.
- **Interactive glossary terms (HTML walkthroughs & deep-dives):** Wire defined terms with a dashed underline and **hover-only** tooltip—no bare bolded terms, no click-to-expand, and no meta-instructions explaining how to hover.

## 3. Charts & Data Visuals

- **Direct labeling first:** Put series names and key endpoint values directly next to the line or bar. Skip legends whenever direct labels fit cleanly.
- **Self-explanatory axes:** Label every chart axis in plain English with concrete endpoint labels—never leave abstract or undefined axis terms.
- **Canvas integration:** Integrate diagrams seamlessly into the canvas—no clunky secondary "pasted box" outlines.
- **High ink ratio:** Thin muted gridlines (`#DDD9CE`, horizontal only when possible), crisp `1px` baseline axis (`#2C2B28`), zero 3D effects, zero gradients, zero drop shadows.
- **Color discipline:** Render context/comparison series in muted warm gray (`#85827A`); apply Pine, Slate, and Amber strictly by semantic meaning.
- **Annotations:** Short monospace callouts with a thin pointer line to mark inflection points or explain *why* a shift happened.

## 4. Document & Memo Skeleton

For analyses, memos, and reports:
1. **Header strip:** Quiet monospace metadata line (topic, date, scope/status) + clear conclusion headline.
2. **Sentence-one conclusion:** 1–2 sentences stating the answer and key number.
3. **Evidence & mechanics:** Short sections, tables, or direct-labeled charts showing *why*.
4. **Caveats / What this doesn't prove:** Explicit `1px` boxed callout covering data gaps, assumptions, and failure modes.
5. **Decision / Next move:** Concrete options with trade-offs—no vague "next steps."

## 5. Visual Cut List (Strictly Avoid)

Before delivering, strip out:
- Generic SaaS or AI-template polish (purple/blue gradients, Tailwind blue defaults, neon dark mode, glowing cards, rounded-pill badges, thick left-accent callout bars, dead right-aligned metadata tags, stock illustrations).
- Attention-seeking gimmicks (hard offset drop shadows, loud safety/neon fills, stamped zine badges, stylized display fonts).
