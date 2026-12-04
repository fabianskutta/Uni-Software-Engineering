# Projektmanagement

## Team und Aufteilung

Aufgeteilt wird **nach Anwendungsfall, nicht nach Diagrammtyp** – so passen Use-Case-, Aktivitäts- und
Sequenzdiagramm jeder Person zusammen (der Prof will den Bezug zwischen den Modellen sehen).

| | Jan | Fabian | Yannick |
|---|---|---|---|
| Anwendungsfall | **D1** Schadenmanagement durchführen | **D2** Schaden reparieren | **D3** Kfz aufbereiten |
| Diagramme | UC-D1, AD-D1, SD-D1 | UC-D2, AD-D2, SD-D2 | UC-D3, AD-D3, SD-D3 |
| Gemeinsame Rolle | **Klassendiagramm (Lead)** | **Glossar / einheitliche Begriffe & Notation** | **Projektdoku: KI-Log, Tagebuch, Entscheidungen (Lead)** |

- D1 ist am umfangreichsten → wenn es zu viel wird, gibt Jan das Klassendiagramm ab.
- Das Klassendiagramm gehört allen: der Lead pflegt es, die anderen melden ihre Klassen/Attribute/Methoden.
- Konkrete To-dos pro Person: [aufgaben.md](aufgaben.md).

## Modelle (10 Stück)

| ID | Typ | Inhalt | Verantwortlich | Status |
|---|---|---|---|---|
| KD | Klassendiagramm | Gesamtes Fachmodell D | Jan | offen |
| UC-D1 | Use Case | Schadenmanagement durchführen | Jan | offen |
| AD-D1 | Aktivität | Schadenmanagement inkl. Sonderfälle | Jan | offen |
| SD-D1 | Sequenz | z. B. Schaden erfassen und bewerten | Jan | offen |
| UC-D2 | Use Case | Schaden reparieren | Fabian | offen |
| AD-D2 | Aktivität | Reparatur inkl. Totalschaden / intern-extern | Fabian | offen |
| SD-D2 | Sequenz | z. B. Reparaturauftrag vergeben | Fabian | offen |
| UC-D3 | Use Case | Kfz aufbereiten | Yannick | offen |
| AD-D3 | Aktivität | Aufbereitung inkl. Schadensfund / Engpass | Yannick | offen |
| SD-D3 | Sequenz | z. B. Aufbereitungsplan erstellen | Yannick | offen |

Optional (bis 12): Überblicks-Use-Case-Diagramm D1–D3, Zustandsdiagramm für Schaden/Kfz.

## Zeitplan

| Bis | Meilenstein | Inhalt |
|---|---|---|
| 04.12.2026 | **Kickoff** | Themenbereich D, Aufteilung, Tool, Repo-Struktur angelegt, erster Entwurf KD + Überblick-UC |
| 18.12.2026 | **M1 Verstehen** | Jeder kennt seinen Anwendungsfall (Recherche Sixt/Europcar), UC-Diagramme fertig, KD v1, Glossar v1 |
| _Weihnachtspause_ | | Puffer / Recherche |
| 17.01.2027 | **M2 Abläufe** | Aktivitätsdiagramme (mit Sonderfällen), danach Sequenzdiagramme (brauchen die Klassen), KD v2 |
| 31.01.2027 | **M3 Konsistenz** | Gemeinsamer Abgleich: Begriffe, Klassen ↔ Sequenzen, Syntax-Check; Doku vollständig; Reflexion |
| 05.02.2027 | **M4 Präsentation** | Folien fertig, Probedurchlauf |
| **06.02.2027** | **Abgabe + Präsentation** | |

## Arbeitsweise

- **Tool**: draw.io, gespeichert als `.drawio.svg` (Bild + bearbeitbare Quelle in einer Datei), siehe [diagramme/README.md](../diagramme/README.md) und E03.
- **Ablage**: `diagramme/<Anwendungsfall>/<ID>.drawio.svg`, daneben je Diagramm eine `.md` mit Bild, Erläuterungstext, Annahmen, Sonderfällen, Bezug zu anderen Modellen und Änderungshistorie.
- **Benennung**: Diagramm-IDs siehe Tabelle oben, keine `_v2`-Kopien – alte Stände liegen in der Git-Historie, Änderungen in der Änderungshistorie der `.md` begründen.
- **Aufgaben**: To-do-Liste pro Person in [aufgaben.md](aufgaben.md), erledigt = abhaken.
- **KI**: Jede Nutzung kurz in [ki-log.md](ki-log.md) eintragen.
- **Begriffe**: Nur Begriffe aus dem Glossar ([modellierungsregeln.md](modellierungsregeln.md)) verwenden; neue Begriffe dort zuerst eintragen.
- **Regelmäßig**: kurzer Abgleich pro Woche/Termin → Eintrag in [tagebuch.md](tagebuch.md).

## Zuordnung der Modelle (Bezug zwischen den Modellen)

| Anwendungsfall | Use Case | Aktivität | Sequenz | Wichtigste Klassen |
|---|---|---|---|---|
| D1 Schadenmanagement | UC-D1 | AD-D1 | SD-D1 | Schaden, Schadensliste, Schadensregulierung, Rücknahmeprotokoll |
| D2 Schaden reparieren | UC-D2 | AD-D2 | SD-D2 | Gutachten, Reparaturauftrag, Werkstatt |
| D3 Kfz aufbereiten | UC-D3 | AD-D3 | SD-D3 | Aufbereitungsplan, Aufbereitungscheckliste, Aufbereitungsprotokoll |

## Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| Begriffe uneinheitlich zwischen D1–D3 | Glossar-Owner (Fabian), gemeinsamer Abgleich M3 |
| Sequenzdiagramm passt nicht zum Klassendiagramm | SD erst nach KD v1; Methodennamen im KD abgleichen |
| KI erzeugt falsche UML-Syntax | Immer selbst prüfen, Fehler im KI-Log dokumentieren |
| Zeitdruck vor Abgabe | Puffer zwischen M3 und Abgabe, Präsentation früh beginnen |
