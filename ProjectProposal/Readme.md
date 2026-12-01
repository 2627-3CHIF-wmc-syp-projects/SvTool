# SV-Wahltool

Schüler:innen wählen ihre Schülervertretung digital, anonym und mit Ergebnis in wenigen Minuten.

## 1. Ausgangssituation

### 1.1. Ist-Situation

An der HTL Leonding wählen jedes Jahr alle Schüler:innen die Schulsprecher:in und deren Stellvertreter:innen, die Schüler:innen jeder Fachabteilung zusätzlich ihre Abteilungssprecher:in (§ 59a Abs. 2 SchUG). Organisiert wird die Wahl von der Schülervertretung und der betreuenden Lehrperson (Wahlkommission).

Am Wahltag teilen die Klassensprecher:innen Stimmzettel aus. Jede:r Schüler:in reiht bis zu sechs Kandidat:innen; Platz 1 bekommt 6 Punkte, Platz 2 bekommt 5 Punkte usw. Die Klassensprecher:innen sammeln die Zettel ein, die Wahlkommission zählt per Hand aus, und das Ergebnis wird per Gruppennachricht verkündet. Die Wahlprogramme der Kandidat:innen sind auf Plakate und Online-Beiträge verteilt.

### 1.2. Verbesserungspotenziale

- **Aufwändige und fehleranfällige Auszählung:** Bei rund 1000 Schüler:innen mit je bis zu 6 Reihungen fallen pro Wahl bis zu 6000 Einträge an, mit der Abteilungssprecherwahl bis zu 12 000. Wenn das Ablesen, Umrechnen in Punkte und Eintragen pro Eintrag ca. 5 Sekunden dauert, sind das rund 17 Stunden reine Zählarbeit (12 000 × 5 s ≈ 16,7 h). Wenn eine zweite Person kontrolliert, sind es über 30 Personenstunden. Schon bei einer Fehlerquote von 0,5 % wären etwa 60 Einträge falsch übertragen. *(Schätzung; die Werte werden beim ersten Meilenstein mit der Wahlkommission abgeglichen.)*
- **Wenig Information:** Wer die Vorstellung verpasst, kann die Kandidat:innen kaum vergleichen.
- **Begrenzte Beteiligung:** Wer am Wahltag fehlt, kann nicht wählen.

### 1.3. Stakeholder

| Stakeholder             | intern / extern | Interesse                                                                |
| ----------------------- | --------------- | ------------------------------------------------------------------------ |
| Schüler:innen           | intern          | Schnell und anonym wählen; Kandidat:innen vergleichen                    |
| Kandidat:innen          | intern          | Sich fair präsentieren; vor beleidigenden Fragen geschützt sein          |
| Wahlkommission          | intern          | Wenig Aufwand; korrektes Ergebnis                                        |
| Schulleitung            | intern          | Datenschutz; erlaubt die Testwahl; entscheidet über einen echten Einsatz |
| Schul-IT-Administration | intern          | Login über Schulaccounts; sicherer Betrieb                               |
| Eltern                  | extern          | Daten ihrer minderjährigen Kinder sind geschützt                         |
| SYP-Lehrkraft           | intern          | Realistisches, termingerechtes Projekt mit nachvollziehbar überprüfbaren Ergebnissen |

## 2. Zielsetzung

### 2.1. Ziele

Schüler:innen melden sich mit dem Schulaccount an, lesen Profile und Wahlprogramme und reihen bis zu sechs Kandidat:innen – für die Schulsprecherwahl und für ihre eigene Abteilung. Das System verhindert Doppelwahlen, ohne zu speichern, wer wen gewählt hat, und zählt automatisch aus. Ergebnis des Projekts ist ein in einer **Testwahl** erprobtes System.

![Mindmap SV-Wahltool](docs/Mindmap.png)

Die Zweige der Mindmap:

- **Zugang & Stimmabgabe:** Anmeldung mit Schulaccount, digitale Stimmabgabe, anonyme Stimmabgabe, Schutz vor Doppelwahl
- **Kandidaten & Kommunikation:** individuelles Kandidatenprofil, Fragen an Kandidat:innen
- **Wahlprogramme:** digitales Wahlprogramm, Hauptpunkte auf einen Blick
- **Organisation:** Wahlzeitraum festlegen, Kandidaturen verwalten
- **Wahlergebnisse:** automatische Auszählung, Ergebnisanzeige
- **Risiken & Annahmen:** Anonymität trotz Login (Wahlvermerk und Stimme getrennt speichern), DSGVO: Daten Minderjähriger

