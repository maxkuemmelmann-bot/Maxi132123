# Projektwissen: Informatik – Datenbanken (Semantisches Modell → Tabellen)

Diese Datei fasst alles aus einem früheren Chat zusammen. Sie ist als Wissensdatei für ein Claude-Projekt gedacht.

---

## 1. Hintergrund

- Schüler/in, Informatikunterricht, Thema **Datenbanken**.
- Die Aufgaben stehen auf einem **Miro-Board** der Lehrkraft. Claude kann das Board nicht öffnen (Seite gesperrt bzw. nur mit JavaScript lesbar). → Aufgaben immer als **Screenshot oder Text** schicken.
- Diagramme werden mit **app.diagrams.net** (draw.io) erstellt. Tabellen werden in **Excel** angelegt.
- Antworten bitte auf Deutsch, kurz, mit Struktur. Fachbegriffe kurz in einfachen Worten erklären.

---

## 2. Aufgabe vom Miro-Board (semantisches Modell)

> Entwickelt ein semantisches Modell eurer Datenbank. Geht dabei wie folgt vor:
> 1. Modelliert ausgehend von eurem Use-Case-Diagramm (Aufgabe „Was genau?“) notwendige Klassen und deren Attribute (**ca. drei bis sechs Klassen, modelliert nicht zu komplex**). Achtet dabei bereits auf mögliche **Redundanzen und Inkonsistenzen** (wie z. B. Alter und Geburtsdatum). Überlegt euch bei jeder Klasse, wie genau ein konkretes Objekt dieser Klasse „aussieht“. Verwendet app.diagrams.net. (45 min)
> 2. Bestimmt die **Beziehungen** zwischen euren Klassen und ergänzt diese im Diagramm. Notiert **Begründungen für die Kardinalitäten**. (45 min)
> Ladet am Ende euren ersten Entwurf als Screenshot in das vorgesehene Feld.

---

## 3. Konventionen der Lehrkraft

### Darstellung im semantischen Modell
- **Klassen** werden als **Rechtecke** dargestellt.
- Der **Klassenbezeichner** wird **immer in GROSSBUCHSTABEN** geschrieben (z. B. `PERSON`).
- Unter dem Namen stehen die **Attribute**.
- Der **Primärschlüssel** ist ein Attribut, dessen Wert alle Objekte der Klasse eindeutig unterscheidet (z. B. `P_ID`). Er wird **unterstrichen**.
- **Objekte** sind konkrete, reale Dinge. Sie werden als **Rechtecke mit abgerundeten Ecken** dargestellt, z. B. `P38: PERSON` mit `ID=38, Vorname="Isolde", Nachname="Maduschen"`. Dabei werden die Attribute durch konkrete **Attributwerte** ersetzt.

### Kardinalitäten (so definiert die Lehrkraft)
- **1:1** – Ein Objekt von KLASSE1 hat eine Beziehung zu maximal einem Objekt der KLASSE2. Das gilt auch umgekehrt.
- **1:n** – Ein Objekt aus KLASSE1 kann eine Beziehung zu einem oder mehreren Objekten der KLASSE2 haben. Ein Objekt der KLASSE2 hat eine Beziehung zu maximal einem Objekt der KLASSE1.
- **m:n** – Ein Objekt der KLASSE1 kann eine Beziehung zu einem oder mehreren Objekten der KLASSE2 haben. Das Gleiche gilt auch umgekehrt.
- Eine Beziehung kann **eigene Attribute** haben. Sie stehen in einem Kasten, der gestrichelt mit der Beziehungslinie verbunden ist (z. B. `Eintrittsdatum` bei „istMitgliedVon“).

### Vom Modell zu Tabellen (Folie „Überblick“)
- **Schritt 1: Klassen zu Tabellen.** Jede Klasse wird eine Tabelle. Der Tabellenname steht über der Tabelle, die Attribute stehen in der hellblauen Kopfzeile, der Primärschlüssel ist unterstrichen. Darunter kommen eine Beispielzeile und leere Zeilen.
  - Beispiel der Lehrkraft: `ABTEILUNG` → `Sport_ID | Sportart | Kategorie | Beitrag` → `1 | Fußball | Ballsport | 150,00`
