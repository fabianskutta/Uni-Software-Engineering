# Domänenwissen Themenbereich D

## Gesamtablauf

```
Kfz-Rückgabe (B3) ──► D3 Kfz aufbereiten ──► Kfz freigegeben
                         │ Schaden entdeckt
                         ▼
                 D1 Schadenmanagement ──► nicht signifikant ──► zurück zu D3
                         │ signifikant
                         ▼
                 D2 Schaden reparieren ──► repariert ──► D3 ──► Neuvermietung
                         │ Totalschaden
                         ▼
                 Kfz aussteuern (z. B. Verkauf → Bereich C)
```

## Akteure / Rollen

| Akteur | Beteiligt an | Aufgabe |
|---|---|---|
| Kunde / Mieter | D1 | gibt Kfz zurück, liefert ggf. Unfallbericht, zeichnet Schadensregulierung gegen, zahlt |
| Stationsmitarbeiter | D1, D3 | Rücknahme, Fahrzeugcheck mit Quick-Damage-Check-Karte, Rücknahmeprotokoll |
| Gutachter | D2 | Gutachterliche Untersuchung, Reparaturempfehlung, Totalschaden feststellen |
| Werkstatt (intern / extern) | D2 | Reparatur durchführen |
| Fahrzeugaufbereiter | D3 | Aufbereitung nach Aufbereitungscheckliste |
| Stationsleiter / Disponent | D3 | Aufbereitungsplan, Kapazitätsplanung |
| Buchhaltung / Abrechnungssystem | D1 | Schaden in Rechnung aufnehmen, Zahlungsabwicklung |
| (optional) Versicherung | D1 | Regulierung bei Haftpflicht / Kasko |

## Sonderfälle für die Aktivitätsdiagramme

### D1 Schadenmanagement
- Schaden ist bereits als **Vorschaden** im Mietvertrag → keine Regulierung
- Schaden ist **nicht signifikant** (laut Schadensliste) → nur Aufbereitung (D3)
- **Unfallbericht** liegt vor / fehlt
- Kunde **verweigert Gegenzeichnung** → Eskalation (z. B. Gutachter, Rechtsabteilung)
- Schaden durch **Schutzpaket** abgedeckt (Glas- & Reifenschutz) → Selbstbeteiligung reduziert/entfällt
- Zahlung bleibt aus → Übergabe an Mahnwesen (Bezug zu B4)

### D2 Schaden reparieren
- **Wirtschaftlicher Totalschaden** → Fahrzeug aussteuern
- **Interne Werkstatt** (großer Standort) vs. **externe Fachwerkstatt**
- Werkstatt hat **keine Kapazität** → andere Werkstatt / Termin verschieben
- Ersatzteile nicht lieferbar → Verzögerung, Fahrzeug bleibt gesperrt
- Nach Reparatur **Qualitätsprüfung nicht bestanden** → Nachbesserung

### D3 Kfz aufbereiten
- Bei der Aufbereitungscheckliste fällt ein **Schaden** auf → D1 anstoßen
- **Waschstraße oder Personal nicht verfügbar** → umplanen
- Fahrzeug wird **nicht rechtzeitig** für die nächste Reservierung fertig → Ersatzfahrzeug / Upgrade
- Starke Verschmutzung / Raucherfahrzeug → Sonderreinigung (ggf. Kosten an Kunde)

## Fachklassen (Kandidaten fürs Klassendiagramm)

