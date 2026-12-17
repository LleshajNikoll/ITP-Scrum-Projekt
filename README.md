# HTL-Verleih

4AHIT, Gruppe 3 · 17. Dezember 2026 · [Trello-Board](https://trello.com/b/2qtTc2aG/itp-scrum-projekt)

Eine Klasse gibt zwölf Laptops zurück. Auf dem Tisch liegen aber nur elf Netzteile. Zu welchem Laptop fehlt eines? Genau das wollen wir bei der Ausgabe festhalten. Die Lehrperson stellt einen Antrag für die ganze Klasse, die Geräteverwaltung vermerkt das Zubehör bei jedem einzelnen Gerät.

In ITP planen wir dafür eine Webanwendung. Die folgenden Unterlagen erklären, wie das nächste Team mit der Umsetzung beginnen kann.

## Aktueller Stand

| Unterlage | Wo finde ich was? |
| --- | --- |
| [Projektplanung](Projektdokumente/Projektplanung.pdf) | S. 1–2 Rollen und Stunden, S. 3–6 alle zehn Stories mit Akzeptanzkriterien und Prüffällen, S. 7 Datenmodell und Definition of Done |
| [Änderungsprotokoll](Projektdokumente/Aenderungsprotokoll.pdf) | Meldung B, die verschobene Statistik und die neue Stundenrechnung für Sprint 3. |
| [Review und Retro](Projektdokumente/Reviews-und-Retros.pdf) | S. 1–2 Sprint 1, S. 3–5 Sprint 2, S. 6–7 Sprint 3. Samuels Beiträge sind eingetragen. Gemeinsame Beschlüsse und Termine sind noch zu ergänzen. |
| [Endpräsentation](Pr%C3%A4sentation/HTL-Verleih.pdf) | Sechs Folien mit Links für die Live-Demo auf der letzten Seite |

## Review und Retro je Sprint

| Sprint | Review | Retrospektive |
| --- | --- | --- |
| 1 | [Suche und Sammelanfrage](Projektdokumente/Review-Sprint-1.pdf) | [Rückblick auf den Projektstart](Projektdokumente/Retrospektive-Sprint-1.pdf) |
| 2 | [Ausgabe und Rücknahme, Word](Projektdokumente/Sprint-Review-2.docx) | [Samuels Beitrag, Word](Projektdokumente/Retro-Sprint-2.docx) und [Edins Entwurf](Projektdokumente/Retrospektive-Sprint-2.pdf) |
| 3 | [Erinnerung und Langzeitverleih](Projektdokumente/Review-Sprint-3.pdf) | [Rückblick auf den Abschluss](Projektdokumente/Retrospektive-Sprint-3.pdf) |

Samuel hat seine Rückmeldung zu Sprint 1 am 17. Dezember nachgeholt. Für Sprint 2 gilt die Rechnung aus dem Wochenplan mit 3 h für US-03, 1,5 h für US-04 und 1,5 h für Besprechungen und Prüfung. Edins früherer Entwurf enthält noch eine andere Aufteilung.

## Persönliche Reflexionen

[Samuel Grasberger](Reflexionen/Reflexion-Samuel-Grasberger.pdf) und [Edin Tafiloski](Reflexionen/Reflexion-Edin-Tafiloski.pdf)

## Wer kümmert sich worum?

- **Samuel Grasberger, Product Owner** hat für die Planung [Meldung B](https://trello.com/c/5AqPx9zK) ausgewählt und klärt die Leihdauer mit Prof. Altermüller und Prof. Brandner. In Sprint 2 hat er die Rückgabe und die Defektsperre beschrieben.
- **Nikoll Lleshaj, Scrum Master** leitet die Besprechungen, hält [Review und Retro](https://trello.com/c/jf4U5D2a) fest und prüft, ob das Messgerät über alle acht Wochen frei ist.
- **Edin Tafiloski, Developer** prüft die Geräteabläufe, plant die Erinnerung und bereitet [Präsentation und Live-Demo](https://trello.com/c/lNLMmnMt) vor.

Die beiden Lehrer sind unsere Kunden. Wir drei schätzen die Arbeit gemeinsam. In Trello sieht man, wer eine Karte betreut. In Git kann man nachlesen, wer die Unterlagen geändert hat.

## Was geht sich in drei Wochen aus?

Jeder hat zwei Stunden pro Woche. Damit stehen uns pro Sprint sechs Personenstunden zur Verfügung. Die Zeiten sind Schätzungen für einen Prototyp mit vorhandenen Schulkonten, Inventardaten, Datenbank und Standardformularen.

| Sprint | Geplante Funktionen | Abstimmung und Prüfung | Reserve |
| --- | --- | ---: | ---: |
| [1](https://trello.com/c/pGrDNggb) | US-01 Suche (1 h 45 min) und US-02 Sammelanfrage (2 h 45 min) | 1 h 30 min | 0 min |
| [2](https://trello.com/c/qDSBUayO) | [US-03 Rückgabe](https://trello.com/c/xGUixMhW) (3 h) und [US-04 Sperre](https://trello.com/c/qzl8kgp5) (1 h 30 min) | 1 h 30 min | 0 min |
| [3](https://trello.com/c/00QSchmV) | [US-05 Erinnerung](Projektdokumente/US-05-Rueckgabeerinnerung.pdf) (1 h 30 min) und [US-08 Langzeitverleih](https://trello.com/c/5ewX3cjZ) (3 h) | 1 h 30 min | 0 min |

## Warum wir die Statistik verschieben

Für die Planung haben wir **Meldung B aus dem Aufgabenblatt** gewählt. Eine eigene Zuteilung für Gruppe 3 liegt uns nicht vor. Ab Anfang Februar brauchen Diplomarbeitsteams Messgeräte für mehrere Wochen. Deshalb bekommt US-08 Vorrang. Für die drei Stunden verwenden wir die 2 h 15 min der [Statistik US-06](https://trello.com/c/pRSlSyZp) und 45 min Reserve.

Im Review zeigen wir eine achtwöchige Anfrage vom 1. Februar bis 28. März 2027. Eine feste Buchung am 10. März verhindert die Zusage. Die Geräteverwaltung kann dem Team einen anderen Zeitraum oder ein anderes Gerät anbieten.

Für später bleiben die digitale Prüfliste zur Bereinigung, die Statistik, die Schadensmeldung und die Ausleihhistorie. Bis dahin prüft die Verwaltung zurückgegebene Geräte von Hand und hält sie bis zur Freigabe gesperrt. Fremde Anfragen sind schon ab Sprint 1 geschützt.

## Was fehlt noch?

- [ ] Samuel erklärt im Review die Verschiebung der Statistik und klärt mit der Schule die maximale Leihdauer und die Freigabe von Ausnahmen.
- [ ] Nikoll ergänzt mit uns die tatsächlichen Ergebnisse der Reviews und Retros. Fehlende Gespräche holen wir nach.
- [ ] Nikoll ergänzt seine persönliche Reflexion als PDF mit einem eigenen Commit.
- [ ] Wir proben fünf Minuten mit dem Live-Board. Alle drei sprechen und beantworten danach Fragen.
- [ ] Wir prüfen die Zugänge für beide Lehrer sowie die beiden Links in Teams und vergleichen die letzte GitHub-Fassung mit dem Board.

## Unterlagen aus Sprint 1 und 2

Die ursprünglichen Dateien liegen wieder unter [Projektdokumente](Projektdokumente). Sie zeigen, wie sich unsere Planung entwickelt hat. Für Rollen, Stunden und Aufgaben gilt der Stand vom 17. Dezember oben.

- [Projektziele](Projektdokumente/2026-12-03_Projektziele_Projektumfang.pdf), [erste User Stories](Projektdokumente/2026-12-03_User-Stories.pdf) und [Verleihprozess](Projektdokumente/2026-12-03_Verleihprozess.pdf)
- [Risiken und offene Fragen](Projektdokumente/2026-12-03_Risiken_Offene-Fragen.pdf) und [erster Scrum-Plan](Projektdokumente/2026-12-03_Scrum-Plan.pdf)
- [Planung für Sprint 1](Projektdokumente/Sprint1-Planung.md) und [Planung für Sprint 2](Projektdokumente/Sprint2-Planung.pdf)
- [PowerPoint aus Sprint 2](Pr%C3%A4sentation/Scrum-Projekt_HTL-Verleih.pptx)
