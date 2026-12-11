# Wintersportakademie 🏔️

Eine augenzwinkernde Spaß-Seite: „Elite-Performance im alpinen Raum" für
pensionierte Business-Hardcore-Bluthunde. Ü60, Underdog-DNA, Après-Ski-Excellence.

**Hinweis:** Reine Parodie. Sämtliche Kennzahlen, Zitate, Zertifizierungen und
Methodiken sind frei erfunden.

## Inhalt
- `index.html` — die komplette Single-Page-Seite (CSS + JS inline, keine externen Abhängigkeiten)
- `robots.txt` — hält die Seite bewusst aus Suchmaschinen raus (`Disallow: /`)

## Lokal ansehen
`index.html` einfach im Browser öffnen (Doppelklick) — alle Animationen
(Schneefall, hochzählende Kennzahlen, Testimonial-Laufband) laufen clientseitig.

## Technik
- Kein Framework, keine Library — reines HTML/CSS/JS
- Schneefall über `<canvas>` + `requestAnimationFrame`
- Scroll-Reveals und Zähler über `IntersectionObserver`
- `<meta name="robots" content="noindex,nofollow">` + `robots.txt` für die Google-Enthaltung
