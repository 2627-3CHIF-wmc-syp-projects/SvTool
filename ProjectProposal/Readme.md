# SV-Wahltool

Schüler:innen wählen ihre Schülervertretung digital, anonym und mit Ergebnis in wenigen Minuten.

## 1. Ausgangssituation

### 1.1. Ist-Situation

An der HTL Leonding wählen jedes Jahr alle Schüler:innen die Schulsprecher:in, jede Fachabteilung zusätzlich ihre Abteilungssprecher:in. Auf Papier-Stimmzetteln reiht man bis zu sechs Kandidat:innen (Platz 1 = 6 Punkte, Platz 2 = 5 Punkte usw.). Die Wahlkommission zählt per Hand aus und verkündet das Ergebnis per Gruppennachricht.

### 1.2. Verbesserungspotenziale

- **Aufwändige, fehleranfällige Auszählung:** Bei rund 1000 Schüler:innen fallen bis zu 12 000 Einträge an. Bei ca. 5 s pro Eintrag sind das rund 17 h Zählarbeit, mit Kontrolle über 30 Personenstunden; schon 0,5 % Fehlerquote ergibt ca. 60 falsche Einträge.
- **Wenig Information:** Wahlprogramme sind auf Plakate und Online-Beiträge verstreut.
- **Begrenzte Beteiligung:** Wer am Wahltag fehlt, kann nicht wählen.

### 1.3. Stakeholder

| Stakeholder    | intern / extern | Interesse                                             |
| -------------- | --------------- | ----------------------------------------------------- |
| Schüler:innen  | intern          | Schnell und anonym wählen; Kandidat:innen vergleichen |
| Kandidat:innen | intern          | Sich fair präsentieren                                |
| Wahlkommission | intern          | Wenig Aufwand; korrektes Ergebnis                     |
| Schulleitung   | intern          | Datenschutz; erlaubt die Testwahl                     |
| Schul-IT       | intern          | Login über Schulaccounts; sicherer Betrieb            |
| Eltern         | extern          | Schutz der Daten ihrer Kinder                         |

## 2. Zielsetzung

### 2.1. Ziele

Schüler:innen melden sich mit dem Schulaccount an, vergleichen Profile und Wahlprogramme und reihen bis zu sechs Kandidat:innen. Das System verhindert Doppelwahlen, ohne zu speichern, wer wen gewählt hat, und zählt automatisch aus. Ergebnis ist ein in einer **Testwahl** erprobtes System.

![Mindmap SV-Wahltool](../docs/mindmap.png)

- **Zugang & Stimmabgabe:** Schulaccount-Login, digitale und anonyme Stimmabgabe, Schutz vor Doppelwahl
- **Kandidaten & Kommunikation:** Kandidatenprofil, Fragen an Kandidat:innen
- **Wahlprogramme:** digitales Wahlprogramm, Hauptpunkte auf einen Blick
- **Organisation:** Wahlzeitraum festlegen, Kandidaturen verwalten
- **Wahlergebnisse:** automatische Auszählung, Ergebnisanzeige
- **Risiken & Annahmen:** Anonymität trotz Login, DSGVO bei Minderjährigen

| Ziel                                        | Art           | Stakeholder                   | Erfolgskriterium                                                                                   |
| ------------------------------------------- | ------------- | ----------------------------- | -------------------------------------------------------------------------------------------------- |
| Gereihte Stimme im Wahlzeitraum abgeben     | Ergebnisziel  | Schüler:innen                 | 9 von 10 Testpersonen wählen ohne Hilfe in unter 2 Minuten; außerhalb des Wahlzeitraums abgelehnt. |
| Nur einmal pro Wahl wählen                  | Ergebnisziel  | Wahlkommission                | Alle zweiten Versuche von 30 Testaccounts werden abgelehnt.                                        |
| Stimme bleibt anonym                        | Ergebnisziel  | Schüler:innen, Schulleitung   | Mit vollem Datenzugriff lässt sich keine Stimme einem Account zuordnen.                            |
| Abteilungswahl nur in der eigenen Abteilung | Ergebnisziel  | Wahlkommission                | Stimmversuche aus fremden Abteilungen werden abgelehnt.                                            |
| Automatische Auszählung                     | Ergebnisziel  | Wahlkommission                | Ergebnis nach max. 5 Minuten sichtbar; stimmt mit Nachzählung und Lasttest (1000 Stimmen) überein. |
| Kandidatenprofile mit Wahlprogramm          | Ergebnisziel  | Kandidat:innen                | 3 Test-Kandidat:innen legen ihr Profil ohne Hilfe an.                                              |
| _Kann:_ Fragen an Kandidat:innen            | Ergebnisziel  | Schüler:innen, Kandidat:innen | Nur beantwortete Fragen sind sichtbar; gemeldete Fragen landen bei der Wahlkommission.             |
| Testwahl durchführen                        | Vorgehensziel | Schulleitung                  | Testwahl mit einer Klasse; Testbericht bewertet jedes Kriterium.                                   |

