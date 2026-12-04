# Annahmen & Design-Entscheidungen

Gehört zur Projektdoku (Lastenheft: Modellannahmen, Design-Entscheidungen). Jede Entscheidung kurz begründen
und die verworfene Alternative nennen – das macht das Vorgehen nachvollziehbar.

## Entscheidungen

| # | Datum | Entscheidung | Verworfene Alternativen | Begründung | Wer |
|---|---|---|---|---|---|
| E01 | 04.12.2026 | Projektdoku im Git-Repo (Markdown) statt Notion | Notion-Board | alles an einem Ort, versioniert, KI kann direkt mitarbeiten | alle |
| E02 | 04.12.2026 | Aufteilung nach Anwendungsfall (D1/D2/D3), nicht nach Diagrammtyp | je Person ein Diagrammtyp | UC-, Aktivitäts- und Sequenzdiagramm einer Person passen inhaltlich zusammen | alle |
| E03 | 04.12.2026 | Diagramme mit draw.io, gespeichert als `.drawio.svg` in `diagramme/` | PlantUML; draw.io-XML + separat exportierte PNGs | eine Datei ist Bild und Quelle zugleich, direkt in Markdown/GitHub sichtbar, kein Auseinanderlaufen von Quelle und Bild; grafisch frei bearbeitbar | alle |

## Modellannahmen

| # | Annahme | Betrifft |
|---|---|---|
| A01 | _z. B. „Signifikanz eines Schadens ergibt sich ausschließlich aus der Schadensliste“_ | D1, KD |

## Offene Design-Fragen

- Werkstatt als eine Klasse mit Attribut `art {intern, extern}` oder Vererbung?
- Mitarbeiter mit Rollen-Attribut oder Unterklassen (Gutachter, Fahrzeugaufbereiter …)?
- Checkliste als abstrakte Oberklasse von Aufbereitungscheckliste und Quick-Damage-Check-Karte?
