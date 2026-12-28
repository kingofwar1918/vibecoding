# Datenbank (Firebase): so ist sie eingerichtet

Stand 28.12.2026. Alles ist eingerichtet, hier steht nur, was wo liegt.

| | |
|---|---|
| Projekt | `zwischen-den-kriegen`, https://console.firebase.google.com/project/zwischen-den-kriegen |
| Datenbank | Realtime Database, Standort Belgien (europe-west1) |
| Bereiche | `regular/eingaben` und `extended/eingaben` |
| Lehrerkonto | E-Mail und Passwort, Selbstregistrierung ist ausgeschaltet |
| Google Analytics, Gemini | ausgeschaltet |
| Dashboard Regular | https://kingofwar1918.github.io/vibecoding/rzg-lernspiel/lehrer.html |
| Dashboard Extended | https://kingofwar1918.github.io/vibecoding/rzg-lernspiel-extended/lehrer.html |

## Wer darf was?
- Lernende dürfen nur ihren eigenen Eintrag senden. Lesen, ändern und löschen von fremden Einträgen geht nicht.
- Nur das Lehrerkonto kann lesen und löschen.
- Die Regeln stehen in `firebase-regeln.json`. `LEHRER_UID` steht dort für die Nutzer-UID des Lehrerkontos.
- Der Web-API-Schlüssel im Quelltext ist kein Geheimnis. Geschützt wird über die Regeln und das Passwort.

## Was gespeichert wird
- Kürzel, Klasse, Kapitel und Ort im Spiel, Ergebnisse, Selbsteinschätzung, eigene Antworten, Karma, Täterweg, Entscheidungen, Spielzeit, Spielstand-Code.
- Kein Name. Wer zu welchem Kürzel gehört, steht nur auf der ausgedruckten Liste der Lehrperson.

## Zurücksetzen
Im Dashboard auf «Zurücksetzen …»: ein Kürzel, eine Klasse oder alles. Vorher CSV exportieren. Der Spielstand auf dem Gerät bleibt, dort «Neues Spiel» wählen.

## Neues Lehrerkonto
1. Authentication, Tab «Nutzer», «Nutzer hinzufügen».
2. Die neue Nutzer-UID in den Regeln eintragen (viermal) und veröffentlichen.
