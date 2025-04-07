# Technische Spezifikationen

In diesem Abschnitt wird die technische Architektur und der verwendete Technologie-Stack des Projekts beschrieben. Hier findet ihr Details zu den verwendeten Frameworks, der Architektur und der Datenbankstruktur.

---

## Inhaltsverzeichnis

1. [Tech-Stack](#tech-stack)
2. [Architektur](#architektur)
3. [Datenbankstruktur](#datenbankstruktur)

---

### Tech-Stack

Eine Übersicht der Technologien und Frameworks, die in diesem Projekt verwendet werden, inklusive Frontend, Backend und Datenbank.

- **Frontend**: _React, Bootstrap_  
  - _React_ wird für die Komponentenstruktur und das Rendern der Benutzeroberfläche verwendet.
  - _Bootstrap_ sorgt für das Layout und die Stilelemente der Anwendung.

- **Backend**: _Node.js, Express.js_  
  - _Node.js_ als serverseitige Laufzeitumgebung und _Express.js_ für die API und das Routing.

- **Datenbank**: _MongoDB_  
  - _MongoDB_ dient als Datenbank zur Speicherung der Nutzerdaten, Habits, Freundesliste und Fortschrittsinformationen.

- **CI/CD**: _GitLab CI/CD_  
  - _GitLab CI/CD_ wird für automatisierte Tests und den Deployment-Prozess verwendet.

### Architektur

Eine Darstellung der Gesamtarchitektur des Projekts, einschließlich der Kommunikation zwischen Frontend, Backend und der Datenbank.

- **Frontend-Backend-Kommunikation**:  
  - Das Frontend kommuniziert mit dem Backend über REST-APIs. Jede Anfrage des Nutzers wird durch den API-Endpunkt im Backend verarbeitet, das dann mit der Datenbank interagiert.

- **Backend-Datenbank-Kommunikation**:  
  - Das Backend interagiert über Datenbank-Abfragen (z.B. Mongoose für MongoDB) mit der Datenbank, um die Nutzerdaten und Fortschritte zu speichern oder abzurufen.

- **API-Endpunkte**:  
  - _Beispiel-Endpunkt 1_: `/api/users/register` – Registrierung eines neuen Nutzers.
  - _Beispiel-Endpunkt 2_: `/api/habits/create` – Erstellen eines neuen Habits.
  - _Beispiel-Endpunkt 3_: `/api/friends/add` – Freund hinzufügen.

*Hinweis: hier ein Diagramm hinzufügen, das die Architektur visuell darstellt.*

### Datenbankstruktur

Ein Überblick über die Datenbankstruktur und die wichtigsten Tabellen/Sammlungen.

- **Nutzer (Users)**  
  - Felder: `user_id`, `name`, `email`, `password`, `created_at`, etc.
  - Zweck: Speicherung von Basisinformationen des Nutzers.

- **Habits**  
  - Felder: `habit_id`, `user_id`, `name`, `category`, `progress`, `xp`, `streak`, etc.
  - Zweck: Speicherung der Gewohnheiten und des Fortschritts jedes Nutzers.

- **Freundesliste (Friends)**  
  - Felder: `user_id`, `friend_id`, `status`, etc.
  - Zweck: Verwaltung der Freundesbeziehungen zwischen Nutzern.

- **XP und Gamification-Statistiken**  
  - Felder: `user_id`, `total_xp`, `streaks`, `achievements`, etc.
  - Zweck: Speicherung der gesammelten XP und Gamification-Daten zur Motivation.

*Hinweis: Hier ein ER-Diagramm oder Schema hinzufügen, um die Datenbankstruktur zu visualisieren.*

---

**Hinweis:** Die technische Spezifikation wird fortlaufend aktualisiert, um aktuelle Änderungen in der Architektur oder im Tech-Stack widerzuspiegeln.

---

## Navigation

- [⬅️ Zurück zur vorherigen Seite](./Anforderungen)
- [🏠 Zur Startseite](./Home)
- [➡️ Weiter zur nächsten Seite](./Setup-und-Installation)

---

### Alle Seiten

1. [Home](./Home)
2. [Projektübersicht](./Projektübersicht)
3. [Anforderungen](./Anforderungen)
4. [Technische Spezifikationen](./Technische-Spezifikationen)
5. [Setup und Installation](./Setup-und-Installation)
6. [CI/CD und Deployment](./CI-CD-und-Deployment)
7. [Entwicklungs- und Arbeitsprozesse](./Entwicklungs-und-Arbeitsprozesse)
8. [Tests](./Tests)
9. [Projektdokumentation](./Projektdokumentation)
10. [Weiterführende Links und Ressourcen](./Weiterführende-Links-und-Ressourcen)