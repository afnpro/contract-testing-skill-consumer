# SPEC: Dockerized Deployment of Grounded Docs MCP Server (grounded.tools)

**Version:** 1.0  
**Status:** Ready for Implementation  
**Last Updated:** 2026-03-27  
**Spec Type:** Spec-Driven Development (SDD)

---

## Overview

This spec instructs Devin to create a fully dockerized deployment of the **Grounded Docs MCP Server** (`grounded.tools`), an open-source [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that indexes third-party documentation from websites, GitHub, npm, PyPI, and local files, enabling AI coding assistants to answer questions based on real, up-to-date documentation instead of hallucinating from stale training data.

**Official Docker image:** `ghcr.io/arabold/docs-mcp-server:latest`  
**Official docs:** https://arabold-docs-mcp-server.mintlify.app  
**GitHub repo:** https://github.com/arabold/docs-mcp-server

---

## Objectives

1. Create a repository with a fully functional `docker-compose.yml` that runs all three services: `worker`, `mcp`, and `web`.
2. Provide a secure, documented `.env.example` with all supported environment variables.
3. Expose the Web UI on port `6281` and the MCP endpoint on port `6280`.
4. Ensure data persists across container restarts via named Docker volumes.
5. Include a health check on the `worker` service so dependent services only start when the worker is ready.
6. Include a backup shell script for the data volumes.
7. Include a `Makefile` with shortcut commands for all common operations.
8. Include a `README.md` with setup and usage instructions.

---

## Constraints and Rules

- **Do NOT** expose the worker's internal tRPC port (`8080`) to the host machine. It must only be accessible within the Docker network.
- **Do NOT** commit or create a `.env` file with real secret values. Only `.env.example` with empty or placeholder values is committed.
- **Do NOT** use `docker-compose` (v1 CLI). Use `docker compose` (v2 plugin).
- **Do NOT** pin a specific image tag other than `:latest` unless explicitly told to.
- All shell scripts must use `#!/usr/bin/env bash` and `set -euo pipefail`.
- All YAML files must be valid and pass `docker compose config` without errors.
- `.gitignore` must always include `.env` and `backups/`.

---

## Repository Structure

Devin must produce a repository with **exactly** this file tree:

```
grounded-tools/
├── .env.example
├── .gitignore
├── Makefile
├── README.md
├── docker-compose.yml
├── scripts/
│   ├── backup.sh
│   └── restore.sh
└── SPEC.md
```

No additional files should be created unless listed above.

---

## Architecture Reference

The deployment runs three services on a single Docker network:

```
┌──────────────────────────────────────────────────────────────┐
│                  Docker Compose Network                      │
│                                                              │
│  ┌────────────────┐  tRPC :8080   ┌────────────────────┐   │
│  │    worker      │◄──────────────►│       mcp          │   │
│  │  (port 8080)   │  (internal)    │   (port 6280)      │◄──┼── AI Client
│  │                │               └────────────────────┘   │   (Claude etc.)
│  │  [SQLite DB]   │                                         │
│  │  [Embeddings]  │  tRPC :8080   ┌────────────────────┐   │
│  │                │◄──────────────►│       web          │   │
│  └────────────────┘  (internal)   │   (port 6281)      │◄──┼── Browser
│                                   └────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

| Service | Host Port | Container Port | Role | Resource Profile |
|---|---|---|---|---|
| `worker` | ❌ NOT exposed | 8080 | Documentation processing, SQLite, embeddings | High (2G RAM limit) |
| `mcp` | 6280 | 6280 | MCP SSE endpoint for AI clients | Low (512M RAM limit) |
| `web` | 6281 | 6281 | Browser-based management UI | Low (512M RAM limit) |

---

## File Specifications

Each file below must be created with **exactly** the content shown. Devin must not add, remove, or modify any section without explicit instruction.

---

### FILE 1: `docker-compose.yml`

```yaml
# =============================================================================
# Grounded Docs MCP Server — Docker Compose
#
# Image:  ghcr.io/arabold/docs-mcp-server:latest
# Docs:   https://arabold-docs-mcp-server.mintlify.app/infrastructure/docker-deployment
# =============================================================================

services:

  # ---------------------------------------------------------------------------
  # WORKER
  # Handles all documentation scraping, indexing, and vector embedding.
  # CPU and memory intensive. Uses SQLite for storage.
  # IMPORTANT: Port 8080 is intentionally NOT mapped to the host.
  #            The tRPC API must remain internal to the Docker network.
  # ---------------------------------------------------------------------------
  worker:
    image: ghcr.io/arabold/docs-mcp-server:latest
    command: ["worker", "--host", "0.0.0.0", "--port", "8080"]
    container_name: docs-mcp-worker
    restart: unless-stopped
    env_file:
      - .env
    volumes:
      - docs-mcp-data:/data
      - docs-mcp-config:/config
    healthcheck:
      test: >-
        node -e
        "require('net').connect(8080,'127.0.0.1').on('connect',()=>process.exit(0)).on('error',()=>process.exit(1))"
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 15s
    deploy:
      resources:
        limits:
          memory: 2G
        reservations:
          memory: 1G

  # ---------------------------------------------------------------------------
  # MCP SERVER
  # Provides the MCP SSE endpoint consumed by AI clients (Claude, Cline, etc.).
  # Lightweight proxy — delegates all work to the worker via tRPC.
  # Only starts after worker passes its health check.
  # ---------------------------------------------------------------------------
  mcp:
    image: ghcr.io/arabold/docs-mcp-server:latest
    command:
      - "mcp"
      - "--protocol"
      - "http"
      - "--host"
      - "0.0.0.0"
      - "--port"
      - "6280"
      - "--server-url"
      - "http://worker:8080/api"
      - "--no-logo"
    container_name: docs-mcp-server
    restart: unless-stopped
    ports:
      - "6280:6280"
    env_file:
      - .env
    volumes:
      - docs-mcp-config:/config
    depends_on:
      worker:
        condition: service_healthy
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M

  # ---------------------------------------------------------------------------
  # WEB INTERFACE
  # Browser-based UI for managing documentation sources.
  # Lightweight proxy — delegates all work to the worker via tRPC.
  # Only starts after worker passes its health check.
  # ---------------------------------------------------------------------------
  web:
    image: ghcr.io/arabold/docs-mcp-server:latest
    command:
      - "web"
      - "--host"
      - "0.0.0.0"
      - "--port"
      - "6281"
      - "--server-url"
      - "http://worker:8080/api"
      - "--no-logo"
    container_name: docs-mcp-web
    restart: unless-stopped
    ports:
      - "6281:6281"
    env_file:
      - .env
    volumes:
      - docs-mcp-config:/config
    depends_on:
      worker:
        condition: service_healthy
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 256M

# =============================================================================
# VOLUMES
# Named volumes ensure data persists across `docker compose down` / `up` cycles.
# docs-mcp-data  → SQLite database, vector embeddings, installation ID
# docs-mcp-config → YAML configuration files
# =============================================================================
volumes:
  docs-mcp-data:
    name: docs-mcp-data
  docs-mcp-config:
    name: docs-mcp-config
```

---

### FILE 2: `.env.example`

```dotenv
# =============================================================================
# Grounded Docs MCP Server — Environment Variables Template
#
# Instructions:
#   1. Copy this file to .env:  cp .env.example .env
#   2. Fill in your values in .env
#   3. NEVER commit .env to version control (it is listed in .gitignore)
# =============================================================================

# -----------------------------------------------------------------------------
# STORAGE — Internal container paths. Do not change unless you know what you're doing.
# -----------------------------------------------------------------------------
DOCS_MCP_STORE_PATH=/data
XDG_CONFIG_HOME=/config

# -----------------------------------------------------------------------------
# EMBEDDING PROVIDER — Required for semantic (vector) search.
# Without this, the server falls back to basic keyword search only.
#
# Supported providers: openai | gemini | azure | aws | ollama
# Default model (OpenAI): text-embedding-3-small
# -----------------------------------------------------------------------------
DOCS_MCP_AI_EMBEDDING_PROVIDER=openai
DOCS_MCP_AI_EMBEDDING_MODEL=text-embedding-3-small

# OpenAI API key (required when DOCS_MCP_AI_EMBEDDING_PROVIDER=openai)
OPENAI_API_KEY=

# Google Gemini API key (required when DOCS_MCP_AI_EMBEDDING_PROVIDER=gemini)
# GEMINI_API_KEY=

# AWS credentials (required when DOCS_MCP_AI_EMBEDDING_PROVIDER=aws)
# AWS_ACCESS_KEY_ID=
# AWS_SECRET_ACCESS_KEY=
# AWS_REGION=us-east-1

# Azure OpenAI (required when DOCS_MCP_AI_EMBEDDING_PROVIDER=azure)
# AZURE_OPENAI_API_KEY=
# AZURE_OPENAI_ENDPOINT=

# -----------------------------------------------------------------------------
# GITHUB — Optional. Allows scraping private repos and increases rate limits.
# Without auth: 60 requests/hour. With auth: 5,000 requests/hour.
# -----------------------------------------------------------------------------
# GITHUB_TOKEN=

# -----------------------------------------------------------------------------
# SCRAPER SETTINGS — Optional overrides for the documentation scraper.
# -----------------------------------------------------------------------------
# DOCS_MCP_SCRAPER_MAX_PAGES=1000
# DOCS_MCP_SCRAPER_MAX_DEPTH=3
# DOCS_MCP_SCRAPER_MAX_CONCURRENCY=3
# DOCS_MCP_SCRAPER_PAGE_TIMEOUT_MS=5000

# -----------------------------------------------------------------------------
# AUTHENTICATION — OAuth2/JWT. Enable only if exposing the MCP endpoint publicly.
# -----------------------------------------------------------------------------
# DOCS_MCP_AUTH_ENABLED=false
# DOCS_MCP_AUTH_ISSUER_URL=https://auth.your-domain.com
# DOCS_MCP_AUTH_AUDIENCE=https://mcp.your-domain.com

# -----------------------------------------------------------------------------
# TELEMETRY — Anonymous usage data sent to the project maintainers.
# Set to false for air-gapped or privacy-sensitive environments.
# -----------------------------------------------------------------------------
# DOCS_MCP_TELEMETRY=true
```

---

### FILE 3: `.gitignore`

```gitignore
# Secrets — never commit
.env

# Local backup archives
backups/

# OS artifacts
.DS_Store
Thumbs.db

# Editor artifacts
.vscode/
.idea/
*.swp
*.swo
```

---

### FILE 4: `Makefile`

```makefile
# =============================================================================
# Grounded Docs MCP Server — Makefile
# Usage: make <target>
# =============================================================================

.PHONY: help setup up down restart logs status pull backup restore clean

help: ## Show this help message
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | \
		awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-15s\033[0m %s\n", $$1, $$2}'

setup: ## Copy .env.example to .env (run once on first install)
	@if [ -f .env ]; then \
		echo "⚠️  .env already exists. Delete it manually if you want to reset."; \
	else \
		cp .env.example .env; \
		echo "✅ .env created from .env.example. Edit it before running 'make up'."; \
	fi

up: ## Start all services in detached mode
	docker compose up -d

down: ## Stop and remove all containers (volumes are preserved)
	docker compose down

restart: ## Restart all services
	docker compose restart

logs: ## Follow logs from all services
	docker compose logs -f

logs-worker: ## Follow logs from the worker service only
	docker compose logs -f worker

logs-mcp: ## Follow logs from the mcp service only
	docker compose logs -f mcp

logs-web: ## Follow logs from the web service only
	docker compose logs -f web

status: ## Show status and health of all containers
	docker compose ps

pull: ## Pull the latest image and restart services
	docker compose pull
	docker compose up -d

backup: ## Backup data and config volumes to ./backups/
	@bash scripts/backup.sh

restore: ## Restore from a backup archive (usage: make restore FILE=backups/docs-mcp-backup-TIMESTAMP.tar.gz)
	@bash scripts/restore.sh $(FILE)

clean: ## Stop containers AND delete all volumes (DESTRUCTIVE — data will be lost)
	@echo "⚠️  WARNING: This will permanently delete all indexed documentation."
	@read -p "Type 'yes' to confirm: " confirm; \
	if [ "$$confirm" = "yes" ]; then \
		docker compose down -v; \
		echo "✅ Containers and volumes removed."; \
	else \
		echo "Aborted."; \
	fi
```

---

### FILE 5: `scripts/backup.sh`

```bash
#!/usr/bin/env bash
# =============================================================================
# Backup script for Grounded Docs MCP Server volumes.
#
# Creates a timestamped .tar.gz archive of /data and /config volumes.
# Archives are saved to ./backups/ relative to this script's parent directory.
#
# Usage:
#   ./scripts/backup.sh
#   make backup
# =============================================================================
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
PROJECT_DIR="$(dirname "$SCRIPT_DIR")"
BACKUP_DIR="${PROJECT_DIR}/backups"
TIMESTAMP="$(date +"%Y%m%d_%H%M%S")"
BACKUP_FILE="${BACKUP_DIR}/docs-mcp-backup-${TIMESTAMP}.tar.gz"

echo "📦 Starting backup of Grounded Docs MCP Server volumes..."
echo "   Output: ${BACKUP_FILE}"

mkdir -p "$BACKUP_DIR"

docker run --rm \
  --volume docs-mcp-data:/data:ro \
  --volume docs-mcp-config:/config:ro \
  --volume "${BACKUP_DIR}:/backup" \
  alpine \
  tar czf "/backup/docs-mcp-backup-${TIMESTAMP}.tar.gz" /data /config

echo "✅ Backup complete: ${BACKUP_FILE}"
echo "   Size: $(du -sh "$BACKUP_FILE" | cut -f1)"
```

---

### FILE 6: `scripts/restore.sh`

```bash
#!/usr/bin/env bash
# =============================================================================
# Restore script for Grounded Docs MCP Server volumes.
#
# Restores /data and /config from a backup archive created by backup.sh.
# Services must be stopped before restoring.
#
# Usage:
#   ./scripts/restore.sh ./backups/docs-mcp-backup-TIMESTAMP.tar.gz
#   make restore FILE=backups/docs-mcp-backup-TIMESTAMP.tar.gz
# =============================================================================
set -euo pipefail

if [ -z "${1:-}" ]; then
  echo "❌ Error: No backup file specified."
  echo "   Usage: $0 <path-to-backup.tar.gz>"
  exit 1
fi

BACKUP_FILE="$(realpath "$1")"

if [ ! -f "$BACKUP_FILE" ]; then
  echo "❌ Error: File not found: ${BACKUP_FILE}"
  exit 1
fi

echo "⚠️  WARNING: This will overwrite all current indexed documentation."
read -rp "   Type 'yes' to confirm restore from ${BACKUP_FILE}: " confirm

if [ "$confirm" != "yes" ]; then
  echo "Aborted."
  exit 0
fi

echo "🔄 Stopping services before restore..."
docker compose down

echo "📂 Restoring volumes from: ${BACKUP_FILE}"

docker run --rm \
  --volume docs-mcp-data:/data \
  --volume docs-mcp-config:/config \
  --volume "${BACKUP_FILE}:/backup/archive.tar.gz:ro" \
  alpine \
  tar xzf /backup/archive.tar.gz -C /

echo "✅ Restore complete. Run 'make up' or 'docker compose up -d' to start services."
```

---

### FILE 7: `README.md`

````markdown
# Grounded Docs MCP Server — Dockerized Deployment

A production-ready Docker Compose setup for [Grounded Docs MCP Server](https://grounded.tools) — your AI's up-to-date documentation expert.

Grounded Docs eliminates LLM hallucinations by indexing real documentation from websites, GitHub, npm, PyPI, and local files, then serving it to AI clients via the [Model Context Protocol (MCP)](https://modelcontextprotocol.io).

---

## Services

| Service | Port | Description |
|---|---|---|
| `worker` | internal only | Documentation processing, SQLite, vector embeddings |
| `mcp` | `6280` | MCP SSE endpoint for AI clients |
| `web` | `6281` | Browser-based management UI |

---

## Requirements

- Docker Engine 24+
- Docker Compose v2 (plugin, not standalone)
- At least 4 GB of RAM available for Docker
- At least 5 GB of free disk space
- (Optional) An OpenAI API key for semantic search

---

## Quick Start

### 1. Clone the repository

```bash
git clone <this-repo-url>
cd grounded-tools
```

### 2. Configure environment variables

```bash
make setup
# Then open .env and fill in OPENAI_API_KEY (optional but recommended)
```

### 3. Start all services

```bash
make up
```

### 4. Verify services are running

```bash
make status
# All three containers should show "Up" and worker should be "(healthy)"
```

### 5. Open the Web UI

Navigate to **http://localhost:6281** in your browser to add documentation sources.

### 6. Connect an AI client

Add the following to your MCP client configuration (e.g., Claude Desktop `claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "docs-mcp-server": {
      "type": "sse",
      "url": "http://localhost:6280/sse"
    }
  }
}
```

Restart your AI client after saving the configuration.

---

## Common Commands

```bash
make help          # Show all available commands
make up            # Start all services
make down          # Stop all services (data preserved)
make logs          # Follow logs from all services
make status        # Show container status and health
make pull          # Pull latest image and restart
make backup        # Backup data volumes to ./backups/
make restore FILE=backups/docs-mcp-backup-TIMESTAMP.tar.gz  # Restore from backup
make clean         # DESTRUCTIVE: stop and delete all volumes
```

---

## Ports and URLs

| URL | Description |
|---|---|
| http://localhost:6280/sse | MCP SSE endpoint (for AI clients) |
| http://localhost:6281 | Web management interface |

---

## Data Persistence

Data is stored in two named Docker volumes:

| Volume | Purpose |
|---|---|
| `docs-mcp-data` | SQLite database, vector embeddings, installation ID |
| `docs-mcp-config` | YAML configuration files |

These volumes survive `docker compose down`. To delete everything, run `make clean`.

---

## Backup and Restore

```bash
# Create a backup
make backup
# Backup is saved to ./backups/docs-mcp-backup-YYYYMMDD_HHMMSS.tar.gz

