# CLAUDE.md – nanobob

## Entscheidungen

- **Grundlage:** Claude-Artefakt mit `desktop`-Capability, als Windows-App installiert. Plan B: Electron.
- **Prompt-Builder:** läuft über Bobs Claude-Abo (Artefakt-Capability `sample`).
- **KIE-Key:** liegt in `nanobob\config\kie-key.txt`, kommt nie ins Repo.
- **Prompt-Skills:** je Skill ein Ordner mit `SKILL.md` und `references/`.
- **Ablage:** Bilder plus je eine JSON-Datei pro Bild, in Unterordnern je Monat.
- **Bilderordner:** `F:\Meine Ablage\NanoBob` (Google Drive, Laufwerk F:). Die App muss prüfen, ob der Ordner erreichbar ist, und sonst klar melden: Google Drive starten; nicht generieren, solange nicht gespeichert werden kann. (Vorher G:\DRIVE\NanoBob auf externer Platte, am 2026-12-06 verworfen, weil die Platte oft nicht angeschlossen ist.)
- **Kostenschutz:** Credit-Vorschau vor jedem Auftrag, Rückfrage ab 20 Credits, Tageslimit am KIE-Key.
- **Reihenfolge:** Schritt 0 Machbarkeitstest, Stufe 1 Generator, Stufe 2 Prompt-Builder.

## KIE.ai

- Modelle: `nano-banana-2-1`, `nano-banana-pro`, `nano-banana-3` (8K, `background` statt `output_format`), `gpt-image-2-5-sunburst` (Credits siehe `config/settings.json`)
- Werkzeug: `nano-banana-3-layer-decomposition` (input image_url, resolution; mehrere resultUrls: Hintergrund + PNG-Ebenen)
- Auftrag anlegen: `POST https://api.kie.ai/api/v1/jobs/createTask`
- Status abfragen: `GET https://api.kie.ai/api/v1/jobs/recordInfo?taskId=…`
- Guthaben: `GET https://api.kie.ai/api/v1/chat/credit`
- Upload-API: `https://kieai.redpandaai.co` (Uploads bleiben 24 h)
- Polling statt Callback.
- Ergebnis-URLs sofort herunterladen.
