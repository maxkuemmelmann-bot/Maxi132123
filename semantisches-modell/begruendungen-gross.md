# Semantisches Modell: Sportverein (gesamter Verein)

15 Klassen, 19 Beziehungen. Primärschlüssel ist jeweils die **ID** (unterstrichen).

## Teil 1: Klassen, Attribute, Beispiel-Objekte

| Klasse | Attribute | Beispiel-Objekt |
|---|---|---|
| MITGLIED | ID, Vorname, Nachname, Geburtsdatum, Geschlecht, Straße, Hausnummer, PLZ, Ort, Telefon, E-Mail, IBAN, Eintrittsdatum, Austrittsdatum | P38: MITGLIED – ID=38, Vorname="Lena", Nachname="Schmidt", Geburtsdatum=12.03.2009, Eintrittsdatum=01.08.2018 |
| ERZIEHUNGSBERECHTIGTER | ID, Vorname, Nachname, Telefon, E-Mail | E5: ERZIEHUNGSBERECHTIGTER – ID=5, Vorname="Anja", Nachname="Schmidt" |
| BEITRAGSART | ID, Bezeichnung, BetragProMonat, Aufnahmegebühr | B2: BEITRAGSART – ID=2, Bezeichnung="Jugendliche", BetragProMonat=8 €, Aufnahmegebühr=10 € |
| ZAHLUNG | ID, Datum, Betrag, Verwendungszweck, Zahlungsart | Z1043: ZAHLUNG – ID=1043, Datum=01.10.2025, Betrag=8 €, Zahlungsart="Lastschrift" |
| LIZENZ | ID, Art, Stufe, Ausstellungsdatum, GültigBis | L12: LIZENZ – ID=12, Art="Trainerlizenz", Stufe="C", GültigBis=31.12.2027 |
| VORSTANDSAMT | ID, Bezeichnung, Amtsbeginn, Amtsende | V3: VORSTANDSAMT – ID=3, Bezeichnung="Kassenwart", Amtsbeginn=01.04.2024 |
| ABTEILUNG | ID, Bezeichnung, Gründungsjahr | A1: ABTEILUNG – ID=1, Bezeichnung="Fußball", Gründungsjahr=1921 |
| INVENTAR | ID, Bezeichnung, Anzahl, Anschaffungsdatum, Anschaffungspreis, Zustand | I77: INVENTAR – ID=77, Bezeichnung="Fußball Größe 5", Anzahl=20, Zustand="gut" |
| MANNSCHAFT | ID, Name, Altersklasse, Geschlecht, Saison | M4: MANNSCHAFT – ID=4, Name="U15", Altersklasse="C-Jugend", Saison="2025/26" |
| LIGA | ID, Name, Spielklasse, Verband | LG2: LIGA – ID=2, Name="Kreisliga A", Spielklasse=8, Verband="WFLV" |
| SPONSOR | ID, Firmenname, Ansprechpartner, Telefon, E-Mail, BetragProJahr | S9: SPONSOR – ID=9, Firmenname="Bäckerei Müller", BetragProJahr=1500 € |
| SPIEL | ID, Datum, Anstoßzeit, Gegner, Heimspiel, ToreEigene, ToreGegner, Spieltag | SP7: SPIEL – ID=7, Datum=14.09.2025, Gegner="SV Musterdorf", Heimspiel=ja, ToreEigene=2, ToreGegner=1 |
| TRAINING | ID, Wochentag, Beginn, Ende | T3: TRAINING – ID=3, Wochentag="Dienstag", Beginn=17:00, Ende=18:30 |
| SPORTSTÄTTE | ID, Name, Art, Straße, Hausnummer, PLZ, Ort, Kapazität | ST1: SPORTSTÄTTE – ID=1, Name="Sportplatz am Wald", Art="Rasenplatz", Kapazität=500 |
| VERANSTALTUNG | ID, Titel, Art, Datum, Beginn, Ende, Beschreibung | VA2: VERANSTALTUNG – ID=2, Titel="Sommerfest", Art="Vereinsfest", Datum=05.07.2025 |

