# Roman Denysov – CV-Website

Einseitige Lebenslauf-Website im nextnetz-Stil, gehostet mit **GitHub Pages**:
**https://rdxi-eng.github.io**

## Dateien
| Datei | Inhalt |
|---|---|
| `index.html` | Die ganze Seite (Texte DE/EN stehen in `data-de` / `data-en`) |
| `nextnetz.css`, `nextnetz.js`, `fonts/` | nextnetz Design Kit (nicht ändern) |
| `globe.js` | Interaktiver Globus von nextnetz.com + Karriere-Route (Stationen stehen in `index.html` unter `#route`) |
| `portrait.jpg` | Foto (600 × 800 px, 3:4) |
| `Lebenslauf_Roman_Denysov_web.pdf` | PDF für „PDF herunterladen“ (ohne Adresse/Geburtsdatum) |

## Änderungen machen
**Variante A – mit Claude (am einfachsten):** im Projekt „Diploma“ schreiben, was geändert werden soll,
z. B. „Füge neue Station hinzu …“. Claude ändert `index.html` und pusht hierher.

**Variante B – im Browser:** auf github.com die Datei öffnen → Stift-Symbol → ändern → *Commit changes*.
Text immer in **beiden** Attributen ändern (`data-de` und `data-en`) und im sichtbaren Text dazwischen.

**Foto oder PDF tauschen:** *Add file → Upload files*, gleicher Dateiname, *Commit changes*.

Nach jedem Commit ist die Seite in 1–2 Minuten online aktualisiert.
