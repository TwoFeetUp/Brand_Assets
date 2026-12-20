# Changelog

Noemenswaardige wijzigingen aan deze repo, met impact op consumers (huisstijl-skill,
prototype-pitch footers, Stella, en alles wat `manifest.json` of directe CDN-URLs gebruikt).
Nieuwste bovenaan.

## 2026-12-20 — Stella Story-merkkit toegevoegd (Factory #1046)

**Wat**
- Nieuw: `stellastory/` met het Stella Story-logo (diskette-spookje) uit de bindende kit van ticket #1036:
  master-SVG's (mark, wordmark, lockups, licht/donker/eenkleurig, pixel-hinted 16/32 px),
  transparante PNG's, favicons, app-iconen, OG-images, avatars, LinkedIn-banner,
  e-mailhandtekening, fonts (DM Sans, Fraunces, Baloo 2, OFL), tokens, `design.md`
  (merkregels) en de volledige kit als zip. Eigen `stellastory/manifest.json`.
- Root-manifest: `products.stellastory`.

**Consumer-impact**
Niets verwijderd of hernoemd. `images/digital employees/AI agent Stella Story.png` houdt
pad, naam, formaat en afmeting (2000x2000 PNG), maar toont nu het Stella Story-beeldmerk als ronde
avatar in plaats van de oude illustratie. Alle consumers (prototype-pitch-footers, View-pagina's,
hotlinks) tonen daardoor vanzelf het nieuwe beeld. Na de merge kan de GitHub Pages-cache
de oude versie nog even serveren.

## 2026-07-17 — Avatar-consistentie + archivering (PR #8)

**Wat**
- `images/employees/Wilfred.png` rechtgetrokken naar de canonieke stijl (vrijgesteld
  onderwerp op transparant, oranje TwoFeetUp-ring). Was een massief wit RGB-vierkant.
- Vertrokken/gast-medewerkers verplaatst naar `images/employees/_archive/`:
  **Fahim**, **Jay** (voormalig stagiair), **Eva** (VR Nederland-gast, geen TFU-medewerker).
- Zeven generieke AI-avatars verplaatst naar `images/digital employees/_archive/`:
  **AI colleague Alex / Charlie / Max / Sam / Jordan / Robin / Extra custom**. Uitgefaseerd.
  De vier named agents (Stella Story, Duco Declaratie, Pieter Post, Brandon Branding)
  blijven actief en op hun plek.
- Manifest: bovenstaande entries op `status: "archived"` met `_archive/`-pad; nieuwe
  `archived`-statuswaarde gedocumenteerd in `CLAUDE.md`.
- Nieuw: `scripts/process_avatar.py` + `docs/avatar-processing.md` (reproduceerbare
  on/offboarding van avatars).

**Waarom deze noot bestaat (consumer-impact)**
Bestanden die naar `_archive/` zijn verplaatst, geven op hun **oude** CDN-pad nu een 404.
Zie je een gebroken avatar-afbeelding, bijvoorbeeld
`.../images/digital employees/AI colleague Alex.png` of een oude employee-foto: dat komt
door deze verplaatsing. Dit raakt vooral **al eerder gegenereerde/verstuurde
prototype-pitch HTML** die die paden hardcodet. Nieuwe output volgt de bijgewerkte
footer-template (claudecode-plugins, `pitch` plugin) en `manifest.json` (`status: "active"`).

Fix voor een gebroken referentie: gebruik een actieve avatar uit `manifest.json`, of het
verplaatste bestand op zijn nieuwe `_archive/`-pad.
