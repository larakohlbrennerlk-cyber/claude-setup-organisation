---
titel: Vault-Struktur
bereich: System
---
# Vault-Struktur

Dieses Repo ist gleichzeitig der Obsidian-Vault. Es gibt diese Bereiche: `Arbeit/`, `Studium/`, `Wissen/`, `00-Eingang/` und `Vorlagen/`. Welche davon genutzt werden, hängt von der Spur ab (`ueber-mich.md`). Jeder Bereichsordner hat eine gleichnamige Übersichtsdatei (`Arbeit/Arbeit.md`), die auf die Inhalte verlinkt.

## Die Ordner

- `Dashboard.md`: Startseite mit Links in alle Bereiche und zum Notion-Dashboard.
- `00-Eingang/`: Unsortiertes. Wird später einsortiert.
- `Arbeit/` (Spur Arbeit): `Projekte/<Projekt>/` mit einer Projektnotiz pro Projekt, `Fachwissen/` für Wissen aus der Arbeit, `Aufgaben.md` für Aufgaben, falls kein Notion verbunden ist.
- `Studium/` (Spur Studium): `Module/<Modul>/` mit einer Modulnotiz und Termin-Indizes (Link auf die Notion-Terminnotiz, Liste der Themennotizen).
- `Wissen/`: Hintergrundwissen. `Wissen/Studium/` für Themennotizen aus dem Studium, `KI-Setup/` für Erfahrungen mit Claude und den Projektprompt der Assistentin.
- `Routinen/`: Prompts der Routinen und ihr Protokoll (`Routinen/log/log.md`).
- `Vorlagen/`: Vorlagen für neue Notizen. Sie werden nicht verändert; eine neue Notiz entsteht als Kopie.

## Notion, Drive, Gmail

Die Struktur dieser drei steht in `.claude/regeln/notion-struktur.md`. Wer ein Notion-System aufbauen will, geht `/kurs notion` durch und startet `/notion-aufbau`. Notion hält Aufgaben, Projekte oder Module, Sitzungen und das Dashboard; der Vault hält Wissen.

## Dateinamen

- Wörter mit Bindestrichen verbinden: `Kanal-Strategie-Newsletter.md`. Leerzeichen und Sonderzeichen vermeiden.
- Umlaute sind erlaubt.
- Termine bekommen das Datum vorne im Format `JJJJ-MM-TT`: `2026-03-12-Kickoff-Relaunch.md`. So sortiert der Ordner nach Zeit.
- Jede Markdown-Datei hat Frontmatter mit mindestens `titel:` und `bereich:`.
- Pro Thema eine Datei. Vor dem Anlegen suchen (Regel in `wissen-erfassen.md`).

## Subagent oder Hauptfenster

Ein Subagent lohnt sich, wenn die Aufgabe viel Material lesen muss und am Ende nur das Ergebnis zählt: ein ganzer Ordner, mehrere Meeting-Transkripte, eine lange Seite. Vorhandener Subagent: `wissen-destillieren` (macht aus einer Meeting-, Workshop- oder Weiterbildungsnotiz Themennotizen).

## Skills einsetzen

Passt zu einer Aufgabe ein Skill aus `.claude/skills/`, wird er ohne Rückfrage verwendet, und die Antwort nennt kurz, welcher. Öffentliche Skills holt `./skills-installieren.sh`; ein weiterer wird erst nach Zustimmung installiert und in `.claude/skills/SOURCES.md` eingetragen.

### Vor dem Bauen suchen

Bevor ein neuer Skill oder Agent entsteht, wird in dieser Reihenfolge gesucht: `.claude/skills/` und `.claude/agents/`, die in claude.ai oder Claude Code eingeschalteten Skills, der Plugin-Katalog, öffentliche Sammlungen auf GitHub. Erst wenn nichts passt, wird ein eigener Skill geschrieben, und die Antwort sagt, wo vorher gesucht wurde.
