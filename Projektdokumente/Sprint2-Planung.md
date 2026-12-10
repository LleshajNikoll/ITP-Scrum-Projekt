# Sprint 2 – Planung, Review und Retrospektive

**Projekt:** HTL-Verleih · **Stand:** 10. Dezember 2026  
**Sprintziel:** Die Geräteverwaltung kann Ausgabe und Rückgabe erfassen und defekte Geräte für neue Reservierungen sperren.

## Ausgangslage und Kapazität

Sprint 2 umfasst laut Sprintauftrag die User Stories US-03 (Ausgabe, Rückgabe und Zubehör erfassen, 5 SP) und US-04 (defekte Geräte sperren, 3 SP). Zusammen sind das 8 Story Points. Die vorgesehene Umsetzungskapazität beträgt 6 Personenstunden pro Wochensprint (3 Personen × 2 Stunden). Story Points sind relative Schätzwerte und lassen sich nicht direkt in Stunden umrechnen. Die vorhandenen Unterlagen enthalten keine Aufteilung der Stories in Stunden oder bestätigte Team-Velocity; daher ist die zeitliche Passung noch durch das Team zu prüfen. Dieses Projekt plant die Anwendung; es wird nicht programmiert.

## Sprintumfang und Verantwortlichkeiten

| Arbeit | Verantwortlich | Prüft / unterstützt |
|---|---|---|
| US-03 und Prüffall T03 | Edin Tafiloski | Samuel Grasberger |
| US-04 und Prüffall T04 | Samuel Grasberger | Edin Tafiloski |
| Sprintplanung, Prozessabgleich, Dokumentation und Trello/README | Nikoll Lleshaj | gesamtes Team |
| Product Backlog und Abnahmekriterien freigeben | Jürgen Altermüller und Christoph Brandner (Product Owner) | gesamtes Team |

Die Zuständigkeiten sind ein Arbeitsvorschlag zur Sichtbarkeit der Beiträge; jedes Ergebnis wird von einem anderen Teammitglied gegengelesen. Die Product Owner priorisieren und klären fachliche Fragen.

### US-03 – Ausgabe, Rückgabe und Zubehör (5 SP)

Bei der Ausgabe speichert die Geräteverwaltung Inventarnummer, Zeitpunkt, Rückgabedatum, Zustand und mitgegebenes Zubehör. Die ausleihende Person unterschreibt; der Vorgang bleibt bis zur dokumentierten Rückgabe offen. Überfällige Ausleihen sind erkennbar. Bei der Rückgabe wird die Zubehörliste mit dem tatsächlichen Zustand abgeglichen; fehlendes Zubehör oder Schäden werden der richtigen Ausleihe zugeordnet und Rückgabezeit sowie Ergebnis gespeichert. Eine vorhandene Defektsperre bleibt bestehen.

**T03:** Laptop samt Ladegerät ausgeben und Übergabe unterschreiben; Rückgabedatum setzen und nach dessen Ablauf als überfällig erkennen; Laptop ohne Ladegerät zurücknehmen und den Fehlbestand der richtigen Ausleihe zuordnen; vollständige Rückgabe als Kontrollfall abschließen.

### US-04 – Defekte Geräte sperren (3 SP)

Die Geräteverwaltung kann ein Gerät mit Sperrgrund blockieren und nach Prüfung wieder freigeben. Ein gesperrtes Gerät wird bei neuen Anfragen als nicht verfügbar behandelt. Bereits bestätigte künftige Reservierungen werden zur Klärung angezeigt und nicht automatisch storniert.

**T04:** Verfügbaren Beamer mit Sperrgrund blockieren und erneut suchen; prüfen, dass er nicht verfügbar ist und ein bestehender bestätigter Termin zur Klärung angezeigt wird; nach Freigabe Verfügbarkeit unter Berücksichtigung des Termins kontrollieren.

## Entscheidung zu US-07

**Entscheidung für den geplanten Sprintumfang: US-07 wird nicht in Sprint 2 aufgenommen und bleibt im Product Backlog.** US-03 und US-04 bilden das festgelegte Sprintziel und sind mit 8 SP geplant; US-07 umfasst weitere 5 SP und behandelt einen eigenen Bereinigungsablauf. Würde US-07 zusätzlich aufgenommen, müsste dafür Umfang verdrängt und die zeitliche Machbarkeit neu geprüft werden. Da SP keine Stunden sind und keine bestätigte Velocity vorliegt, begründet die Summe allein keine Stundenprognose. US-07 bleibt eine prioritäre Must-Story und ist bei der nächsten Kapazitätsplanung erneut zu prüfen. Der Teamkonsens zur Entscheidung ist in den bereitgestellten Quellen nicht protokolliert und muss im Planning bestätigt werden.

## Geplante Increments und Definition of Done

