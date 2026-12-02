# Semantisches Modell: Sportverein (alle Details)

**43 Klassen, 61 Beziehungen.** Jede Klasse hat eine **ID** als Primärschlüssel.

## Teil 1: Klassen nach Bereichen

### Personen und Mitgliedschaft
| Klasse | Attribute | Beispiel-Objekt |
|---|---|---|
| MITGLIED | ID, Vorname, Nachname, Geburtsdatum, Geschlecht, Straße, Hausnummer, Telefon, Mobilnummer, E-Mail, Eintrittsdatum, Austrittsdatum, Fotoerlaubnis, NewsletterErlaubt | P38 – Lena Schmidt, geb. 12.03.2009, Fotoerlaubnis=ja |
| ORT | ID, PLZ, Ortsname, Bundesland | O3 – 48143, Münster, NRW |
| ERZIEHUNGSBERECHTIGTER | ID, Vorname, Nachname, Telefon, E-Mail | E5 – Anja Schmidt |
| NOTFALLKONTAKT | ID, Name, Telefon, Beziehung | N2 – Oma Schmidt, Beziehung="Großmutter" |
| BANKVERBINDUNG | ID, Kontoinhaber, IBAN, BIC, Mandatsreferenz, Mandatsdatum | BV7 – Kontoinhaber="Anja Schmidt" |
| BEITRAGSART | ID, Bezeichnung, BetragProMonat, Aufnahmegebühr, Mindestalter, Höchstalter | B2 – "Jugendliche", 8 €, 6–17 Jahre |
| ZAHLUNG | ID, Datum, Betrag, Verwendungszweck, Zahlungsart, Status | Z1043 – 01.10.2025, 8 €, Status="eingegangen" |
| MAHNUNG | ID, Datum, Mahnstufe, Mahngebühr, Frist | MA4 – Mahnstufe=1, Gebühr=2 € |
| EHRUNG | ID, Bezeichnung, Datum, Anlass | EH1 – "Silberne Ehrennadel", Anlass="25 Jahre Mitglied" |
| ATTEST | ID, Ausstellungsdatum, GültigBis, Arztpraxis | AT9 – gültig bis 31.08.2026 |
| SPIELERPASS | ID, Passnummer, Ausstellungsdatum, SpielberechtigtAb | SP-0815 |
| LIZENZ | ID, Art, Stufe, Ausstellungsdatum, GültigBis | L12 – Trainerlizenz C |
| FORTBILDUNG | ID, Titel, Datum, Anbieter, Lerneinheiten | F3 – "Erste Hilfe im Sport", 8 LE |
| VORSTANDSAMT | ID, Bezeichnung, Amtsbeginn, Amtsende | V3 – "Kassenwart" |
| HELFERDIENST | ID, Aufgabe, Beginn, Ende, BenötigteHelfer | H11 – "Kuchenverkauf", 14–17 Uhr, 4 Helfer |
| MITGLIEDERVERSAMMLUNG | ID, Datum, Beginn, Art, Protokoll | MV2025 – Art="ordentlich" |
| BESCHLUSS | ID, Tagesordnungspunkt, Titel, JaStimmen, NeinStimmen, Enthaltungen | BS4 – "Beitragserhöhung", 54/12/3 |

