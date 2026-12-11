---
titel: Modul 0, Vorbereitung
bereich: Kurs
---
# Modul 0: Vorbereitung von Null

## Erklärung

Das Setup ist ein Ordner auf deinem Rechner (ein Git-Repo), in dem Claude Code arbeitet. Alles, was Claude über dich und dein Studium oder deine Arbeit wissen soll, liegt dort als Textdateien. Bei Anbietern liegt nur, was du bewusst über Connectoren verbindest (Notion, Drive, Gmail, Kalender).

## Was du brauchst

1. Ein Claude-Konto mit einem Plan, der Claude Code enthält (Preise und Umfang stehen bei Anthropic).
2. Claude Code auf dem Rechner (Terminal oder Desktop-App). Installationsweg: Anleitung bei Anthropic, Stichwort «Claude Code installieren».
3. Ein GitHub-Konto und Git auf dem Rechner.
4. Optional: Obsidian (kostenlos), um die Notizen schön zu lesen. Der Ordner ist gleichzeitig ein Obsidian-Vault.

## Aufgabe: Repo anlegen

1. Auf GitHub beim Template-Repo «Use this template» wählen, **Private** einstellen, einen Namen vergeben.
2. Im Terminal einen Ordner wählen, in dem deine Projekte liegen sollen (zum Beispiel `~/Projekte`), und klonen:

```bash
git clone <dein-repo-link> organisation-setup
cd organisation-setup
claude
```

3. Tippe `/kurs`.

## Welche Ordner es gibt und wozu

```
organisation-setup/
  CLAUDE.md               Kurzregeln, werden in jeder Session geladen
  .claude/                Regeln, Hooks, Befehle, Skills, Agent
  Arbeit/                 Projekte (Arbeit/Projekte/<Projekt>/), Aufgaben, Fachwissen
  Studium/                Module (Studium/Module/<Modul>/), nur bei Spur Studium
  Wissen/                 Themennotizen (Wissen/Studium/ für Lernstoff)
  Routinen/               Prompts für geplante Läufe in claude.ai (Notion-Kurs)
  00-Eingang/             alles Unsortierte, Claude sortiert es ein
  Vorlagen/               Grundlage für neue Notizen, wird nicht verändert
  Dashboard.md            Einstieg über alles
  Kurs/                   dieser Kurs
```

Die Ordner legt das Template an. Neu legt Claude nur an: `Arbeit/Projekte/<Projekt>/` und `Studium/Module/<Modul>/`, sobald es sie braucht.

## Kontrollfrage

Wohin kommt eine Datei, bei der du nicht weisst, wohin sie gehört? Antwort: nach `00-Eingang/`, Claude sortiert sie später ein.
