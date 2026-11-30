# Semantisches Modell: Sportverein

## Teil 1: Klassen und Attribute

| Klasse | Attribute | Beispiel-Objekt |
|---|---|---|
| SPORTART | <u>ID</u>, Bezeichnung, Monatsbeitrag | S1: SPORTART – ID=1, Bezeichnung="Fußball", Monatsbeitrag=15 € |
| MANNSCHAFT | <u>ID</u>, Name, Altersklasse, Liga | M4: MANNSCHAFT – ID=4, Name="1. Herren", Altersklasse="Herren", Liga="Kreisliga A" |
| TRAINER | <u>ID</u>, Vorname, Nachname, Telefon, E-Mail, Lizenzstufe | T2: TRAINER – ID=2, Vorname="Jonas", Nachname="Becker", Lizenzstufe="C-Lizenz" |
| MITGLIED | <u>ID</u>, Vorname, Nachname, Geburtsdatum, Straße, Hausnummer, PLZ, Ort, E-Mail, Eintrittsdatum | P38: MITGLIED – ID=38, Vorname="Lena", Nachname="Schmidt", Geburtsdatum=12.03.2009 |
| SPIEL | <u>ID</u>, Datum, Uhrzeit, Gegner, Heimspiel, ToreEigene, ToreGegner | SP7: SPIEL – ID=7, Datum=14.09.2025, Gegner="SV Musterdorf", Heimspiel=ja, ToreEigene=2, ToreGegner=1 |

**Redundanzen/Inkonsistenzen vermieden:**
- **Geburtsdatum statt Alter:** Das Alter ändert sich jedes Jahr, das Geburtsdatum nicht. Das Alter kann man ausrechnen.
- **Keine Spieleranzahl in MANNSCHAFT:** Die Anzahl ergibt sich aus der Beziehung zu MITGLIED. Würde man sie extra speichern, könnte sie falsch werden.
- **Kein Attribut „Ergebnis“ in SPIEL:** Das Ergebnis (Sieg/Niederlage) folgt aus ToreEigene und ToreGegner.
- **Adresse aufgeteilt** (Straße, Hausnummer, PLZ, Ort), damit man z. B. nach Ort sortieren/suchen kann.
- **Monatsbeitrag bei SPORTART** statt bei jedem Mitglied, damit er nur an einer Stelle geändert werden muss.

## Teil 2: Beziehungen und Kardinalitäten

| Beziehung | Kardinalität | Begründung |
|---|---|---|
| SPORTART – MANNSCHAFT („hat“) | **1:n** | Eine Sportart (z. B. Fußball) hat mehrere Mannschaften (Herren, Damen, U15 …). Eine Mannschaft gehört aber zu genau einer Sportart. |
| TRAINER – MANNSCHAFT („trainiert“) | **1:n** | Ein Trainer kann mehrere Mannschaften trainieren. Eine Mannschaft hat bei uns genau einen (Haupt-)Trainer. |
| MANNSCHAFT – MITGLIED („hat Spieler“) | **m:n** | Eine Mannschaft hat viele Spieler. Ein Mitglied kann in mehreren Mannschaften spielen (z. B. Fußball und Volleyball). |
| MANNSCHAFT – SPIEL („bestreitet“) | **1:n** | Eine Mannschaft bestreitet viele Spiele in der Saison. Ein Spiel gehört zu genau einer Mannschaft unseres Vereins (der Gegner ist nur ein Attribut). |
