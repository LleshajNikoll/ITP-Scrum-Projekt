<<<<<<< HEAD
# HTL-Verleih – Scrum-Projekt

## Projektziel

Geplant wird eine Web-Anwendung für den Geräteverleih der HTL. Sie soll die heute verteilten Excel-Listen, E-Mails und Papierzettel durch einen nachvollziehbaren Ablauf für Verfügbarkeit, Anfragen, Ausgabe und Rückgabe ersetzen. Im Schulprojekt wird **geplant, nicht programmiert**.

Die Unterlagen sollen einem anderen Team ermöglichen, am nächsten Tag mit der Umsetzung zu beginnen. Ungeklärte Regeln sind deshalb als offene Fragen gekennzeichnet und nicht als bereits beschlossene Anforderungen dargestellt.

## Rahmen und Kapazität

- Geplantes Entwicklungsteam: 3 Personen
- Verfügbare Projektzeit: 2 Stunden pro Person und Woche
- Sprintlänge: 1 Woche; insgesamt 3 Sprints
- Bruttokapazität: 6 Personenstunden pro Sprint, 18 Personenstunden insgesamt
- Die Unterrichtszeit für unsere eigene Planung ist davon getrennt zu betrachten.

Die Schätzungen im Backlog sind vorläufig. Scrum-Events und Abstimmung müssen bei der Sprintprognose mitgerechnet werden.

## Projektboard

