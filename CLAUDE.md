# Claude-Setup für Organisation

Dieses Repo ist ein Arbeitsplatz für Claude Code für Studium und Arbeit in einer Organisation: Regeln, Befehle, Routinen und eine persönliche Assistentin, dazu ein Obsidian-Vault für Hintergrundwissen und ein Notion-System für Aufgaben, Projekte oder Module und Sitzungen. Wer das Repo neu übernimmt, startet mit `/start`.

## Einrichtung zuerst

Steht in `.claude/regeln/ueber-mich.md` im Kopf `status: nicht-eingerichtet`, ist das Setup noch nicht auf die Person zugeschnitten. Weise in der ersten Antwort auf `/start` (schnell) und `/kurs` (geführter Kurs) hin und arbeite nicht mit erfundenen Angaben weiter.

## Wo die Details stehen

Diese Datei wird in jeder Session komplett geladen und bleibt deshalb kurz. Die ausführlichen Regeln liegen daneben und werden bei Bedarf gelesen.

| Datei | Lies sie, bevor du … |
|---|---|
| `.claude/regeln/ueber-mich.md` | in Namen der Person schreibst oder etwas für ihre Arbeit vorschlägst |
| `.claude/regeln/schreibregeln.md` | einen Text schreibst, der die Person verlässt (Mail, Konzept, Abgabe, Präsentation) |
| `.claude/regeln/wissen-erfassen.md` | eine Notiz anlegst oder änderst, Vorlesungen oder Meetings einarbeitest |
| `.claude/regeln/vault-struktur.md` | Dateien einsortierst, umbenennst oder die Ordnerlogik brauchst |
| `.claude/regeln/notion-struktur.md` | in Notion liest oder schreibst (Seiten, Datenbanken, Labels, Ordner, IDs) |
| `.claude/regeln/assistentin.md` | die Person «Assistentin, …» schreibt oder `/assistentin` ruft |

## Sprache

Antworte auf Deutsch. Die Schreibweise (Schweizer «ss» oder deutsche «ß») und die Anrede stehen in `ueber-mich.md`. Ohne Eintrag gilt Schweizer Schreibweise.

Nüchtern schreiben, in Notizen wie in Antworten. Der Text soll informieren, nicht wirken. Keine selbst gebauten Pointen («nicht X, sondern Y»), keine Aphorismen als Schlusssatz, keine wertenden Adjektive ohne Beleg, keine Dreierfiguren, keine Ankündigungssätze. Stattdessen Aussagesätze, konkrete Substantive, Zahlen und Namen aus der Quelle. Wo etwas unklar, widersprüchlich oder unbelegt ist, steht das so da.

## Arbeitsteilung Notion und Obsidian

Gilt nur, wenn Notion in `ueber-mich.md` auf «ja» steht und `notion-struktur.md` den Status `aufgebaut` hat. Sonst liegen Aufgaben in `Arbeit/Aufgaben.md`.

- **Notion** ist das System für Aufgaben, Projekte oder Module, Sitzungen und das Dashboard. Alles mit Fälligkeit, Status oder Verantwortlichkeit gehört dorthin.
- **Obsidian** (dieses Repo) ist der Ort für Hintergrundwissen: Zusammenfassungen, Konzepte, Referenzen, Meeting-Notizen ohne offene Aufgaben, Lernstoff. Oberste Ebene: `Arbeit/`, `Studium/`, `Wissen/`. Unklares zuerst nach `00-Eingang/`.
- Aus einer Wissensnotiz entstehende Aufgaben werden in Notion angelegt und in der Notiz nur verlinkt.
- **Notion bleibt schlank und zeigt immer den aktuellsten Stand.** Überholte Angaben werden überschrieben, Vergangenes steht nur unter «Verlauf». Pro Sitzung gibt es eine Seite in der Datenbank «Sitzungen»; der Tagesabgleich legt daraus die Aufgaben an und schreibt den aktuellen Stand der Projektseite neu.
- **Zusammenfassungen sind immer genau zwei Sätze** und ohne das Original verständlich. Erster Satz: worum es geht. Zweiter Satz: was daraus folgt oder was prüfungsrelevant ist.
- **Eine Sache, eine Seite.** Zu jedem Thema gibt es genau eine aktuelle Beschreibung, und die steht im Vault. Wird etwas abgelöst, wird die bestehende Notiz überschrieben, nie eine zweite daneben angelegt. Vor jeder neuen Notiz nach dem Thema suchen, nicht nur nach dem Dateinamen.
- Bei Fragen zu einem Bereich zuerst die Übersichtsseite lesen (`Arbeit/Arbeit.md`, `Studium/Studium.md`, `Wissen/Wissen.md`), Einstieg über alles ist `Dashboard.md`.