- **Schritt 2: 1:n-Beziehungen.** Der Primärschlüssel der **1-Seite** wird als **Fremdschlüssel** in die Tabelle der **n-Seite** eingetragen. Fremdschlüssel sind auf der Folie **gestrichelt unterstrichen**.
  - Beispiel: PERSON n : 1 ORT („wohntIn“) → `Ort_ID` kommt in die Tabelle PERSON.
- **Schritt 3: m:n-Beziehungen.** Es entsteht eine **eigene Tabelle** aus den beiden Primärschlüsseln. Attribute der Beziehung kommen mit in diese Tabelle.
  - Beispiel: ABTEILUNG m:n PERSON („istMitgliedVon“) → Tabelle `Sport_ID | M_ID`.

**Fachbegriffe:**
- **Primärschlüssel** = ID, die jede Zeile eindeutig macht.
- **Fremdschlüssel** = Spalte, die auf die ID einer anderen Tabelle zeigt.
- **Redundanz** = dieselbe Information ist doppelt gespeichert.
- **Inkonsistenz** = gespeicherte Daten widersprechen sich.

---

## 4. Aktuelles Projekt: Tennisclub-Datenbank TC Bamberg

### Semantisches Modell (eigener Entwurf)

| Klasse | Attribute (Primärschlüssel zuerst) |
|---|---|
| MITGLIED | ID_M, Vorname, Nachname, Geburtsdatum, Straße, PLZ, Ort, Telefon, E-Mail, Eintrittsdatum, Mitgliedsart, Funktion |
| BEITRAG | ID_B, Jahr, Betrag, Fälligkeitsdatum, bezahlt, Zahlungsdatum |
| AUFGABE | ID_A, Bezeichnung, Beschreibung, Fälligkeitsdatum, erledigt |
| PLATZ | ID_P, Platznummer, Belag, Flutlicht, Halle |
| TRAINING | ID_T, Bezeichnung, Wochentag, Beginn, Ende |
| MANNSCHAFT | ID_Ma, Bezeichnung, Altersklasse, Liga, Saison |

### Beziehungen

| Beziehung | Kardinalität | Bemerkung |
|---|---|---|
| MITGLIED – BEITRAG „zahlt“ | 1 : n | |
| MITGLIED – AUFGABE „übernimmt“ | 1 : n | |
| MITGLIED – PLATZ „bucht“ | m : n | Attribute der Beziehung: Datum, Beginn, Ende |
| MITGLIED – MANNSCHAFT „spieltIn“ | m : n | |
| MITGLIED – TRAINING „leitet“ | 1 : n | |
| MANNSCHAFT – TRAINING „hat“ | 1 : n | |
| PLATZ – TRAINING „findetStattAuf“ | 1 : n | |
| ~~MITGLIED – MANNSCHAFT „führt“~~ | ~~1 : 1~~ | **entfernt** (einzige 1:1-Beziehung). Muss im draw.io-Diagramm noch gelöscht werden. Mannschaftsführer kann über das Attribut „Funktion“ eingetragen werden. |

### Tabellen nach Schritt 1–3 (Stand der Excel-Datei)

Legende: **fett + unterstrichen = Primärschlüssel**, *doppelt unterstrichen = Fremdschlüssel* (in Excel gibt es keine gestrichelte Unterstreichung).

| Tabelle | Spalten | Woher |
|---|---|---|
| MITGLIED | **ID_M**, Vorname, Nachname, Geburtsdatum, Straße, PLZ, Ort, Telefon, E-Mail, Eintrittsdatum, Mitgliedsart, Funktion | Schritt 1 |
| BEITRAG | **ID_B**, Jahr, Betrag, Fälligkeitsdatum, bezahlt, Zahlungsdatum, *ID_M* | Schritt 1 + 2 („zahlt“) |
| AUFGABE | **ID_A**, Bezeichnung, Beschreibung, Fälligkeitsdatum, erledigt, *ID_M* | Schritt 1 + 2 („übernimmt“) |
| PLATZ | **ID_P**, Platznummer, Belag, Flutlicht, Halle | Schritt 1 |
| TRAINING | **ID_T**, Bezeichnung, Wochentag, Beginn, Ende, *ID_M*, *ID_Ma*, *ID_P* | Schritt 1 + 2 („leitet“, „hat“, „findetStattAuf“) |
| MANNSCHAFT | **ID_Ma**, Bezeichnung, Altersklasse, Liga, Saison | Schritt 1 |
| BUCHT | ***ID_M***, ***ID_P***, **Datum**, **Beginn**, Ende | Schritt 3 („bucht“) |
| SPIELT_IN | ***ID_M***, ***ID_Ma*** | Schritt 3 („spieltIn“) |

