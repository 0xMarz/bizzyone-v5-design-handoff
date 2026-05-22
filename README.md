# BizzyONE v5 → hi-fi build-out · Claude Design handoff

Handoff-pakke for Claude Design som leverer hi-fi build-out av BizzyAI sin operatør-flate.

## Start her

1. **[`HANDOFF.md`](./HANDOFF.md)** — full master-brief (10 seksjoner). Mission, 6-flate-arkitektur, hva som er LOCKED, hva som er ÅPENT, deliverables, acceptance criteria, hva du IKKE skal gjøre.
2. **[`COVER.md`](./COVER.md)** — cover-melding (Kris bruker denne ved opplastning).
3. **[`reference/MEMORY-LOCKS.md`](./reference/MEMORY-LOCKS.md)** — destillert oppsummering av alle design-låser fra workspace-minnet.

## Mockup

**[`mockup/bizzyone-v5.html`](./mockup/bizzyone-v5.html)** — gjeldende mockup, 5356 linjer, alt inline, ingen iframes. Last ned + åpne i nettleser. Tastatur `1`–`6` bytter mellom de 6 flatene.

## Screenshots

`screenshots/` inneholder PNG-er på 1440×900 av hver flate:

- `v5-bizzy.png` — agent-core (presence-organisme + materialiserte vinduer + command-stack)
- `v5-code.png` — multi-agent terminal ADE (8 terminaler + Bridge-rail med orb + tasks + transmission log)
- `v5-build.png` — eid infrastruktur (oversikt + Bizzy-nudge + KPI + hull-detect)
- `v5-studio.png` — outreach (innhold + brand-meter + officer-forslag)
- `v5-operate.png` — daglig drift (3-pane unified inbox)
- `v5-control.png` — cockpit (KPI + integrasjoner + tjenester + crew)

## Brand

**[`brand/BRAND.md`](./brand/BRAND.md)** — brand v3.0 silver pivot.

`brand/logo/` — 8 autoritative SVG-er. ALDRI lag egne varianter — bruk filene som finnes, eller be om en ny variant.

- `bizzyai-symbol.svg` — ren Slashed B (Hjernen r=5 + Kroppen r=7 + diagonal polygon-slash)
- `bizzyai-favicon.svg` — Slashed B på charcoal-tile rx=6
- `bizzyai-primary.svg` — horisontal lockup
- `bizzyai-wordmark.svg`, `bizzyai-wordmark-light.svg`
- `bizzyai-avatar.svg` — 512×512 PWA-avatar
- `bizzyai-symbol-mono.svg`, `bizzyai-primary-light.svg`

## Deliverables

Per `HANDOFF.md §5`, lever tilbake:

1. Refinet `bizzyone-v5.html` (eller `v6.html`) i hi-fi-tilstand
2. `DESIGN-NOTES.md` med valg, begrunnelser, pending decisions
3. Eventuelle nye brand-asset-varianter i `brand/logo/`
4. Eventuelle screenshots av nøkkel-tilstander

Levering enten via PR til dette repoet, eller som ZIP til Kris.

## Acceptance

Per `HANDOFF.md §6`:

- Brand-trofi (Slashed B korrekt, ingen retired-saffron, ingen tekst-"B")
- Arkitektur-trofi (6 flater, én sidenav, prosjekt-velger i sidenav, organism-bar nederst, BridgeMind-style Code)
- Forbedring kan begrunnes
- Norsk first
- Implementerbar

## Kontakt

Operator: Kris Eriksen · krisieriksen@gmail.com
Date: 2026-05-22
