# Sprint 1 – Verfügbarkeit und Reservierung

**Stand:** 3. Dezember 2026  
**Zielgruppe:** Umsetzungsteam, das nach der Übergabe mit der Implementierung beginnt  
**Wichtig:** Dieses Dokument plant das Produkt. Im Schulprojekt wird nicht programmiert.

## 1. Sprintziel

> Schüler:innen und Lehrpersonen können für einen Zeitraum erkennen, ob Geräte verfügbar sind. Lehrpersonen können eine Sammelanfrage für mehrere Geräte in einem Antrag einreichen. Eine Anfrage wird erst nach Prüfung bestätigt; die Verfügbarkeit darf keine Überbuchung zulassen.

Das Sprintziel folgt den Trello-Karten [Sprintziel 1](https://trello.com/c/pGrDNggb/1-sprintziel-1-verf%C3%BCgbarkeit-und-reservierung), [US-01](https://trello.com/c/BNYuWsbf/2-us-01-verf%C3%BCgbare-ger%C3%A4te-finden) und [US-02](https://trello.com/c/BKIywSyW/3-us-02-mehrere-ger%C3%A4te-in-einer-anfrage-reservieren).

## 2. Umfang und Priorität

| Priorität | Story | Vorläufiger Aufwand | Begründung |
|---|---|---:|---|
| P1 | US-01 – Verfügbare Geräte finden | 3 SP | Ohne verlässliche Verfügbarkeit kann niemand eine sinnvolle Anfrage planen. Die Suche bildet die Grundlage für die Reservierung. |
| P1 | US-02 – Mehrere Geräte in einer Anfrage reservieren | 5 SP | Löst den Fall „12 Laptops, aber nicht 12 Anträge“ und baut auf US-01 auf. |

Die vorläufige Schätzung beträgt zusammen 8 Story Points nach der Fibonacci-Skala. Sprint 1 deckt die Suche, die Sammelanfrage, die Bestandsprüfung vor Bestätigung und den Zugriff auf eigene Anfragen ab. Wer Anfragen bestätigt, bleibt eine offene Kundenfrage. Ausgabe, Rückgabe und Zubehörkontrolle folgen in Sprint 2.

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
3. Angemeldete Schüler:innen und Lehrpersonen sehen nur eigene Anfragen und deren Status. Ein direkter Aufruf einer fremden Anfrage wird abgewiesen.
4. Eine berechtigte Person prüft den Bestand vor der Bestätigung erneut. Bei einem Engpass bleibt die Anfrage unbestätigt.

**T02 – Sammelanfrage und Engpass**

- Bei zwölf freien Laptops: eine Anfrage mit Menge zwölf wird eingereicht und bleibt bis zur Prüfung unbestätigt.
- Bei zehn freien Laptops: Das System zeigt den Engpass von zwei Geräten und legt keinen Teilantrag über zehn an.
- Bei zwei gleichzeitig geprüften Anfragen kann der Bestand höchstens einmal bestätigt werden.
- Mit zwei Schulkonten prüfen, dass jedes Konto nur eigene Anfragen sieht. Der direkte Aufruf einer fremden Anfrage wird abgewiesen.

## 4. Geplantes Increment und Übergabehinweise

Das **geplante Produkt-Increment** ist ein durchgängiger Entwurf für Gerätesuche und Einreichen einer Sammelanfrage. Dazu gehören die Akzeptanzkriterien, T01/T02, ein einfacher Formularentwurf und die nachfolgend beschriebene Statuslogik. Im Schulprojekt werden diese Artefakte geplant; die Web-Anwendung wird nicht implementiert.

### Minimales Datenmodell für den Start

| Objekt | Benötigte Planungsfelder |
|---|---|
| Gerät | Geräte-ID, Kategorie, Status (verfügbar/gesperrt), ggf. Kurzbezeichnung |
| Anfrage | zugeordnetes Schulkonto, Kategorie, Menge, Start, Ende, Status |
| Reservierung | Gerät, Start, Ende, Status (bestätigt/storniert/abgeschlossen) |

**Verfügbarkeitsregel:** Eine Einheit ist im gesuchten Zeitraum nur dann verfügbar, wenn sie nicht gesperrt ist und keine bestätigte Reservierung den Zeitraum überschneidet. Eine eingereichte Anfrage blockiert den Bestand noch nicht. Bei der Bestätigung wird der Bestand erneut geprüft.

**Statusfolge der Sammelanfrage:** `Eingereicht → Bestätigt` oder `Eingereicht → Abgelehnt`. Nur eine bestätigte Reservierung belegt konkrete Geräte. Zuständigkeit für die Bestätigung muss noch mit dem Auftraggeber geklärt werden.

## 5. Kapazitätsprüfung

| Größe | Planungswert |
|---|---:|
| US-01 – Verfügbarkeit | 3 SP |
| US-02 – Sammelanfrage und Schutz fremder Anfragen | 5 SP |
| Vorläufiger Umfang | 8 SP |
| Kapazität für eine Woche | 6 Personenstunden |

Die Fibonacci-Punkte beschreiben den relativen Aufwand. Die drei Personen haben je zwei Stunden pro Woche. Im Sprint Planning prüfen sie, welcher Umfang einschließlich Abstimmung, Prüfung und Scrum-Events in die verfügbare Zeit passt.

## 6. Rollen und Zuständigkeiten

| Rolle | Besetzung | Zuständigkeit |
|---|---|---|
| Product Owner | Jürgen Altermüller und Christoph Brandner | Prioritäten, Kundenfragen und fachliche Rückmeldung |
| Scrum Master | Nikoll Lleshaj | Scrum-Events unterstützen und Hindernisse sichtbar machen |
| Scrum-Team | Edin Tafiloski und Samuel Grasberger | Stories, Prüffälle und Planungsunterlagen ausarbeiten |

Nikoll, Edin und Samuel arbeiten gemeinsam an der schulischen Projektplanung. Das Team legt je Karte die Zuständigkeit und eine zweite Person für die Prüfung fest.

## 7. Offene Fragen für Auftraggeber und Team

1. Wer darf Sammelanfragen bestätigen oder ablehnen: Geräteverwaltung, Lehrperson oder beide?
2. Soll eine Anfrage bei zu geringer Verfügbarkeit immer vollständig abgelehnt werden, oder darf die anfragende Person ausdrücklich eine Teilmenge wählen? Der aktuelle Entwurf erstellt keinen automatischen Teilantrag.
3. Sind Start- und Enddatum inklusive? Wie werden Wochenenden, Ferien und Uhrzeiten behandelt?
4. Woher kommen der Gerätebestand und die eindeutigen Geräte-IDs, und wer pflegt sie?
5. Die Zuordnung läuft über das Schulkonto. Die Anbindung des Schul-Logins ist mit der IT-Betreuung zu klären. Private Wohnadresse, Telefonnummer und E-Mail werden nicht separat erfasst.
6. K-04 hält die Entscheidung gegen GPS fest. Bei der Ausgabe unterschreibt die ausleihende Person. Die Geräteverwaltung erfasst Übergabe, Rückgabedatum und offene oder überfällige Rückgaben.

## 8. Sprint-1-Arbeit und Abgabestatus

| Arbeitsschritt aus der Trello-Karte | Stand |
|---|---|
| Rollen und Zuständigkeiten vereinbaren und festhalten | Namen und Aufgaben sind in Abschnitt 6 dokumentiert. |
| Projektauftrag und README mit Repo und Board abgleichen | README und Board-Verweis sind zusammengeführt; Teamreview ausständig. |
| US-01/US-02 priorisieren und T01/T02 prüfen | Reihenfolge, Kriterien und Prüffälle in diesem Dokument festgehalten. |
| Lesezugriff für Al und Bn auf Trello und GitHub prüfen | Beide sind Trello-Mitglieder. Altermüllers Lesezugriff auf GitHub ist bestätigt. Brandners Zugriff auf GitHub ist noch nicht bestätigt. |
| Review/Retro dokumentieren und Links in Teams abgeben | Trello zeigt den Schritt als erledigt. Die tatsächlichen Review- und Retro-Ergebnisse sowie die Ablage der Links in Teams konnten in den geprüften Unterlagen noch nicht bestätigt werden. |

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