### Sportbetrieb
| Klasse | Attribute | Beispiel-Objekt |
|---|---|---|
| ABTEILUNG | ID, Bezeichnung, Gründungsjahr, Zusatzbeitrag | A1 – "Fußball", 1921 |
| ALTERSKLASSE | ID, Bezeichnung, Altersgrenze | AK3 – "U15", Altersgrenze=15 |
| SAISON | ID, Bezeichnung, Beginn, Ende | S25 – "2025/26" |
| MANNSCHAFT | ID, Name, Geschlecht | M4 – "U15", männlich |
| LIGA | ID, Name, Spielklasse, Staffel | LG2 – "Kreisliga A", Staffel 2 |
| VERBAND | ID, Name, Kürzel, Website | VB1 – "Westdeutscher Fußballverband", WDFV |
| SPIEL | ID, Datum, Anstoßzeit, Spielart, Spieltag, ToreGegner, EigentoreGegner, Zuschauerzahl | SP7 – 14.09.2025, ToreGegner=1, EigentoreGegner=0, Spielart="Liga" |
| GEGNER | ID, Vereinsname, Mannschaftsname, Ansprechpartner | G6 – "SV Musterdorf", "U15" |
| SCHIEDSRICHTER | ID, Vorname, Nachname, Telefon | SR2 – Tim Wagner |
| SPIELEREINSATZ | ID, Rückennummer, Einwechselminute, Auswechselminute, Tore, Vorlagen | EI88 – Nr. 10, Einwechselminute leer (= Startelf), 1 Tor |
| KARTE | ID, Farbe, Spielminute, Grund | K5 – "Gelb", 63. Minute, "Foulspiel" |
| TRAINING | ID, Wochentag, Beginn, Ende, GültigAb, GültigBis | T3 – Dienstag 17:00–18:30 |
| TRAININGSEINHEIT | ID, Datum, Thema, Ausgefallen, Ausfallgrund | TE120 – 07.10.2025, "Passspiel" |
| VERLETZUNG | ID, Art, Körperteil, Verletzungsdatum, VoraussichtlichFitAm | VL2 – "Bänderdehnung", Knöchel |
| TURNIER | ID, Name, Datum, Veranstalter, Startgebühr | TU1 – "Hallenturnier", 25 € |

### Orte, Material, Geld, Öffentlichkeit
| Klasse | Attribute | Beispiel-Objekt |
|---|---|---|
| SPORTSTÄTTE | ID, Name, Art, Straße, Hausnummer, Kapazität, Belag, Flutlicht, Vereinseigen | ST1 – "Sportplatz am Wald", Kunstrasen, Flutlicht=ja, Vereinseigen=ja |
| INVENTAR | ID, Bezeichnung, Anzahl, Anschaffungsdatum, Anschaffungspreis, Zustand | I77 – "Fußball Größe 5", 20 Stück |
| AUSLEIHE | ID, Menge, Ausleihdatum, GeplanteRückgabe, TatsächlicheRückgabe | AU3 – 3 Bälle, geplant 10.10., zurück 12.10. |
| TRIKOTSATZ | ID, Farbe, Hersteller, Anschaffungsjahr, AnzahlTrikots | TS2 – "Rot-Weiß", 18 Trikots |
| SCHLÜSSEL | ID, Schlüsselnummer, Bezeichnung, Ausgabedatum | SL14 – "Kabine 2" |
| SPONSOR | ID, Firmenname, Ansprechpartner, Straße, Hausnummer, Telefon, E-Mail | SPO9 – "Bäckerei Müller" |
| SPONSORINGVERTRAG | ID, Vertragsbeginn, Vertragsende, BetragProJahr, Gegenleistung | SV1 – 1500 €/Jahr, "Bandenwerbung" |
| BUCHUNG | ID, Datum, Betrag, Art, Kategorie, Belegnummer | BU301 – Ausgabe, 240 €, "Bälle" |
| VERANSTALTUNG | ID, Titel, Art, Datum, Beginn, Ende, Eintrittspreis, Beschreibung | VA2 – "Sommerfest" |
| NEWSBEITRAG | ID, Titel, Text, Veröffentlichungsdatum, Bild | NB55 – "U15 gewinnt Derby" |
| FAHRGEMEINSCHAFT | ID, Treffpunkt, Abfahrtszeit, Sitzplätze | FG8 – "Parkplatz Schule", 9:15, 4 Plätze |

