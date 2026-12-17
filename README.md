# Claude-Setup für Organisation

*Ein Setup von [Communicated by L](https://communicated-by-l.pages.dev), Lara Kohlbrenner. Your voice, but louder.*

Ein Arbeitsplatz für [Claude Code](https://claude.com/claude-code) für Studium und Arbeit in einer Organisation. Das Repo ist zugleich ein Obsidian-Vault. Es enthält Regeln, Befehle, Routinen und eine persönliche Assistentin, dazu ein Notion-System mit Dashboard, das sich mit Claude aktuell hält: Aufgaben, Projekte oder Module und Sitzungen, Drive und Gmail geordnet, Wissen im Vault.

Das Setup kennt am Anfang weder dich noch deine Organisation. Du richtest es mit `/start` ein oder gehst `/kurs` Modul für Modul durch. Zu jeder Wahl steht der Use Case, damit du entscheiden kannst, ob du sie brauchst.

Für Kommunikation und Marketing (Marken-Steckbrief, Social-Media-Team, Video, Command Center) gibt es das Schwesterrepo «Claude-Setup für Kommunikation».

## Was drin ist

| Bereich | Was Claude dafür mitbringt |
|---|---|
| Kurs | `/kurs` ist ein geführter Kurs: Ordner, Connectoren, Wahl von Spur und Zusätzen, Arbeitsweise, Befehle und Skills, Assistentin, Abschluss. Die Module stehen auch als Notizen in `Kurs/`. |
| Notion-Kurs | `/kurs notion`: Dashboard, Datenbanken, Regeln für ein ruhiges Notion, Drive- und Gmail-Ordnung, Routinen, Wissen nach Obsidian, Prüfen und Pflegen. Zwei Spuren: Studium oder Arbeit in der Organisation, auch kombinierbar. |
| Einrichtung | `/start` führt in neun Schritten durch Person, Spur, Werkzeuge, Assistentin, Notion, Routinen, Skills und Probelauf. |
| Notion | `/notion-aufbau` legt Seiten und Datenbanken an (Aufgaben, Projekte oder Module, Sitzungen, Notizen & Wissen) und das Dashboard. Die Struktur steht danach in `Einstellungen/notion-struktur.md`. |
| Routinen | Vier Prompts in `Routinen/` für geplante Läufe in claude.ai: Tagesroutine, Drive Watcher, Meeting-Zuordnung, Wissen nach Obsidian. |
| Assistentin | `/assistentin` nimmt Aufgaben, Termine, Mails und Notizen entgegen und legt sie ab; Mails senden und Termine zusagen nur nach deinem Okay. |
| Wissen | `/notiz` und `/meeting` legen Notizen nach Vorlage an, ein Hook legt passende Notizen vor jede Antwort, der Agent `wissen-destillieren` zieht Themennotizen aus Notion-Terminnotizen. |
| Lernen | `/fehler-merken` trägt eine Korrektur als Regel ein, damit sie in jeder künftigen Session gilt. |

## Voraussetzungen

- Claude Code (Terminal, Desktop-App oder IDE) und ein Claude-Konto
- Git
- Python 3.9 oder neuer (für die Hooks)
- Optional: [Obsidian](https://obsidian.md) zum Lesen und Bearbeiten des Vaults
- Windows: Die Hooks suchen `python3`, `python` und `py`. Ist Python nicht installiert, bleiben sie aus; Python von python.org mit «Add python.exe to PATH» installieren.
- Optional, je nach Wahl: Connectoren für Notion, Google Drive, Gmail, Kalender, Consensus. Routinen laufen in claude.ai und brauchen einen Plan, der sie erlaubt; welcher, steht bei Anthropic. Preise stehen beim Anbieter. Ohne Connectoren läuft das Setup mit dem Vault.

## Einrichten

1. Den Code für den Kurs auf der Website eingeben und Lara deinen GitHub-Namen schicken. Sie lädt dich in dieses Repo ein. Dann auf GitHub «Use this template» wählen und ein **privates** Repo anlegen. Der Vault enthält später deine Notizen.
2. Das neue Repo klonen und im Ordner Claude Code starten:

   ```bash
   git clone <URL-deines-Repos> organisation-setup
   cd organisation-setup
   claude
   ```

3. `/kurs` eingeben für den geführten Kurs, oder `/start` für die schnelle Einrichtung. Beide führen durch Fragen. Jeder Schritt lässt sich überspringen und später fortsetzen.
4. Optional den öffentlichen Skill `grilling` holen:

   ```bash
   ./skills-installieren.sh
   ```

   Das Skript zeigt zuerst, was es von GitHub holt, und fragt nach. Quelle und Lizenz: `.claude/skills/SOURCES.md`.

## Aufbau

```
CLAUDE.md                 Regeln für jede Session, kurz gehalten
.claude/
├── regeln/               ausführliche Regeln, bei Bedarf gelesen (assistentin.md, …)
├── agents/               Agent wissen-destillieren
├── commands/             Slash-Befehle
├── skills/               öffentliche Skills kommen per Skript dazu
├── hooks/                Vorlagenschutz, Frontmatter-Prüfung, Wissensabruf, Einrichtungshinweis
└── settings.json         wann welcher Hook läuft
Arbeit/                   Projekte, Aufgaben, Fachwissen
Studium/                  Module (bei Spur Studium)
Wissen/                   Themennotizen
Routinen/                 Prompts der Routinen und Protokoll
Vorlagen/                 Vorlagen für neue Notizen, werden nicht verändert
Kurs/                     Kurs (`/kurs`) und Notion-Kurs (`/kurs notion`)
00-Eingang/               Unsortiertes
Einstellungen/            ueber-mich.md und notion-struktur.md (ausserhalb von .claude/, damit /start sie ohne Rückfrage schreiben kann)
Dashboard.md              Einstieg über alles
```

Obsidian: den Ordner als Vault öffnen.

## Sicherheit und Datenschutz

- Lege das Repo privat an, solange Notizen aus Studium oder Arbeit darin stehen. Veröffentliche nur eine bereinigte Kopie.
- Keine Passwörter, API-Keys und Tokens in Dateien. Keys kommen über Umgebungsvariablen.
- Hooks führen Python-Skripte aus. Lies `.claude/hooks/` und `.claude/settings.json`, bevor du ein fremdes Setup benutzt, auch dieses.
- Routinen arbeiten ohne dich. Sie senden keine Mails, löschen nichts und teilen nichts; das steht in jedem Routinen-Prompt. Lies die Prompts, bevor du eine Routine anlegst.
- Wenn Arbeitsunterlagen deines Arbeitgebers in Notion, Drive oder im Vault landen: kläre vorher, ob eure Richtlinien das erlauben.

## Anpassen

Das Setup lernt durch Korrekturen. Sagst du, dass etwas nicht passt, schreibt `/fehler-merken` die Regel an den richtigen Ort. Neuer Befehl oder Agent: erst in `.claude/` suchen, ob es das schon gibt, dann bauen und in `.claude/regeln/vault-struktur.md` eintragen.

## Von Communicated by L

Das Setup stammt aus der täglichen Arbeit von Communicated by L. Wer es nicht allein einrichten will, findet auf [communicated-by-l.pages.dev](https://communicated-by-l.pages.dev) den Gratis-Check und die Angebote für Einrichtung und Begleitung.

## Lizenz

Alle Rechte vorbehalten (`LICENSE`). Das Repo ist privat und wird einzeln per Einladung freigegeben. Nutzen und anpassen für die eigene Arbeit ist erlaubt, Weitergeben, Verkaufen und Nachbauen nicht. Öffentliche Skills, die `skills-installieren.sh` holt, behalten ihre eigene Lizenz.