# Restore from a backup (services will be stopped automatically)
make restore FILE=backups/docs-mcp-backup-20260327_120000.tar.gz
```

---

## References

- [Official Documentation](https://arabold-docs-mcp-server.mintlify.app)
- [Docker Deployment Guide](https://arabold-docs-mcp-server.mintlify.app/infrastructure/docker-deployment)
- [GitHub Repository](https://github.com/arabold/docs-mcp-server)
- [grounded.tools](https://grounded.tools)
````

---

### FILE 8: `SPEC.md`

```markdown
# SPEC: Dockerized Deployment of Grounded Docs MCP Server

This file is the source of truth for this repository.
See SPEC-grounded-tools-docker.md for the full implementation specification.
```

---

## Implementation Tasks

Devin must complete the following tasks **in order**. Each task has an explicit verification step that must pass before moving to the next task.

---

### TASK 1 — Initialize the repository structure

**Action:** Create the `grounded-tools/` directory and all files listed in the [Repository Structure](#repository-structure) section with the exact contents defined in [File Specifications](#file-specifications).

**Verification:**

Run this command from inside the `grounded-tools/` directory:

```bash
ls -1
```

Expected output (order may vary):

```
.env.example
.gitignore
Makefile
README.md
SPEC.md
docker-compose.yml
scripts
```

```bash
ls -1 scripts/
```

Expected output:

```
backup.sh
restore.sh
```

---

### TASK 2 — Make scripts executable

**Action:** Run the following commands:

```bash
chmod +x scripts/backup.sh
chmod +x scripts/restore.sh
```

**Verification:**

```bash
ls -la scripts/
```

Both `backup.sh` and `restore.sh` must have the `x` bit set (e.g., `-rwxr-xr-x`).

---

### TASK 3 — Create the `.env` file from the template

**Action:** Run:

```bash
make setup
```

Or equivalently:

```bash
cp .env.example .env
```

**Verification:**

```bash
test -f .env && echo "EXISTS" || echo "MISSING"
```

Expected output: `EXISTS`

```bash
grep -c "OPENAI_API_KEY" .env
```

Expected output: `1` (the variable must be present, value may be empty)

---

### TASK 4 — Validate the `docker-compose.yml` syntax

**Action:** Run:

```bash
docker compose config --quiet
```

**Verification:**

The command must exit with code `0` and produce no error messages. If there are YAML syntax errors or invalid service definitions, fix them before proceeding.

---

### TASK 5 — Pull the Docker image

**Action:** Run:

```bash
docker compose pull
```

**Verification:**

```bash
docker images ghcr.io/arabold/docs-mcp-server --format "{{.Repository}}:{{.Tag}}"
```

Expected output must include:

```
ghcr.io/arabold/docs-mcp-server:latest
```

---

### TASK 6 — Start all services

**Action:** Run:

```bash
docker compose up -d
```

**Verification:**

Wait up to 60 seconds for the worker healthcheck to pass, then run:

```bash
docker compose ps
```

Expected output must show **all three containers** with `Status` = `Up` and the worker showing `(healthy)`:

```
NAME                IMAGE                                      STATUS
docs-mcp-worker     ghcr.io/arabold/docs-mcp-server:latest    Up X seconds (healthy)
docs-mcp-server     ghcr.io/arabold/docs-mcp-server:latest    Up X seconds
docs-mcp-web        ghcr.io/arabold/docs-mcp-server:latest    Up X seconds
```

If worker is not `(healthy)` within 60 seconds, run `docker compose logs worker` to inspect errors.

---

### TASK 7 — Verify the MCP endpoint responds

**Action:** Run:

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:6280/sse
```

