# immonora Beta Landing — CLAUDE.md

## Überblick

Statische GitHub-Pages-Website: **Beta Login Page** für immonora.

- **Live-URL:** https://beta.immonora.com (nach DNS-Konfiguration)
- **GitHub-Pages-URL:** https://immonora.github.io/immonora-beta-landing
- **Repository:** https://github.com/immonora/immonora-beta-landing
- **Deployment:** GitHub Pages (Branch `main`, Root `/`)

Zweck: Zeigt Nutzern, dass der Beta-Login noch nicht verfügbar ist, und sammelt Wartelisten-Einträge.

---

## Dateistruktur

```
immonora-beta-landing/
├── index.html   ← Gesamte Seite (HTML + CSS + JS in einer Datei)
├── CNAME        ← Custom Domain: beta.immonora.com
└── CLAUDE.md    ← Diese Datei
```

Kein Build-Prozess, kein Framework, kein npm. Direkt über GitHub Pages ausgeliefert.

---

## Design-System

Identisch mit der Haupt-Landing-Page (`immonora/immonora.github.io`).

| Variable | Wert |
|---|---|
| Font | Geist (Google Fonts) |
| Accent | `oklch(0.50 0.22 248)` — Indigo/Blau |
| Hintergrund | `#f6f6fb` |
| Surface | `#ffffff` |
| Surface-2 | `#eeeef5` |
| Border | `rgba(10,10,40,0.08)` |
| Text | `#09090f` |
| Text-2 | `#48486a` |
| Text-3 | `#9090aa` |
| Radius | 12px / 20px (lg) |

**Kein Tailwind, keine externen CSS-Frameworks.** Alle Styles inline im `<style>`-Block.

---

## Seitenstruktur

1. **Nav** — Logo, "Beta deaktiviert"-Status-Badge, "Zurück"-Link
2. **Eyebrow** — "Geschlossene Beta"-Pill (animiert)
3. **Login-Card** (zentriert, floating animiert) — enthält:
   - Logo + Markenname
   - Schloss-Icon mit Wobble-Animation
   - Heading + Subtext
   - **Status-Banner** (orange): "Beta-Zugriff ist aktuell deaktiviert"
   - **Deaktiviertes Login-Formular** (ausgegraut, pointer-events: none)
   - Divider: "Frühzeitig Zugang sichern"
   - **Wartelisten-Formular** (aktiv, E-Mail)
4. **Footer** — Links zu immonora.com, Datenschutz, Impressum

---

## Animationen & Effekte

| Effekt | Beschreibung |
|---|---|
| Partikel-Canvas | 55 schwebende Partikel mit Verbindungslinien (requestAnimationFrame) |
| Cursor Glow | Folgt der Maus mit sanftem Lag (radial gradient) |
| Card Float | login-card schwebt sanft auf/ab (8s-Loop) |
| Card Tilt | 3D-Perspektive-Neigung beim Drüberfahren mit der Maus |
| Lock Wobble | Schloss-Icon wackelt periodisch |
| Lock Glow | Pulsierender Glüh-Effekt um das Schloss |
| Border Shimmer | Animierter Gradient-Rahmen auf der Card |
| Orbs | 3 große, unscharfe Farbblobs im Hintergrund (drift-Animationen) |
| BG Grid | Dezentes Raster wie auf der Haupt-Landing-Page |
| BG Glow | Pulsierendes Hintergrund-Radial-Gradient |
| Scroll-In | card-in, eyebrow-in, banner-in, waitlist-in, below-in via CSS-Animationen |

---

## Warteliste / Signup

**Aktuell: E-Mails werden nicht gespeichert.** Das Formular zeigt nur eine lokale Bestätigung.

Integrationspunkt: Funktion `handleWaitlist(event)` in `index.html` (ca. Zeile 390).
Den Kommentarbereich `// TODO: Integrate with email service` durch einen `fetch()`-Aufruf ersetzen.

**Empfohlene Optionen:**
- **Mailchimp** — fetch an Mailchimp Subscribe API
- **ConvertKit** — Embedded Form oder API
- **Resend + eigene API** — wenn ein Backend entsteht

---

## GitHub Pages aktivieren

1. Repo-Settings → Pages → Source: `main` / `/ (root)`
2. CNAME-Datei im Root ist bereits vorhanden (`beta.immonora.com`)
3. Im DNS: CNAME-Eintrag `beta` → `immonora.github.io` setzen
4. GitHub Pages aktiviert HTTPS automatisch (Let's Encrypt)

---

## Beta-Zugang aktivieren (später)

Wenn die Beta startet:

1. Status-Banner in `index.html` entfernen oder auf "aktiv" umstellen
2. Login-Formular `aria-disabled` + `pointer-events: none` entfernen
3. Button auf echten Auth-Endpoint zeigen lassen (z.B. Keycloak auf `app.immonora.com`)
4. Eyebrow-Text von "Geschlossene Beta" auf "Beta — aktiv" ändern
5. `nav-status`-Badge grün färben

---

## Häufige Änderungen

### Status-Text ändern
Im `status-banner`-Div `banner-title` und `banner-desc` anpassen.

### Farben ändern
`:root`-Variablen im `<style>`-Block oben bearbeiten.

### Eigenen Auth-Endpoint anschließen
Wenn Login aktiviert wird: `btn-login` auf `<form action="...">` umstellen oder per JS `fetch()` gegen Keycloak/eigenen Auth-Server.

### Impressum / Datenschutz
Footer-Links zeigen auf `immonora.com/datenschutz` und `immonora.com/impressum`. Wenn eigene Seiten gewünscht: `datenschutz.html` und `impressum.html` im Root anlegen.
