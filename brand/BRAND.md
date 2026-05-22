# BizzyAI Brand Guide

Canonical brand reference for every BizzyAI surface — web app, dashboard,
Telegram, documents, Electron desktop, PWA, marketing.

The canonical source of tokens is
[`tokens/brand-tokens.css`](./tokens/brand-tokens.css). The canonical
interactive visual proof is [`guide/index.html`](./guide/index.html) —
the 17-section curated brand guide.

---

## 01. Brand essence

BizzyAI is the parent organisation behind an AI-orchestration konsern —
one operator at the centre, three deliberation models in council, four
subsidiaries, and a globally shared Hjernen and Kroppen substrate beneath
every agent.

The brand expresses that quietly. The visual language is a true-neutral
charcoal substrate with a single signal of nickel-silver; the typographic
spine is Inter; the document feel is closer to a financial filing than
to a product landing page. Where other AI brands lean kinetic and bright,
BizzyAI is calm, precise, and serious — built to host a holding company,
not to win a hackathon.

**One sentence.** *Calm, considered, Nordic — an operating company, not
a chatbot.*

## 02. Voice and tone

Five principles:

1. **Si mindre.** Cut sentences until only the load-bearing one remains.
2. **Aldri "AI-powered".** No marketing verbs for what we obviously are.
3. **Konkret er voksent.** Numbers, names, timestamps. Not "many," not "soon".
4. **Vi gir uten å selge.** Information is the offer.
5. **Norsk, ikke nordisk-stereotyp.** Use Norwegian where it carries; never write a sauna metaphor.

### Do

| # | Rule | Norwegian example | English example |
|---|------|-------------------|-----------------|
| 1 | State the operative fact first, then the context. | "Konsern-readiness 9.5/10. Fem NSSM-tjenester live; Vault 2-of-3 sjekkpunkt forfaller torsdag." | "Konsern-readiness 9.5/10. Five NSSM services live; the Vault 2-of-3 checkpoint is due Thursday." |
| 2 | Prefer precise tokens (Hjernen, Kroppen, Konstellasjon, Council) over generic AI nouns. | "Council deliberasjon 313fe23d returnerte APPROVE-WITH-MITIGATIONS." | "Council deliberation 313fe23d returned APPROVE-WITH-MITIGATIONS." |
| 3 | Quote numbers. Avoid "many" or "several." | "23 av 23 tester grønne." | "23 of 23 tests green." |
| 4 | Use semicolons to bind related clauses; preserve sentence pacing. | "Vi merger Codex sin sprint i morgen; rename-bølgen følger samme uke." | "We merge Codex's sprint tomorrow; the rename wave follows the same week." |
| 5 | Norwegian and English coexist. Tag konsern-specific tokens in their original language. | "Hjernen + Kroppen er globalt substrat." | "Hjernen and Kroppen are global substrates." |

### Don't

| # | Rule | Counter-example |
|---|------|-----------------|
| 1 | No exclamation marks, no breathless intensifiers ("revolutionary," "game-changing," "amazing"). | "Revolutionerende ny AI-stack!" |
| 2 | No emoji. Anywhere. Including Telegram. | "✅ Council godkjent 🚀" |
| 3 | No marketing verbs ("unleash," "supercharge," "empower"). | "Supercharge your konsern with BizzyAI." |
| 4 | No second-person sales address ("you'll love," "we believe"). | "You'll love the new Council interface." |
| 5 | No AI-cliche metaphors (neural, magic, brain icons in body copy). | "Our magic neural brain orchestrates your agents." |
| 6 | No italic-serif for emphasis. The accent is colour. | *"We orchestrate your operations"* (italic-serif) |

### The two tests

Before anything is sent out, the writer must be able to answer **yes**
to both:

1. Does the operative fact land in the first eight words?
2. Could a regulator's lawyer read this and find nothing decorative?

## 03. Logo system

### Mark — Slashed B

The mark is the **Slashed B** — a standard B-letterform (spine plus
upper and lower D-counters) intersected by a single 2.2-unit diagonal
slash carved from upper-right to lower-left at ~40° from horizontal.
The slash is the one distinctive idea: it reads as motion, as a
Council/audit signal passing through the form, and at any size it
asserts that this is not "just a B" but **the B with a slash through it**.
At 16 px the slash survives as a single dark pixel-line; at 200 px it is
a deliberate diagonal cleave through silver mass. The slash is empty
geometry (SVG mask cut-out), so the mark works in any colour without
modification — silver on charcoal, charcoal on paper, mono via
`currentColor`.

