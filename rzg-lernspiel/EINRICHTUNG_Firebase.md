# Einrichtung: Ergebnisse senden und Dashboard (Firebase)

Einmalig, etwa 10 Minuten. Danach senden die Spiele der Lernenden ihre Ergebnisse mit einem Kürzel, und du siehst sie im Dashboard:
https://kingofwar1918.github.io/vibecoding/rzg-lernspiel/lehrer.html

## 1. Firebase-Projekt anlegen
1. https://console.firebase.google.com → «Projekt hinzufügen» → Name z.B. `rzg-lernspiel` → Google Analytics **ausschalten** → erstellen.

## 2. Realtime Database
2. Menü «Build» → «Realtime Database» → «Datenbank erstellen» → Standort **europe-west1 (Belgien)** → **«Im gesperrten Modus starten»** (nicht Testmodus).
3. Oben steht die Adresse, z.B. `https://rzg-lernspiel-default-rtdb.europe-west1.firebasedatabase.app` → kopieren.

## 3. Lehrerkonto
4. «Build» → «Authentication» → «Los geht's» → Anmeldeart **E-Mail/Passwort** aktivieren.
5. Tab «Users» → «Nutzer hinzufügen» → deine E-Mail und ein eigenes Passwort (nur du kennst es).
6. In der Liste die **Nutzer-UID** dieses Kontos kopieren.

## 4. Regeln einspielen
7. Realtime Database → Tab «Regeln» → Inhalt von `firebase-regeln.json` einfügen → **`LEHRER_UID` durch deine UID ersetzen** (zweimal) → «Veröffentlichen».

## 5. Web-API-Schlüssel
8. Zahnrad → «Projekteinstellungen» → Tab «Allgemein» → «Meine Apps» → Web-App `</>` hinzufügen (Name egal, kein Hosting) → aus dem angezeigten Code den Wert von **`apiKey`** kopieren.

## 6. Werte eintragen
9. Datenbank-Adresse und `apiKey` in `b_daten.js` unter `DATEN.online` eintragen (oder Claude schicken), dann `python3 bau.py` und neu hochladen.
   - Der `apiKey` ist kein Geheimnis, er steht in jeder Web-App im Quelltext. Geschützt wird über die Regeln und dein Passwort.

## 7. Prüfen
10. Im privaten Browserfenster `<Datenbank-Adresse>/zdk/eingaben.json` öffnen → es muss **«Permission denied»** erscheinen.
11. Spiel öffnen, mit Kürzel `TEST-01` starten, eine Wissenskarte lösen → im Dashboard anmelden → `TEST-01` erscheint. Testeintrag danach im Dashboard löschen.

## Was gespeichert wird
- Kürzel (z.B. `KK9-07`, von dir vergeben), Klasse (optional), Kapitel und Ort im Spiel, Ergebnisse der Wissenskarten und des Abschlusses, Selbsteinschätzung, Entscheidungen im Spiel, Spielzeit, Spielstand-Code (ohne Namen).
- **Kein Name.** Den Namen, den die Lernenden beim Start eingeben, sendet das Spiel nicht.
- Lesen kann nur dein Lehrerkonto. Die Lernenden schreiben nur ihren eigenen Eintrag.
- Nach der Einheit: im Dashboard CSV exportieren und die Einträge löschen. Die Datenbank ist kein Archiv.
- Ob das an deiner Schule so zulässig ist (Leistungsdaten bei einem externen Dienst, Standort EU), klärst du mit der Schulleitung.
