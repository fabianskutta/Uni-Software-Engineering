# Aufgabe (aus dem Lastenheft v0.6)

Quelle: [Lastenheft_Autovermietung_WS2026.pdf](Lastenheft_Autovermietung_WS2026.pdf)

## Worum es geht

Wir programmieren **nichts**. Wir beschreiben mit UML-Diagrammen, wie eine Software für einen Themenbereich
einer Autovermietung (Vorbild: Sixt, Europcar) funktionieren soll. Das Lastenheft enthält fünf Themenbereiche (A–E);
wir bearbeiten **D: Schadensmanagement / Aufbereitung**.

## Geforderte Diagramme (Abschnitt 1)

Alle Diagramme müssen sich **aufeinander beziehen**.

| Typ | Anzahl | Anforderungen |
|---|---|---|
| Klassendiagramm | 1 | Klassen mit Attributen und Methoden (beispielhaft); Assoziationen mit **Multiplizitäten und Rollen** |
| Anwendungsfalldiagramm | 2–3 | je ein Diagramm für die spezifizierten Anwendungsfälle |
| Sequenzdiagramm | 2–3 | für ausgewählte Anwendungsfälle / Unteranwendungsfälle |
| Aktivitätsdiagramm | 2–3 | für ausgewählte Anwendungsfälle; **müssen Sonderfälle enthalten** |

- Mit geeigneter Software visualisieren.
- Zu **jedem Modell** einen kurzen Erläuterungstext.
- Gesamt: **10–12 UML-Modelle** (Abschnitt 5). Unser Plan: 1 + 3 + 3 + 3 = **10**.

## Anforderungen an die Diagramme (Abschnitt 3)

- **Syntaktisch** korrekt gemäß UML-Notation.
- **Semantisch**:
  - Aktivitäten: `<Objekt> <aktives Verb>` – z. B. „Schaden erfassen“, „Gutachten erstellen“
  - (Fehler-)Ereignisse: `<Objekt> <Partizip>` – z. B. „Rücknahmeprotokoll ist erstellt“
  - Qualifizierte Begriffe: „Aufbereitungscheckliste“ statt „Checkliste“
  - Rollen und Verantwortlichkeiten benannt
- Fachliche Ausnahmen / Varianten / Fehlerfälle abgebildet (v. a. im Aktivitätsdiagramm).

## Themenbereich D im Detail

### D1: Schadenmanagement durchführen
| | |
|---|---|
| Beschreibung | Ein bei der Kfz-Rücknahme ermittelter **signifikanter** Schaden ist abzuwickeln |
| Ergebnis | Schadenregulierung ist eingeleitet |
| Nachbedingung | Schadenregulierung ist abgeschlossen |
| Essenzielle Schritte | Mietvertrag identifizieren · Fahrzeugcheck inkl. Abgleich mit Vorschäden (Mietvertrag) und Schadensliste · Unterlagen auswerten · Rücknahmeprotokoll erzeugen (PDF) und per E-Mail versenden · Abrechnung/Regulierung gem. Preislisten |

Details: Signifikanz gemäß **Schadensliste** (z. B. Unfallschaden, Falschbetankung, Reifenschaden).
Ermittlung mit **Quick-Damage-Check-Karte**, finanzielle Bewertung mit der Schadensliste.
Liegt ein Kundenprotokoll (z. B. **Unfallbericht**) vor, wird es berücksichtigt.
Die Schadensregulierung muss vom Kunden **gegengezeichnet** werden, danach finanzielle Abwicklung
(Schaden in Rechnung aufnehmen, Zahlungsabwicklung).

### D2: Schaden reparieren
| | |
|---|---|
| Beschreibung | Ein im Schadenmanagement identifiziertes Fahrzeug wird repariert |
| Ergebnis | Schaden ist repariert |
| Nachbedingung | Fahrzeug kann wieder in die Neuvermietung aufgenommen werden |
| Essenzielle Schritte | Gutachterliche Untersuchung durchführen · Reparaturen einplanen · Reparaturen durchführen bzw. durchführen lassen · Fahrzeugdaten aktualisieren |

