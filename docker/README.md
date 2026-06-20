# Local CyTube (Docker)

Dev stack for [BillTube3-slim](https://github.com/intentionallyIncomplete/BillTube3-slim) local testing ([#61](https://github.com/intentionallyIncomplete/BillTube3-slim/issues/61)).

## Prerequisites

- Docker Desktop (or Docker Engine + Compose v2)
- BillTube asset server on host (`npm run dev` from BillTube3-slim, [#60](https://github.com/intentionallyIncomplete/BillTube3-slim/issues/60))

## Start

From the `sync` repo root:

```bash
docker compose up --build
```

- CyTube UI: http://localhost:8080
- Socket.IO: port 1337

## First-time setup

1. Register an account at http://localhost:8080
2. Create a channel (e.g. `billtube-dev`)
3. Channel Settings → **Javascript** tab → paste generated `dev/channel-settings.js` from BillTube (`npm run dev`). External Javascript requires `https://` and cannot point at the local `http://` asset server.
4. Allow script access when CyTube prompts

## Stop

```bash
docker compose down
```

Data persists in volume `cytube-mysql`. Use `docker compose down -v` to reset DB.

## Config

- `docker/config.yaml` — MySQL host `mysql`, HTTP on `0.0.0.0:8080`
- MySQL 5.7 with `--explicit_defaults_for_timestamp=0` (CyTube schema uses timestamp default `0`)
- Credentials are dev-only; never use in production

## Troubleshooting

- **Raw file playback is not enabled on this server:** set `ffmpeg.enabled: true` in `docker/config.yaml` (default in this repo) and rebuild: `docker compose up -d --build`. Raw URLs must be `https://`.
- **CyTube restart loop / `ER_INVALID_DEFAULT`:** ensure MySQL service uses the `command:` flags in `docker-compose.yml`
- **`google-drive-subtitles` ENOENT:** non-fatal on first boot; ignore for BillTube dev
