---
titel: Modul 4, Befehle und Skills
bereich: Kurs
---
# Modul 4: Befehle, Agent und Skill

## Erklärung

Drei Begriffe, die oft verwechselt werden:

- **Befehl** (Slash Command): ein gespeicherter Ablauf, den du mit `/name` aufrufst.
- **Agent** (Subagent): eine eigene Rolle mit eigenen Anweisungen, an die Claude Teilaufgaben übergibt.
- **Skill**: eine Anleitung für eine Aufgabenart, die Claude bei Bedarf selbst lädt.

## Was im Setup liegt

| Name | Art | Use Case |
|---|---|---|
| `/start` | Befehl | Einrichtung in neun Schritten |
| `/kurs` | Befehl | dieser Kurs |
| `/notion-aufbau` | Befehl | Notion-Seiten und Datenbanken anlegen (Notion-Kurs N2) |
| `/notiz` | Befehl | Wissensnotiz nach Vorlage am richtigen Ort anlegen |
| `/meeting` | Befehl | Meeting-Extrakt in den Projektordner ziehen |
| `/assistentin` | Befehl | persönliche Assistentin aufrufen |
| `/fehler-merken` | Befehl | eine Korrektur als dauerhafte Regel eintragen |
| `wissen-destillieren` | Agent | aus einer Notion-Terminnotiz Themennotizen für den Vault ziehen |
| `grilling` | Skill (öffentlich, `./skills-installieren.sh`) | bei offenen Ideen in Runden nachfragen, bevor Claude ausarbeitet |

## Aufgabe

1. Tippe `/notiz` und lege eine Testnotiz zu einem Thema an, das du gerade lernst oder bearbeitest.
2. Prüfe: Hat sie Frontmatter, steht die Zusammenfassung in zwei Sätzen, zeigen die Wikilinks auf Dateien, die es gibt?
3. Lass mit `./skills-installieren.sh` den Skill `grilling` holen (Claude zeigt vorher, was geholt wird).

## Kontrollfrage

Was ist der Unterschied zwischen einem Befehl und einem Agenten? Antwort: Ein Befehl ist ein Ablauf, den du startest; ein Agent ist eine Rolle, an die Claude Teilaufgaben übergibt.
