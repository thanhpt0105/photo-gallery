# Photo Gallery (Docker)

This project uses Immich, an existing self-hosted photo and video platform, as a practical Google Photos replacement.

The stack is containerized with Docker and can run on Windows, Linux servers, and NAS systems that support Docker.

## Why Immich

- Web UI + mobile apps (iOS and Android)
- Auto backup/sync from phone to your own server
- Album sharing, timeline, map view, search
- Active development and strong community support

## Prerequisites

- Docker Engine + Docker Compose plugin
- A storage location for uploads and database files

## Quick Start

1. Copy environment template.

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

2. Edit .env and set paths.

- UPLOAD_LOCATION: where Immich stores uploaded media
- PHOTO_LIBRARY_LOCATION: optional read-only existing photo folder
- DB_DATA_LOCATION: PostgreSQL data directory
- DB_PASSWORD: strong password

3. Start stack.

```bash
docker compose up -d
```

4. Open web app.

- http://localhost:2283

Create your admin account on first run.

## Mobile App Sync

Install Immich mobile app:

- iOS App Store: Immich
- Google Play: Immich

In the mobile app:

1. Server URL: http://<your-server-ip>:2283
2. Login with account created in web UI
3. Enable Background Backup and select camera folders

If using Tailscale, use your Tailscale hostname or IP instead of local LAN IP.

## Notes by Platform

### Windows

- Use absolute paths with forward slashes in .env (for example D:/photo-gallery/data/upload).
- Keep Docker Desktop running.

### Linux Server / NAS

- Use absolute Linux paths (for example /srv/photo-gallery/data/upload).
- Ensure Docker user can read/write configured folders.

## Basic Operations

```bash
# Start
docker compose up -d

# Stop
docker compose down

# Logs
docker compose logs -f immich-server

# Update images
docker compose pull
docker compose up -d
```

## Health Checks

Use these commands to verify the stack is healthy:

```bash
# Container status
docker compose ps

# Follow logs
docker compose logs -f immich-server
docker compose logs -f immich-machine-learning
docker compose logs -f database
```

Expected first-run behavior:

- `immich-server`, `immich-machine-learning`, `immich_redis`, and `immich_postgres` are `Up`
- Web app responds on `http://localhost:2283`

## Backup Guidance

At minimum, back up:

- `UPLOAD_LOCATION` (uploaded media)
- `DB_DATA_LOCATION` (PostgreSQL data)

For consistent backups, stop containers before snapshot/backup:

```bash
docker compose down
# run your backup job here
docker compose up -d
```

## Troubleshooting

### Cannot open web UI

- Check `docker compose ps` and ensure `immich-server` is running.
- Check port conflicts on `2283`.
- Review logs: `docker compose logs --tail=200 immich-server`.

### Mobile app cannot connect

- Ensure server URL is reachable from phone (`http://<server-ip>:2283` or Tailscale host/IP).
- If on Tailscale, verify both devices are connected to the same tailnet.

### Permission errors on uploads/database

- Verify host folder paths in `.env` exist and are writable.
- On Linux/NAS, ensure Docker user has read/write permissions.

## Files in this repo

- docker-compose.yml: Immich + Redis + PostgreSQL stack
- .env.example: environment template for paths and database settings
- .gitignore: ignores local runtime data and local environment files