### Redundanzen und Inkonsistenzen vermieden
- **ORT als eigene Klasse:** PLZ und Ortsname gehören zusammen. Ständen sie bei jedem Mitglied, könnte „48143 Münster“ einmal als „48143 Muenster“ gespeichert werden.
- **Trainer, Abteilungsleiter, Vorstand und Fahrer sind Mitglieder:** Keine Person wird doppelt gespeichert. Die Rolle ergibt sich aus der jeweiligen Beziehung.
- **Geburtsdatum statt Alter.** Ob jemand in eine Altersklasse passt, ergibt sich aus Geburtsdatum und Altersgrenze.
- **Kein Attribut „aktiv“:** Ein leeres Austrittsdatum bedeutet aktiv.
- **BANKVERBINDUNG getrennt:** Geschwister können über dasselbe Konto zahlen, die IBAN wird nur einmal gespeichert.
- **Keine berechenbaren Werte:** kein offener Betrag, keine eigenen Tore, kein Heimspiel-Attribut, kein Startelf-Attribut, keine Tabellenplatzierung, keine Kaderanzahl, keine Anzahl freier Plätze in der Fahrgemeinschaft und keine Anwesenheitsquote. All das lässt sich aus anderen Daten berechnen (siehe Teil 3).
- **GEGNER als Klasse statt Text:** Sonst wäre derselbe Gegner einmal als „SV Musterdorf“ und einmal als „SV Musterdorf e.V.“ gespeichert.
- **SPIELEREINSATZ als eigene Klasse:** Tore, Minuten und Karten gehören weder nur zum Spieler noch nur zum Spiel, sondern zu genau einem Einsatz.
- **TRAINING und TRAININGSEINHEIT getrennt:** Der feste Wochentermin wird nur einmal gespeichert. Jeder konkrete Termin (fand statt / fiel aus) wird einzeln gespeichert.
- **SAISON bei MANNSCHAFT:** Liga und Kader können sich jede Saison ändern. So bleiben alte Saisons erhalten.

## Teil 2: Beziehungen und Kardinalitäten