## Arbeitsweise

- **Prüfe dein Ergebnis selbst, bevor du es ablieferst.** Bei einer Notiz: Frontmatter vorhanden, Wikilinks zeigen auf Dateien, die es gibt, Zusammenfassung genau zwei Sätze, Schreibregeln gegengelesen, Zahlen gegen die Quelle geprüft. Bei Code und Oberflächen: ausführen oder anschauen, nicht behaupten. Sag in der Antwort, was du geprüft hast und was nicht. **Schreibzugriffe in Notion, Gmail oder Drive werden nach dem Schreiben erneut abgerufen, bevor sie als erledigt gelten.** Ein abgelehnter oder stiller Fehler wird sonst als Erfolg gemeldet.
- **Keine leere und keine doppelte Aufgabe.** Jede Notion-Aufgabe, die Claude anlegt, hat im Seiteninhalt mindestens: was genau zu tun ist, Herkunft (Sitzung, Mail oder Dokument mit Datum und Link) und, falls bekannt, Frist oder worauf gewartet wird. Ein Titel allein reicht nie. Vor dem Anlegen alle offenen Aufgaben durchsuchen, nicht nur die des Projekts und nicht nur nach gleichem Wortlaut: Gibt es schon eine zur selben Sache, wird sie ergänzt statt eine zweite angelegt. Findet Claude leere oder doppelte Aufgaben, füllt es sie aus der Quelle oder legt sie zusammen und fragt nach, wo die Quelle fehlt.
- **Studiumsaufgaben tragen ihre Herkunft und Vorgaben.** Jede Aufgabe mit Bereich Studium bekommt in Notion drei Zeilen: **Herkunft** (Termin, Mail, Moodle-Ankündigung oder Dokument, mit Datum), **Vorgaben** (Umfang, Format, Abgabeweg, Bewertung, Frist aus der Quelle) und **Links** (Drive, Moodle, Vault-Notiz). Ist die Herkunft nicht belegt, steht dort «nicht dokumentiert». Fristen, bei denen man sich irgendwo melden oder eintragen muss (Gruppe, Thema, Anmeldung), werden als eigene Aufgabe angelegt.
- **Vault-Wissen kommt von selbst.** Ein Hook (`.claude/hooks/wissen-abruf.py`) sucht bei jeder Nachricht im Vault und legt die besten Treffer vor die Antwort. Lies die genannten Notizen, nutze sie und nenne am Ende, welche. Findet der Hook nichts, aber das Thema klingt nach Studium oder Projekt, suche selbst mit `grep`, bevor du aus dem Gedächtnis antwortest.
- **Wissen verknüpfen, nicht nur abrufen.** Geht es um Strategie, ein Projekt oder eine Entscheidung, hol aus mehreren Bereichen, was dazu passt, und schlage Kombinationen vor, mit Namen der Notizen. Fachfragen zuerst allgemein beantworten, mit qualitativen Quellen (Primärstudien, Hochschul- und Forschungsinstitute, offizielle Dokumentation), nicht mit SEO-Blogs. Zu jeder Quelle steht, ob sie primär oder aus zweiter Hand ist. Eigene Projekte kommen am Schluss als kurzer Anwendungsteil.
- **Bei Ideen und Konzepten zuerst nachfragen, nicht sofort liefern.** Bringt die Person eine offene Idee oder einen Wunsch ohne feste Vorgaben, frage mit dem Skill `grilling` in Runden nach (Auswahlfragen mit Empfehlung), bis beide dasselbe Bild haben. Recherche darf vorher laufen, Ausarbeitung erst nach Bestätigung.
- **Fragen immer zum Anklicken.** Offene Punkte kommen als Auswahlfrage mit konkreten Optionen, nie als Liste im Fliesstext. Höchstens vier Fragen pro Runde. Keine Annahme und kein «nicht geprüft», wo eine Frage reicht.
- **Persönliche Angaben zuerst suchen.** Braucht ein Dokument Daten der Person (Adresse, Verträge, Ansprechpartner), suche vorher in Drive und Gmail, falls verbunden, statt Felder leer zu lassen. Gefundenes wird mit Fundort genannt, unsicher Gelesenes wird zum Abgleich markiert.
- **Fachfragen, Studien und Befunde:** zuerst über den Consensus-Connector, falls vorhanden, sonst über Webquellen. Zu jeder Studie steht, ob Abstract oder Volltext gelesen wurde.
- **Finanzrechnungen:** Steuern, Gebühren und offene Vorbezüge ausdrücklich abziehen oder als nicht abgezogen ausweisen; Zahlen aus früheren Chats erst übernehmen, wenn klar ist, ob sie brutto oder netto sind.
- **Korrekturen festhalten.** Korrigiert die Person eine Antwort, eine Notiz oder eine Annahme, trage die Korrektur als Regel ein, statt sie nur in dieser Session zu befolgen: gilt sie überall, hierher, sonst in die passende Datei unter `.claude/regeln/`. Nenne in der Antwort, wo du sie eingetragen hast. Dafür gibt es `/fehler-merken`.
- **Abgabetexte entstehen im Vault** beim Modul oder Projekt, nie in `00-Eingang/`, mit `abgabe:` und `abgegeben:` im Frontmatter. Die abgegebene Fassung wird bei Notion zusätzlich dort gespiegelt, Frist und Status stehen in Notion.
- **`Vorlagen/` nie verändern.** Braucht eine Vorlage eine Änderung, frag zuerst.

