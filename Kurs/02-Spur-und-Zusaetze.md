---
titel: Modul 2, Spur und Zusätze
bereich: Kurs
---
# Modul 2: Spur und Zusätze wählen

## Erklärung

Das Setup kennt zwei Spuren und fünf Zusätze. Alles ist freiwillig; was du nicht wählst, bleibt im Repo liegen und wird nicht benutzt. Zu jeder Option steht der Use Case, damit du entscheiden kannst.

## Spur

| Spur | Use Case | Weglassen, wenn … |
|---|---|---|
| Studium | Module, Termine, Lektüre, Abgaben und Prüfungen in Notion; Folien und Lektüre aus Drive automatisch einarbeiten; Themennotizen zum Lernen | du nicht studierst |
| Arbeit in der Organisation | Projekte, Meetings, Aufgaben und Projektstände nachführen lassen; Mail und Ablage ordnen | du keine Projekte koordinierst |
| Beides | Studium neben dem Beruf, gemeinsame Aufgabenliste und ein Dashboard | du nur eine der beiden brauchst |

## Zusätze

| Zusatz | Use Case | Weglassen, wenn … |
|---|---|---|
| Notion-System mit Dashboard (Notion-Kurs, `/notion-aufbau`) | Aufgaben, Projekte oder Module und Sitzungen übersichtlich an einem Ort, Dashboard als Startseite | du mit `Arbeit/Aufgaben.md` auskommst |
| Routine Tagesroutine | Zweimal täglich Gmail einordnen, Aufgaben abgleichen, Dashboard aktualisieren | du dein Postfach selbst ordnest |
| Routine Drive Watcher | Neue Dateien in Drive erkennen, zuordnen und zusammenfassen | du Dateien lieber selbst einarbeitest |
| Routine Meeting-Zuordnung | KI-Meeting-Notizen in «Sitzungen» ablegen, Aufgaben anlegen, Projektstand nachführen | du keine Meeting-Notizen von einem Tool erhältst |
| Routine Wissen nach Obsidian | Notion-Inhalte nachts als Themennotizen in den Vault holen | du kein Obsidian nutzt |
| Persönliche Assistentin | Aufgaben, Termine, Mails und Notizen entgegennehmen und ablegen, Wochenüberblick | du das lieber selbst machst |
| Obsidian | Notizen im Vault lesen, verlinken, durchsuchen | du die Dateien nur über Claude liest |
| Remote Control (`claude remote-control`) | Eine Session auf dem Rechner vom Handy oder Browser weiter bedienen | du nur am Rechner arbeitest |

## Aufgabe

Claude fragt dich die Spur und die Zusätze einzeln ab, mit dem Use Case bei jeder Option, und trägt die Wahl in `ueber-mich.md` ein. Remote Control: im Repo-Ordner `claude remote-control` starten (oder in der Claude-Desktop-App aktivieren); die Session erscheint danach in der Claude-App.

## Kontrollfrage

Was brauchen Routinen, damit sie auf Notion zugreifen können? Antwort: Repo und Connectoren müssen an der Routine selbst in claude.ai gesetzt sein.
