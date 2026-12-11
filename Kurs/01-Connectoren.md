---
titel: Modul 1, Connectoren
bereich: Kurs
---
# Modul 1: Connectoren

## Erklärung

Connectoren (MCP-Server) geben Claude Zugriff auf andere Programme. Das Setup läuft ohne jeden Connector, mit dem Vault als Ablage. Jeder Connector erweitert es. Verbunden wird auf zwei Wegen: in claude.ai unter Einstellungen, Connectoren (gilt für alle deine Sessions), oder in Claude Code mit `/mcp`. Ein Server, der nur auf deinem Rechner mit `claude mcp add` eingetragen ist, gilt nicht in Cloud-Sessions und nicht in Routinen. Connectoren werden beim Start einer Session gelesen: nach dem Verbinden eine neue Session öffnen.

## Übersicht, mit Use Case

| Connector | Use Case | Weglassen, wenn … | Kosten |
|---|---|---|---|
| Notion | Aufgaben, Projekte oder Module, Sitzungen und Dashboard an einem Ort | du Aufgaben lieber in `Arbeit/Aufgaben.md` führst | je nach Notion-Plan |
| Google Drive | Neue Dateien erkennen und einordnen, Dokumente suchen, Ablage ordnen | deine Unterlagen nicht in Drive liegen | kostenlos mit Google-Konto |
| Gmail | Posteingang einordnen, Fristen und Termine aus Mails, Antworten als Entwurf | du Mail nicht von Claude lesen lassen willst | kostenlos mit Google-Konto |
| Google Kalender | Termine in Sitzungen und Fristen übernehmen, Wochenüberblick | du Termine nicht in Google führst | kostenlos mit Google-Konto |
| Consensus | Studien und Forschungsstand für Fachfragen und Abgaben | du keine Fachrecherche machst | Konto bei Consensus |

Preise und Pläne ändern sich: sie stehen beim Anbieter, nicht hier. Die Details zu den Connectoren des Notion-Systems stehen in [[Kurs/Notion/N1-Verbindungen]].

## Aufgabe

1. Öffne in Claude Code `/mcp` und lies, was verbunden ist.
2. Verbinde, was du nutzen willst, und öffne danach eine neue Session mit `claude`.
3. Sag Claude, welche Connectoren du verbunden hast. Es prüft mit je einem kleinen Lesezugriff, ob sie erreichbar sind, und trägt nur Erreichbares als «ja» ein.

## Sicherheit

Keine Passwörter, Tokens oder API-Keys in Dateien des Repos. Keys gehören in Umgebungsvariablen oder in die Connector-Einstellungen. Claude löscht keine Mails, versendet nichts und teilt nichts ohne dein Okay.

## Kontrollfrage

Was passiert, wenn du keinen Connector verbindest? Antwort: Das Setup läuft mit Vault und Webrecherche; Notion-System, Routinen, Mail und Kalender fehlen.
