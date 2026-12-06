# Nanobob – Übergabe auf einen zweiten PC

Stand: 6.12.2026

## Was es gibt

| Teil | Wo | Wandert wie |
| --- | --- | --- |
| App (Code, läuft als Claude-Artefakt) | https://claude.ai/artifact/XFmx71E3YRurDfgiKibQwJ | Hängt an deinem Claude-Account, nichts kopieren |
| Quellcode, Einstellungen, CLAUDE.md | GitHub `chboehne-a11y/nanobob` | `git clone` |
| KIE-Key | `config\kie-key.txt` | Absichtlich nicht im Repo, selbst übertragen |
| Bilder + JSON + Vorschauen | `F:\Meine Ablage\NanoBob` (Google Drive) | Synchronisiert Google Drive |
| Prompt-Skills | `~\ClaudeCode\skills-optimized\nano-banana-…` | Selbst kopieren |
| Plan | https://claude.ai/artifact/ApXGQNAJZxtMGSkEWTWqGU | Hängt am Account |

Stufe 1 (Generator) ist abgenommen. Stufe 2 (Prompt-Builder) ist gebaut, dein Test steht aus.

## Einrichtung auf dem zweiten PC

1. Claude-Desktop-App installieren und mit demselben Account anmelden.
2. Git für Windows installieren, falls noch nicht da (https://git-scm.com/download/win).
3. In PowerShell:
   ```
   mkdir $HOME\ClaudeCode
   cd $HOME\ClaudeCode
   git clone https://github.com/chboehne-a11y/nanobob.git
   ```
   Der Ordner muss genau `<dein Benutzerordner>\ClaudeCode\nanobob` heißen, die App sucht dort.
4. `kie-key.txt` nach `ClaudeCode\nanobob\config\` legen. Per USB-Stick oder Passwortmanager, nicht per Mail oder Cloud-Ordner.
5. Den Skill-Ordner `nano-banana-pro-prompt-generator` nach `ClaudeCode\skills-optimized\` kopieren.
6. Google Drive für Desktop installieren und prüfen, unter welchem Laufwerk „Meine Ablage“ liegt.
   - Ist es `F:\Meine Ablage`: nichts tun.
   - Sonst `config\settings.local.json` anlegen (wird nicht ins Repo übernommen), zum Beispiel:
     ```
     { "imageDir": "G:\\Meine Ablage\\NanoBob" }
     ```
7. Die App-URL oben in der Claude-Desktop-App öffnen, „Als App installieren“, starten, Zugriff erlauben.
8. Kontrolle: Guthaben oben rechts erscheint, die Galerie zeigt deine bisherigen Bilder, im Prompt-Builder steht dein Skill.

## Weiterentwickeln

Entwickelt wird im Claude-Projekt „Nanobob“, nicht auf einem bestimmten PC. Claude ändert den Code, schreibt ihn ins Repo und veröffentlicht die App neu. Auf jedem PC reicht danach ein Neustart der App.

Auf dem PC selbst brauchst du nur:
- `git pull` in `ClaudeCode\nanobob`, wenn sich `config\settings.json` oder `CLAUDE.md` geändert haben.
- Remote Control für Aufgaben direkt auf dem PC (Ordner prüfen, Git). Beim ersten Mal fragt Claude nach dem Ordner `ClaudeCode` auf dem neuen PC.

## Regeln, die überall gelten

- Pro Auftrag Credit-Vorschau, Rückfrage ab 20 Credits (`confirmAboveCredits`).
- Fehlt der Bilderordner, generiert die App nichts.
- Ergebnis-URLs von KIE laufen nach rund 24 h ab, die App lädt sofort herunter.
- Nie zwei PCs gleichzeitig dieselben Dateien in `config` ändern lassen; Bilder kollidieren nicht, weil jeder Dateiname eine Zufallsendung hat.
