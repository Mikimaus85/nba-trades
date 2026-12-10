# NBA Trade-Simulator

Trades mit 2 bis 5 NBA-Teams bauen, mit dem Trade-Finder passende Partner finden, nach CBA-Regeln prüfen, durchführen, speichern und per Siege-Prognose bewerten. Aktualisiert sich beim Öffnen automatisch live (Bilanzen, Kader, Statistiken, Verletzungen) und per Knopf „↻ Aktualisieren“.

## Hochladen vom iPhone

1. Auf github.com ein neues Repository anlegen, z. B. `nba-trade-simulator`.
2. **Add file → Upload files** und diese 7 Dateien auswählen (alle liegen direkt im Hauptordner, keine Unterordner):
   `index.html`, `data.json`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
3. **Commit changes** tippen.
4. **Settings → Pages → Branch: main, Ordner: / (root) → Save.**
5. Nach 1–2 Minuten: `https://DEIN-NAME.github.io/nba-trade-simulator/` in Safari öffnen → Teilen → **Zum Home-Bildschirm**.

## Später aktualisieren

Nur die geänderte Datei erneut über **Add file → Upload files** hochladen – gleiche Namen überschreiben die alten.
Die Liga-Daten holt die App selbst; `data.json` ist nur der Startstand.

Quellen: ESPN (live), Basketball-Reference, RealGM, NBA.com. Alle Angaben ohne Gewähr.