[Trello-Board: ITP Scrum-Projekt](https://trello.com/b/2qtTc2aG/itp-scrum-projekt)

Die Listen und Karten bilden den aktuellen Planungsstand ab. Sprint 1 plant Verfügbarkeit und Reservierung. Details und Nachweise dazu stehen in [Sprint 1 – Planung und Teilabgabe](Projektdokumente/Sprint1-Planung.md).

## Unterlagen

| Datei | Zweck |
|---|---|
| [Sprint1-Planung.md](Projektdokumente/Sprint1-Planung.md) | Sprintziel, US-01/US-02, Prüffälle, Kapazitätsprüfung, Rollenentwurf und offene Teilabgabe-Schritte |
| `Projektdokumente/` | Weitere Planungsdokumente; werden bis zur Gesamtabgabe als PDF bereitgestellt |
| `Präsentation/` | Abschlusspräsentation für fünf Minuten plus Live-Demo des Boards |

## Sprint-1-Stand

Der Sprint-1-Plan und die Kriterien für US-01/US-02 sind im Sprint-1-Dokument festgehalten. Die Sprint-1-Karte zeigt aktuell 5/5 abgehakte Arbeitsschritte. Diese Board-Angabe ist der dokumentierte Teamstatus; GitHub-Zugriff und Teams-Abgabe sollten vor der endgültigen Übergabe in den jeweiligen Systemen geprüft werden. Review und Retrospektive werden mit den tatsächlichen Ergebnissen ergänzt.

## Datenschutz und GPS

Die Verfügbarkeitsabfrage soll keine Namen anderer Ausleihender anzeigen. GPS-Ortung wird nicht als festgelegte Lösung übernommen: Zuerst wird das zugrunde liegende Problem geklärt und geprüft, ob Gerätestatus und Ausleihhistorie ausreichen.
=======
# HTL-Verleih

Scrum-Projektplanung für ITP · 4AHIT · Schuljahr 2026/27

## Projektauftrag

An der HTL werden Laptops, Kameras, Beamer, Mikrocontroller-Sets und Messgeräte über Excel-Listen, E-Mails und Zettel verliehen. Dadurch ist oft unklar, welche Geräte frei sind. Rückgaben erfolgen teilweise verspätet oder ohne vollständiges Zubehör.

Wir planen eine Web-Anwendung, mit der Schüler:innen und Lehrpersonen verfügbare Geräte finden und Ausleihen anfragen können. Die Geräteverwaltung soll Ausgaben und Rückgaben mit Zubehör dokumentieren und defekte Geräte sperren können. Die Projektunterlagen sollen einem anderen Team ermöglichen, mit der Umsetzung zu beginnen.

## Rollen

| Rolle | Besetzung |
| --- | --- |
| Product Owner | Jürgen Altermüller und Christoph Brandner |
| Scrum Master | Nikoll Lleshaj |
| Scrum-Team | Edin Tafiloski und Samuel Grasberger |

Nikoll, Edin und Samuel arbeiten gemeinsam an der schulischen Projektplanung.

## Sprint 1 – Auftrag und Planung aufsetzen

**Ziel für die Unterrichtseinheit:** Der Projektauftrag, die ersten priorisierten Anforderungen und offene Kundenfragen sind im Repository und auf dem Trello-Board nachvollziehbar.

- [x] GitHub-Repository anlegen und den Projektauftrag in der README festhalten.
- [x] Scrum-Rollen dokumentieren.
- [x] Erste User Stories mit Akzeptanzkriterien in Trello priorisieren.
- [ ] Lesezugriff für Al und Bn auf Repository und Trello prüfen.
- [ ] Sprint-1-Review und Retrospektive mit den tatsächlichen Ergebnissen festhalten.
- [ ] Links zum Repository und zum Board in Teams abgeben.

## Geplante Umsetzung

Für die schulische Planung stehen drei Einheiten zu je zwei UE zur Verfügung. Die geplante Umsetzung umfasst drei Wochensprints. Bei drei Personen mit je zwei Stunden pro Woche sind das sechs Personenstunden pro Sprint und 18 Personenstunden insgesamt.

Wir schätzen die User Stories mit der **Fibonacci-Skala 1, 2, 3, 5, 8, 13** in Story Points (SP). Die Punkte geben den relativen Aufwand an. Das Team prüft die vorläufigen Schätzungen und die verfügbare Zeit im Sprint Planning.

| Sprint | Geplantes Ergebnis | User Stories | Aufwand | Kapazität |
| --- | --- | --- | ---: | ---: |
| 1 | Verfügbarkeit und Sammelanfrage | US-01, US-02 | 8 SP | 6 h |
| 2 | Unterschriebene Übergabe, Rückgabe, Zubehör und Gerätesperre | US-03, US-04 | 8 SP | 6 h |
| 3 | Rückgabeerinnerung und Nutzungsübersicht | US-05, US-06 | 6 SP | 6 h |

Die zehn User Stories folgen dem Trello-Stand. Im Product Backlog stehen **US-07** (Bereinigung, 5 SP), **US-08** (Langzeitausleihe, 5 SP), **US-09** (Schadensmeldung, 5 SP) und **US-10** (Schutz der Ausleihhistorie, 3 SP). US-07 ist ein Kandidat für Sprint 2. Die Entscheidung K-04 dokumentiert die unterschriebene Übergabe, offene Rückgaben und den Verzicht auf GPS-Ortung.

## Ausleihregeln

- Eine Sammelanfrage wird zuerst eingereicht. Erst nach erneuter Bestandsprüfung durch eine berechtigte Person gilt sie als bestätigt.
- Bei der Ausgabe unterschreibt die ausleihende Person. Die Geräteverwaltung hält Gerät, Zustand, Zubehör und Rückgabedatum fest und erkennt überfällige Rückgaben.
- Das Schulkonto genügt zur Zuordnung. GPS-Ortung und die separate Erfassung privater Kontaktdaten sind nicht vorgesehen.

## Projektunterlagen

1. [Projektziele und Projektumfang](Projektdokumente/2026-12-03_Projektziele_Projektumfang.pdf) · [Word](Projektdokumente/2026-12-03_Projektziele_Projektumfang.docx)
2. [User Stories mit Akzeptanzkriterien und Prüffällen](Projektdokumente/2026-12-03_User-Stories.pdf) · [Word](Projektdokumente/2026-12-03_User-Stories.docx)
3. [Verleihprozess von der Anfrage bis zur Rückgabe](Projektdokumente/2026-12-03_Verleihprozess.pdf) · [Word](Projektdokumente/2026-12-03_Verleihprozess.docx)
4. [Risiken und offene Kundenfragen](Projektdokumente/2026-12-03_Risiken_Offene-Fragen.pdf) · [Word](Projektdokumente/2026-12-03_Risiken_Offene-Fragen.docx)
5. [Scrum-Plan mit Rollen, Sprint Backlogs und Definition of Done](Projektdokumente/2026-12-03_Scrum-Plan.pdf)
6. [Kurzpräsentation](Pr%C3%A4sentation/Scrum-Projekt_HTL-Verleih.pptx)

Auf dem [Trello-Board](https://trello.com/b/2qtTc2aG/itp-scrum-projekt) stehen das Product Backlog, die drei Sprints und der Stand der schulischen Planungsarbeit. Bis zur Gesamtabgabe ergänzen wir die tatsächlichen Review- und Retro-Ergebnisse sowie die persönliche Reflexion jedes Teammitglieds.
>>>>>>> ab887b0c01ed81b153ff1a4da3724d676263ff79
