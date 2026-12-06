# KI-Labor – Deploy Your Own AI Chatbot

Ein eigener KI-Chatbot auf dem eigenen Rechner: **Open WebUI** als Oberfläche, ein **Sprachmodell per API** (GWDG Chat AI, OpenAI-kompatibel), **SearXNG** als eigene Websuche und zwei **Skills** mit festen Arbeitsanweisungen. Alles läuft in Docker-Containern und wird mit einer einzigen `docker-compose.yml` gestartet.

| Level | Was passiert | Status |
|---|---|---|
| 1 | Browser → Open WebUI → LLM (per API) | ✅ |
| 2 | Open WebUI fragt zusätzlich SearXNG per HTTP/JSON (Websuche) | ✅ |
| 3 | Eigene Skills geben dem Modell feste Regeln | ✅ |

---

## 1. Projektbeschreibung

Open WebUI ist eine Chat-Oberfläche wie ChatGPT, die wir selbst betreiben. Sie hat kein eigenes Modell. Jede Frage schickt das Open-WebUI-**Backend** per HTTPS an eine OpenAI-kompatible REST-API (`/v1/chat/completions`, JSON). Ist die Websuche eingeschaltet, fragt das Backend vorher unsere eigene Suchmaschine **SearXNG** im Docker-Netz ab (`http://searxng:8080/search?format=json`) und gibt die Treffer als Kontext an das Modell weiter. **Skills** sind Markdown-Dateien (`SKILL.md`) mit Arbeitsanweisungen. Das Modell liest sie mit und hält sich daran, Code wird dabei nicht ausgeführt.

## 2. Skizze der digitalen Infrastruktur

```mermaid
flowchart LR
    B["Browser<br/>http://localhost:3000"] -->|"HTTP · Port 3000"| H

    subgraph R["Demo-Rechner (macOS, Docker Desktop)"]
        H(("Port 3000 / 8888<br/>auf dem Rechner"))
        subgraph N["Docker-Netz ki-labor_default"]
            OW["open-webui<br/>Container-Port 8080"]
            SX["searxng<br/>Container-Port 8080"]
        end
        V[("Volume<br/>open-webui-data")]
        S["./searxng/settings.yml<br/>(Bind-Mount)"]
    end

    H -->|"3000:8080"| OW
    H -->|"8888:8080"| SX
    OW -->|"HTTP/JSON<br/>http://searxng:8080/search"| SX
    OW --- V
    SX --- S
    OW -->|"HTTPS · REST/JSON<br/>/v1/chat/completions"| LLM["LLM-API<br/>chat-ai.academiccloud.de<br/>Modell glm-5.3-flash"]
    SX -->|"HTTPS"| WEB["Suchmaschinen<br/>(Google, Bing, Wikipedia …)"]
```

**Wichtig:** Der Browser spricht nur mit Port 3000 auf dem Rechner. Docker leitet ihn auf Port 8080 **im** Container weiter (`3000:8080` = Rechner-Port : Container-Port). Untereinander finden sich die Container über ihren **Dienstnamen** (Docker-internes DNS). Darum steht in Open WebUI `http://searxng:8080` und nicht `localhost:8888`, denn `localhost` wäre im Container der Container selbst.

## 3. Anleitung: Deployment und Nutzung

Voraussetzungen: Docker Desktop (läuft, Wal-Symbol), Git, mindestens 8 GB RAM, rund 10 GB frei.

```bash
git clone https://github.com/LauraMX-6/KI-Labor.git
cd KI-Labor

# 1) Geheimnisse anlegen (.env wird NIE committet)
cp .env.example .env
openssl rand -hex 32   # Wert für WEBUI_SECRET_KEY
openssl rand -hex 32   # zweiter, anderer Wert für SEARXNG_SECRET
nano .env              # beide Platzhalter ersetzen

# 2) Prüfen
git check-ignore -v .env      # muss ".gitignore:2:.env  .env" ausgeben
docker compose config --quiet # keine Ausgabe = YAML in Ordnung

# 3) Starten
docker compose up -d
docker compose ps             # zwei Container: open-webui (healthy) und searxng
```

Danach:

1. **Open WebUI:** <http://localhost:3000> öffnen und das erste Konto anlegen (wird automatisch Admin, gilt nur lokal).
2. **LLM anbinden:** Admin-Bereich → Einstellungen → Verbindungen → „OpenAI API“ → **+** → URL `https://chat-ai.academiccloud.de/v1`, Key = Team-Key → Verbindung prüfen → Speichern. Im Chat oben das Modell `glm-5.3-flash` wählen.
3. **SearXNG testen:** <http://localhost:8888> (Oberfläche) und <http://localhost:8888/search?q=Wolfsburg&format=json> (so fragt Open WebUI).
4. **Websuche:** Admin-Bereich → Einstellungen → Websuche: aktiviert, Anbieter `searxng`, URL `http://searxng:8080/search`, 3 Treffer. Im Chat über **+** unter dem Eingabefeld einschalten.
5. **Skills:** Arbeitsbereich → Skills → Erstellen, Inhalt aus `skills/*/SKILL.md` einfügen. Im Chat `$` tippen und den Skill auswählen.