**Beispielzeilen** (alle Fremdschlüssel zeigen auf ID 1, damit die Daten zusammenpassen):
- MITGLIED: `1 | Lukas | Hofmann | 12.04.1985 | Luitpoldstraße 14 | 96052 | Bamberg | 0951 123456 | l.hofmann@mail.de | 01.03.2010 | Erwachsener | 1. Vorsitzender`
- BEITRAG: `1 | 2026 | 180,00 | 31.03.2026 | ja | 02.03.2026 | 1`
- AUFGABE: `1 | Plätze abziehen | Sandplätze nach dem Training abziehen | 10.05.2026 | nein | 1`
- PLATZ: `1 | 1 | Sand | ja | nein`
- TRAINING: `1 | Herrentraining | Montag | 18:00 | 20:00 | 1 | 1 | 1`
- MANNSCHAFT: `1 | Herren I | Herren | Landesliga | 2026`
- BUCHT: `1 | 1 | 02.05.2026 | 10:00 | 11:00`
- SPIELT_IN: `1 | 1`

Format der Excel-Datei: ein Blatt pro Tabelle, Tabellenname als Überschrift, hellblaue Kopfzeile, eine Beispielzeile und 8 leere Zeilen, Schrift Arial, **kein Text unter den Tabellen**.

### Entscheidungen und Begründungen
- **Kein Attribut „gebucht (ja/nein)“ bei PLATZ.** Ob ein Platz belegt ist, hängt von der Zeit ab und ergibt sich aus der Beziehung „bucht“ (Datum, Beginn, Ende). Ein eigenes Attribut wäre redundant und könnte sich mit den Buchungen widersprechen.
- **Primärschlüssel von BUCHT = ID_M + ID_P + Datum + Beginn.** Mit nur ID_M + ID_P könnte ein Mitglied denselben Platz nur ein einziges Mal buchen.
- **Fremdschlüssel immer auf die n-Seite.** Ein Mitglied hat viele Beiträge, also steht ID_M in BEITRAG (nicht ID_B in MITGLIED).

### Offene Hinweise zum Modell (noch nicht geändert)
- **BEITRAG.bezahlt ist redundant.** Das ergibt sich schon aus Zahlungsdatum (leer = nicht bezahlt).
- **MITGLIED.Funktion überschneidet sich mit den Beziehungen.** Ob jemand Trainer ist, steht schon in „leitet“. Widersprüche sind möglich.
- **PLZ und Ort stehen direkt in MITGLIED.** Sauberer wäre eine eigene Klasse ORT (Ort_ID, PLZ, Ortsname), wie im Beispiel der Lehrkraft (PERSON n : 1 ORT „wohntIn“).

---

## 5. Früheres Übungsbeispiel: Sportverein

Dieses Beispiel ist im Chat entstanden, **bevor** das eigentliche Thema Tennisclub feststand. Es gibt drei Versionen:

### Kleines Modell (passt zur Aufgabe: 5 Klassen)
- SPORTART (ID, Bezeichnung, Monatsbeitrag)
- MANNSCHAFT (ID, Name, Altersklasse, Liga)
- TRAINER (ID, Vorname, Nachname, Telefon, E-Mail, Lizenzstufe)
- MITGLIED (ID, Vorname, Nachname, Geburtsdatum, Straße, Hausnummer, PLZ, Ort, E-Mail, Eintrittsdatum)
- SPIEL (ID, Datum, Uhrzeit, Gegner, Heimspiel, ToreEigene, ToreGegner)
- Beziehungen:
  - SPORTART 1:n MANNSCHAFT
  - TRAINER 1:n MANNSCHAFT
  - MANNSCHAFT m:n MITGLIED
  - MANNSCHAFT 1:n SPIEL