### Redundanzen und Inkonsistenzen vermieden
- **Trainer sind Mitglieder:** Es gibt keine eigene Klasse TRAINER. Sonst stünden Name und Adresse einer Person doppelt in der Datenbank. Wer trainiert, steht in der Beziehung „trainiert“, die Qualifikation in LIZENZ.
- **Geburtsdatum statt Alter:** Das Alter ändert sich jedes Jahr, das Geburtsdatum nicht.
- **Kein Attribut „aktiv“:** Ob jemand noch Mitglied ist, sieht man am Austrittsdatum (leer = aktiv).
- **Beitrag in BEITRAGSART statt bei jedem Mitglied:** Ändert sich der Preis, muss man ihn nur an einer Stelle ändern.
- **Kein „offener Betrag“ beim Mitglied:** Der ergibt sich aus BEITRAGSART und den ZAHLUNGEN.
- **Kein „Ergebnis“ und keine „Tabellenplatzierung“:** Beides lässt sich aus den Toren berechnen.
- **Keine Spieleranzahl in MANNSCHAFT:** Die ergibt sich aus der Beziehung „spielt in“.
- **Sportstätte als eigene Klasse:** Sonst müsste die Adresse des Platzes bei jedem Spiel und jedem Training erneut gespeichert werden.

## Teil 2: Beziehungen und Kardinalitäten

| Beziehung | Kard. | Begründung |
|---|---|---|
| MITGLIED – ERZIEHUNGSBERECHTIGTER („hat“) | m:n | Ein Kind kann zwei Erziehungsberechtigte haben, und ein Elternteil kann mehrere Kinder im Verein haben. |
| MITGLIED – LIZENZ („besitzt“) | 1:n | Ein Mitglied kann mehrere Lizenzen haben (z. B. Trainer- und Schiedsrichterlizenz). Eine Lizenz gehört genau einer Person. |
| MITGLIED – ZAHLUNG („leistet“) | 1:n | Ein Mitglied zahlt jeden Monat. Jede Zahlung kommt von genau einem Mitglied. |
| MITGLIED – VORSTANDSAMT („bekleidet“) | 1:n | Ein Mitglied kann mehrere Ämter haben (auch nacheinander). Ein Amt wird jeweils von genau einem Mitglied bekleidet. |
| BEITRAGSART – MITGLIED („gilt für“) | 1:n | Viele Mitglieder zahlen den gleichen Tarif. Jedes Mitglied hat genau einen Tarif. |
| MITGLIED – VERANSTALTUNG („nimmt teil an“) | m:n | Zu einem Fest kommen viele Mitglieder. Ein Mitglied besucht viele Veranstaltungen. |
| ABTEILUNG – MITGLIED („wird geleitet von“) | 1:1 | Jede Abteilung hat genau einen Abteilungsleiter. Ein Mitglied leitet höchstens eine Abteilung. |
| MITGLIED – MANNSCHAFT („spielt in“) | m:n | Eine Mannschaft hat viele Spieler. Ein Mitglied kann in mehreren Mannschaften spielen (z. B. Fußball und Volleyball). |
| MITGLIED – MANNSCHAFT („trainiert“) | m:n | Eine Mannschaft kann Haupt- und Co-Trainer haben. Ein Trainer kann mehrere Mannschaften trainieren. |
| MITGLIED – SPIEL („spielt mit in“) | m:n | In einem Spiel kommen viele Spieler zum Einsatz. Ein Spieler spielt in vielen Spielen. |
| SPORTSTÄTTE – VERANSTALTUNG („ist Ort von“) | 1:n | Auf einem Platz finden viele Veranstaltungen statt. Eine Veranstaltung findet an genau einem Ort statt. |
| SPORTSTÄTTE – SPIEL („ist Ort von“) | 1:n | Auf einem Platz finden viele Spiele statt. Ein Spiel findet an genau einem Ort statt. |
| SPORTSTÄTTE – TRAINING („ist Ort von“) | 1:n | In einer Halle trainieren viele Gruppen. Ein Trainingstermin findet an genau einem Ort statt. |
| MANNSCHAFT – SPIEL („bestreitet“) | 1:n | Eine Mannschaft hat viele Spiele. Ein Spiel gehört zu genau einer Mannschaft des Vereins (der Gegner ist nur ein Attribut). |
| ABTEILUNG – MANNSCHAFT („hat“) | 1:n | Die Fußballabteilung hat viele Mannschaften. Jede Mannschaft gehört zu genau einer Abteilung. |
| ABTEILUNG – INVENTAR („besitzt“) | 1:n | Eine Abteilung besitzt viele Gegenstände (Bälle, Tore, Netze). Ein Gegenstand gehört genau einer Abteilung. |
| MANNSCHAFT – LIGA („spielt in“) | n:1 | In einer Liga spielen viele Mannschaften. Eine Mannschaft spielt pro Saison in genau einer Liga. |
| MANNSCHAFT – SPONSOR („wird gesponsert von“) | m:n | Ein Sponsor kann mehrere Mannschaften unterstützen. Eine Mannschaft kann mehrere Sponsoren haben. |
| MANNSCHAFT – TRAINING („hat“) | 1:n | Eine Mannschaft trainiert mehrmals pro Woche. Ein Trainingstermin gehört zu genau einer Mannschaft. |