| Ziel | Art | Für wen | Erfolgskriterium |
| --- | --- | --- | --- |
| Gereihte Stimme mit dem Schulaccount in einem mehrtägigen Wahlzeitraum abgeben | Ergebnisziel | Schüler:innen | Mindestens 9 von 10 Testpersonen wählen ohne Hilfe in unter 2 Minuten. Stimmversuche vor Beginn und nach Ende des eingestellten Wahlzeitraums werden abgelehnt. |
| Nur einmal pro Wahl wählen | Ergebnisziel | Wahlkommission | Jeder von 30 Testaccounts versucht pro Wahl zweimal zu wählen; alle 30 zweiten Versuche werden abgelehnt, und es werden genau 30 Stimmen pro Wahl gezählt. |
| Stimme bleibt anonym | Ergebnisziel | Schüler:innen, Schulleitung | 30 Testaccounts wählen in bekannter Reihenfolge und zu bekannten Zeitpunkten. Die Lehrperson erhält danach vollen Zugriff auf alle Daten, die das System gespeichert hat, und kann keine einzige Stimme einem Account zuordnen. Wahlkommission und Schüler:innen sehen nur Gesamtergebnisse. |
| Abteilungssprecher:in nur in der eigenen Abteilung wählen | Ergebnisziel | Wahlkommission | 10 Stimmversuche mit Testaccounts aus fremden Abteilungen werden alle abgelehnt. |
| Ergebnis automatisch berechnen und anzeigen | Ergebnisziel | Wahlkommission, Schüler:innen | Das Ergebnis ist spätestens 5 Minuten nach Wahlschluss sichtbar. Es stimmt bei der Testwahl mit einer händischen Nachzählung und beim Lasttest (1000 simulierte Stimmen mit vorab berechnetem Ergebnis) zu 100 % überein. |
| Kandidatenprofile mit Wahlprogramm | Ergebnisziel | Kandidat:innen | 3 von 3 Test-Kandidat:innen legen ihr Profil ohne Hilfe in unter 10 Minuten an. |
| Fragen an Kandidat:innen (Kann-Ziel, siehe Planung) | Ergebnisziel | Schüler:innen, Kandidat:innen | Eine unbeantwortete Testfrage ist für Wählende nicht sichtbar, eine beantwortete schon. Eine gemeldete Frage erscheint bei der Wahlkommission. |
| Testwahl durchführen und auswerten | Vorgehensziel | Schulleitung | Testwahl mit mindestens einer Klasse durchgeführt. Der Testbericht gibt für jedes Erfolgskriterium „erfüllt“ oder „nicht erfüllt“ an. |

Wenn Anonymität und Nachvollziehbarkeit kollidieren, **gewinnt die Anonymität**.

### 2.2. Nicht-Ziele

- Kein Einsatz bei einer offiziellen SV-Wahl und keine Klärung, ob diese digital rechtlich zulässig ist; darüber entscheidet die Schulleitung nach Projektende.
- Keine Klassensprecher-, Landes- oder Bundesschülervertretungswahlen.
- Kein allgemeines Umfragetool.
- Kein Chat, keine Kommentare; Fragen gehen nur an die Kandidat:innen selbst.
- Keine native App und keine eigenen Benutzerkonten.

## 3. Chancen und Risiken

Das Tool würde der Wahlkommission die händische Auszählung ersparen, das Wahlgeheimnis besser schützen und allen Kandidat:innen gleich viel Platz geben. Es könnte jährlich wiederverwendet werden.

**Realistische Einschätzung:** Dass das Tool tatsächlich bei einer offiziellen SV-Wahl eingeführt wird, ist sehr unrealistisch. Ob eine digitale SV-Wahl rechtlich zulässig ist, ist offen. Dazu kommen Datenschutzfragen bei Minderjährigen, der Betrieb auf der Schul-IT und eine nötige Zustimmung der Schulleitung, die das Team nicht beeinflussen kann. Das Projekt ist deshalb erfolgreich, wenn ein funktionierender Prototyp in einer Testwahl erprobt wurde, nicht erst bei einem echten Einsatz.

| Risiko                                                        | Gegenmaßnahme                                                                            |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Anonymität wird verletzt                                      | „Hat gewählt“ und Stimme getrennt speichern, ohne gemeinsamen Schlüssel oder Zeitstempel |
| Missbrauch der Fragen-Funktion                                | Nur beantwortete Fragen werden veröffentlicht; Meldefunktion an die Wahlkommission       |
| Fotos von Minderjährigen ohne Einwilligung                    | Foto optional, nur nach Einwilligung; Löschung nach der Wahl                             |
| Testwahl mit einer Klasse zeigt keine Last von 1000 Wählenden | Lasttest mit 1000 simulierten Stimmen                                                    |
| Manipulation, z. B. Mehrfachstimmen                           | Nur Schulaccount; eine Stimme pro Account in der Datenbank erzwungen; HTTPS              |