| Beziehung | Kard. | Begründung |
|---|---|---|
| ORT – MITGLIED („wohnt in“) | 1:n | In einem Ort wohnen viele Mitglieder, jedes Mitglied hat einen Wohnort. |
| ORT – SPORTSTÄTTE („liegt in“) | 1:n | In einem Ort gibt es mehrere Sportstätten, jede liegt in einem Ort. |
| ORT – SPONSOR („hat Sitz in“) | 1:n | Mehrere Firmen sitzen im selben Ort, jede Firma hat einen Sitz. |
| MITGLIED – ERZIEHUNGSBERECHTIGTER („hat“) | m:n | Ein Kind hat bis zu zwei Erziehungsberechtigte, ein Elternteil kann mehrere Kinder im Verein haben. |
| MITGLIED – NOTFALLKONTAKT („hat“) | 1:n | Ein Mitglied kann mehrere Notfallkontakte angeben. |
| BANKVERBINDUNG – MITGLIED („zahlt für“) | 1:n | Über ein Konto werden die Beiträge mehrerer Familienmitglieder gezahlt. |
| BEITRAGSART – MITGLIED („gilt für“) | 1:n | Viele Mitglieder haben denselben Tarif, jedes Mitglied hat genau einen. |
| MITGLIED – ZAHLUNG („leistet“) | 1:n | Jeden Monat kommt eine neue Zahlung dazu. |
| MITGLIED – MAHNUNG („erhält“) | 1:n | Ein Mitglied kann mehrfach gemahnt werden. |
| MITGLIED – EHRUNG („erhält“) | 1:n | Ehrungen für 10, 25, 50 Jahre Mitgliedschaft. |
| MITGLIED – ATTEST („legt vor“) | 1:n | Atteste laufen ab, dann kommt ein neues dazu. |
| MITGLIED – SPIELERPASS („besitzt“) | 1:n | Ein Pass pro Sportart bzw. Verband möglich. |
| VERBAND – SPIELERPASS („stellt aus“) | 1:n | Ein Verband stellt viele Pässe aus. |
| MITGLIED – LIZENZ („besitzt“) | 1:n | Z. B. Trainer- und Schiedsrichterlizenz. |
| VERBAND – LIZENZ („stellt aus“) | 1:n | Lizenzen werden vom Verband ausgestellt. |
| MITGLIED – FORTBILDUNG („besucht“) | m:n | Viele Teilnehmende pro Kurs, ein Mitglied besucht viele Kurse. |
| MITGLIED – VORSTANDSAMT („bekleidet“) | 1:n | Jedes Amt hat einen Inhaber, ein Mitglied kann mehrere Ämter haben. |
| MITGLIED – HELFERDIENST („übernimmt“) | m:n | Ein Dienst braucht mehrere Helfer, ein Helfer übernimmt mehrere Dienste. |
| VERANSTALTUNG – HELFERDIENST („braucht“) | 1:n | Ein Fest braucht viele Dienste (Grill, Kasse, Aufbau). |
| MITGLIED – MITGLIEDERVERSAMMLUNG („nimmt teil an“) | m:n | Viele Teilnehmende pro Versammlung, jährlich eine neue. |
| MITGLIEDERVERSAMMLUNG – BESCHLUSS („fasst“) | 1:n | Pro Versammlung mehrere Beschlüsse. |
| SPORTSTÄTTE – MITGLIEDERVERSAMMLUNG („ist Ort von“) | 1:n | Versammlungen finden z. B. immer im Vereinsheim statt. |
| MITGLIED – ABTEILUNG („ist in“) | m:n | Ein Mitglied kann in Fußball und Tennis sein. |
| ABTEILUNG – MITGLIED („wird geleitet von“) | 1:1 | Eine Abteilung hat genau einen Leiter, ein Mitglied leitet höchstens eine Abteilung. |
| ABTEILUNG – MANNSCHAFT („hat“) | 1:n | Die Fußballabteilung hat viele Mannschaften. |
| ALTERSKLASSE – MANNSCHAFT („gilt für“) | 1:n | Mehrere Mannschaften in derselben Altersklasse (U15 I, U15 II). |
| SAISON – MANNSCHAFT („gilt für“) | 1:n | Jede Mannschaft wird pro Saison neu gebildet. |
| LIGA – MANNSCHAFT („hat“) | 1:n | In einer Liga spielen viele Mannschaften. |
| VERBAND – LIGA („organisiert“) | 1:n | Ein Verband organisiert viele Ligen. |
| MITGLIED – MANNSCHAFT („spielt in“) | m:n | Viele Spieler pro Mannschaft, ein Spieler auch in mehreren Mannschaften. |
| MITGLIED – MANNSCHAFT („trainiert“) | m:n | Haupt- und Co-Trainer, ein Trainer für mehrere Mannschaften. |
| MANNSCHAFT – SPIEL („bestreitet“) | 1:n | Viele Spiele pro Saison. |
| GEGNER – SPIEL („spielt gegen“) | 1:n | Gegen denselben Gegner wird mehrmals gespielt (Hin- und Rückspiel). |
| SCHIEDSRICHTER – SPIEL („leitet“) | 1:n | Ein Schiedsrichter pfeift viele Spiele, ein Spiel hat einen Hauptschiedsrichter. |
| SPORTSTÄTTE – SPIEL („ist Ort von“) | 1:n | Auf einem Platz finden viele Spiele statt. |
| SPIEL – SPIELEREINSATZ („hat“) | 1:n | In einem Spiel gibt es viele Einsätze. |
| MITGLIED – SPIELEREINSATZ („hat“) | 1:n | Ein Spieler hat über die Saison viele Einsätze. |
| SPIELEREINSATZ – KARTE („bekommt“) | 1:n | Gelb und danach Gelb-Rot im selben Spiel möglich. |
| MANNSCHAFT – TRAINING („hat“) | 1:n | Mehrere feste Trainingszeiten pro Woche. |
| SPORTSTÄTTE – TRAINING („ist Ort von“) | 1:n | In einer Halle trainieren viele Gruppen. |
| TRAINING – TRAININGSEINHEIT („besteht aus“) | 1:n | Aus „jeden Dienstag“ werden viele konkrete Termine. |
| MITGLIED – TRAININGSEINHEIT („ist anwesend bei“) | m:n | Anwesenheitsliste: viele Spieler pro Termin, viele Termine pro Spieler. |
| MITGLIED – VERLETZUNG („hat“) | 1:n | Ein Spieler kann sich mehrmals verletzen. |
| MANNSCHAFT – TURNIER („nimmt teil an“) | m:n | Viele Mannschaften pro Turnier, eine Mannschaft spielt viele Turniere. |
| ABTEILUNG – INVENTAR („besitzt“) | 1:n | Bälle, Tore, Netze gehören einer Abteilung. |
| SPORTSTÄTTE – INVENTAR („lagert“) | 1:n | Material liegt in einem bestimmten Geräteraum. |
| INVENTAR – AUSLEIHE („wird verliehen“) | 1:n | Ein Gegenstand wird mehrmals verliehen. |
| MITGLIED – AUSLEIHE („leiht“) | 1:n | Ein Mitglied leiht mehrmals etwas aus. |
| MANNSCHAFT – TRIKOTSATZ („trägt“) | 1:n | Heim- und Auswärtstrikots. |
| SPONSORINGVERTRAG – TRIKOTSATZ („wirbt auf“) | 1:n | Ein Vertrag kann Werbung auf mehreren Trikotsätzen umfassen, ein Satz hat einen Hauptsponsor. |
| SPORTSTÄTTE – SCHLÜSSEL („hat“) | 1:n | Für eine Halle gibt es mehrere Schlüssel. |
| MITGLIED – SCHLÜSSEL („besitzt“) | 1:n | Ein Trainer kann mehrere Schlüssel haben, jeder Schlüssel ist bei einer Person. |
| SPONSOR – SPONSORINGVERTRAG („schließt“) | 1:n | Verträge werden verlängert oder neu abgeschlossen. |
| ABTEILUNG – SPONSORINGVERTRAG („erhält“) | 1:n | Eine Abteilung kann mehrere Sponsoren haben. |
| ABTEILUNG – BUCHUNG („hat“) | 1:n | Jede Einnahme und Ausgabe wird einer Abteilung zugeordnet. |
| SPORTSTÄTTE – VERANSTALTUNG („ist Ort von“) | 1:n | Viele Feste auf demselben Gelände. |
| MITGLIED – VERANSTALTUNG („besucht“) | m:n | Viele Besucher, viele Veranstaltungen. |
| MITGLIED – NEWSBEITRAG („schreibt“) | 1:n | Ein Mitglied schreibt viele Beiträge für die Website. |
| SPIEL – FAHRGEMEINSCHAFT („hat“) | 1:n | Zu einem Auswärtsspiel fahren mehrere Autos. |
| MITGLIED – FAHRGEMEINSCHAFT („fährt“) | 1:n | Jede Fahrgemeinschaft hat einen Fahrer. |
| MITGLIED – FAHRGEMEINSCHAFT („fährt mit in“) | m:n | Mehrere Mitfahrer pro Auto, ein Mitglied fährt bei vielen Spielen mit. |

