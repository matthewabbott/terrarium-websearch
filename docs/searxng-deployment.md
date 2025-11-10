# SearxNG Deployment Plan

Terrarium IRC currently reaches the outside world through the `search_web` tool. Until MCP support lands, the near-term goal is to stand up a local SearxNG instance, proxy it through `terrarium-websearch` (optional), and point `terrarium-irc` at that endpoint. The steps below assume everything runs on the same host (`/home/consulear`), but the paths can be adapted for remote servers.

## 1. Prepare the Host
- Ensure Docker Engine (and optionally Docker Compose v2) is installed and running.
- Create `ops/searxng/` inside this repository to hold Compose files, configs, and future TLS assets so the service ships with the project.
- Copy `ops/searxng/.env.example` to `.env` and generate a long `SEARX_SECRET` before bringing up the stack. The `.env` file stays untracked (see `.gitignore`).

## 2. Capture and Customize Settings
- Pull the stock config with `docker run --rm searxng/searxng cat /etc/searxng/settings.yml > ops/searxng/settings.yml`.
- Edit the config:
  - Generate a `server.secret_key` (e.g., `python - <<'PY'` snippet).
  - Set `public_instance: false`, tune `ui` defaults, and disable upstream engines you do not need.
  - Enable `limiter: true` and configure `outgoing.useragent`, `proxies`, or `tor` if required.
  - If you do not plan to route traffic through Tor/YaCy/Wikidata, set `disabled: true` on those engines (already the default in this repo) to avoid startup warnings.

## 3. Define the Docker Service
- Author `ops/searxng/docker-compose.yml`:
  - Mount `settings.yml` into `/etc/searxng/settings.yml`.
  - Expose `8087:8080`.
  - Set `BASE_URL=http://localhost:8087/` and other env vars as needed.
- Optionally add a reverse proxy container if HTTPS or auth will be handled separately.

## 4. Launch and Verify
- Run `docker compose up -d` from `ops/searxng/`.
- Tail logs (`docker compose logs -f searxng`) to ensure engines initialize.
- Hit `http://localhost:8087/search?q=terra&format=json` and verify you get `title/url/content` triples.
- If you keep the built-in limiter disabled (default in `settings.yml`), no extra dependencies are needed. If you re-enable it, deploy a Valkey/Redis instance and provide its connection string per the SearxNG docs.

## 5. Integrate with terrarium-websearch
- Decide whether to proxy SearxNG through this repo:
  - **Direct**: Point `terrarium-irc` straight at SearxNG if you do not need extra caching/auth.
  - **Via Proxy**: Implement `/search` here that validates queries, injects API keys, applies caching/rate limits, and forwards to `http://localhost:8087/search`.
- Add config knobs (`SEARX_BASE_URL`, `CACHE_TTL`, `MAX_RESULTS`, `SEARCH_API_KEY`) and document them.

## 6. Configure terrarium-irc
- Update `/home/consulear/Programming/terrarium-irc/.env` (or copy `ops/searxng/terrarium-irc.search.env.example` and merge it):
  ```
  SEARCH_API_URL=http://localhost:8087/search?format=json
  SEARCH_API_KEY=<optional-if-proxy>
  SEARCH_MAX_RESULTS=5
  ```
- Restart the bot and confirm logs show the `search_web` tool registered.

## 7. End-to-End Validation
- Start `terrarium-agent`, `terrarium-irc`, and (if applicable) `terrarium-websearch`.
- Issue `!ask <question>` in IRC and ensure the harness calls the search endpoint.
- Capture curl smoke tests (stored in `docs/`) so we can quickly confirm response shape after upgrades.

## 8. Maintain and Automate
- Document update cadence: `docker compose pull && docker compose up -d`.
- Add a `systemd` unit or cron job if the service needs to auto-start on boot.
- Periodically review `settings.yml` for engine deprecations and refresh API keys if any upstream requires them.

`ops/searxng/terrarium-searxng.service` is a starter `systemd` unit. Copy it to `/etc/systemd/system/terrarium-searxng.service`, tweak `WorkingDirectory`/paths if this repo lives elsewhere, then run:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now terrarium-searxng
```

The unit simply runs `docker compose up -d`/`down`, so it inherits whatever settings you configure in `ops/searxng/.env`.