### Anatomy

The symbol is drawn on a 32×32 grid. The B is **one continuous form** —
no horizontal gap between the lobes. The diagonal slash is the only
intervention; the radius shift between the two counter-arcs is what
reads as the B's waist.

- **Spine.** Single rectangle, 3 px wide at x=5→8, full mark height y=4→28.
- **Hjernen (upper counter).** D-shape attached to the spine's right edge,
  y=4→14, radius 5 px. Right edge extends to x=22.5.
- **Kroppen (lower counter).** D-shape attached to the spine's right edge,
  y=14→28, radius 7 px. ~40 % taller than Hjernen — Body carries more than
  Brain. Right edge extends to x=24.5. The two lobes share the same
  top-edge terminus (x=17.5) so the right-side curves transition smoothly
  with no 1 px sliver; the arc-radius shift (5 → 7) is what defines the
  waist.
- **Slash.** A 2.2 px-wide diagonal parallelogram carved from the entire
  mark via SVG `<mask>`. Geometry: polygon `(28,5) (28,7.2) (4,28) (4,25.8)`.
  Travels from upper-right to lower-left at ~40° from horizontal. Empty
  geometry — works on any surface.

Canonical source: [`logo/bizzyai-symbol.svg`](./logo/bizzyai-symbol.svg)
(silver fill). Favicon uses slightly tighter proportions (2.5 px spine,
2 px slash) so the slash survives the 16×16 raster grid as a visible
line.

### Clear-space

Clear space equals one symbol-height on every side. Inside that boundary
nothing competes with the mark — no text, no rules, no icons.

### Minimum size

- Digital: 16 px tall for the favicon and tile variants; 24 px tall for
  the full symbol; 80 px wide for the horizontal lockup.
- Print: 6 mm tall for the symbol; 24 mm wide for the lockup.

### Approved colour pairings

| Pairing | Symbol | Wordmark | Surface | File |
|---------|--------|----------|---------|------|
| Primary (dark) | `silver` filled, slash carves to `bg` | `text` + `silver` | `bg` or `bg-deep` | [`logo/bizzyai-primary.svg`](./logo/bizzyai-primary.svg) |
| Primary (light) | charcoal filled, slash carves to paper | charcoal + `silver-deep` | paper white | [`logo/bizzyai-primary-light.svg`](./logo/bizzyai-primary-light.svg) |
| Symbol mono | currentColor, slash transparent | — | any | [`logo/bizzyai-symbol-mono.svg`](./logo/bizzyai-symbol-mono.svg) |
| Favicon tile | `silver` + charcoal tile | — | true-neutral charcoal with 6 px radius | [`logo/bizzyai-favicon.svg`](./logo/bizzyai-favicon.svg) |
| Avatar (PWA / Telegram) | `silver` mark on charcoal-gradient surface, round silver status-pip | — | 112 px rounded square | [`logo/bizzyai-avatar.svg`](./logo/bizzyai-avatar.svg) |

### Misuse

Do not stretch the mark non-uniformly. Do not recolour to non-brand
hues (no purple, no rainbow, no source-encoding palette). Do not add
drop shadows, bevels, glows, or strokes (the spotlight in the brand
guide hero is a *page* effect, not a *mark* effect). Do not rotate.
Do not embed the wordmark inside a shape. Do not pair with another
wordmark on the same line without a vertical rule between them.

## 04. Colour system

All colours are authored as sRGB hex with documented `rgba()` for
translucent tokens. The substrate is **true neutral** (R = G = B) so
the silver accent reads as cool quality-metal rather than as a
blue-violet halo.

### Primary brand pairs (dark mode)

