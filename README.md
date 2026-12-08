# App-Store-Bewertungen

Kleine statische Website, um Bewertungen aus dem Apple App Store abzurufen, zu filtern und als CSV oder JSON zu exportieren.

## Nutzung
1. `index.html` im Browser öffnen (lokal per Doppelklick oder über GitHub Pages).
2. App-ID oder App-Store-Link eingeben (z. B. `https://apps.apple.com/de/app/…/id284882215`), Länder wählen, **Abrufen**.
3. Nach Sternen, Zeitraum, Version, Land oder Stichwort filtern.
4. **CSV exportieren** (Trennzeichen `;` passt zu deutschem Excel) oder **JSON exportieren**.

## Grenzen der Datenquelle
- Quelle ist Apples öffentlicher Feed `itunes.apple.com/{land}/rss/customerreviews/…/json`.
- Pro Land gibt Apple nur die **neuesten 500 Bewertungen mit Text** heraus. Reine Sterne-Bewertungen fehlen.
- Für ein lückenloses Archiv regelmäßig abrufen, den letzten JSON-Export über „JSON-Export laden“ wieder einlesen und neu exportieren. Doppelte Einträge werden erkannt.

## Datenschutz
Alles läuft im Browser. Gespeicherte Apps, Länder und Bewertungen liegen nur im lokalen Speicher des jeweiligen Browsers.
