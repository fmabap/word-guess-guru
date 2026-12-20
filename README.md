# Word Guess Guru

Partyspiel für Handys: Ein Spieler hält sich das Handy an die Stirn, die anderen erklären den angezeigten Begriff. Richtig oder Weiter per Button – oder durch Kippen des Handys.

## Features

- **20 Kategorien mit je 250 deutschen Begriffen – insgesamt 5000 eindeutige Begriffe**
- Kategorien einzeln, mehrfach oder alle auswählbar
- Spielzeit 1–5 Minuten, Einstellungen werden in einem Cookie gespeichert
- 5-Sekunden-Countdown mit Ton, danach Begriffe in großer zentrierter Schrift
- Grüner „Richtig“- und roter „Weiter“-Button, alternativ Kippen nach vorn/hinten
- Töne für Richtig, Weiter, Countdown und Spielende (Web Audio API, keine Audiodateien)
- Ergebnisanzeige mit Trefferquote, „Erneut spielen“ und „Zurück zum Menü“
- Highscore-Liste (Top 10) im `localStorage` – bleibt über Neustarts erhalten, bis die Browserdaten gelöscht werden
- PWA mit Manifest, Icons und Service Worker; das App-Bundle wird in eine einzelne `index.html` gebaut
- Design: Nachtblau / Neon-Spielshow (dunkles Blau, Violett-Cyan-Akzente)

## Spielablauf

1. Im Menü Kategorien und Spielzeit wählen und auf „Spiel starten“ tippen.
2. Nach dem 5-Sekunden-Countdown den ersten Begriff erklären lassen.
3. Der Spieler mit dem Handy an der Stirn tippt auf „Richtig“ (grün) oder „Weiter“ (rot) – oder kippt das Handy nach vorn bzw. hinten.
4. In den letzten 10 Sekunden tickt ein Countdown, danach ertönt der Ende-Ton und die Auswertung erscheint.
5. Die Runde landet automatisch in der Highscore-Liste (Top 10).

## Entwicklung

```bash
npm install
npm run dev      # Dev-Server
npm run test     # Vitest
npm run build    # Typprüfung + Produktions-Build nach dist/
npm run preview  # Build lokal ansehen
npm run icons    # PWA-Icons neu erzeugen
```

## Aufbau

| Pfad | Inhalt |
| --- | --- |
| `src/game/` | Spiellogik: `engine.ts` (Zustandsautomat), `timer.ts`, `wordPool.ts` |
| `src/lib/` | `cookies.ts`, `highscores.ts`, `audio.ts`, `tilt.ts`, `random.ts` |
| `src/data/` | Kategorien und Wortlisten (20 × 250 Begriffe) |
| `src/ui/` | Screens (Menü, Countdown, Spiel, Ergebnis, Highscores) und DOM-Helfer |
| `tests/` | Vitest-Tests für Logik, Daten und UI-Ablauf |

## Hinweise

- Der Service Worker (`dist/sw.js`) kann nicht in die HTML-Datei eingebettet werden und wird beim Start registriert; für die Installation als PWA muss `dist/` als Ganzes ausgeliefert werden.
- Die Kippsteuerung nutzt `DeviceOrientationEvent` und fragt auf iOS beim Spielstart die Berechtigung ab.

