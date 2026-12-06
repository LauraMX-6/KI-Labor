# Ablauf der Live-Demo (ca. 10 Minuten)

Demo-Rechner: MacBook (Apple Silicon, 8 GB RAM), Docker Desktop läuft, Projektordner `~/ki-labor`.

**Vorher prüfen:** Docker Desktop läuft (Wal-Symbol) · `docker compose ps` zeigt zwei Container · Browser-Tabs vorbereitet: `localhost:3000`, `localhost:8888`, GitHub-Repository · **kein** Fenster mit dem Team-Key offen.

| # | Was zeigen | Wer | Was sagen |
|---|---|---|---|
| 1 | Terminal: `docker compose ps` | Rolle A | Zwei laufende Container. `3000:8080` heißt: Port 3000 auf dem Rechner wird auf Port 8080 im Container weitergeleitet. Der Browser spricht nur mit dem Container, die Anfrage ans Modell stellt das Open-WebUI-Backend per HTTPS (REST/JSON). |
| 2 | Open WebUI, neuer Chat mit `glm-5.3-flash`, eine Frage stellen | Rolle A | Das Modell läuft nicht bei uns, sondern bei der GWDG. Angebunden über eine OpenAI-kompatible API (Admin → Verbindungen). |
| 3 | `localhost:8888` und `localhost:8888/search?q=Wolfsburg&format=json` | Rolle B | Eigene Suchmaschine, JSON-Format muss in `settings.yml` erlaubt sein. In Open WebUI steht `http://searxng:8080/search`: Dienstname und interner Port, weil die Container sich im Docker-Netz über ihren Namen finden. |
| 4 | Vergleichstabelle (`docs/vergleichstest.md`) + die beiden Chats | Rolle B | Ohne Websuche: keine Daten und sogar falsche Angaben. Mit Websuche: SearXNG wurde abgefragt, Quellen sind sichtbar, die Antwort ist überprüfbar. |
| 5 | Chat mit `$Quellen-Check`, Wetterfrage mit Websuche | Rolle C | Skill = Markdown-Datei mit Regeln, kein Code. Jetzt Quelle mit Titel, Link und Datum und am Ende „Stand der Informationen“. |
| 6 | Live: `$Erklär-Coach` + Begriff aus der Vorlesung (z. B. „Volume“) | Rolle C | Unser eigener Skill: drei Stufen (ein Satz, Alltag, Fachdefinition) plus Kontrollfrage. |
| 7 | GitHub-Repository | Rolle A | README, Compose-Datei, `settings.yml`, Skills, **keine** `.env` (`git check-ignore -v .env`). |

**Falls etwas klemmt:** `localhost:3000` lädt nicht → 1–3 Minuten warten, `docker compose logs -f open-webui`. Websuche ohne Treffer → `docker compose logs searxng | grep -i error`, `json` in `settings.yml` prüfen, `docker compose restart searxng`.

**Nach der Demo:** Team-Key in Open WebUI löschen oder `docker compose down -v`.
