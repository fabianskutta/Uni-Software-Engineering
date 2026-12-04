# Modellierungsregeln und Glossar

## Formulierungsregeln (Pflicht laut Lastenheft)

| Element | Muster | Richtig | Falsch |
|---|---|---|---|
| Aktivität / Use Case | Objekt + aktives Verb | „Schaden erfassen“, „Reparaturauftrag vergeben“ | „Erfassung“, „Schaden“ |
| Ereignis / Zustand | Objekt + ist + Partizip | „Rücknahmeprotokoll ist erstellt“, „Schaden ist bewertet“ | „fertig“ |
| Begriffe | qualifiziert | „Aufbereitungscheckliste“ | „Checkliste“ |
| Rollen | immer benannt | Swimlane „Gutachter“ | anonyme Aktivität |

## UML-Syntax-Checkliste

- **Use Case**: Systemgrenze mit Namen; Akteure außerhalb; `<<include>>` zeigt zum eingebundenen UC, `<<extend>>` zeigt zum erweiterten UC (mit Extension Point/Bedingung).
- **Aktivität**: genau ein Startknoten, Endknoten; Verzweigung mit Raute und Guards `[Bedingung]`; Zusammenführung wieder mit Raute; Parallelität mit Gabelung/Vereinigung (Balken); Swimlanes für Rollen.
- **Sequenz**: Lebenslinien `:Klasse` bzw. `objekt:Klasse` – Klassen müssen im Klassendiagramm existieren; synchrone Nachricht = gefüllte Pfeilspitze; Rückgabe = gestrichelt; `alt`/`opt`/`loop`-Fragmente für Varianten.
- **Klasse**: Attribute `name: Typ`, Methoden `name(param: Typ): Rückgabe`; jede Assoziation mit **Multiplizität an beiden Enden und Rollennamen**; Komposition/Aggregation bewusst wählen; Enumerationen mit `<<enumeration>>`.

## Diagramm-IDs

`KD` · `UC-D1..3` · `AD-D1..3` · `SD-D1..3` · `UC-Uebersicht` – Dateien: `diagramme/D2/AD-D2.drawio.svg` + `AD-D2.md`.

## Glossar (verbindliche Begriffe)

Neue Begriffe erst hier eintragen, dann verwenden.

| Begriff | Bedeutung | Nicht verwenden |
|---|---|---|
| Kfz | konkretes Fahrzeug (mit Kennzeichen) | Auto, Wagen |
| Kfz-Typ | Kategorie/Modell (Kleinwagen, SUV …) | Fahrzeugklasse |
| Mietvertrag | Vertrag zur konkreten Vermietung | Vertrag |
| Rücknahmeprotokoll | Protokoll bei Kfz-Rückgabe (B3/D1) | Protokoll, Rückgabeprotokoll |
| Vorschaden | im Mietvertrag bereits dokumentierter Schaden | Altschaden |
| Quick-Damage-Check-Karte | Karte/Formular zur schnellen Schadensermittlung | Schadenskarte |
| Schadensliste | Katalog Schadensarten mit Preisen + Signifikanz | Preisliste |
| signifikanter Schaden | Schaden, der laut Schadensliste reguliert wird | großer Schaden |
| Unfallbericht | vom Kunden erstelltes Protokoll zum Unfall | Unfallprotokoll |
| Schadensregulierung | finanzielle Abwicklung des Schadens mit dem Kunden | Regulierung |
| Gutachten | Ergebnis der gutachterlichen Untersuchung | Bewertung |
| wirtschaftlicher Totalschaden | Reparatur teurer als Wiederbeschaffungswert | |
| Reparaturauftrag | Auftrag an eine Werkstatt | Auftrag |
| Werkstatt (intern/extern) | unternehmenseigene bzw. Fachwerkstatt | |
| Fahrzeugstammsatz | Stammdaten des Kfz in der Datenbank | Fahrzeugdaten |
| Aufbereitungsplan | Tagesplan der Aufbereitung je Station | Plan |
| Aufbereitungscheckliste | Prüfpunkte bei der Aufbereitung | Checkliste |
| Aufbereitungsprotokoll | Ergebnisdokument der Aufbereitung | Protokoll |
| Ressource | Waschstraße, Hilfsmittel, Stellplatz | |
| Fahrzeugaufbereiter | Rolle, die aufbereitet | Reiniger |

## Tooling

- draw.io, Dateiformat `.drawio.svg` – Bearbeiten in VS Code (Extension *Draw.io Integration*) oder draw.io Desktop/app.diagrams.net. Details: [diagramme/README.md](../diagramme/README.md).
- UML-Formen aus der draw.io-Bibliothek „UML“ verwenden (Akteur, Use Case, Lebenslinie, Aktivität …).
- draw.io prüft keine UML-Syntax → Checkliste oben selbst durchgehen.
- Einheitlicher Stil wie in der UC-Übersicht: Use Cases hellblau (`#dae8fc`, Rand `#6c8ebf`), Schrift Helvetica 13, Rest schwarz-weiß.