### 2.2. Nicht-Ziele

- Kein Einsatz bei einer offiziellen SV-Wahl; darüber entscheidet die Schulleitung nach Projektende.
- Keine Klassensprecher-, Landes- oder Bundesschülervertretungswahlen, kein allgemeines Umfragetool.
- Kein Chat, keine native App, keine eigenen Benutzerkonten.

## 3. Chancen und Risiken

Das Tool erspart die händische Auszählung, schützt das Wahlgeheimnis und gibt allen Kandidat:innen gleich viel Platz. Ein echter Einsatz ist wegen offener Rechts- und Datenschutzfragen unrealistisch, daher gilt das Projekt mit einer erfolgreichen Testwahl als gelungen.

| Risiko                         | Gegenmaßnahme                                                    |
| ------------------------------ | ---------------------------------------------------------------- |
| Anonymität wird verletzt       | „Hat gewählt“ und Stimme getrennt speichern, ohne Verknüpfung    |
| Missbrauch der Fragen-Funktion | Nur beantwortete Fragen veröffentlichen; Meldefunktion           |
| Fotos von Minderjährigen       | Foto optional, nur mit Einwilligung; Löschung nach der Wahl      |
| Mehrfachstimmen                | Nur Schulaccount; eine Stimme pro Account in der Datenbank       |

| Annahme (Klärung bis 18.12.2026)                     | Quelle                                                           |
| ---------------------------------------------------- | ---------------------------------------------------------------- |
| Schulleitung erlaubt eine Testwahl                   | Schriftliche Anfrage an die Schulleitung                         |
| Login mit Schulaccount liefert auch die Abteilung    | Microsoft 365 nutzt bereits Schulaccounts; Anfrage an Schul-IT   |
| System darf kostenlos auf einem Schulserver laufen   | Schriftliche Anfrage an die Schul-IT                             |
| Datenverarbeitung bei Datenminimierung zulässig      | Art. 5 Abs. 1 lit. c DSGVO; Datenschutzbeauftragte:r der Schule  |

## 4. Planung

**Team:** Jakob Stieger, Lukas Auer, Fabian Vallant, Timo Quass – keine Kosten.

| Meilenstein                                        | Datum      | Verantwortlich | Aufwand (h) |
| -------------------------------------------------- | ---------- | -------------- | ----------- |
| Antrag genehmigt; offene Fragen geklärt            | 18.12.2026 | Jakob Stieger  | 5–8         |
| Login mit Schulaccount, Abteilung wird erkannt     | 29.01.2027 | Lukas Auer     | 25–35       |
| Wahlzeitraum und Kandidaturen verwaltbar           | 19.02.2027 | Jakob Stieger  | 15–20       |
| Kandidatenprofile mit Wahlprogramm                 | 19.03.2027 | Fabian Vallant | 20–25       |
| Gereihte Stimmabgabe; Doppelwahl wird abgelehnt    | 16.04.2027 | Timo Quass     | 25–30       |
| Auszählung und Ergebnisanzeige; Lasttest bestanden | 30.04.2027 | Lukas Auer     | 15–25       |
| _Kann:_ Fragen-Funktion                            | 07.05.2027 | Fabian Vallant | 15–20       |
| Testwahl durchgeführt; Testbericht liegt vor       | 21.05.2027 | Jakob Stieger  | 10–15       |

## 5. Technologie

| Bereich   | Wahl                                    | Begründung                                         |
| --------- | --------------------------------------- | -------------------------------------------------- |
| Plattform | Responsive Webanwendung                 | Ohne Installation auf Smartphone und Schul-PC      |
| Frontend  | Angular                                 | Routing, HTTP-Client und Formular-Validierung      |
| Backend   | NestJS (TypeScript)                     | Wahlregeln am Server; gleiche Sprache wie Frontend |
| Datenbank | SQLite                                  | Kein eigener Server; Transaktionen                 |
| Login     | OpenID Connect mit Schul-Microsoft-365  | Bestehende Accounts, keine eigenen Passwörter      |
| Betrieb   | Docker am Schulserver                   | Einfache Installation für die IT                   |
