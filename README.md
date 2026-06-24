# Join – Task Management App

Join ist eine webbasierte Kanban-Aufgabenverwaltung, entwickelt mit Vanilla HTML, CSS und JavaScript. Als Backend dient Firebase Realtime Database.

## Features

- **Login & Registrierung** – Benutzerkonto erstellen oder als Gast einloggen
- **Dashboard (Summary)** – Übersicht über alle Aufgaben mit Statistiken und Priorisierung
- **Board** – Kanban-Board mit den Spalten *To Do*, *In Progress*, *Await Feedback* und *Done*
- **Aufgaben erstellen** – Titel, Beschreibung, Fälligkeitsdatum, Priorität, Kontaktzuweisung und Subtasks
- **Kontaktverwaltung** – Kontakte anlegen, bearbeiten und löschen
- **Responsive Design** – Vollständig mobiloptimiert

## Technologien

| Bereich    | Technologie                        |
|------------|------------------------------------|
| Frontend   | HTML5, CSS3, Vanilla JavaScript    |
| Backend    | Firebase Realtime Database (REST)  |
| Fonts      | Inter, Open Sans                   |
| Icons      | Eigene SVG-Icons                   |

## Projektstruktur

```
join/
├── index.html          # Login-Seite (Einstiegspunkt)
├── script.js           # Globale Hilfsfunktionen
├── style.css           # Globale Styles
├── html/
│   ├── summary.html    # Dashboard
│   ├── board.html      # Kanban-Board
│   ├── add_task.html   # Aufgabe erstellen
│   ├── contacts.html   # Kontaktverwaltung
│   └── sign_up.html    # Registrierung
├── js/
│   ├── db.js           # Firebase-Anbindung (CRUD)
│   ├── login.js        # Login-Logik
│   ├── board.js        # Board-Steuerung
│   ├── add_task.js     # Aufgaben erstellen/bearbeiten
│   ├── contacts_*.js   # Kontaktverwaltung
│   └── summary.js      # Dashboard-Logik
├── css/                # Modulare Stylesheets
└── assets/
    ├── img/icon/       # SVG-Icons
    └── fonts/          # Schriftarten
```

## Lokale Einrichtung

Das Projekt benötigt keinen Build-Schritt.

1. Repository klonen:
   ```bash
   git clone <repo-url>
   cd join
   ```

2. `index.html` im Browser öffnen – entweder direkt oder über einen lokalen Server:
   ```bash
   npx serve .
   ```

> **Hinweis:** Die App kommuniziert direkt mit der Firebase Realtime Database. Eine eigene Firebase-Instanz kann in `js/db.js` unter `BASE_URL` konfiguriert werden.

## Nutzung

1. **Registrieren** oder mit **"Guest Log In"** als Gast starten
2. Im Dashboard (Summary) erhältst du eine Übersicht aller Tasks
3. Im Board kannst du Tasks per Drag & Drop zwischen Spalten verschieben
4. Unter "Add Task" legst du neue Aufgaben mit Priorität, Fälligkeitsdatum und Unteraufgaben an
5. Im Kontaktbereich verwaltest du alle Projektmitglieder

## Gastverwaltung

Im Gastmodus sind Lese- und begrenzte Schreibzugriffe möglich. Sensible Kontaktdaten (E-Mail, Telefon) werden automatisch maskiert.

## Lizenz

Dieses Projekt wurde im Rahmen einer Weiterbildung erstellt und dient ausschließlich Lernzwecken.