| Annahme                                                                    | Quelle                                       | Wer bestätigt  |
| -------------------------------------------------------------------------- | -------------------------------------------- | -------------- |
| Die Schulleitung erlaubt eine Testwahl mit einer Klasse.                   | Schriftliche Anfrage an die Schulleitung; Antwort bis 18.12.2026 (Meilenstein 1) | Schulleitung |
| Login mit Schulaccount ist möglich, und die Abteilung ist daraus ablesbar. | Schuldienste (z. B. Microsoft 365) nutzen bereits den Schulaccount; Abteilung über Klassen-/Gruppenzugehörigkeit, Anfrage an Schul-IT | Schul-IT |
| Das System darf kostenlos auf einem Schulserver laufen.                    | Schriftliche Anfrage an die Schul-IT; Antwort bis 18.12.2026 (Meilenstein 1) | Schul-IT |
| Die Abteilungssprecherwahl nutzt dasselbe Punktesystem.                    | Stimmzettel und Ablauf der letzten SV-Wahl | Wahlkommission |
| Datenverarbeitung ist zulässig, wenn nur das Nötigste gespeichert wird.    | Grundsatz der Datenminimierung, Art. 5 Abs. 1 lit. c DSGVO; Abstimmung mit der/dem Datenschutzbeauftragten der Schule | Schulleitung, Datenschutzbeauftragte:r |
| Alle Schüler:innen haben Zugang zu einem Smartphone oder Schul-PC mit Browser. | Schulausstattung (EDV-Säle); Rückfrage bei der Wahlkommission | Wahlkommission |

## 4. Planung

**Team:** Jakob Stieger, Lukas Auer, Fabian Vallant, Timo Quass – je 2–3 h pro Woche, keine Kosten.

| Meilenstein (überprüfbares Ergebnis)                                            | Datum      | Verantwortlich | Aufwand (h) |
| ------------------------------------------------------------------------------- | ---------- | -------------- | ----------- |
| Antrag genehmigt; IT-, Datenschutz- und Testwahl-Fragen schriftlich beantwortet | 18.12.2026 | Jakob Stieger  | 5 - 8       |
| Login mit Schulaccount funktioniert, Abteilung wird erkannt                     | 29.01.2027 | Lukas Auer     | 25 - 35     |
| Wahlzeitraum und Kandidaturen sind durch die Wahlkommission verwaltbar          | 19.02.2027 | Jakob Stieger  | 15 - 20     |
| Kandidatenprofile mit Wahlprogramm sind fertig                                  | 19.03.2027 | Fabian Vallant | 20 - 25     |
| Gereihte Stimmabgabe funktioniert; Doppelwahl wird abgelehnt                    | 16.04.2027 | Timo Quass     | 25 - 30     |
| Auszählung und Ergebnisanzeige korrekt; Lasttest bestanden                      | 30.04.2027 | Lukas Auer     | 15 - 25     |
| *Kann:* Fragen-Funktion inkl. Meldefunktion ist fertig                          | 07.05.2027 | Fabian Vallant | 15 - 20     |
| Testwahl mit einer Klasse durchgeführt; Testbericht liegt vor                   | 21.05.2027 | Jakob Stieger  | 10 - 15     |
| **Summe Muss-Umfang**                                                           | 01.12.2026 – 21.05.2027 | ganzes Team | **115 - 158** |
| **Summe inkl. Kann-Umfang**                                                     | 01.12.2026 – 21.05.2027 | ganzes Team | **130 - 178** |

**Abgleich mit der verfügbaren Teamzeit:** Vom 01.12.2026 bis 21.05.2027 sind es rund 24 Wochen. Ohne Weihnachts-, Semester- und Osterferien bleiben etwa 20 Schulwochen. Bei 4 Personen × 2–3 h × 20 Wochen stehen **160–240 h** zur Verfügung.

- **Ungünstiger Fall (2 h pro Woche, 160 h):** Der Muss-Umfang passt auch bei der oberen Schätzung (158 h). Die Fragen-Funktion wird nur umgesetzt, wenn nach dem Meilenstein am 30.04.2027 noch Zeit übrig ist; sonst entfällt sie, ohne die übrigen Ziele zu gefährden.
- **Günstiger Fall (3 h pro Woche, 240 h):** Auch der Kann-Umfang passt, es bleiben mindestens 60 h Puffer.

Die Aufwände sind Teamstunden: Die verantwortliche Person koordiniert, die Arbeit wird auf mehrere aufgeteilt.

## 5. Technologie

| Bereich   | Wahl                                        | Begründung                                                                                               |
| --------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Zielplattform | Webanwendung im Browser, für Smartphone und PC (responsive) | Läuft ohne Installation auf privaten Smartphones und Schul-PCs; keine App-Store-Veröffentlichung nötig |
| Frontend  | Angular                                     | Komplettes Framework mit Routing, HTTP-Client und Formular-Validierung; die Validierung prüft die Reihung schon vor dem Absenden |
| Backend   | TypeScript mit NestJS                       | Setzt die Wahlregeln am Server durch; gleiche Sprache und Datentypen wie das Frontend                    |
| Datenbank | SQLite                                      | Eine Datei, kein eigener Server; Transaktionen speichern Wahlvermerk und Stimme gemeinsam oder gar nicht |
| Login     | OpenID Connect mit Schul-Microsoft-Accounts | Bestehende Accounts; keine eigenen Passwörter                                                            |
| Betrieb   | Docker am Schulserver                       | Einfache Installation für die IT                                                                         |