| Pair | Foreground | Background | Contrast | Pass |
|------|------------|------------|----------|------|
| Body copy | `text` `#F0EEE8` | `bg` `#141414` | 15.1 : 1 | AAA |
| Strong text | `text-strong` `#FFFFFF` | `bg` `#141414` | 17.6 : 1 | AAA |
| Accent on body | `silver` `#B8B8B8` | `bg` `#141414` | 9.5 : 1 | AAA |
| Brighter accent | `silver-2` `#D4D4D4` | `bg` `#141414` | 12.6 : 1 | AAA |
| Primary button | `bg` `#141414` | `silver` `#B8B8B8` | 9.5 : 1 | AAA |
| Pressed / border | `silver-deep` `#6E6E6E` | `bg` `#141414` | 3.3 : 1 | non-text |
| Muted on panel | `muted` `#8A857D` | `panel` `#1C1C1C` | 4.7 : 1 | AA |
| Hairline | `line` `rgba(255,255,255,0.08)` | `bg` | — | decorative |
| Silver hairline | `line-silver` `rgba(184,184,184,0.22)` | `bg` | — | emphasis |

### Surface scale (dark)

`bg` → `bg-deep` (recessed wells) → `panel`/`bg-raised` (opaque raised)
→ `panel-2` (elevated) → `panel-3` (popovers, header chrome).

For cards inside a section, prefer the **translucent surface tokens**
(`surface`, `surface-2`, `surface-3`) rendered over `bg` plus a
tone-on-tone `line` border and the `top-hi` inset highlight. That is
the Linear-depth recipe — the section atmospheric glow shows through
the card, so the surface feels lit from above rather than stamped on.

The body surface is **not flat**. Use `var(--bz-bg-gradient)` — a
vertical fall-off plus a soft white radial highlight from the top
centre. Atmospheric. The substrate breathes.

### Section depth recipe

Inside each section:

1. **Top atmospheric fade** — `linear-gradient(180deg, rgba(255,255,255,0.022), transparent 80%)`.
   This is *lighting*, not a hotspot. It must be broad and barely visible.
2. **Off-axis accent glow** (accent sections only) — a 75 %-wide
   diffuse radial offset to one side,
   `radial-gradient(50% 50% at 50% 50%, color-mix(in oklab, var(--bz-silver), transparent 86%), transparent 70%)`
   with 80 px blur. Never centred — that creates the repeating-spotlight
   anti-pattern.
3. **Tone-on-tone card border** — `1px solid var(--bz-line)`.
4. **Card top-inset** — `box-shadow: var(--bz-top-hi)` (a 1 px inner
   white at 5 % opacity). The lift is the light, not a drop-shadow.

### Hero spotlight policy

The hero composition supports a cursor-following spotlight (`--mx`/`--my`).
Subtle, not headlight: 320 px radius, 0.40 dim outside, 50 px blur on
the following glow. Bound to the inner composition element so the
gradient coordinates match the actual cursor position. Honour
`prefers-reduced-motion` by collapsing the spotlight to a static
centred glow.

### Semantic state coding

| State | Token | Hex | Use |
|---|---|---|---|
| Default (ink) | `silver` | `#B8B8B8` | Navigation, lists, neutral labels |
| Active | `silver` (accent) | `#B8B8B8` | Running, in-progress, focused |
| Success | `success` | `#7AB48A` | Completed, validated, delivered |
| Warn | `warn` | `#D4B47A` | Caution, soft alert |
| Danger | `danger` | `#D4847A` | Error, requires action |
| Info | `info` | `#7A9AC4` | Informational, neutral signal |

All four non-default states are deliberately desaturated so they read
as a family on charcoal, never as competing primaries.

### Iconography category coding

Six families. Same luminance against charcoal so they read as a
*family*, not a rainbow. Defined as CSS tokens (`--bz-icon-system`,
`--bz-icon-runtime`, etc.) — see §08.

| Category | Color | Icons it owns | Why |
|---|---|---|---|
| **System** | `silver` (`#B8B8B8`) | search, settings, plus, arrow | Neutral utilities. Carry no meaning. |
| **Runtime** | `silver` (`#B8B8B8`) | agent, run, pause, status | Agent presence. Tilfeldigvis vår aksent — bevisst. |
| **Activity** | amber `#D4B47A` | activity, calendar, history | Time and movement. |
| **Signal** | coral `#D4847A` | alert, chart, metric | Measurement and warning. Numbers demanding attention. |
| **Structure** | slate-blue `#7A9AC4` | doc, layers, source | Hierarchy and data — documents, sources, structure. |
| **Trust** | sage `#7AB48A` | check, lock, users, validate | Security, people, validation. |

The icon library remains monochrome at rest. Category colour appears
only when the icon carries meaning in the interface (filtered lists,
audit-trails, status pills, breadcrumb anchors).

### Source-encoding palette