Details: Mitarbeiter/**Gutachter** prüft, ob und wie repariert wird. In der Regel **ortsansässige Fachwerkstatt**,
an großen, zentralen Standorten auch **unternehmenseigene Werkstatt**. Danach Daten im **Fahrzeugstammsatz** aktualisieren.

### D3: Kfz aufbereiten
| | |
|---|---|
| Beschreibung | Zurückgegebenes Kfz für die Neuvermietung aufbereiten |
| Ergebnis | Kfz ist aufbereitet **bzw. Schadensmanagement wird eingeleitet** |
| Nachbedingung | Kfz ist in der Datenbank für Neuvermietung freigegeben |
| Essenzielle Schritte | Kapazitäten (Mitarbeiter, Hilfsmittel, Ressourcen wie Waschstraße) planen/reservieren · Fahrzeugzustand anhand Checkliste erfassen · Fahrzeugdaten aktualisieren · Aufbereitungsprotokoll erstellen |

Details: Standardisierter Prozess für jedes zurückgegebene Fahrzeug. Planung: die für den Tag **auslaufenden Mietverträge**
auswerten (Anzahl nach Art/Typ) → **Aufbereitungsplan**. Umsetzung mit **Aufbereitungscheckliste**, danach Fahrzeugdaten
aktualisieren und **Aufbereitungsprotokoll** erstellen, das zum Fahrzeug abgelegt wird.
Tipp im Lastenheft: Websites von Autovermietern auswerten.

## Allgemeine Hinweise zum Klassendiagramm (Abschnitt 4)

Mindestens abzubildende Fachklassen (gelten themenübergreifend, für D relevant markiert):

- Kunde / Mieter ✔
- Reservierung
- Kfz-Typ: Kategorie {Kleinwagen | Kompaktklasse | Mittelklasse | Oberklasse | SUV | Kombi};
  Ausstattungsoptionen {Türen | Sitzanzahl | Zubehör [Navigation | Klimaanlage | Automatik | Winterreifen] |
  Schutz & Extras [Haftpflichtversicherung | Freikilometer (750/1500 km) | **Glas- & Reifenschutz** | Zweitfahrer]} ✔
- Vermietung (immer konkretes Kfz) ✔
- Tarif
- Kfz ✔
- Rücknahmeprotokoll ✔
- Mietstation ✔
- Status für Reservierung, Vermietung, Rücknahmeprotokoll (z. B. bestätigt | aktiv | storniert | abgeschlossen) ✔
- **Checklisten** ✔
- Für Kfz-Typ und Ausstattung **marktnahe Preise** ermitteln.

**Bezug zwischen den Modellen** muss in der Doku sichtbar sein (Beispiel im Lastenheft: Use Case „Wartung“
→ zugehöriges Sequenzdiagramm mit denselben Akteuren/Objekten).

## Lieferumfang (Abschnitt 5)

1. 10–12 UML-Modelle (mit geeignetem Editor erstellt)
2. Kurze Online-Projektdoku (Lastenheft nennt z. B. Notion-Board; wir machen das vorerst im Repo): Modellannahmen, zusätzliches Domänenwissen,
   **KI-Einsatz zur Erläuterung der Fachlichkeit**, Design-Entscheidungen, Nachvollziehbarkeit, Reflexion
3. Abschlusspräsentation der Modelle und des Projektvorgehens am **06.02.2027**

## Literatur

Balzert, H.: Lehrbuch der Softwaretechnik – Basiskonzepte und Requirements Engineering, 3. Aufl.;
Balzert, H.: Lehrbuch der Softwaretechnik – Entwurf, Implementierung, Installation und Betrieb, 3. Aufl.
(beide über VPN in der WHS-Online-Bibliothek).
