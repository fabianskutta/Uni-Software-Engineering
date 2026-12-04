# UC-Übersicht – Use-Case-Diagramm: Themenbereich D

| Typ | Anwendungsfall | Verantwortlich | Status |
|---|---|---|---|
| Use-Case-Diagramm | D1–D3 übergreifend | Fabian | Entwurf v0 (KI-generiert, ungeprüft) |

![UC-Übersicht](UC-Uebersicht.drawio.svg)

## Erläuterung

Das Diagramm zeigt die drei Anwendungsfälle des Themenbereichs D und ihre Akteure. Jedes zurückgegebene Kfz
wird aufbereitet (D3). Wird dabei ein Schaden festgestellt, erweitert das Schadenmanagement (D1) die Aufbereitung.
Ist der Schaden signifikant, folgt die Reparatur (D2).

## Annahmen

- D1 erweitert D3 (`«extend»`), weil nicht jedes Kfz einen Schaden hat.
- D2 erweitert D1, weil nur signifikante Schäden repariert werden.
- Die Buchhaltung ist Akteur in D1 (Schaden in Rechnung aufnehmen, Zahlung).

## Offene Punkte

- [ ] Stimmen die `«extend»`-Richtungen? Alternativ: D1 als eigenständiger Anwendungsfall, ausgelöst durch die Rücknahme (B3).
- [ ] Werkstatt als Akteur (externe Fachwerkstatt) – interne Werkstatt eher Teil des Systems?
- [ ] Fehlt ein Akteur „Disponent/Stationsleiter“ für den Aufbereitungsplan?

## Bezug zu anderen Modellen

- Verfeinert durch UC-D1, UC-D2, UC-D3

## Änderungshistorie

| Datum | Version | Änderung | Grund |
|---|---|---|---|
| 04.12.2026 | v0 | Entwurf per KI erzeugt | Startpunkt für den Kickoff-Termin |
