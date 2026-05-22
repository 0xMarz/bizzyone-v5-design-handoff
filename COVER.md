# Cover-melding · copy + paste til Claude Design

---

Hei Claude Design.

Jeg trenger total hi-fi build-out av operatør-flata til BizzyAI ("BizzyONE"). Du har levert brand v3.0 silver pivot tidligere — vi bygger nå videre på samme språk.

Jeg har lastet opp 6 skjermbilder som viser nåværende v5-mockup (én per flate): B.I.Z.Z.Y, Code, Build, Studio, Operate, Control. Jeg har også lastet opp brand-guiden, alle autoritative Slashed B-SVG-er, og en master-brief som dekker scope, locks, deliverables og acceptance.

**Det viktigste å forstå før du tegner:**

1. **6 flater, lest fra venstre til høyre**: B.I.Z.Z.Y → Code → Build → Studio → Operate → Control. Verdikjeden er be om hjelp → kod selv → eierskap → markedsføring → drift → overvåking. Ikke endre rekkefølgen eller antallet.

2. **Audiensen er ikke utviklere.** Operatøren er en entreprenør som driver en strikkebutikk eller et lite byrå. Bizzy er agenten som gjør jobben. UI-en må føles trygg, rolig, og tilstedeværende — ikke som et utvikler-verktøy.

3. **Brand v3.0 silver** er låst. True-neutral charcoal (#141414) substrate, nickel-silver (#B8B8B8) primær. Saffron-gold er retired. Slashed B har diagonal polygon-slash (ikke circle-counters — gjentakende feil hos andre agenter).

4. **Én sidenav, aldri to.** Indre tab-rader er anti-pattern. All pane-navigasjon styres fra venstre sidenav.

5. **Bizzy er HAN.** Maskulin pronomen.

**Master-briefen (`HANDOFF.md`) dekker:**
- Mission (§1)
- 6-flate-arkitekturen (§2)
- Hva som er LOCKED (§3) — brand, layout, Code-pattern, marketplace-lag
- Hva som er ÅPENT for design (§4) — visuell raffinement, mikrointeraksjoner, lys-modus?, responsiveness, persona-tilstedeværelse, onboarding, voice-modus, densitet
- Deliverables (§5)
- Acceptance criteria (§6)
- Forbudt (§7)

**Hva jeg vil ha tilbake:**

En ZIP (eller ny chat) med:
- `mockup/bizzyone-v5.html` (eller `v6.html`) i hi-fi-tilstand
- `DESIGN-NOTES.md` med dine valg, begrunnelser, og pending decisions
- Eventuelle nye brand-asset-varianter i `brand/logo/`
- Eventuelle screenshots av nøkkel-tilstander

**Tidshorisont:** Ikke tidskritisk. Kvalitet over hastighet.

Hvis du støter på noe som ikke er dekket i master-briefen: legg det under "Pending decisions" i `DESIGN-NOTES.md` og lever pakken — jeg responder asynkront.

Takk. Gleder meg til å se hva du leverer.

— Kris

---

## OPPLASTNING TIL claude.ai/design — gjør dette

claude.ai/design tar **ikke ZIP**. Last opp filer individuelt i denne rekkefølgen:

### Steg 1 · Lim inn cover-meldingen ovenfor som første chat-melding
(alt fra `Hei Claude Design` til `— Kris`)

### Steg 2 · Last opp 6 skjermbilder (én melding)
Fra `D:\BizzyAI 2.0\experiments\claude-design-handoff-v5-2026-05-22\screenshots\`:
- `v5-bizzy.png`
- `v5-code.png`
- `v5-build.png`
- `v5-studio.png`
- `v5-operate.png`
- `v5-control.png`

Hver er 1440×900 px, viser én flate i sin nåværende tilstand.

### Steg 3 · Last opp brand-assets (én melding eller del opp)
Fra `D:\BizzyAI 2.0\experiments\claude-design-handoff-v5-2026-05-22\brand\logo\`:
- `bizzyai-symbol.svg`
- `bizzyai-favicon.svg`
- `bizzyai-primary.svg`
- `bizzyai-wordmark.svg`
- `bizzyai-avatar.svg`
- `bizzyai-primary-light.svg`
- `bizzyai-wordmark-light.svg`
- `bizzyai-symbol-mono.svg`

### Steg 4 · Last opp tekst-briefene
Fra rot-mappen:
- `HANDOFF.md` (master-brief)
- `brand/BRAND.md` (brand-guide)
- `reference/MEMORY-LOCKS.md` (design-låser destillert)

Hvis claude.ai/design avviser `.md`-format: åpne filene i Notisblokk/VSCode, kopier alt innhold, og lim direkte i chat som tekst-melding.

### Steg 5 · Last opp `bizzyone-v5.html` (valgfritt men anbefalt)
Fra `mockup/bizzyone-v5.html`. Hvis claude.ai/design ikke aksepterer `.html`, åpne fila lokalt og send Claude Design en beskrivelse av at hi-fi-build skal speile strukturen i screenshotene.

### Alternativ flyt: claude.ai (vanlig chat, ikke design)

Hvis claude.ai/design ikke aksepterer alle filtypene, prøv vanlig claude.ai chat — den har større fileksibilitet. Da kan du laste opp ZIP-en direkte:
`D:\BizzyAI 2.0\experiments\claude-design-handoff-v5-2026-05-22.zip`

### Alternativ flyt: Claude Code i terminal

```
cd "D:\BizzyAI 2.0"
claude
> Les D:\BizzyAI 2.0\experiments\claude-design-handoff-v5-2026-05-22\HANDOFF.md
> og lever hi-fi build-out per deliverables-spec §5.
```
