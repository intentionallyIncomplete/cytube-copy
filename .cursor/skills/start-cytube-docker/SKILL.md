---
name: start-cytube-docker
description: Starts the local CyTube Docker stack (MySQL + CyTube) from the sync repo. Use when the user asks to run, start, or spin up local CyTube, sync docker, docker compose, or test BillTube against a local CyTube instance.
---

# CyTube Local Docker Stack

Starts CyTube (`sync`) + MySQL via Docker Compose for BillTube local end-to-end testing.

## Stack

| Service | Ports | Role |
|---------|-------|------|
| `mysql` | 3306 | CyTube database (volume `cytube-mysql`) |
| `cytube` | 8080 (HTTP), 1337 (Socket.IO) | CyTube web + realtime |

Config: `docker/config.yaml` (mounted read-only). Dev credentials in `docker-compose.yml` — never use in production.

## Workflow

```
- [ ] 1. Confirm sync repo root
- [ ] 2. Check Docker is running; ports 8080/1337 free
- [ ] 3. Start compose (detached)
- [ ] 4. Wait for healthy mysql + cytube logs
- [ ] 5. Verify HTTP + socketconfig
- [ ] 6. Report URLs + BillTube wiring (if relevant)
```

### 1. Repo root

```bash
cd <sync-repo-root>
```

Must contain `docker-compose.yml` and `docker/Dockerfile`.

### 2. Prerequisites

- Docker Desktop or Docker Engine + Compose v2
- Ports **8080** and **1337** available on host

First build can take several minutes (`--build`).

### 3. Start (background)

Detached (preferred for agents):

```bash
docker compose up -d --build
```

Foreground (logs in terminal, `block_until_ms: 0`):

```bash
docker compose up --build
```

Rebuild only CyTube after config change:

```bash
docker compose restart cytube
```

### 4. Wait for ready

MySQL must pass healthcheck before CyTube starts. Poll:

```bash
docker compose ps
```

Expect `mysql` **healthy**, `cytube` **Up**.

Check logs if cytube restarts:

```bash
docker compose logs cytube --tail 50
docker compose logs mysql --tail 20
```

### 5. Verify

```bash
curl.exe -s -o NUL -w "%{http_code}" http://localhost:8080/
```

Expect **200**.

Socket.IO URL (must be `http://localhost:1337`, not `8080:1337`):

```bash
curl.exe -s http://localhost:8080/socketconfig/test.json
```

Expect: `{"servers":[{"url":"http://localhost:1337","secure":false}]}`

### 6. Report to user

- CyTube UI: `http://localhost:8080`
- Socket.IO: port `1337`
- First-time: register account → create channel → wire BillTube snippet

## BillTube full stack

CyTube alone does not load BillTube assets. Pair with BillTube3-slim dev server:

1. Start CyTube (this skill): `docker compose up -d --build` from `sync`
2. Start BillTube: `npm run dev` from BillTube3-slim (see `start-billtube-server` skill)
3. Channel Settings → **Javascript** tab → paste `dev/channel-settings.js` → Save JS (External Javascript requires `https://`)

Use **local** CyTube (`http://localhost:8080`) — not `https://cytu.be` — to avoid mixed-content blocks on `http://127.0.0.1:3000` assets.

## Stop

```bash
docker compose down
```

Data persists in named volume (e.g. `sync_cytube-mysql`). Accounts survive normal restarts.

Reset database (destructive):

```bash
docker compose down -v
```

## Troubleshooting

| Symptom | Cause / fix |
|---------|-------------|
| `http://localhost:8080:1337/...` socket error | `io.domain` in `docker/config.yaml` must be `http://localhost` **without** `:8080`. CyTube appends `:1337` in `src/config.js`. Restart cytube after fix. |
| Login fails after restart | DB likely persisted — wrong password/username, not data loss. Verify: `docker exec <mysql-container> mysql -ucytube3 -pcytube3dev cytube3 -e "SELECT name FROM users;"` |
| Data wiped unexpectedly | Only `docker compose down -v` removes the volume |
| `ER_INVALID_DEFAULT` on MySQL | Ensure `mysql` service `command:` flags in `docker-compose.yml` |
| `google-drive-subtitles` ENOENT | Non-fatal on first boot; safe to ignore for BillTube dev |
| CyTube won't start | `docker compose logs cytube`; confirm mysql is healthy |
| PowerShell `&&` fails | Use `;` as separator |

## Related docs

- `docker/README.md` — first-time channel setup
- BillTube3-slim `BUILD.md` — local asset server
- BillTube3-slim `.cursor/skills/start-billtube-server/` — `npm run dev`
