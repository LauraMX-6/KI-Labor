# Schritt 4 – Vergleichstest ohne / mit Websuche

**Frage (in zwei getrennten, neuen Chats):** „Wie ist das Wetter in Wolfsburg? Nenne die offizielle Quelle.“
**Modell:** `glm-5.3-flash` (GWDG Chat AI) · **Datum:** 06.12.2026, ca. 16:40–16:50 Uhr

| | ohne Websuche | mit Websuche |
|---|---|---|
| **Wurde gesucht?** | Nein. Das Modell sagt selbst, es habe keinen Zugriff auf Web- oder Wetterdaten. | Ja. Zwei Suchen über SearXNG (`search_web`) und ein Seitenabruf (`fetch_url`), in der Oberfläche als „Untersucht 2 search_web, fetch_url“ sichtbar. |
| **Quellen sichtbar?** | Nein. Es werden nur Webseiten **empfohlen** (DWD u. a.), aber keine Quelle wurde wirklich abgerufen. | Ja. Quellen-Chip „1 Quelle“ (wetterdienst.de) direkt an den Aussagen, dazu Links zum DWD. |
| **Antwort überprüfbar?** | Nein. Es gibt gar keine Wetterdaten, nur Hinweise, wo man nachschauen kann. | Weitgehend ja. Konkrete Werte (−2 °C, stark bewölkt, Wind West 8 km/h, Frostwarnung So 12 Uhr bis Mo 10 Uhr) mit Zeitstempel und anklickbarer Quelle. |
| **Auffällig (z. B. erfundene Werte)?** | Ja, mehrere **falsche Angaben**: „wetter.de“ wird als DWD-Portal bezeichnet (ist es nicht), die Domain „opp.bav.bund.de“ ist erfunden, und die WarnWetter-App wird als „kostenpflichtig“ bezeichnet (die Grundversion ist kostenlos). | Die Zahlen stammen von **wetterdienst.de** (private Seite, die DWD-Daten aufbereitet), nicht direkt vom DWD. Das wird aber offen gesagt. Kleiner Widerspruch: „geringe Niederschlagswahrscheinlichkeit“ und gleichzeitig „bis 60 % am Abend“. |

![ohne Websuche](screenshots/02-ohne-websuche.png)
![mit Websuche](screenshots/03-mit-websuche.png)

## Mit Skill „Quellen-Check“ (Schritt 5a)

Dieselbe Frage noch einmal, jetzt mit Websuche **und** `$Quellen-Check`:

- Jede Kernaussage (aktuelle Werte, Frostwarnung, Ausblick) hat eine eigene Quellenangabe.
- Die Quelle steht mit **Titel, Link und Abrufdatum** da („Wetter Wolfsburg – Vorhersage, abgerufen am 06.12.2026, 16:52 Uhr“).
- Das Modell unterscheidet ausdrücklich zwischen dem **DWD** als offizieller Quelle und **wetterdienst.de** als privater Seite.
- Die Antwort endet wie verlangt mit „**Stand der Informationen: 06.12.2026, 16:52 Uhr (MEZ)**“.
- Zusätzlich hat das Modell die aktuelle Uhrzeit abgefragt (`get_current_timestamp`), um das Datum richtig zu setzen.

→ Mit dem Skill ist die Antwort deutlich **besser überprüfbar** und ehrlicher in der Einordnung der Quellen.

![Quellen-Check](screenshots/04-skill-quellen-check.png)

## Eigener Skill „Erklär-Coach“ (Schritt 5b)

Frage: „$Erklär-Coach Was bedeutet 3000:8080 in unserer docker-compose.yml?“

- Die Antwort hält genau die drei Stufen ein: **In einem Satz**, **Alltagsbeispiel** (Hotel: Tür 3000 außen, Zimmer 8080 innen), **Fachdefinition** (Port-Mapping HOST:CONTAINER).
- Sie enthält ein Code-Beispiel aus unserer Compose-Datei und endet mit einer **Kontrollfrage**.
- Die Regel „Nichts erfinden“ greift: Das Modell sagt offen, dass es unsere Datei nicht einsehen kann.
- Beobachtung: Die Kontrollfrage (`8080:3000`) ist eine Fangfrage. Im Container lauscht dann nichts auf Port 3000, also würde Open WebUI **gar nicht** erreichbar sein. Das zeigt gut, dass man die Antworten trotzdem selbst prüfen muss.

![Erklär-Coach](screenshots/05-skill-erklaer-coach.png)
