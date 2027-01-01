# vibecoding

Lernspiele für die Oberstufe, entstanden mit Vibe Coding.

**Seite:** https://kingofwar1918.github.io/vibecoding/

## RZG – Lernspiel

| Spiel | Fach | Link |
|---|---|---|
| Zwischen den Kriegen, Regular: Rollenspiel Berlin 1918–1939 | RZG Geschichte | https://kingofwar1918.github.io/vibecoding/rzg-lernspiel/ |
| Zwischen den Kriegen, Extended | RZG Geschichte | https://kingofwar1918.github.io/vibecoding/rzg-lernspiel-extended/ |

- Dashboard für die Lehrperson: https://kingofwar1918.github.io/vibecoding/rzg-lernspiel/lehrer.html (Anmeldung mit dem Lehrerkonto in Firebase).
- Ergebnisse senden: Firebase Realtime Database, Stufe 2 (nur das Lehrerkonto liest). Beide Fassungen nutzen dieselbe Datenbank mit getrennten Bereichen (`regular`, `extended`). Aufbau in `rzg-lernspiel/EINRICHTUNG_Firebase.md`, Regeln in `rzg-lernspiel/firebase-regeln.json` (`LEHRER_UID` ersetzen).
- Gesendet wird nur ein Kürzel, das die Lehrperson vergibt, nie der Name. Der Name bleibt auf dem Gerät.
- Lehrpersonenbereich im Spiel (PIN unter `DATEN.lehrerPin`): direkt zu einem Kapitel springen, Ergebnisse, CSV.
- Gebaut aus Quellteilen (`bau.py`); die Quellen liegen bei der Lehrperson, hier nur die fertigen Dateien.

## Weitere Spiele

| Spiel | Fach | Link |
|---|---|---|
| Nebel über der Schweiz – Kantone-Abenteuer | Geografie | https://kingofwar1918.github.io/vibecoding/kantone/ |
| Hüter der Wortsteine – Wortarten-Abenteuer | Deutsch | https://kingofwar1918.github.io/vibecoding/wortarten/ |
| Verbenläufer: Laufspiel zu den sechs Zeitformen | Deutsch | https://kingofwar1918.github.io/vibecoding/verbenlaeufer/ |
| Kurs Nordost – Karte und Kompass (Beispielspiel) | Geografie | https://kingofwar1918.github.io/vibecoding/kurs-nordost/ |
| Westwärts – Kolumbus 1492 | Geschichte | https://kingofwar1918.github.io/vibecoding/westwaerts/ |

Jedes Spiel ist eine einzelne HTML-Datei ohne Login und ohne externe Abhängigkeiten. Inhalte (Fragen, Texte) stehen jeweils zuoberst im Code im Block `DATEN`.

## Hüter der Wortsteine

- Lehrerbereich auf dem Titelbild (PIN steht im Code unter `DATEN.lehrerPin`): Klassenmodus, eigene Wortlisten, Codes zum Überspringen, Online-Einstellungen.
- Codes zum Überspringen: `DATEN.codes`.
- Optional Firebase für Live-Übersicht und Abstimmung: Adresse unter `DATEN.online.datenbank`, Regeln in `wortarten/firebase-regeln.json`.