Aufräumen: `docker compose down` (Daten bleiben) bzw. `docker compose down -v` (löscht auch Konten, Chats und den Key).

## 4. Anmerkungen zu den Konfigurationen

**`docker-compose.yml`**
- `image: …:main` / `:latest` holt die neueste Version (getestet: Open WebUI 0.13.3).
- `ports: "3000:8080"` / `"8888:8080"`: Rechner-Port : Container-Port. Ist ein Port belegt, ändert man nur die linke Zahl.
- `volumes: open-webui-data:/app/backend/data`: benanntes Volume. Konten, Chats, Einstellungen und Skills überleben einen Neustart.
- `./searxng:/etc/searxng`: Bind-Mount. SearXNG liest unsere `settings.yml` direkt aus dem Projektordner.
- `${WEBUI_SECRET_KEY}` / `${SEARXNG_SECRET}`: Werte kommen aus `.env`. In der Compose-Datei steht kein Geheimnis.
- `ENABLE_WEB_SEARCH`, `WEB_SEARCH_ENGINE`, `SEARXNG_QUERY_URL`, `WEB_SEARCH_RESULT_COUNT` gelten **nur beim allerersten Start**. Danach speichert Open WebUI die Werte in seiner Datenbank, und Änderungen müssen in der Oberfläche gemacht werden.
- `GRANIAN_HOST: "0.0.0.0"`: SearXNG lauscht auf IPv4 (verhindert „os error 97“).
- `restart: unless-stopped`: Container starten nach einem Neustart des Rechners wieder.

**`searxng/settings.yml`**
- `use_default_settings: true`: Die Datei enthält nur die Abweichungen vom Standard.
- `formats: [html, json]`: **Pflicht**, denn ohne `json` lehnt SearXNG die Anfragen von Open WebUI ab (403 Forbidden).
- `limiter: false`: private Laborinstanz ohne Drosselung.

**`.env.example` / `.gitignore` / `.gitattributes`**
- `.env` steht in `.gitignore` und ist **nicht** im Repository. Der Team-Key steht nur in der Datenbank von Open WebUI, nie in einer Datei im Repo.
- `.gitattributes` erzwingt LF-Zeilenenden für YAML und `.env` (wichtig unter Windows).

**`skills/`**
- `quellen-check/SKILL.md`: vorgegebener Skill, antwortet mit überprüfbaren Quellen.
- `erklaer-coach/SKILL.md`: unser eigener Skill, erklärt Vorlesungsbegriffe in drei Stufen.

Ergebnisse und Beobachtungen: [`docs/vergleichstest.md`](docs/vergleichstest.md) · Ablauf der Live-Demo: [`docs/demo-ablauf.md`](docs/demo-ablauf.md)

## 5. Contributions

3er-Team, deshalb entfällt Rolle D (Aufteilung laut Aufgabenstellung):

| Rolle | Verantwortlich für | Wer |
|---|---|---|
| A – Plattform (+ Repository) | Docker auf dem Demo-Rechner, `docker-compose.yml`, `.env`, Open WebUI starten, LLM anbinden, GitHub-Repository anlegen und alle einladen | ‹Name› |
| B – Suche (+ Vergleichstest) | SearXNG und `settings.yml`, JSON-Test, Websuche in Open WebUI aktivieren, Vergleichstest durchführen und dokumentieren | ‹Name› |
| C – Skills (+ Demo-Ablauf) | Quellen-Check einrichten, eigenen Skill entwerfen, testen und ablegen, Demo-Ablauf planen und dokumentieren | ‹Name› |

Team: Laura Marx ([@LauraMX-6](https://github.com/LauraMX-6)), [@zeyneb-kjalb](https://github.com/zeyneb-kjalb), [@Sefika-kocabiyik](https://github.com/Sefika-kocabiyik)

## Quellen

- Open WebUI Quick Start: <https://docs.openwebui.com/getting-started/quick-start/>
- Open WebUI + SearXNG: <https://docs.openwebui.com/features/chat-conversations/web-search/providers/searxng/>
- Open WebUI Skills: <https://docs.openwebui.com/features/workspace/skills>
- SearXNG Search API: <https://docs.searxng.org/dev/search_api.html>
- SearXNG mit Docker: <https://docs.searxng.org/admin/installation-docker.html>
