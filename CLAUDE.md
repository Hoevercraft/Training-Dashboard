# CLAUDE.md

## Zweck
„TrainingOS Dashboard“: persönliches Trainings-Analyse-Dashboard. Ansichten: letztes Training (Pace/Watt, HF-Zonen, Einschätzung), 8-Wochen-Entwicklung (Chart), Chat mit einem Trainingscoach. Sprache der UI und Doku: Deutsch.

## Struktur
- `index.html` – komplette Single-Page-App (HTML, CSS, JS inline, kein Build-Schritt). Chart.js 4.4.1 per CDN.
- `netlify/functions/claude-proxy.js` – Netlify Function unter `/api/claude`; leitet Requests an die Anthropic Messages API weiter und setzt den Key aus `ANTHROPIC_API_KEY` (Netlify-Umgebungsvariable).
- `netlify.toml` – Publish-Verzeichnis `.`, Functions in `netlify/functions`, Security-Header.

## Datenquelle / Datenformat
- Trainingsdaten kommen von Tredict über dessen MCP-Server (`https://www.tredict.com/api/mcp/v2`), den Claude über den `mcp_servers`-Parameter der Messages API aufruft (Beta-Header `mcp-client-2025-04-04` im Proxy).
- Modell und MCP-Konfiguration stehen als Konstanten (`API`, `MODEL`, `TREDICT_MCP`) am Anfang des `<script>`-Blocks in `index.html`.
- Strukturierte Antworten liefert Claude als JSON-Text, der im Frontend per `JSON.parse` ausgewertet wird.

## Lokal starten
```bash
npm install -g netlify-cli
netlify dev
```
Dann `http://localhost:8888`. Für die Function muss `ANTHROPIC_API_KEY` in der Umgebung gesetzt sein.

## Veröffentlichen
Netlify ist mit dem GitHub-Repo verbunden; Push auf `main` löst das Deployment aus. `ANTHROPIC_API_KEY` wird in Netlify unter Site settings → Environment variables gepflegt.

## Konventionen
- Keine Build-Tools, kein `package.json` – Änderungen direkt in `index.html` bzw. der Function.
- API-Aufrufe aus dem Frontend nur über `/api/claude`, nie direkt an api.anthropic.com.

## Secrets
- Secrets (Tokens, API-Keys, Passwörter, `.env`) werden nie committet, auch nicht in Code oder Doku.
- Ein globaler gitleaks-pre-commit-Hook blockiert sie. Den Hook nie mit `--no-verify` umgehen; bei einem Fehlalarm den Nutzer fragen.