`#f59e0b` Vault · `#a855f7` Obsidian · `#60a5fa` Claude memory ·
`#34d399` ChatGPT memory · `#f87171` Audit channel · `#e5e7eb` System.
**Data colours only**, reserved for the Konstellasjon memory graph and
per-source filter dots. They must never appear as a brand surface,
button, accent on chrome, gradient, or logo colour.

### Light mode

The light variant is a calm warm-white paper (`#FAFAF7`) with charcoal
ink (`#111111`). Light mode maps `silver` to `#6E6E6E` so the accent
remains AA-safe on paper. Light mode is for documents, letterheads,
and printed artefacts; the product surfaces are dark by default.
See [`tokens/brand-tokens.css :root[data-theme="light"]`](./tokens/brand-tokens.css).

## 05. Typography

### Stack

- Display + UI: **Inter** with `ss01` and `cv11` features enabled.
- Long-form prose (optional): **Manrope** for body copy in documents
  and the workbench, where the slightly higher x-height reads more
  comfortably.
- Code and monospace meta: **JetBrains Mono**.

System fallbacks: `ui-sans-serif, system-ui, -apple-system,
BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif`.

**No italic-serif accent.** The accent is colour, not italic. Italic
is reserved for foreign-language tokens inside prose, never for
emphasis.

### Scale

| Token | Size | Weight | Tracking | Use |
|-------|------|--------|----------|-----|
| display | clamp(40, 4vw, 60) px | 800 | -0.02em | hero only |
| h1 | clamp(32, 3.2vw, 44) px | 800 | -0.015em | page title |
| h2 | clamp(24, 2.4vw, 32) px | 800 | -0.01em | section |
| h3 | 20 px | 700 | 0 | subsection |
| h4 | 17 px | 700 | 0 | inline group |
| section header | 16 px | 500 | -0.005em | **inline** with eyebrow |
| body | 16 px | 400 | 0 | default |
| prose | 17 px | 400 | 0 | Manrope long-form, 1.65 leading |
| small | 14 px | 400 | 0 | meta, footnotes |
| micro | 12 px | 500 | 0.04em | eyebrows, labels |
| eyebrow-mono | 10 px | 500 | 0.16em | JetBrains Mono uppercase markers |
| mono | 15 px | 500 | -0.005em | code, IDs, timestamps |

### Section header rhythm

Headers are 16 px, inline with the 10 px-mono eyebrow on the same line
(auto-wraps on narrow viewports). Vertical section padding is 64 px
top + 64 px bottom. Margin under header is 24 px. Headers read as
labels, not as billboards — they take the space of one line of body
copy, not the space of a hero.

### Weight policy

Display weights (800) live only on headings and metric values. Body
copy is 400; emphasis is 600 (`strong`). No 900 anywhere in the
system; 800 is the ceiling.

### Letter-spacing

Tightens at large sizes (-0.02em at display), neutral at body, widens
at eyebrows and uppercase labels (+0.04em wide, +0.16em on Mono
eyebrows). Mono spacing is slightly tight (-0.005em) to avoid the
default JetBrains looseness on Windows.

## 06. Spacing and layout

### Grid

8 px base. Tokens: `2xs` 2, `xs` 4, `sm` 8, `md` 16, `lg` 24, `xl` 32,
`2xl` 48, `3xl` 64, `4xl` 96. Use the named tokens; avoid arbitrary px.

### Section rhythm

Default section is 64 px top + 64 px bottom padding, 60 px horizontal.
64 px reads as a calm document beat — not a billboard.

### Radius

`sm` 4, `md` 8 (default for inputs, badges, micro-controls), `lg` 12
(card default), `xl` 16 (shell, hero), `full` 999. Larger radii are
reserved for hero surfaces and modals.

### Shadow

`subtle` — affordance lift, focus states. `lifted` — cards, panels.
`floating` — modals, popovers. Plus `top-hi` (inset white 5 %) for the
Linear-style light-from-above on cards. Shadows are calibrated against
the true-neutral charcoal substrate.

## 07. UI components

The interactive component reference is in
[`guide/index.html`](./guide/index.html) §07. Buttons (primary on
silver, secondary on surface, ghost), inputs with ⌘K shortcut, status
pills (Running glowing on silver, Idle muted, Error coral, Paused
dashed), agent cards, avatar tokens, badge variants, toast with
accent-stripe.