### Großes Modell (15 Klassen, 19 Beziehungen)
- Trainer sind hier Mitglieder (keine eigene Klasse TRAINER, damit keine Person doppelt gespeichert ist).
- Neue Klassen: BEITRAGSART, ZAHLUNG, LIZENZ, VORSTANDSAMT, ERZIEHUNGSBERECHTIGTER, ABTEILUNG, LIGA, SPONSOR, SPORTSTÄTTE, TRAINING, INVENTAR, VERANSTALTUNG.
- Enthält alle drei Kardinalitäten (1:1 Abteilung „wird geleitet von“ Mitglied).

### Riesiges Modell (43 Klassen, 61 Beziehungen)
- Mit ORT, NOTFALLKONTAKT, BANKVERBINDUNG, MAHNUNG, EHRUNG, ATTEST, SPIELERPASS, FORTBILDUNG, HELFERDIENST, MITGLIEDERVERSAMMLUNG, BESCHLUSS, SAISON, ALTERSKLASSE, VERBAND, GEGNER, SCHIEDSRICHTER, SPIELEREINSATZ, KARTE, TRAININGSEINHEIT, VERLETZUNG, TURNIER, AUSLEIHE, TRIKOTSATZ, SCHLÜSSEL, SPONSORINGVERTRAG, BUCHUNG, NEWSBEITRAG, FAHRGEMEINSCHAFT.
- **Bei der Prüfung behoben:**
  1. ToreEigene war doppelt zu Tore pro Einsatz gespeichert.
  2. Heimspiel ergibt sich aus Sportstätte.Vereinseigen.
  3. Startelf ergibt sich aus der Einwechselminute.
  4. Datum stand bei HELFERDIENST doppelt zur VERANSTALTUNG.
  5. JahrgangVon/Bis wechselte jede Saison, ersetzt durch Altersgrenze.
  6. Bei AUSLEIHE fehlte die Menge.
  7. Der Sponsor auf dem Trikot hängt jetzt am Vertrag statt direkt am Sponsor.
- **Ehrlicher Hinweis:** Die Aufgabe verlangt ca. 3–6 Klassen. Das große und das riesige Modell sind nur Zusatz, nicht zur Abgabe gedacht.

---

## 6. Allgemeine Regeln gegen Redundanz und Inkonsistenz (gesammelt)

- **Geburtsdatum statt Alter** speichern. Das Alter lässt sich berechnen.
- **Nichts speichern, was man ausrechnen kann:**
  - Summen, Anzahlen, Ergebnisse
  - „bezahlt ja/nein“, wenn es ein Zahlungsdatum gibt
  - „gebucht ja/nein“, wenn es Buchungen gibt
- **Gleiche Angaben nicht an mehreren Stellen speichern** (z. B. PLZ + Ort → eigene Klasse ORT, Beitrag in einer Tarif-Klasse statt bei jedem Mitglied).
- **Eine Person nur einmal speichern.** Rollen wie Trainer oder Mannschaftsführer ergeben sich aus Beziehungen, nicht aus einer zweiten Klasse mit denselben Personendaten.
- **Werte, die sich jedes Jahr ändern** (z. B. Jahrgänge einer Altersklasse), sind ein Inkonsistenz-Risiko. Besser zeitlose Werte speichern (z. B. Altersgrenze).

---

## 7. Dateien (Repo `Maxi132123`, Branch `claude/pensive-einstein-8x5d84`)

| Datei | Inhalt |
|---|---|
| `tennisclub/tennisclub-klassen-zu-tabellen.xlsx` | **Aktuell:** Tennisclub-Tabellen nach Schritt 1–3 im Stil der Folie |
| `tennisclub/tennisclub-tabellen.xlsx` | Veraltet (enthält noch die 1:1-Beziehung „führt“) |
| `semantisches-modell/sportverein.*` | Kleines Sportverein-Modell (.drawio, .png, Begründungen) |
| `semantisches-modell/sportverein-gross.*` | Großes Sportverein-Modell |
| `semantisches-modell/sportverein-riesig.*` | Riesiges Sportverein-Modell inkl. Prüfung (Teil 3 der Begründungen) |

---

## 8. Wahrscheinlich nächste Schritte

- Die Linie „führt“ im draw.io-Diagramm des Tennisclubs löschen.
- Eventuell ORT als eigene Klasse auslagern und „bezahlt“ streichen (siehe offene Hinweise).
- Danach vermutlich: Tabellen in einem Datenbankprogramm anlegen bzw. SQL-Abfragen.
