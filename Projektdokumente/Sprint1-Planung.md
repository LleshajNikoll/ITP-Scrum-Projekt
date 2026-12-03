# Sprint 1 – Verfügbarkeit und Reservierung

**Stand:** 3. Dezember 2026  
**Zielgruppe:** Umsetzungsteam, das nach der Übergabe mit der Implementierung beginnt  
**Wichtig:** Dieses Dokument plant das Produkt. Im Schulprojekt wird nicht programmiert.

## 1. Sprintziel

> Schüler:innen und Lehrpersonen können für einen Zeitraum erkennen, ob Geräte verfügbar sind. Lehrpersonen können eine Sammelanfrage für mehrere Geräte in einem Antrag einreichen. Eine Anfrage wird erst nach Prüfung bestätigt; die Verfügbarkeit darf keine Überbuchung zulassen.

Das Sprintziel folgt den Trello-Karten [Sprintziel 1](https://trello.com/c/pGrDNggb/1-sprintziel-1-verf%C3%BCgbarkeit-und-reservierung), [US-01](https://trello.com/c/BNYuWsbf/2-us-01-verf%C3%BCgbare-ger%C3%A4te-finden) und [US-02](https://trello.com/c/BKIywSyW/3-us-02-mehrere-ger%C3%A4te-in-einer-anfrage-reservieren). Das Board wurde nicht geändert.

## 2. Umfang und Priorität

| Priorität | Story | Vorläufiger Aufwand | Begründung |
|---|---|---:|---|
| P1 | US-01 – Verfügbare Geräte finden | 2 Personenstunden | Ohne verlässliche Verfügbarkeit kann niemand eine sinnvolle Anfrage planen. Die Suche bildet die Grundlage für die Reservierung. |
| P1 | US-02 – Mehrere Geräte in einer Anfrage reservieren | 3 Personenstunden | Löst den Fall „12 Laptops, aber nicht 12 Anträge“ und baut auf US-01 auf. |

Die Aufwände stammen aus den aktuellen Trello-Karten und sind vorläufige Schätzungen, keine gemessene Velocity. Die Genehmigung einer Anfrage, Ausgabe/Rückgabe und Zubehörkontrolle liegen außerhalb des Sprint-1-Umfangs.

## 3. Anforderungen und Prüffälle

### US-01 – Verfügbare Geräte finden

**User Story**  
Als Schüler:in möchte ich sehen, welche Geräte in meinem gewünschten Zeitraum frei sind, damit ich meinen Verleih planen kann.

**Akzeptanzkriterien**

1. Gerätekategorie sowie Start- und Enddatum sind auswählbar. Ein Enddatum vor dem Startdatum wird mit einem verständlichen Hinweis abgewiesen.
2. Die Suche zeigt nur freie Einheiten der gewählten Kategorie. Eine bestätigte, zeitlich überlappende Reservierung und eine Gerätesperre schließen ein Gerät aus.
3. Gibt es keine freien Geräte, zeigt das System einen Hinweis für den Zeitraum. Namen anderer Ausleihender werden in der Suche nicht angezeigt.

**T01 – Verfügbarkeitsfilter**

- Ausgangsdaten: drei Kameras; eine ist frei, eine im angefragten Zeitraum bestätigt reserviert, eine gesperrt.
- Erwartung: Die Ergebnisliste enthält genau die freie Kamera.
- Zusätzlich prüfen: Zeitraum ohne freie Kamera sowie ungültiger Zeitraum mit Enddatum vor Startdatum.

### US-02 – Sammelanfrage für mehrere Geräte

**User Story**  
Als Lehrperson möchte ich mehrere Geräte für meine Klasse in einer Anfrage reservieren, damit ich nur einen Antrag brauche.

**Akzeptanzkriterien**

1. Gerätekategorie, Menge und Zeitraum lassen sich in einer Anfrage erfassen. Bei zwölf freien Laptops wird eine Anfrage mit Menge zwölf im Status „Eingereicht“ angelegt. Sie wird nicht automatisch bestätigt.
2. Sind nur zehn Laptops frei, zeigt das System die verfügbare Menge und erstellt keinen Teilantrag. Null oder negative Mengen werden abgewiesen.
3. Die anfragende Person sieht die eigene Anfrage und deren Status. Eine berechtigte Person prüft beim Bestätigen den Bestand erneut. Ist nicht mehr genug verfügbar, wird nicht bestätigt; Überbuchung ist ausgeschlossen.

**T02 – Sammelanfrage und Engpass**

- Bei zwölf freien Laptops: eine Anfrage mit Menge zwölf wird eingereicht und bleibt bis zur Prüfung unbestätigt.
- Bei zehn freien Laptops: Das System zeigt den Engpass von zwei Geräten und legt keinen Teilantrag über zehn an.
- Bei zwei gleichzeitig geprüften Anfragen: Der Bestand kann höchstens einmal bestätigt werden.

## 4. Geplantes Increment und Übergabehinweise

Das **geplante Produkt-Increment** ist ein durchgängiger Entwurf für Gerätesuche und Einreichen einer Sammelanfrage. Dazu gehören die Akzeptanzkriterien, T01/T02, ein einfacher Formularentwurf und die nachfolgend beschriebene Statuslogik. Im Schulprojekt werden diese Artefakte geplant; die Web-Anwendung wird nicht implementiert.

### Minimales Datenmodell für den Start

| Objekt | Benötigte Planungsfelder |
|---|---|
| Gerät | Geräte-ID, Kategorie, Status (verfügbar/gesperrt), ggf. Kurzbezeichnung |
| Anfrage | anfragende Person, Kategorie, Menge, Start, Ende, Status |
| Reservierung | Gerät, Start, Ende, Status (bestätigt/storniert/abgeschlossen) |

**Verfügbarkeitsregel:** Eine Einheit ist im gesuchten Zeitraum nur dann verfügbar, wenn sie nicht gesperrt ist und keine bestätigte Reservierung den Zeitraum überschneidet. Eine eingereichte Anfrage blockiert den Bestand noch nicht. Bei der Bestätigung wird der Bestand erneut geprüft.

**Statusfolge der Sammelanfrage:** `Eingereicht → Bestätigt` oder `Eingereicht → Abgelehnt`. Nur eine bestätigte Reservierung belegt konkrete Geräte. Zuständigkeit für die Bestätigung muss noch mit dem Auftraggeber geklärt werden.

## 5. Kapazitätsprüfung

| Rechnung | Personenstunden |
|---|---:|
| 3 Personen × 2 Stunden pro Woche | 6 brutto pro Sprint |
| US-01 + US-02 laut aktuellem Board | 5 |
| Rest vor Scrum-Events und Abstimmung | 1 |

Die aktuelle Prognose passt noch nicht belastbar in die Kapazität: Wenn Sprint Planning, ein Daily Scrum am gemeinsamen Arbeitstag, Review und Retrospektive jeweils 15 Minuten dauern, sind das bei drei Personen insgesamt 3 Personenstunden an Events. Zusammen mit den 5 Personenstunden für US-01/US-02 wären 8 von 6 Stunden belegt. Bei mehreren Arbeitstagen steigt der Daily-Scrum-Aufwand weiter.

**Entscheidung vor Sprintstart:** Das Team muss im Sprint Planning klären, ob die Schätzungen Events bereits enthalten. Falls nicht, muss der Umfang reduziert, die Schätzung neu begründet oder die Kapazitätsannahme korrigiert werden. Bis dahin ist US-01 + US-02 eine vorläufige Prognose und kein belastbares Commitment. Das Trello-Board wurde entsprechend der Nutzeranweisung nicht angepasst.

## 6. Rollenentwurf für das Dreierteam

Die Sprint-1-Karte verlangt, Rollen und Zuständigkeiten im Dreierteam festzuhalten. Die Karte zeigt derzeit 5/5 erledigte Arbeitsschritte. Die Namen und die konkrete Aufteilung sind im Repo noch nicht dokumentiert; deshalb ist die folgende Tabelle ein Übergabefeld und keine erfundene Vereinbarung.

| Scrum-Verantwortung | Zuständigkeit | Person |
|---|---|---|
| Product Owner | Backlog-Reihenfolge, offene Kundenfragen und fachliche Abnahme koordinieren | Vom Team einzutragen |
| Scrum Master | Events moderieren, Hindernisse sichtbar machen und Scrum-Ablauf unterstützen | Vom Team einzutragen |
| Developers | Gemeinsam Anforderungen, Abläufe, Mockups und Prüffälle erstellen; alle drei wirken mit | Alle drei Teammitglieder; Namen einzutragen |

Bei drei Personen können Product Owner und Scrum Master zugleich Teil des Entwicklerteams sein. Die Aufteilung darf nicht dazu führen, dass nur eine Person am Ergebnis arbeitet. Für jede Story sollte eine verantwortliche Person und eine prüfende zweite Person benannt sein.

## 7. Offene Fragen für Auftraggeber und Team

1. Wer darf Sammelanfragen bestätigen oder ablehnen: Geräteverwaltung, Lehrperson oder beide?
2. Soll eine Anfrage bei zu geringer Verfügbarkeit immer vollständig abgelehnt werden, oder darf die anfragende Person ausdrücklich eine Teilmenge wählen? Der aktuelle Entwurf erstellt keinen automatischen Teilantrag.
3. Sind Start- und Enddatum inklusive? Wie werden Wochenenden, Ferien und Uhrzeiten behandelt?
4. Woher kommen der Gerätebestand und die eindeutigen Geräte-IDs, und wer pflegt sie?
5. Welche Anmeldung der Schule wird verwendet? Das Umsetzungsteam soll keine eigene Benutzerverwaltung annehmen, bevor die IT-Betreuung das bestätigt.
6. GPS: Welches konkrete Problem soll Ortung lösen? Vor einer Entscheidung prüfen, ob Status, letzter Ausgabevorgang und zuständige Geräteverwaltung genügen. Keine Standortdaten ohne fachliche und datenschutzrechtliche Klärung einplanen.

## 8. Sprint-1-Arbeit und Abgabestatus

| Arbeitsschritt aus der Trello-Karte | Stand |
|---|---|
| Rollen und Zuständigkeiten vereinbaren und festhalten | Trello-Karte zeigt den Schritt als erledigt. Die Namen/Zuordnung sollten noch in der Rollentabelle oben dokumentiert werden. |
| Projektauftrag und README mit Repo und Board abgleichen | README und Board-Verweis sind zusammengeführt; Teamreview ausständig. |
| US-01/US-02 priorisieren und T01/T02 prüfen | Reihenfolge, Kriterien und Prüffälle in diesem Dokument festgehalten. |
| Lesezugriff für Al und Bn auf Trello und GitHub prüfen | Trello zeigt Christoph Brandner und Jürgen Altermüller als Boardmitglieder. Laut Board ist die Checklistenaufgabe erledigt; GitHub-Berechtigungen wurden hier nicht geöffnet oder geändert. |
| Review/Retro dokumentieren und Links in Teams abgeben | Trello zeigt den Schritt als erledigt. Tatsächlicher Review/Retro-Text ist im Repo noch nicht vorhanden; Teams-Abgabe wurde nicht vorgenommen. |

### Review- und Retro-Nachweis

Nach dem tatsächlichen Sprint mit den realen Ergebnissen ausfüllen:

- **Review – gezeigt:** …
- **Review – Rückmeldung/Änderung am Product Backlog:** …
- **Retro – gut funktioniert:** …
- **Retro – nächste konkrete Verbesserung:** …
- **Beiträge aller drei Personen:** …

## 9. Referenzen

- [Trello-Board](https://trello.com/b/2qtTc2aG/itp-scrum-projekt)
- [Planungsarbeit 1](https://trello.com/c/41pHtmGs/4-planungsarbeit-1-team-zugang-und-teilabgabe)
- [US-01](https://trello.com/c/BNYuWsbf/2-us-01-verf%C3%BCgbare-ger%C3%A4te-finden)
- [US-02](https://trello.com/c/BKIywSyW/3-us-02-mehrere-ger%C3%A4te-in-einer-anfrage-reservieren)
- Aufgabenstellung: `Scrum-Projekt.pptx`, Folien 2–9, 11 und 14.