Components rest on the translucent surface tokens (§04) and use
`top-hi` for the inset highlight — they always look lit from above,
never stamped on.

## 08. Iconography

- Stroke: 1.5 px, rounded caps, rounded joins.
- Viewbox: 24×24 standard.
- Fill: monochrome at rest (uses `currentColor`); category colour only
  when the icon carries meaning in the interface.
- Library: Lucide is the default fallback. Bespoke icons follow the
  same geometry.
- **Category coding (§04)**: six families — System, Runtime, Activity,
  Signal, Structure, Trust — never more.
- **State coding**: an icon may switch to `success`, `warn`, `danger`,
  or `info` when it carries a state; otherwise it stays in its
  category colour. State overrides category; category overrides
  default.

The 16-icon system reference (search · settings · agent · run · pause
· alert · doc · plus · arrow · check · calendar · activity · layers ·
lock · users · chart) lives in [`guide/index.html`](./guide/index.html)
§08, with the anatomy-grid and safe-area-grid plates.

## 09. Motion

### Tokens

| Type | Token | Value |
|------|-------|-------|
| Easing | `standard` | `cubic-bezier(0.4, 0, 0.2, 1)` |
| Easing | `decelerate` | `cubic-bezier(0, 0, 0.2, 1)` |
| Easing | `accelerate` | `cubic-bezier(0.4, 0, 1, 1)` |
| Duration | `instant` | 80 ms |
| Duration | `short` | 160 ms |
| Duration | `medium` | 240 ms |
| Duration | `long` | 400 ms |

### When to animate

Animate state transitions that the operator needs to track — open and
close, focus, hover, route changes. Use `short` for hover and focus,
`medium` for open and close, `long` only for route transitions.
Animate the Council deliberation pulse and the audit stream entry —
those carry information.

### Hero spotlight

The hero composition carries a cursor-following spotlight. Tokens in
§04. The spotlight is the only ambient cursor effect — never parallax,
never drift on idle cards, never pulse on static elements.

### When not to animate

Decorative drift, idle pulses on static elements, parallax on hero
surfaces, animated gradients. The Konstellasjon 3 D graph is an
exception because the motion encodes the data; nothing else should
drift on its own.

### Reduced motion

`@media (prefers-reduced-motion: reduce)` collapses all duration
tokens to 0 ms. The hero spotlight falls back to a static centred
glow.

## 10. Agents (personification)

Agents are operators, not bots. They have:

- **Human names** — Astrid, Eivind, Marit, Knut. Never "Agent-7" or
  "CardlaneGPT". We speak Norwegian. We are adults.
- **Real titles** — "Junior Accountant", "Senior Support Lead", "Data
  Analyst". Descriptions of *what they do*, not what they are.
- **Specific skills** — "Norwegian VAT", "Faktura-matching",
  "Slack-tone". Not "machine learning" or "natural language processing".
- **Personality through choice** — what they prioritise, what they
  refuse, a signature line. Never self-irony about being an AI. They
  never refer to themselves as agent or model. They are employees.
- **Measurable output** — invoices processed, response time, calls
  taken. Numbers that prove they exist.

Soul comes from specificity, not from decoration. When Astrid says *"Jeg
er tregere enn de andre, men jeg har aldri bommet på et komma"* — that
is personality. When Marit refuses to send a reply without reading the
whole thread — that is character. No emoji required.

### Visual register — Trading card v2 with editorial monoline portraits

Agents render as **trading cards** (the Pokémon-energy-without-the-
Pokémon-æstetikk register) carrying register-C density: reports-to,
joined date, this-week stats, three metrics, skills, signature quote.

Each agent has an **editorial monoline portrait** — a charcoal disc
with a 1.4 px-stroke silver portrait built from primitives:
head shape · hair · brows · eyes · glasses · nose · mouth · facial-hair
· accessory · shoulders · tier. Component library across 11 slots
yields >1 million unique combinations; the in-product customizer with
randomizer is documented in [`guide/polished-agents.jsx`](./guide/polished-agents.jsx)
and the customizer source in `polished-extras.jsx` / Agent customizer
library exploration.

Officers carry a 3 px silver-deep ring on the disc — no pin, no badge.
Drawing principles: asymmetry, hatching at 0.10–0.25 opacity, natural
shoulders, individual hair strands, stroke 1.4 px primary / 0.9 px
secondary / 0.6 px hatching.

