# Bewertung

## Schema laut Lastenheft (Abschnitt 6)

| Kriterium | Gewicht |
|---|---|
| **Qualität der UML-Modelle**: syntaktische Korrektheit · semantische Korrektheit · Abdeckungsgrad · **Kreativität bei der Erweiterung des Domänenwissens** · Lesbarkeit | **70 %** |
| **Projektdokumentation**: Qualität · Inhalt · Nachvollziehbarkeit | **15 %** |
| **Präsentation** am 06.02.2027: Sprache · zielgruppenorientierte Aufbereitung · Präsentationstechnik | **15 %** |

## Checkliste: so holen wir die Punkte

Das Folgende sind unsere eigenen Ableitungen, nicht Vorgaben des Lastenhefts.

### Modelle (70 %)
- [ ] **Syntax**: jedes Diagramm gegen UML-Regeln geprüft (Pfeilarten, include/extend-Richtung, Start-/Endknoten, Guards in `[ ]`, Lebenslinien, Aktivierungsbalken, Rückgabepfeile gestrichelt)
- [ ] **Semantik**: Aktivitäten „Objekt + Verb“, Ereignisse „Objekt ist + Partizip“, qualifizierte Begriffe (siehe [modellierungsregeln.md](modellierungsregeln.md))
- [ ] **Rollen** in Use-Case- und Aktivitätsdiagrammen benannt (Swimlanes!)
- [ ] **Abdeckung**: alle essenziellen Schritte aus D1–D3 kommen vor; alle Sonderfälle aus [domaene.md](domaene.md) im Aktivitätsdiagramm
- [ ] **Konsistenz**: Klassen/Methoden aus dem Sequenzdiagramm existieren im Klassendiagramm; Akteure identisch benannt
- [ ] **Kreativität**: mind. 2–3 begründete Erweiterungen (z. B. Foto-Schadensdoku, Schutzpaket/Selbstbeteiligung, Versicherungsanbindung) – im Modell sichtbar UND in der Doku begründet
- [ ] **Lesbarkeit**: keine Linienkreuzungen-Chaos, einheitliches Layout, Legende falls nötig
- [ ] Klassendiagramm: Attribute + Methoden, **Multiplizitäten + Rollennamen** an jeder Assoziation, Status als Enumeration

### Doku (15 %)
- [ ] Erläuterungstext zu jedem Modell
- [ ] Zuordnungstabelle Use Case ↔ Aktivität ↔ Sequenz ↔ Klassen
- [ ] Annahmen + Design-Entscheidungen mit Begründung und verworfenen Alternativen
- [ ] KI-Log – auch wo die KI falsch lag und wir korrigiert haben
- [ ] Änderungshistorie in jeder Diagramm-`.md` (was, warum) + Git-Historie
- [ ] Reflexion am Ende
- [ ] **Kurz halten** – Lastenheft fordert „kurze“ Doku

### Präsentation (15 %)
- [ ] Roter Faden: ein Fahrzeug kommt beschädigt zurück → D1 → D2 → D3 → wieder vermietbar
- [ ] Jede Person präsentiert ihren Anwendungsfall
- [ ] Zielgruppengerecht: erst Fachlichkeit, dann Diagramm
- [ ] Probedurchlauf mit Zeitmessung
