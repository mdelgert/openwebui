# Open WebUI — Docker Compose Setup

Self-hosted AI chat UI with support for Ollama, OpenAI, and other OpenAI-compatible backends.

**Current pinned version:** `v0.11.0` ([release notes](https://github.com/open-webui/open-webui/releases/tag/v0.11.0))

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) ≥ 24
- [Docker Compose](https://docs.docker.com/compose/install/) ≥ v2 (included with Docker Desktop)
- *(Optional)* [Ollama](https://ollama.com) running locally or on another host

---

## Quick Start

```bash
# 1. Copy the example env file and fill in your values
cp .env.example .env

# 2. Edit .env — at minimum set WEBUI_SECRET_KEY
#    Generate a strong secret:  openssl rand -hex 32

# 3. Start
docker compose up -d

# 4. Open in your browser
open http://localhost:3000
```

The first user to register becomes the admin.

---

## Configuration

All settings are controlled via `.env`. See `.env.example` for all available variables.

| Variable | Default | Description |
|---|---|---|
| `WEBUI_SECRET_KEY` | *(required)* | Secret key for session signing — use a long random string |
| `WEBUI_PORT` | `3000` | Host port exposed by Open WebUI |
| `OLLAMA_BASE_URL` | *(empty)* | URL of your Ollama instance (e.g. `http://host.docker.internal:11434`) |
| `OPENAI_API_BASE_URL` | *(empty)* | OpenAI-compatible API base URL |
| `OPENAI_API_KEY` | *(empty)* | API key for the OpenAI-compatible backend |
| `WEBUI_NAME` | `Open WebUI` | Browser title / branding |
| `ENABLE_SIGNUP` | `true` | Allow new user registration — set to `false` after initial setup |

---

## Upgrade

1. Update the image tag in `docker-compose.yml` to the new version.
2. Review the [release notes](https://github.com/open-webui/open-webui/releases) for breaking changes.
3. Run:

```bash
docker compose pull
docker compose up -d
```

---

## Backup

The only stateful component is the named volume `open-webui-data`. Back it up with:

```bash
docker run --rm \
  -v open-webui_open-webui-data:/data \
  -v "$(pwd)":/backup \
  alpine tar czf /backup/open-webui-backup-$(date +%Y%m%d).tar.gz -C /data .
```

---

## Useful Commands

```bash
# View logs
docker compose logs -f

# Stop
docker compose down

# Stop and remove volumes (destructive!)
docker compose down -v

# Check health
docker compose ps
```