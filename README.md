# kaffeeladen-lager
Lagerverwaltung für einen fiktiven Kaffee-Onlineshop (BPMN, ER-Modell mit n:m-Beziehung, SQLite, ABC-Analyse)

## Firmenprofil

Die **Kaffeeladen GmbH** ist ein kleiner Online-Shop aus Stuttgart, der
Kaffeebohnen und Zubehör verkauft. Die Ware wird in einem eigenen Lager
aufbewahrt und von dort an die Kunden versendet.

## Ausgangsproblem

Der Lagerbestand wird manuell gezählt. Dadurch passiert es, dass:

- beliebte Produkte **ausverkauft** sind und Kunden nicht bestellen können,
- andere Produkte **zu lange im Lager liegen** und Kapital binden,
- niemand weiß, **welche Produkte den größten Umsatz** bringen.

## Projektziel

1. Den Nachbestellprozess mit **BPMN** modellieren (Meldebestand)
2. Ein **ER-Modell mit n:m-Beziehung** entwerfen (Bestellungen und Produkte)
3. Eine **SQLite-Datenbank** mit Testdaten aufbauen
4. Mit **SQL** analysieren: Meldebestand-Warnung, Top-Produkte, **ABC-Analyse**

## Wichtige Begriffe

| Begriff | Bedeutung |
|---|---|
| Lagerbestand | aktuelle Menge im Lager |
| Mindestbestand | Sicherheitsbestand, der nicht unterschritten werden soll |
| Meldebestand | Bestand, bei dem nachbestellt werden muss |

**Formel:** Meldebestand = Tagesverbrauch × Lieferzeit + Mindestbestand

## Nachbestellprozess (BPMN)

![Nachbestellprozess](docs/nachbestellprozess.png)

Nach jedem Warenausgang wird der Lagerbestand in der Datenbank aktualisiert.
Ist der **Meldebestand** erreicht, bestellt der Einkauf beim Lieferanten nach.
Beim Wareneingang wird die Lieferung geprüft; Fehlmengen werden reklamiert.
Erst danach wird der Bestand erhöht und die Lieferantenrechnung gebucht.

## Projektstatus

- [x] Projektstruktur und Firmenprofil
- [X] BPMN: Nachbestellprozess
- [ ] ER-Modell (n:m)
- [ ] Datenbank und Testdaten
- [ ] SQL-Analysen (inkl. ABC-Analyse)
- [ ] Dashboard

---
*Hinweis: Die Kaffeeladen GmbH ist ein fiktives Unternehmen. Alle Daten sind erfunden.*