**Verification:**

Expected output: `200`

If the response is not `200`, inspect logs with:

```bash
docker compose logs mcp
```

---

### TASK 8 — Verify the Web UI responds

**Action:** Run:

```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:6281
```

**Verification:**

Expected output: `200`

If the response is not `200`, inspect logs with:

```bash
docker compose logs web
```

---

### TASK 9 — Verify data persistence

**Action:** Run the following sequence:

```bash
# Step 1: stop and remove containers (volumes must survive)
docker compose down

# Step 2: confirm volumes still exist
docker volume ls --filter name=docs-mcp
```

Expected output must include both volumes:

```
DRIVER    VOLUME NAME
local     docs-mcp-config
local     docs-mcp-data
```

```bash
# Step 3: restart services
docker compose up -d

# Step 4: wait for health and verify
sleep 30
docker compose ps
```

Expected: all three containers `Up` and worker `(healthy)`.

---

### TASK 10 — Verify the backup script runs successfully

**Action:** Run:

```bash
make backup
```

**Verification:**

```bash
ls -lh backups/
```

Expected: at least one file named `docs-mcp-backup-YYYYMMDD_HHMMSS.tar.gz` with a non-zero size.

```bash
# Verify archive is a valid gzipped tar
tar tzf backups/docs-mcp-backup-*.tar.gz | head -5
```