| Klasse | Beispiel-Attribute | Beispiel-Methoden |
|---|---|---|
| Kfz | kennzeichen, fin, kmStand, tankfuellstand, status: KfzStatus | zustandAktualisieren(), freigeben(), sperren() |
| KfzTyp | kategorie: KfzKategorie, tueren, sitzanzahl | |
| Mietvertrag / Vermietung | vertragsNr, beginn, ende, status, vorschaeden[] | vorschaedenAbgleichen() |
| Kunde | kundenNr, name, typ (privat/geschäftlich) | gegenzeichnen() |
| Schutzpaket | art, selbstbeteiligung | deckt(schaden): Boolean |
| Rücknahmeprotokoll | datum, kmStand, tankfuellstand, status | pdfErzeugen(), versenden() |
| QuickDamageCheckKarte | fahrzeugzonen[], markierungen[] | schadenMarkieren() |
| Schaden | schadensNr, art, position, beschreibung, signifikant, fotos[] | bewerten() |
| Schadensliste | positionen (Schadensart → Preis, Signifikanz) | preisErmitteln(art) |
| Unfallbericht | datum, ort, hergang, beteiligte | |
| Schadensregulierung | betrag, selbstbeteiligung, status, gegengezeichnetAm | einleiten(), abschliessen() |
| Gutachten | datum, reparaturkosten, wiederbeschaffungswert, totalschaden | erstellen() |
| Reparaturauftrag | auftragsNr, kostenvoranschlag, termin, status | vergeben(), abschliessen() |
| Werkstatt | name, art {intern, extern}, kapazitaet | kapazitaetPruefen() |
| Aufbereitungsplan | datum, mietstation | erstellen(auslaufendeVertraege) |
| Aufbereitungscheckliste | punkte[] (innen, außen, Tank, Ladekabel …) | abhaken() |
| Aufbereitungsprotokoll | datum, ergebnis, mitarbeiter | erstellen() |
| Ressource | art (Waschstraße, Staubsauger …), verfuegbar | reservieren() |
| Mietstation | stationsNr, ort, typ, hatWerkstatt | |
| Mitarbeiter | personalNr, rolle {Stationsmitarbeiter, Gutachter, Fahrzeugaufbereiter, …} | |

Status-Enumerationen: `KfzStatus {verfügbar, vermietet, inAufbereitung, inReparatur, gesperrt, ausgesteuert}`,
`RegulierungsStatus {eingeleitet, gegengezeichnet, abgerechnet, abgeschlossen, eskaliert}`,
`ReparaturStatus {geplant, inArbeit, abgeschlossen}`.

Design-Fragen (als Entscheidung in [entscheidungen.md](entscheidungen.md) dokumentieren):
- Werkstatt als eine Klasse mit Attribut `art` vs. Vererbung `InterneWerkstatt` / `ExterneWerkstatt`
- Mitarbeiter mit Rollen-Attribut vs. Unterklassen
- Checkliste als abstrakte Oberklasse von Aufbereitungscheckliste / Quick-Damage-Check-Karte

## Ideen für kreative Erweiterungen (zählen bei „Kreativität“)

- **Foto-Schadensdokumentation per Tablet-App** (wie bei Sixt/Europcar üblich), Fotos am Schaden-Objekt
- **Selbstbeteiligung abhängig vom gebuchten Schutzpaket** (Glas- & Reifenschutz aus Abschnitt 4)
- **Anbindung an die Versicherung** des Kunden/Unternehmens (Schadenmeldung)
- **Digitale Gegenzeichnung** auf dem Tablet
- **KI-gestützte Schadenserkennung** auf Fotos (Vorschlag Schadensart + Preis aus Schadensliste)
- Automatische **Priorisierung im Aufbereitungsplan** nach nächster Reservierung

## Recherche-Aufträge

- Wie läuft die Fahrzeugrückgabe und Schadensabwicklung bei Sixt / Europcar ab? (Schadensdoku, Fristen, Gebühren)
- Was steht typischerweise in einer Schadenspauschalen-/Preisliste (Kratzer, Delle, Felge, Glas, Falschbetankung)?
- Wann ist ein wirtschaftlicher Totalschaden? (Reparaturkosten > Wiederbeschaffungswert)
- Wie sieht eine Aufbereitungscheckliste in der Praxis aus?
- Marktnahe Preise für Kfz-Typen und Ausstattungsoptionen (Abschnitt 4)

Ergebnisse mit Quelle hier in dieser Datei ergänzen.