## Teil 3: Prüfung auf Redundanzen und Inkonsistenzen

### Gefunden und behoben
| # | Problem | Art | Lösung |
|---|---|---|---|
| 1 | SPIEL.**ToreEigene** und SPIELEREINSATZ.**Tore** speichern dieselben Tore doppelt. Die Summe kann abweichen. | Redundanz | ToreEigene gestrichen. Eigene Tore = Summe der Tore aller Einsätze + **EigentoreGegner** (neu). |
| 2 | SPIEL.**Heimspiel** ergibt sich daraus, ob das Spiel auf einer vereinseigenen Sportstätte stattfindet. | Redundanz | Heimspiel gestrichen, dafür SPORTSTÄTTE.**Vereinseigen** (ja/nein). Damit ist auch klar, dass SPORTSTÄTTE fremde Plätze für Auswärtsspiele enthalten darf. |
| 3 | SPIELEREINSATZ.**Startelf** ergibt sich aus der Einwechselminute (leer = von Anfang an). | Redundanz | Startelf gestrichen. |
| 4 | HELFERDIENST.**Datum** steht schon in der zugehörigen VERANSTALTUNG. | Redundanz | Datum gestrichen. |
| 5 | ALTERSKLASSE mit **JahrgangVon/JahrgangBis**: Die Jahrgänge der U15 ändern sich jede Saison. Alte Daten wären danach falsch. | Inkonsistenz | Ersetzt durch **Altersgrenze** (z. B. 15 = unter 15 Jahren). Die gilt jedes Jahr. |
| 6 | AUSLEIHE ohne **Menge**: Bei INVENTAR mit Anzahl=20 sieht man nicht, wie viele Bälle verliehen sind. | Inkonsistenz | Attribut Menge ergänzt. |
| 7 | SPONSOR – TRIKOTSATZ direkt verbunden: Ein Sponsor könnte auf dem Trikot stehen, obwohl sein Vertrag abgelaufen ist. | Inkonsistenz | Beziehung geht jetzt von **SPONSORINGVERTRAG** zu TRIKOTSATZ. |

