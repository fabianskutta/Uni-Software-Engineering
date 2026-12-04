# Notion-Struktur (Projektdoku = 15 % der Note)

Lastenheft fordert: Modellannahmen · zusätzliches Domänenwissen · KI zur Erläuterung der Fachlichkeit ·
Design-Entscheidungen · Nachvollziehbarkeit · Reflexion · Erläuterungstext je Modell · Bezug zwischen Modellen.

## Seitenbaum

**SE-Projekt Autovermietung – Themenbereich D** (Startseite)

1. **Projektübersicht** – Team & Rollen, Kurzbeschreibung D, Meilensteine bis 06.02., Links zu allen Seiten
2. **Aufgaben-Board** – Datenbank als Kanban: To do · In Arbeit · Review · Fertig
   Eigenschaften: Verantwortlich, Anwendungsfall (D1/D2/D3/übergreifend), Fällig am
3. **Domänenwissen & Glossar** – Recherche (Sixt/Europcar, Quick-Damage-Check, Gutachten, Totalschaden) mit Quellen; Glossar aus [modellierungsregeln.md](modellierungsregeln.md)
4. **Modelle** – Datenbank, eine Seite pro Diagramm
   Eigenschaften: Typ, Anwendungsfall, Verantwortlich, Status, Version
   Jede Seite: Bild · Erläuterungstext · Annahmen · abgebildete Sonderfälle · Bezug zu anderen Modellen · Änderungshistorie
5. **Annahmen & Design-Entscheidungen** – Tabelle: Datum · Entscheidung · verworfene Alternativen · Begründung
6. **KI-Log** – Datenbank: Datum · Wer · Wofür · Prompt (kurz) · Übernommen · Geändert & warum
7. **Projekttagebuch** – ein Eintrag pro Woche/Termin: gemacht · Probleme · nächste Schritte · Prof-Feedback
8. **Reflexion** – zum Schluss: was lief gut, wo war Modellieren schwer, was gelernt, wie hilfreich war KI wirklich

## Zuordnungstabelle (auf Startseite)

| Anwendungsfall | Use Case | Aktivität | Sequenz | Wichtigste Klassen |
|---|---|---|---|---|
| D1 Schadenmanagement | UC-D1 | AD-D1 | SD-D1 | Schaden, Schadensliste, Schadensregulierung, Rücknahmeprotokoll |
| D2 Schaden reparieren | UC-D2 | AD-D2 | SD-D2 | Gutachten, Reparaturauftrag, Werkstatt |
| D3 Kfz aufbereiten | UC-D3 | AD-D3 | SD-D3 | Aufbereitungsplan, Aufbereitungscheckliste, Aufbereitungsprotokoll |

## Tipps
- Alte Diagrammversionen behalten + Grund der Änderung → Nachvollziehbarkeit.
- Im KI-Log auch Fehler der KI notieren (falsche Syntax, falsche Multiplizitäten) und wie korrigiert.
- Kurz halten: Stichpunkte und Tabellen statt Fließtext.