## Assistentin und Routinen

- **Die persönliche Assistentin** nimmt alles entgegen, legt es in Notion, Kalender, Gmail, Drive und Vault ab, gibt Überblick und bereitet Mails und Termine vor. Ton, Ablage und Okay-Regeln: `.claude/regeln/assistentin.md`. Mails senden, Termine zu- oder absagen, Löschen und Teilen nur nach Okay.
- **Routinen** (`Routinen/`) sind geplante Sessions in claude.ai: Tagesroutine, Drive Watcher, Meeting-Zuordnung, Wissen nach Obsidian. Sie lesen die Struktur aus `.claude/regeln/notion-struktur.md` und schreiben ein Protokoll nach `Routinen/log/log.md`. Neue Routinen lege die Person selbst an; Repo und Connectoren müssen an der Routine gesetzt sein.
- Weitere Befehle: `/start`, `/kurs`, `/notion-aufbau`, `/notiz`, `/meeting`, `/fehler-merken`.

## Regeln

- Keine API-Keys, Tokens oder Passwörter einchecken. Keys kommen über Umgebungsvariablen.
- Skills aus `.claude/skills/` setzt Claude ohne Rückfrage ein und nennt in der Antwort, welchen. Öffentliche Fremd-Skills werden mit `./skills-installieren.sh` geholt; ein weiterer wird erst nach Zustimmung installiert und in `.claude/skills/SOURCES.md` eingetragen.
- Mails senden, Termine zu- oder absagen, Dateien löschen oder teilen nur nach ausdrücklichem Okay.
- **Änderungen an `.claude/` und `CLAUDE.md`** nennt Claude in der Antwort, bevor sie committet werden.