**Geplantes Increment:** Ein fachlich beschriebener, prüfbarer Ablauf für Ausgabe und Rückgabe samt Zubehör- und Überfälligkeitsnachweis sowie Sperre defekter Geräte mit Anzeige kollidierender bestehender Reservierungen. Die Abnahmekriterien und Prüffälle T03/T04 sind so eindeutig, dass ein übernehmendes Team ohne zusätzliche Grundsatzentscheidung mit der Umsetzung starten kann. Es wird kein Software-Increment programmiert.

**Definition of Done für die Planung:**

- Akzeptanzkriterien sind eindeutig und mit Prüffällen verknüpft.
- Normalfall, Fehlerfall und Auswirkungen auf bestehende Reservierungen sind beschrieben.
- Verantwortliche Person und unabhängige prüfende Person sind im Board eingetragen.
- Offene Kundenentscheidungen und Annahmen sind gekennzeichnet und einer Rolle zugeordnet.
- Trello, PDF und README verweisen auf denselben Arbeitsstand.
- Review- und Retrospektiv-Ergebnisse werden als tatsächlich erfolgt nur mit belegtem Teamfeedback eingetragen.

## Scrum-Events

- **Sprint Planning:** Sprintziel und Umfang US-03/US-04 festlegen; Arbeit aufteilen, Zuständigkeiten festlegen, Kapazität gegen die geplante Umsetzung prüfen und Entscheidung zu US-07 dokumentieren.
- **Daily Scrum:** kurze Abstimmung während der Unterrichtseinheit; Fortschritt, nächste Arbeit und Hindernisse aktualisieren. Trello zeigt den Stand.
- **Sprint Review:** T03 und T04 mit Samuel durchgehen; Ergebnisse an Akzeptanzkriterien messen und tatsächliche Rückmeldungen festhalten.
- **Sprint Retrospektive:** Zusammenarbeit und Arbeitsablauf auswerten; eine konkrete, überprüfbare Verbesserung samt verantwortlicher Person für Sprint 3 beschließen.

<!-- PAGEBREAK -->

## Review-Ergebnis T03/T04

**Dokumentationsstand:** In den bereitgestellten Unterlagen und den geprüften Trello-Karten sind nur die geplanten Prüffälle beschrieben. Ein tatsächlich durchgeführtes Review, Testergebnisse oder wörtlich bzw. sinngemäß belegtes Feedback von Samuel sind dort nicht dokumentiert. Nikoll bestätigt am 10.12.2026, dass kein Feedback dokumentiert ist. Die geplanten Erwartungen in T03/T04 werden daher nicht als tatsächliche Ergebnisse ausgegeben.

| Prüffall | Tatsächliches Ergebnis / Feedback | Status |
|---|---|---|
| T03 – Ausgabe und Rückgabe | Noch zu ergänzen nach Review mit Samuel. | offen |
| T04 – Defektsperre und bestehende Reservierung | Noch zu ergänzen nach Review mit Samuel. | offen |

## Retrospektive Sprint 2 und Maßnahme für Sprint 3

**Tatsächliches Retrospektiven-Ergebnis:** In den bereitgestellten Quellen ist keine gemeinsam beschlossene Retrospektive dokumentiert. Die folgende Maßnahme ist ein konkreter Vorschlag und muss vom Team bestätigt werden:

> **Maßnahme:** Zu Beginn von Sprint 3 zerlegt Nikoll jede ausgewählte User Story in höchstens einstündige Arbeitspakete mit zugehörigem Prüfkriterium. Edin prüft die Aufteilung im Planning. Am Sprintende vergleichen wir geplante und erledigte Pakete und halten Abweichungen fest.

Die Maßnahme macht die Stundenplanung nachvollziehbar und verbessert die Prüfung der 6-Personenstunden-Kapazität, ohne Story Points mit Stunden gleichzusetzen. **Status:** Teamzustimmung und Übernahme sind noch zu bestätigen.

## Noch zu klären

1. Samuel ergänzt die tatsächlichen Ergebnisse und sein Feedback zu T03/T04 nach dem Review.
2. Das Team bestätigt die Entscheidung zu US-07 sowie die Retro-Maßnahme und die Zuständigkeit.
3. Das Team zerlegt US-03 und US-04 in umsetzbare Arbeitspakete und prüft damit die 6 Stunden Umsetzungskapazität.
4. Die Product Owner klären verbleibende fachliche Fragen vor Umsetzung.

---

*Quelle: Sprint-2-Auftrag vom 10.12.2026, Sprint-2-Aufgabenkarte und User Stories/Prüffälle im Projekt-Repo und Trello. Tatsächliche Review- und Retro-Aussagen sind nur markiert, wenn sie in den vorliegenden Quellen nachweisbar waren.*
