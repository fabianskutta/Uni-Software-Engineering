# Projektmanagement

## Team und Aufteilung

Aufgeteilt wird **nach Anwendungsfall, nicht nach Diagrammtyp** – so passen Use-Case-, Aktivitäts- und
Sequenzdiagramm jeder Person zusammen (der Prof will den Bezug zwischen den Modellen sehen).

| | Person 1 | Person 2 | Person 3 |
|---|---|---|---|
| Name | _tbd_ | _tbd_ | _tbd_ |
| Anwendungsfall | **D1** Schadenmanagement durchführen | **D2** Schaden reparieren | **D3** Kfz aufbereiten |
| Diagramme | UC-D1, AD-D1, SD-D1 | UC-D2, AD-D2, SD-D2 | UC-D3, AD-D3, SD-D3 |
| Gemeinsame Rolle | **Klassendiagramm (Lead)** | **Glossar / einheitliche Begriffe & Notation** | **Notion-Doku + KI-Log (Lead)** |

- D1 ist am umfangreichsten → wenn es zu viel wird, gibt Person 1 das Klassendiagramm ab.
- Das Klassendiagramm gehört allen: der Lead pflegt es, die anderen melden ihre Klassen/Attribute/Methoden.
- Namen hier eintragen, sobald festgelegt (Team u. a. mit Yannick).

## Modelle (10 Stück)

| ID | Typ | Inhalt | Verantwortlich | Status |
|---|---|---|---|---|
| KD | Klassendiagramm | Gesamtes Fachmodell D | P1 | offen |
| UC-D1 | Use Case | Schadenmanagement durchführen | P1 | offen |
| AD-D1 | Aktivität | Schadenmanagement inkl. Sonderfälle | P1 | offen |
| SD-D1 | Sequenz | z. B. Schaden erfassen und bewerten | P1 | offen |
| UC-D2 | Use Case | Schaden reparieren | P2 | offen |
| AD-D2 | Aktivität | Reparatur inkl. Totalschaden / intern-extern | P2 | offen |
| SD-D2 | Sequenz | z. B. Reparaturauftrag vergeben | P2 | offen |
| UC-D3 | Use Case | Kfz aufbereiten | P3 | offen |
| AD-D3 | Aktivität | Aufbereitung inkl. Schadensfund / Engpass | P3 | offen |
| SD-D3 | Sequenz | z. B. Aufbereitungsplan erstellen | P3 | offen |

Optional (bis 12): Überblicks-Use-Case-Diagramm D1–D3, Zustandsdiagramm für Schaden/Kfz.

## Zeitplan

| Bis | Meilenstein | Inhalt |
|---|---|---|
| 04.12.2026 | **Kickoff** | Themenbereich D, Aufteilung, Tool, Notion-Board angelegt, erster Entwurf KD + Überblick-UC |
| 18.12.2026 | **M1 Verstehen** | Jeder kennt seinen Anwendungsfall (Recherche Sixt/Europcar), UC-Diagramme fertig, KD v1, Glossar v1 |
| _Weihnachtspause_ | | Puffer / Recherche |
| 17.01.2027 | **M2 Abläufe** | Aktivitätsdiagramme (mit Sonderfällen), danach Sequenzdiagramme (brauchen die Klassen), KD v2 |
| 31.01.2027 | **M3 Konsistenz** | Gemeinsamer Review: Begriffe, Klassen ↔ Sequenzen, Syntax-Check; Doku vollständig; Reflexion |
| 05.02.2027 | **M4 Präsentation** | Folien fertig, Probedurchlauf |
| **06.02.2027** | **Abgabe + Präsentation** | |

## Arbeitsweise

- **Tool**: PlantUML (Text → versionierbar im Git-Repo, KI kann es direkt erzeugen); Export als PNG/SVG für Notion.
  Alternativ draw.io. Entscheidung im Tagebuch festhalten.
- **Ablage**: Diagramm-Quellen im Repo (z. B. `diagramme/`), Bilder + Erläuterung in Notion.
- **Benennung**: Diagramm-IDs siehe Tabelle oben, Versionen `v1`, `v2`, … (alte Versionen behalten!).
- **Review**: Jedes Diagramm wird von einer zweiten Person gegengelesen, bevor es „Fertig“ ist
  (Kanban: To do → In Arbeit → Review → Fertig).
- **KI**: Jede Nutzung kurz in [ki-log.md](ki-log.md) bzw. Notion eintragen.
- **Begriffe**: Nur Begriffe aus dem Glossar ([modellierungsregeln.md](modellierungsregeln.md)) verwenden; neue Begriffe dort zuerst eintragen.
- **Regelmäßig**: kurzer Abgleich pro Woche/Termin → Eintrag in [tagebuch.md](tagebuch.md).

## Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| Begriffe uneinheitlich zwischen D1–D3 | Glossar-Owner (P2), Review M3 |
| Sequenzdiagramm passt nicht zum Klassendiagramm | SD erst nach KD v1; Methodennamen im KD abgleichen |
| KI erzeugt falsche UML-Syntax | Immer selbst prüfen, Fehler im KI-Log dokumentieren |
| Zeitdruck vor Abgabe | Puffer zwischen M3 und Abgabe, Präsentation früh beginnen |
