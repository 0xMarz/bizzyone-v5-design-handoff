# BizzyONE v5 → hi-fi build-out · Claude Design handoff

**Operator:** Kris Eriksen (founder, BizzyAI)
**Date:** 2026-05-22
**Mockup:** `mockup/bizzyone-v5.html` (5356 linjer, alt inline, ingen iframes)
**Brand source-of-truth:** `brand/BRAND.md` + `brand/logo/*.svg`
**Mission:** Total hi-fi build-out av BizzyONE som ferdig produkt-design — ikke en mockup lenger, men noe vi kan implementere direkte.

---

## 1. Hva BizzyONE er

BizzyONE er operatør-flata til BizzyAI — en plattform for autonome digitale bedrifter. Kris driver flere selskaper parallelt (Marit's Shop, Cardlane.no, Klarnett, Bizzylabs.co, Grønn Strikk AS) gjennom én operatør-AI ("Bizzy") som kan delegere til navngitte officers (Buck, Nelson, Edvin, Sigrid, Torild, Frida, Olav, Rolf, Astrid). Bizzy bor i hovedrepo som default; han jobber på tvers av prosjekter.

**Bizzy er HAN, ikke hun.** Maskuline pronomen konsekvent.

**Audiensen er ikke utviklere.** BizzyONE er for entreprenører som driver små digitale bedrifter — strikkebutikker, konsulent-virksomheter, marketplaces. De skal kunne snakke med Bizzy og få ting gjort.

---

## 2. Den 6-flate-arkitekturen

Verdikjeden er **be om hjelp → kod selv → eierskap → markedsføring → drift → overvåking**. Hver flate er ett modus.

```
1. B.I.Z.Z.Y      Agentens egen flate. Snakker, lytter, materialiserer
                  arbeidsvinduer. Presence-organisme i sentrum.
2. Code           Multi-agent terminal ADE. Bizzy som orchestrator i
                  Bridge-tab. Browser/Editor som søsken-tabs.
3. Build          Eid infrastruktur. Domener, mail, nettside,
                  nettbutikk-oppsett, integrasjons-handshake,
                  affiliate-marketplace.
4. Studio         Outreach. Brand-guide, content-produksjon, kanaler
                  (IG/FB/YT/TikTok/Pinterest/blogg/nyhetsbrev),
                  publisering, kampanjer, asset-bibliotek, verktøy.
5. Operate        Daglig drift. Unified inbox (mail + DM + chat),
                  ordrer, kunder, finans, booking, support, tilbud.
6. Control        Cockpit. Tjeneste-helse, integrasjoner, godkjenninger,
                  crew, virksomheter, vault, audit, compliance.
```

Hver flate har 6–8 paner som styres fra venstre sidenav (én sidenav, aldri to). Bizzy kan kalle handlinger på tvers av flater.

---

## 3. Hva som er LOCKED (ikke åpent for endring)

Disse er beslutninger som har tatt mange iterasjoner og council-runder å lande. De skal IKKE røres uten eksplisitt Kris-approval.

### 3.1 Brand v3.0 silver pivot

- Substrate: `#0d0d0d` (bg) → `#141414` (charcoal) → `#181818` (panel)
- Primary silver: `#B8B8B8` (nickel)
- Bright silver: `#DADADA` (hover, active)
- Dim silver: `#8A857D` (mute)
- Tekst: `#E8E6E1` (default), `#F5F4F1` (strong), `#8A857D` (mute), `#5a5550` (faint)
- Persona-aksenter brukes som hairlines (ikke fyll): Buck `#5b8def`, Nelson `#7aa6ff`, Edvin `#c87ad0`, Sigrid `#e07a7a`, Torild `#8acf9a`, Frida `#e8a07a`, Olav `#7acfc0`, Rolf `#d8b86a`, Astrid `#c9c0a0`
- Saffron-gold `#FACC15` er RETIRED — fjernet i mai 2026
- Live-state grønn: `#8acf9a` (samme verdi som Torild)

### 3.2 Slashed B-logoen

Diagonal slash, ikke circle-counters. Hjernen (øvre lobe, r=5) + Kroppen (nedre lobe, r=7, ~40 % høyere) + diagonal polygon-mask. Eksakte SVG-filer i `brand/logo/`:

- `bizzyai-symbol.svg` — ren Slashed B uten tile
- `bizzyai-favicon.svg` — Slashed B på charcoal-tile rx=6
- `bizzyai-primary.svg` — horisontal lockup med "BizzyAI"-wordmark
- `bizzyai-wordmark.svg`, `bizzyai-wordmark-light.svg`
- `bizzyai-avatar.svg` — 512×512 PWA-avatar med gradient + status-pip
- `bizzyai-symbol-mono.svg`, `bizzyai-primary-light.svg`

**ALDRI:** tekst-"B" i en boks, circle-mask counters, brunaktig gold, B-monogram med ramme. Hvis hi-fi-designet trenger en logo-variant som ikke finnes — be om den, ikke lag selv.

### 3.3 Layout-låser

- **Skall-sidenav er ENESTE nav.** Ingen indre tab-rader i en flate. Pane-bytting skjer fra sidenav.
- **Sidenav default låst åpen.** Lock-knapp toggle-er til icons-only-modus.
- **Prosjekt-velger ligger øverst i sidenaven.** Aldri i topnav oppe til høyre.
- **Bottom organism-bar** signaliserer Bizzy lever på alle flater — orb-mini + state + workflow + chips.
- **Glass-stilen** er ekte: `backdrop-filter: blur(14–18px) saturate(140%)`, `rgba(20,20,20,0.8)` substrat.
- **Hairline-borders** (`#232323` til `#2a2a2a`), aldri solid heavy lines.
- **Materialiserte arbeidsvinduer** på B.I.Z.Z.Y-flata (vær, e-post, etc.) — drag-bare, lukkbare, popper opp via voice/chat-kommando.
- **Norsk first.** Engelsk parallelt der det er teknisk standard.

### 3.4 Code-flata speiler BridgeMind-ADE-pattern

- Senter = ren terminal-grid (auto-fit, 4 cols default).
- Hver terminal har modell-mascot (◬ Claude · ◯ Codex · ◇ Gemini · ◆ Cursor) + versjon + directory + tips.
- Høyre rail har 3 tabs: **Browser / Editor / Bizzy**.
- Bizzy-tab inneholder: stor orb med Slashed B + state-label + TASKS-seksjon + TRANSMISSION LOG (chat-feed) + input-felt nederst.
- Orchestrator-kommandoer i Bridge-tab ("Åpne 3 Claude + 2 Codex + 4 Gemini", "Lag plan for X med research-swarm") spawnes terminaler i griden.

### 3.5 Affiliate / marketplace-laget

- Hver av Build / Studio / Operate har en alltid-tilgjengelig "Marketplace" / "Verktøy" / "Tilbud"-pane.
- I tillegg vises kontekstuelle Bizzy-nudges i toppen av relevante paner ("Du har ingen nyhetsbrev-tjeneste — Resend eller ConvertKit?").
- `REF`-badge gjør provisjons-forholdet eksplisitt. Kunden betaler det samme som ellers.

---

## 4. Hva som er ÅPENT for design

Dette er hva vi vil at Claude Design skal forme. Hver bullet er en konkret invitasjon.

### 4.1 Visuell raffinement

- Hi-fi gjennomgang av alle 6 flater — typografi-hierarki, spacing-system (8/12/16/22/32?), tactile-feel, mikrointeraksjoner.
- B.I.Z.Z.Y-organismens visuelle språk — føles den fortsatt "levende" når den ikke gjør noe? Bør den lytte-modus ha sterkere visuell signal?
- Empty-states for alle paner (innboks tom, ingen ordrer, ingen kunder).
- Loading- og skeleton-states (særlig under terminal-spawn i Code).
- Error-states (offline, integrasjon brutt, permission denied).

### 4.2 Mikrointeraksjoner

- Surface-bytte: er fade-translateY-mønstret riktig, eller bør det være mer "kamera-bevegelse"?
- Sidenav expand: stagger-pattern på labels (60–100ms delay nå) — kan det føles bedre?
- Bridge-orb breathing: er 4.5s den rette pulsen, eller bør den synke til operatørens stemme-amplitude?
- Bizzy-nudge entrance — slide ned vs. fade?
- Marketplace-card hover — tilt? glow? subtle scale?

### 4.3 Dark-mode-only eller lys-variant?

I dag er BizzyONE rendyrket dark (true-neutral charcoal). Brand-guiden har lyse varianter (`bizzyai-primary-light.svg`, `bizzyai-wordmark-light.svg`) for paper-substrat (rapporter, fakturaer). Spørsmål: skal hele operatør-flata få en lys-modus, eller forblir lys-substrat eksklusivt for printout/eksport?

### 4.4 Responsiveness

- Mobile-pattern (operatør på telefon, særlig for B.I.Z.Z.Y + Operate Innboks).
- Tablet-pattern (iPad, hjemme).
- Desktop er primær (Marit sitter på Mac).
- Electron-shell må også fungere (`BizzyHQ-Web` er Vite+React med electron-builder).

### 4.5 Persona-tilstedeværelse

I dag er officers usynlige med mindre du klikker dem. Spørsmål: skal navngitte officers (Edvin/Buck/Sigrid/etc.) ha en lett presence i UI-en — for eksempel i Studio (Edvin gir brand-anbefalinger), Operate (Torild flagger finans), Control (Sigrid på audit)? Hvordan blir det uten å bli rotete?

### 4.6 Onboarding + first-run

I dag faller du midt inn i en moden state. Hvordan ser første øyeblikket ut når en operatør melder seg på? Hvilken flate møter dem? Hvilke spørsmål stiller Bizzy?

### 4.7 Voice-modus

Lytt-knappen finnes på B.I.Z.Z.Y-flata. Hvordan ser voice-aktivert tilstand ut på de andre flatene? Skal det være en alltid-tilgjengelig push-to-talk (mellomrom holdt)? Hvordan signaliseres at Bizzy hører deg på Code-flata mens du leser et terminal-log?

### 4.8 Densitet

Code-flata kan vise 4×N terminaler — er det riktig for operatør-bruk eller burde det være 3 max? Operate Innboks viser tre kolonner (list + view + context) — er det for tett på 14"-skjerm?

---

## 5. Deliverables

Vi vil ha tilbake:

1. **En refinet `bizzyone-v5.html`** (eller `v6.html` hvis Claude Design vil ha det) som er i hi-fi-tilstand. Same arkitektur, refinet visuelt.
2. **`DESIGN-NOTES.md`** der Claude Design forklarer:
   - Hvilke valg som ble tatt og hvorfor
   - Hva som ble vurdert og forkastet (med begrunnelse)
   - Hvilke åpne spørsmål som gjenstår
   - Eventuelle anbefalinger for senere iterasjoner
3. **Eventuelt** nye brand-assets (varianter av Slashed B-en, hvis nødvendig — i `brand/logo/` med eksakte filnavn som matcher konvensjonen).
4. **Eventuelt** screenshots av nøkkel-tilstander (B.I.Z.Z.Y idle/listening/working, Code med swarm, Operate inbox åpen, etc.) i `screenshots/`.

Format: **én ZIP** tilbake til Kris med strukturen:

```
bizzyone-v5-hifi/
├── mockup/
│   └── bizzyone-v5.html       (eller v6.html)
├── brand/
│   └── logo/ (kun nye SVG-er hvis relevant)
├── screenshots/ (valgfritt)
└── DESIGN-NOTES.md
```

---

## 6. Acceptance criteria

Vi går videre med leveransen hvis:

1. **Brand-trofi.** Slashed B er korrekt overalt (diagonal polygon-slash, ikke circles), brand-tokens er konsistente, ingen retired-saffron, ingen "B-tekst-i-boks".
2. **Arkitektur-trofi.** Alle 6 flater er der, ingen indre tab-rader, én sidenav, prosjekt-velger i sidenav, organism-bar nederst, materialiserte work-windows på B.I.Z.Z.Y, BridgeMind-style Code-flate.
3. **Forbedring kan begrunnes.** Hver visuelle endring kan forklares i én setning ("Endret X til Y fordi Z"). Ingen endring "fordi det ser bedre ut".
4. **Norsk first.** Tekst i UI er norsk; kode-kommentarer kan være engelsk.
5. **Implementerbar.** En utvikler skal kunne åpne fila og oversette til React-komponenter uten å gjette på intensjon. Selectors, klassenavn, og CSS-strukturen kan fortsatt være mockup-stil, men intensjonen må være tydelig.

---

## 7. Hva Claude Design IKKE skal gjøre

- Ikke endre 6-flate-modellen til 5 eller 7.
- Ikke flytte prosjekt-velger til topnav.
- Ikke gjeninnføre indre tab-rader.
- Ikke bytte ut Slashed B med en annen logo.
- Ikke gjeninnføre saffron-gold.
- Ikke legge til ny scope (CRM-modul, e-handel-builder, etc.) som ikke er i v5.
- Ikke skrive om copy fra norsk til engelsk.
- Ikke fjerne organism-bar.

---

## 8. Filer i denne handoff-pakken

```
HANDOFF.md                  ← dette dokumentet
mockup/bizzyone-v5.html     ← gjeldende mockup (5356 linjer, alt inline)
brand/BRAND.md              ← brand-guiden (v3.0 silver pivot)
brand/logo/*.svg            ← 8 autoritative SVG-er
reference/MEMORY-LOCKS.md   ← oppsummering av alle design-låser fra memory
```

---

## 9. Kontaktpunkt

Spørsmål, presiseringer, eller forslag som krever Kris-decision: legg dem i `DESIGN-NOTES.md` under en seksjon "Pending decisions" og lever pakken — Kris responder asynkront.

For tvil om brand-detaljer: brand-guiden i `brand/BRAND.md` + SVG-filene i `brand/logo/` er ENESTE sannhet. Alt annet er tolkning.
