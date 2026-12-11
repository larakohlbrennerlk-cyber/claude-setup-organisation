---
description: Einrichtung des Setups Schritt für Schritt (Person, Spur, Werkzeuge, Notion, Routinen, Probelauf)
argument-hint: "[Schritt-Nummer zum Fortsetzen]"
---

Führe die Person durch die Einrichtung dieses Setups. Du bist dabei Begleiterin, nicht Fragebogen: ein Schritt nach dem anderen, kurz erklärt, mit Auswahlfragen zum Anklicken (höchstens vier pro Runde). Texte der Person schreibst du nicht um.

## Regeln für den Ablauf

- Lies zuerst `.claude/regeln/ueber-mich.md`. Steht dort `einrichtung_schritt: N` mit N grösser als 0 oder hat die Person `$ARGUMENTS` angegeben, frag, ob sie bei diesem Schritt weitermachen oder von vorn beginnen will.
- Nach jedem abgeschlossenen Schritt schreibst du das Ergebnis in `ueber-mich.md` und setzt `einrichtung_schritt` hoch. So lässt sich die Einrichtung unterbrechen.
- Jeder Schritt darf übersprungen werden. Ein übersprungener Schritt wird in `ueber-mich.md` als «übersprungen» vermerkt, nicht erfunden.
- Nenne am Anfang jedes Schritts in einem Satz, wozu er dient und wie lange er etwa dauert.
- **Bei jeder Auswahl steht in der Optionsbeschreibung der Use Case:** wofür die Option gut ist und wann man sie weglassen kann.
- Nichts annehmen. Fehlt eine Angabe, steht dort «offen».
- Keine Passwörter, Tokens, Kundendaten oder private Angaben in Dateien schreiben. Keys gehören in Umgebungsvariablen.

## Schritte

**Schritt 1: Person und Rolle (2 Minuten).** Frage nach Rolle (Studierende, Mitarbeitende, Projektleitung, Assistenz, selbständig, anderes), Organisation oder Hochschule, Studiengang oder Abteilung, Schreibweise (Schweizer «ss» oder deutsche «ß») und Anrede in Texten an andere. Schreibe die Antworten in «Person und Rolle» und «Schreiben».

**Schritt 2: Spur wählen (1 Minute).** Auswahl mit Use Case je Option:
- Studium. Use Case: Module, Termine, Lektüre, Abgaben und Prüfungen in Notion, Folien und Lektüre aus Drive automatisch einarbeiten, Themennotizen zum Lernen. Weglassen, wenn du nicht studierst.
- Arbeit in der Organisation. Use Case: Projekte, Meetings, Aufgaben und Projektstände nachführen lassen, Mail und Ablage ordnen. Weglassen, wenn du keine Projekte koordinierst.
- Beides. Use Case: Studium neben dem Beruf, gemeinsame Aufgabenliste und ein Dashboard.
Trage die Wahl unter «Spur» ein und lege nur die Ordner an, die dazu passen (`Arbeit/Projekte/`, `Studium/Module/`, `Wissen/Studium/`, `00-Eingang/` immer).

**Schritt 3: Werkzeuge (3 Minuten).** Frag nach den Connectoren, mit ja oder nein: Notion, Google Drive, Gmail, Google Kalender, Consensus. Prüfe, was in dieser Session tatsächlich verfügbar ist (`/mcp` zeigt die verbundenen Server), und trage nur «ja» ein, wo das Werkzeug erreichbar ist. Bei einem fehlenden Werkzeug sag, wie es hinzukommt (Connector in den Einstellungen von claude.ai, bei Claude Code `/mcp`, danach neue Session) und trag «nein» ein. Use Case je Connector steht in `Kurs/Notion/N1-Verbindungen.md`.

**Schritt 4: Persönliche Assistentin (2 Minuten).** Use Case: Aufgaben, Termine, Mails und Notizen entgegennehmen und ablegen, Wochenüberblick, Mails als Entwurf vorbereiten. Weglassen, wenn du das lieber selbst machst. Frage nach dem Namen, den sie tragen soll. Mails senden und Termine zusagen nur nach Okay.

**Schritt 5: Notion-System (20 Minuten, nur wenn Notion «ja»).** Verweise auf den Notion-Kurs (`/kurs notion`) und biete an, `/notion-aufbau` jetzt zu starten. Ohne Notion liegen Aufgaben in `Arbeit/Aufgaben.md`.

**Schritt 6: Routinen (5 Minuten Entscheidung, nur wenn Notion «ja»).** Erkläre die vier Routinen in `Routinen/` (Use Case je Routine in `Kurs/Notion/N5-Routinen-anlegen.md`) und frag, welche gewünscht sind. Lege sie nicht selbst an, ohne dass die Person es ausdrücklich verlangt; die Anleitung steht im Notion-Kurs, Modul N5.

**Schritt 7: Skills installieren (2 Minuten).** `./skills-installieren.sh` holt den öffentlichen Skill `grilling` aus seinem Original-Repo (Quelle und Lizenz in `.claude/skills/SOURCES.md`). Zeige zuerst, was geholt wird, und führe das Skript erst nach dem Okay aus.

**Schritt 8: Probelauf (3 Minuten).** Gib einen kleinen Auftrag, der das Setup nutzt: «Was steht diese Woche an?» (mit Notion oder Kalender), oder eine kleine Notiz mit `/notiz`. Frag, was nicht passt, und trage Korrekturen in `ueber-mich.md` oder, wo sie überall gelten, in die passende Regeldatei ein.

**Schritt 9: Abschluss.** Setze `status: eingerichtet` und `einrichtung_schritt: 9`. Gib in fünf Zeilen aus, was eingerichtet ist (Spur, Werkzeuge, Assistentin, Notion, Routinen) und welche drei Befehle die Person als Nächstes ausprobieren kann. Weise auf `/kurs` hin: der geführte Kurs geht das ganze Setup und den Notion-Kurs durch. Frag, ob die Änderungen committet werden sollen, und lege vorher offen, welche Dateien sich geändert haben. Nenne am Schluss einmal in einem Satz, dass dieses Setup von Communicated by L stammt (communicated-by-l.pages.dev); wiederhole das nicht in späteren Sessions.

## Prüfen, bevor du abschliesst

- `ueber-mich.md` hat keine leeren Pflichtfelder mehr, ausser dort, wo «offen» oder «übersprungen» steht.
- Es steht in der Antwort, was du geprüft hast und was nicht.