### Bewusst so gelassen (mit Regel)
Diese Punkte lassen sich im semantischen Modell nicht ganz verhindern. Dafür gelten Regeln (Integritätsbedingungen = Regeln, die die Daten immer erfüllen müssen):

- **ZAHLUNG und BUCHUNG:** Mitgliedsbeiträge stehen nur in ZAHLUNG. BUCHUNG enthält alle *anderen* Einnahmen und Ausgaben. Sonst würde jeder Beitrag doppelt gezählt.
- **BEITRAGSART und Alter:** Das Alter eines Mitglieds muss zwischen Mindest- und Höchstalter seiner Beitragsart liegen.
- **ABTEILUNG „ist in“ und MANNSCHAFT „spielt in“:** Wer in einer Mannschaft spielt, muss auch in deren Abteilung sein. Die Beziehung „ist in“ bleibt trotzdem, weil es Mitglieder ohne Mannschaft gibt (z. B. Tennis, Freizeitsport).
- **SPIELEREINSATZ:** Ein Mitglied darf nur bei Spielen einer Mannschaft eingesetzt werden, in der es spielt.
- **TRAININGSEINHEIT:** Das Datum passt normalerweise zum Wochentag des TRAININGS. Abweichungen sind erlaubt (verlegtes Training).
- **FAHRGEMEINSCHAFT:** Der Fahrer darf nicht gleichzeitig als Mitfahrer eingetragen sein, und es darf nicht mehr Mitfahrer als Sitzplätze geben.
- **Personen außerhalb von MITGLIED:** ERZIEHUNGSBERECHTIGTER, NOTFALLKONTAKT und SCHIEDSRICHTER können in Wirklichkeit auch Mitglieder sein. Dann stehen Name und Telefon doppelt in der Datenbank. Die saubere Lösung wäre eine gemeinsame Klasse PERSON. Das ist für ein Schulmodell aber deutlich komplizierter.
- **VORSTANDSAMT:** Jede Amtszeit ist ein eigenes Objekt, deshalb wiederholt sich die Bezeichnung („Kassenwart“). Ganz sauber wären zwei Klassen AMT und AMTSZEIT.
- **MANNSCHAFT – TURNIER (m:n):** Die Platzierung gehört zur Teilnahme, nicht zum Turnier oder zur Mannschaft. Im Modell gibt es dafür noch keinen Platz. Lösung wäre eine Klasse TURNIERTEILNAHME (wie SPIELEREINSATZ).
