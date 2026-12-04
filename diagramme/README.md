# Diagramme

Ein Ordner pro Anwendungsfall, je Diagramm zwei Dateien:

- `<ID>.drawio.svg` – das Diagramm. **Bild und bearbeitbare draw.io-Quelle in einer Datei.**
- `<ID>.md` – Erläuterung, Annahmen, Sonderfälle, Bezug zu anderen Modellen, Änderungshistorie (= Projektdoku je Modell)

| Ordner | Inhalt | Wer |
|---|---|---|
| [UC-Uebersicht/](UC-Uebersicht/UC-Uebersicht.md) | Überblick D1–D3 | Fabian |
| [KD/](KD/KD.md) | Klassendiagramm | Jan |
| [D1/](D1/) | UC-D1, AD-D1, SD-D1 | Jan |
| [D2/](D2/) | UC-D2, AD-D2, SD-D2 | Fabian |
| [D3/](D3/) | UC-D3, AD-D3, SD-D3 | Yannick |

## Neues Diagramm anlegen

**VS Code (empfohlen):** Extension *Draw.io Integration* (`hediet.vscode-drawio`) installieren, leere Datei
`UC-D1.drawio.svg` anlegen, öffnen – der draw.io-Editor startet direkt im Repo.

**draw.io Desktop / app.diagrams.net:** Diagramm zeichnen → *Datei → Speichern unter* → Format **SVG (.drawio.svg)**
bzw. *Exportieren als → SVG* mit Häkchen bei **„Kopie meines Diagramms einbeziehen“** → in den passenden Ordner legen.

Danach in der `.md` die Bildzeile einkommentieren.

## Regeln

- Nur die eigenen Diagramme bearbeiten. draw.io-Dateien lassen sich bei Git-Konflikten praktisch nicht zusammenführen.
  Das Klassendiagramm ändert nur Jan, die anderen schicken ihm ihre Klassen.
- Vor dem Arbeiten `git pull`, danach direkt committen.
- Keine `_v1`/`_v2`-Kopien: alte Stände liegen in der Git-Historie, Änderungen kurz in der Änderungshistorie der `.md` begründen.
- UML-Syntax selbst prüfen (draw.io erzwingt nichts): Checkliste in [modellierungsregeln.md](../.ai/modellierungsregeln.md).
- KI-Entwürfe ins [KI-Log](../.ai/ki-log.md) eintragen.
