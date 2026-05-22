# BizzyONE design-låser — memory-snapshot 2026-05-22

Destillert fra `C:\Users\krisi\.claude\projects\D--BizzyAI-2-0\memory\`. Disse er beslutninger som krever Kris-approval for å endre.

## v5 IA (2026-05-22)
- 6 hovedflater langs aksen Sett opp → Rull ut → Driv:
  1. B.I.Z.Z.Y — agent-core
  2. Code — multi-agent terminal ADE (BridgeMind-style)
  3. Build — eid infrastruktur + marketplace
  4. Studio — outreach (brand + content + kanaler + assets + verktøy)
  5. Operate — daglig drift (innboks + ordrer + kunder + finans + booking + support + tilbud)
  6. Control — cockpit
- Ingen iframes for surface-composition. Inline sections.
- Indre tab-rader er anti-pattern. Sidenav er kanonisk.
- Sidenav default låst åpen.
- Affiliate marketplace alltid-tilgjengelig + kontekstuelle Bizzy-nudges.

## Code-flata speiler BridgeMind-ADE (2026-05-22)
- Senter = ren terminal-grid (Claude Code / Codex / Gemini / Cursor / Gemma).
- Høyre rail med 3 tabs: Browser / Editor / Bizzy.
- Bizzy-tab = orb + state + TASKS + TRANSMISSION LOG + input-felt.
- Orchestrator-kommandoer spawnes terminaler ("Åpne 3 Claude + 2 Codex").
- File-tree er content (i Editor-pane), ikke sidebar.

## Brand v3.0 silver pivot (2026-05-15)
- Substrate true-neutral charcoal (#141414 hoved, #0d0d0d substrate, #181818 panel).
- Primary nickel-silver (#B8B8B8).
- Saffron-gold (#FACC15) er RETIRED.
- Persona-aksenter brukes som hairlines, ikke fyll.
- 17-section brand-guide i `brand/BRAND.md`.

## Slashed B (autoritativ)
- Brand-assets bor i `D:\BizzyAI 2.0\brand\logo\` — eneste sannhet.
- Diagonal POLYGON-slash, ikke circle-counters.
- Hjernen (øvre lobe r=5) + Kroppen (nedre lobe r=7, ~40% høyere).
- Symbol path: `M5 4 H17.5 a5 5 0 0 1 5 5 a5 5 0 0 1 -5 5 a7 7 0 0 1 7 7 a7 7 0 0 1 -7 7 H5 Z`
- Symbol slash: `polygon points="28,5 28,7.2 4,28 4,25.8"`
- Favicon-proportions: r=4.5/5.5, slash `points="26,7 26,9 6,26 6,24"`
- ALDRI tekst-"B" i boks. ALDRI circle-mask counters. ALDRI B-monogram med ramme.

## Layout-prinsipper (2026-05-14)
- 3-pane workspace layout er kanonisk: left-nav-tree + center-content + right-agent-chat.
- Top-nav-tabs er anti-pattern (men 4–6 hovedflate-tabs i topnav er OK, det er surface-switching).
- Glassy stil (backdrop-filter blur), animasjoner, collapsibles, bunn-statuslinje.
- Hairline-borders.

## Surfaces er likestilte, ikke primær/fallback (2026-05-14)
- Telegram / PWA / Claude Code / Codex / Gemini / Cursor designes for feature-parity.
- Aldri rangere flatene.

## Bizzy = HAN (2026-05-12)
- Konsekvent maskulin pronomen (han/ham/hans). Ingen feminine eller nøytrale referanser.

## Audience-pivot (2026-05-21)
- BizzyONE er for ikke-utviklere (entreprenører som driver små digitale bedrifter).
- Ikke for software-utviklere. Ikke for tekniske beslutningstakere.
- Marit's Shop (strikkebutikk) er prototype-persona.

## Persona-kode (Buck cobalt, Edvin magenta, etc.)
- Buck #5b8def — operator-modus
- Nelson #7aa6ff — tech-lead
- Edvin #c87ad0 — brand
- Sigrid #e07a7a — legal
- Torild #8acf9a — finance
- Frida #e8a07a — content
- Olav #7acfc0 — ops
- Rolf #d8b86a — strategy
- Astrid #c9c0a0 — knowledge

## Prosjekt-velger plassering
- I sidenav øverst, IKKE i topnav oppe til høyre.
- Default-prosjekt: "Bizzy · hovedrepo" (der Bizzy jobber tverr-konsern).
- Andre: Marit's Shop, Cardlane.no, Klarnett, Bizzylabs.co, Grønn Strikk AS + "Nytt prosjekt"-row.

## Bottom organism-bar
- Signalerer Bizzy lever på alle 6 flater.
- Orb-mini + state-label + workflow-step-chips + helse-chips.
- Workflow: Task valgt → Plan låst → Agenter kjører → Review.

## "Aldri push uten L4-approval"
- Lokale commits OK.
- `git push`, `vercel deploy`, `npm publish`, live Stripe/email/Telegram krever eksplisitt Kris-approval (L4).

## Forbudt
- Iframes for surface-composition.
- Tekst-"B" som logo.
- Circle-mask counters i Slashed B.
- Saffron-gold.
- Duplikate menyer (skall + indre).
- Workspace-velger i topnav.
- Engelsk-først UI-copy.

## Memory bootstrap
Når en agent åpner en ny session, leser den:
1. `AGENTS.md` (cross-LLM boot)
2. `BIZZYAI_CONSTITUTION.md` (Hjernen+Kroppen, Prime Directive)
3. `WORKBENCH.html` / `.md` (live state)
4. `AUDIT.md` (åpne findings)
5. `CODEBASE_MAP.md` (top-level layout)
6. `BIZZY_CODING_PRINCIPLES.md` (surgical coding)

Claude Design er ikke en kodings-session, men prinsippet om å laste design-låser før man tegner er det samme.
