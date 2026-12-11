---
titel: Kurs, Übersicht
bereich: Kurs
---
# Kurs: Das Setup Schritt für Schritt

Der Kurs führt durch das ganze Setup, vom leeren Rechner bis zum ersten echten Auftrag. Er läuft in Claude Code mit dem Befehl `/kurs`. Jedes Modul hat vier Teile: Erklärung, Aufgabe zum Selbermachen, Kontrollfrage, Weiter. Der Stand wird in `.claude/regeln/ueber-mich.md` unter `kurs_modul` gemerkt; `/kurs 3` springt zu Modul 3.

## Teil A: Grundlagen

| Modul | Thema | Dauer | Pflicht |
|---|---|---|---|
| 0 | [[Kurs/00-Vorbereitung]]: Konto, Claude Code, Repo, Ordner | 15 Min. | ja |
| 1 | [[Kurs/01-Connectoren]]: was verbunden wird und wie | 10 Min. | ja |
| 2 | [[Kurs/02-Spur-und-Zusaetze]]: Spur wählen (Studium, Arbeit), Zusätze mit Use Case | 5 Min. | ja |
| 3 | [[Kurs/03-Arbeitsweise]]: Regeln, Hooks, Vault, Korrekturen | 10 Min. | ja |

## Teil B: Notion-Kurs (Zusatz)

Wer Notion gewählt hat, geht den Notion-Kurs durch: `/kurs notion`, Übersicht in [[Kurs/Notion/Notion-Kurs]]. Er baut Dashboard, Datenbanken, Drive- und Gmail-Ordnung und die Routinen auf, in zwei Spuren (Studium oder Arbeit in der Organisation).

## Teil C: Befehle, Assistentin, Abschluss

| Modul | Thema | Dauer | Pflicht |
|---|---|---|---|
| 4 | [[Kurs/04-Skills-und-Befehle]]: Befehle, Agent, Skill, wann was | 10 Min. | ja |
| 5 | [[Kurs/05-Assistentin]]: persönliche Assistentin | 10 Min. | nach Wahl |
| 6 | [[Kurs/06-Abschluss]]: erster echter Auftrag, Pflege | 10 Min. | ja |

`/kurs` läuft A, dann B (falls gewählt), dann C. Mit `/kurs 4` oder `/kurs notion` lässt sich direkt springen.
