<p align="center">
  <img src="assets/banner.png" alt="Advent Cheering: 18 Tage Aufmunterung, 6 handgebaute Mini-Erlebnisse" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-vanilla-ff2e88?style=flat-square" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-handgeschrieben-ff7a45?style=flat-square" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-ohne%20Framework-3fb6a8?style=flat-square" alt="JavaScript">
  <img src="https://img.shields.io/badge/Abh%C3%A4ngigkeiten-0-d4ec3a?style=flat-square" alt="0 Abhängigkeiten">
  <img src="https://img.shields.io/badge/Tracking-keins-2b2233?style=flat-square" alt="Kein Tracking">
</p>

# Advent Cheering

Ein digitaler Adventskalender mit Mini-Erlebnissen, gebaut für einen Moment am Handy und nicht für die Ewigkeit.

## Prinzipien

| | |
| --- | --- |
| **Eine Datei pro Türchen** | Jede Seite ist eine einzelne `index.html` mit eigenem CSS und JavaScript. Kein Build, kein Bundler, kein Framework. |
| **Mobile first** | Gedacht für einen Handybildschirm, inklusive Touch-Gesten und Bewegungssensor. |
| **Barrierearm** | `prefers-reduced-motion` schaltet Animationen ab, alle Bedienelemente sind per Tastatur erreichbar und haben sichtbare Fokuszustände, Statusmeldungen laufen über `aria-live`. |
| **Privat** | Kein Tracking, keine Cookies, keine externen Requests außer Google Fonts. `noindex` und `robots.txt` halten Suchmaschinen draußen. |
| **Ein Guss** | Alle Seiten teilen denselben Basis-Block an Design-Tokens. |

## Technik

- **SVG-Illustrationen**, komplett von Hand gezeichnet und per JavaScript animiert
- **Canvas** für Partikel und freirubbelbare Flächen (`globalCompositeOperation: destination-out`)
- **DeviceMotion API** mit iOS-Permission-Flow, damit die Seite auf echtes Schütteln reagiert
- **Zeitgesteuerte CSS-Transitions** für eine geführte Atemübung
- **Open Graph** mit eigenen Vorschaubildern (1200 × 630), damit jedes Türchen schon im Chat wie ein kleines Geschenk aussieht
- **`localStorage`** merkt sich Auswahlen, sauber in `try/catch` gekapselt

## Designsystem

| Token | Wert | Einsatz |
| --- | --- | --- |
| `--pink` | `#ff2e88` | Akzent, Hervorhebung, Buttons |
| `--orange` | `#ff7a45` | Verläufe, Kicker |
| `--mint` | `#3fb6a8` | Linien, Zähler, Fokus |
| `--lime` | `#d4ec3a` | kleine Lichtpunkte |
| `--rose` | `#f6a6b5` | Flächen, Rahmen |
| `--lilac` | `#ddd6e6` | ruhige Flächen |
| `--ink` | `#2b2233` | Schrift |

**Typografie:** [Unbounded](https://fonts.google.com/specimen/Unbounded) für Überschriften, [Inter](https://fonts.google.com/specimen/Inter) für Text.
**Hintergrund:** weiche, überlagerte Radialverläufe in Rosa, Mint und Neon.

## Aufbau

```
.
├── index.html          # neutrale Startseite
├── robots.txt          # Suchmaschinen aussperren
├── .nojekyll           # Dateien unverändert ausliefern
├── assets/
│   └── banner.png
└── <türchen-ordner>/
    └── 01 … 18/
        ├── index.html  # das Türchen
        └── vorschau.png
```

## Lokal ansehen

```bash
python3 -m http.server 8000
# dann http://localhost:8000/<türchen-ordner>/01/ öffnen
```

Für den Bewegungssensor auf dem Handy braucht es HTTPS, also die Seite über GitHub Pages öffnen.

## Hosting

GitHub Pages, Branch `main`, Ordner `/ (root)`.