Expected: output lists paths starting with `data/` or `config/`.

---

### TASK 11 — Verify the Makefile targets work

**Action:** Run each command and confirm it exits with code `0`:

```bash
make help    # prints help table
make status  # shows docker compose ps output
make logs-worker &  # starts following logs (Ctrl-C to stop)
```

**Verification:**

`make help` must output a formatted table that includes at minimum these targets:

```
  setup           Copy .env.example to .env (run once on first install)
  up              Start all services in detached mode
  down            Stop and remove all containers (volumes are preserved)
  logs            Follow logs from all services
  status          Show status and health of all containers
  backup          Backup data and config volumes to ./backups/
  clean           Stop containers AND delete all volumes (DESTRUCTIVE — data will be lost)
```

---

## Acceptance Criteria Summary

The implementation is complete when **all** of the following are true:

- [ ] Repository has exactly the file structure defined in [Repository Structure](#repository-structure).
- [ ] `docker compose config --quiet` exits with code `0`.
- [ ] `docker compose up -d` starts all three containers without errors.
- [ ] `docker compose ps` shows `docs-mcp-worker` as `(healthy)` within 60 seconds.
- [ ] `curl -s -o /dev/null -w "%{http_code}" http://localhost:6280/sse` returns `200`.
- [ ] `curl -s -o /dev/null -w "%{http_code}" http://localhost:6281` returns `200`.
- [ ] After `docker compose down && docker compose up -d`, both volumes still exist and services start correctly.
- [ ] `make backup` creates a valid `.tar.gz` archive in `./backups/`.
- [ ] `make help` displays a formatted command table.
- [ ] `.env` is listed in `.gitignore`.
- [ ] Port `8080` (worker tRPC) is NOT mapped in `docker-compose.yml` (no `ports:` section on the `worker` service).
- [ ] All shell scripts have the executable bit set (`chmod +x`).

---

## Known Failure Modes and How to Handle Them

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Worker never becomes `(healthy)` | Not enough RAM, image pull failed | Ensure Docker has ≥ 4 GB RAM; run `docker compose pull` manually |
| `curl http://localhost:6280/sse` returns `502` or `connection refused` | mcp started before worker was ready | Increase `start_period` in healthcheck from `15s` to `30s` |
| `curl http://localhost:6281` returns `502` | Same as above | Same resolution |
| `docker compose config` fails | YAML syntax error | Validate YAML at https://yaml.lint.sh or use `python3 -c "import yaml; yaml.safe_load(open('docker-compose.yml'))"` |
| Backup script fails with `volume not found` | Volumes don't exist yet | Run `make up` first to create the volumes |
| `make` targets not found | Tabs vs spaces in Makefile | Makefile recipe lines MUST use tabs, not spaces |

---

## References

| Resource | URL |
|---|---|
| Official Docker image | `ghcr.io/arabold/docs-mcp-server:latest` |
| Docker Deployment Guide | https://arabold-docs-mcp-server.mintlify.app/infrastructure/docker-deployment |
| Configuration Reference | https://arabold-docs-mcp-server.mintlify.app/setup/configuration |
| Installation Guide | https://arabold-docs-mcp-server.mintlify.app/setup/installation |
| GitHub Source | https://github.com/arabold/docs-mcp-server |
| grounded.tools | https://grounded.tools |

---

*This spec follows Spec-Driven Development (SDD): no implementation work begins until this document is accepted. Each task has a machine-verifiable acceptance criterion. Implementation is complete only when all criteria in the [Acceptance Criteria Summary](#acceptance-criteria-summary) are satisfied.*