The roster grid renders agents at 72 px with the officer-ring
distinguishing principals from line agents. Avatars work from 110 px
hero down to 28 px inline.

## 11. Workspace UI

The agent-OS chat surface is a 3-pane workspace: **left rail** (staff
roster grouped by datterselskap + active agents), **centre** (active
conversation thread + tool-output cards + copy/regenerate per assistant
turn), **composer** (textarea + attach + mic + send pinned to the
bottom). Empty state shows "Hva trengs gjort?" + 3 specific agent
suggestions.

Active agent identity carries the silver accent pip on the avatar; the
agent's stop-line, signature, and metric ribbon live in the conversation
gutter. Layout reference: [`guide/polished-webapp.jsx`](./guide/polished-webapp.jsx).

## 12. Documents and templates

Embedded paper artefacts (invoices, contracts, NDAs, white-papers,
deck-slides, email signatures, social posts) render as paper *inside*
the dark UI — never as a separate light "mode". Use the paper
substrate tokens (`--bz-paper`, `--bz-paper-text`, etc.) and tag the
artefact with a mono eyebrow `Paper · embedded`. Object, not mode.

The reference templates live in [`guide/polished-suite.jsx`](./guide/polished-suite.jsx):

- **Decks** — 6 slide variants (Title · Section divider · Content w/ 3 metrics · Data multi-line chart · Quote · Closing).
- **Emails** — 4 templates (Cold outreach · Internal memo with bullets · Customer reply with agent-signature · Transactional with inline faktura-card).
- **Documents** — 4 A4 papers (One-pager · Service agreement · Mutual NDA · White-paper).
- **Imagery** — Do (portrait / interior / data / still with treatment-specs) versus Never (AI-render / handshake / glow / emoji).
- **Identity objects** — App icons (iOS squircle, macOS with glow, favicon 48/32/16) · Avatars 88/56/32 · Business card front (charcoal) + back (paper).

The static A4 letterhead lives at
[`samples/document-letterhead.svg`](./samples/document-letterhead.svg).

## 13. Applications

### Web and dashboard

Consume `tokens/brand-tokens.css` at the root. The `BizzyHQ-Web` shell
imports the canonical file; downstream surfaces must not redefine
tokens.

### Telegram

Telegram has no rich styling, so the brand expression is restricted to
copy discipline. Use MarkdownV2 sparingly: `**bold**` for the
operative fact, plain text for body, ` ``` ` fenced blocks for tool
IDs and logs. No emoji. No decorative dividers. The bot avatar uses
[`logo/bizzyai-avatar.svg`](./logo/bizzyai-avatar.svg).

### Document / letterhead

A4 portrait, 56 pt margins, paper substrate, 1.5 pt silver rule under
the header lockup, JetBrains Mono meta strip at the foot. Reference
[`samples/document-letterhead.svg`](./samples/document-letterhead.svg).

### Favicon and PWA icon

- `favicon.svg` — [`logo/bizzyai-favicon.svg`](./logo/bizzyai-favicon.svg)
  (charcoal tile, silver mark, 6 px radius).
- PWA maskable icon + Telegram avatar —
  [`logo/bizzyai-avatar.svg`](./logo/bizzyai-avatar.svg) (charcoal
  surface with vertical body-gradient + Slashed B above visual centre +
  round silver status-pip with soft glow). Deliberately NOT a
  "letter in a tile" monogram — the canvas is treated as a platform
  surface so the avatar reads as "the system is live", not as a logo
  badge.

## 14. Accessibility

### Contrast (verified pairs)

All primary copy pairs clear WCAG AA on the canonical dark substrate;
most clear AAA. See §04 for the contrast table. In light mode, use
`silver-deep` (`#6E6E6E`) for accent foreground text on paper; the
default `silver` is reserved for rules, dividers, and non-text
accents.

### Focus ring

2 px silver outline at 2 px offset, paired with a 2 px substrate-coloured
inner ring so the focus reads on every surface including buttons that
already carry a silver fill. Implemented in
`brand-tokens.css :root --bz-shadow-focus`.

### Reduced motion

Honoured globally. See §09.

### Keyboard

Every interactive element must be reachable via Tab in document
order. Use `:focus-visible` (not `:focus`) so mouse focus doesn't
redundantly ring the silver outline.
