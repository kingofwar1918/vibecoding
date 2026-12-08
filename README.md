# vibecoding

Lernspiele für die Oberstufe, entstanden mit Vibe Coding.

**Seite:** https://kingofwar1918.github.io/vibecoding/

## Spiele

| Spiel | Fach | Link |
|---|---|---|
| Nebel über der Schweiz – Kantone-Abenteuer | Geografie | https://kingofwar1918.github.io/vibecoding/kantone/ |
| Hüter der Wortsteine – Wortarten-Abenteuer | Deutsch | https://kingofwar1918.github.io/vibecoding/wortarten/ |

Jedes Spiel ist eine einzelne HTML-Datei ohne Login und ohne externe Abhängigkeiten. Inhalte (Fragen, Texte) stehen jeweils zuoberst im Code im Block `DATEN`.

## Hüter der Wortsteine

- Lehrerbereich auf dem Titelbild (PIN steht im Code unter `DATEN.lehrerPin`): Klassenmodus, eigene Wortlisten, Codes zum Überspringen, Online-Einstellungen.
- Codes zum Überspringen: `DATEN.codes`.
- Optional Firebase für Live-Übersicht und Abstimmung: Adresse unter `DATEN.online.datenbank`, Regeln in `wortarten/firebase-regeln.json`.
