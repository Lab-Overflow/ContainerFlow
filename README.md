# ContainerFlow

ContainerFlow is a lightweight, self-hosted Docker dashboard for visualizing Docker Compose projects in real time. It discovers containers through the Docker socket, groups them by project, draws service relationships, and exposes operational actions from a React interface.

## What it does

- Discovers Docker containers and Compose projects automatically.
- Shows service graphs with inferred links such as app to database, cache, broker, and proxy.
- Streams live CPU, memory, logs, and Docker events.
- Provides container actions: start, stop, restart, rebuild, recreate, remove, and exec.
- Stores monitoring history in SQLite for 1 hour, 6 hour, 24 hour, and 7 day views.
- Supports authentication with `AUTH_TOKEN`.
- Supports path-based access control with `ALLOWED_PATHS` for shared hosts.
- Sends optional Discord notifications for state changes, resource alerts, UI actions, and errors.
- Flags missing Docker production safeguards such as memory limits, CPU limits, and restart policies.

## Stack

| Area | Technology |
| --- | --- |
| Runtime | Bun |
| Server | Hono, WebSocket, dockerode |
| Frontend | React 19, Vite, Tailwind CSS |
| Graph UI | `@xyflow/react` |
| Persistence | SQLite and JSON files under `DATA_DIR` |
| Tests | Vitest |
| Packaging | Docker and Docker Compose |

## Quick start with Docker

```bash
cp .env.example .env
docker compose up -d
```

Open:

```text
http://localhost:9470
```

The default Compose file mounts the Docker socket and common project locations read-only so ContainerFlow can inspect containers and locate Compose files for rebuild/remove actions.

## Build from source

```bash
cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.local.yml up -d --build
```

## Native development

Prerequisites:

- Bun 1.x
- Docker running locally

```bash
bun install
bun run dev
```

Development mode starts the Bun backend and Vite frontend with hot reload. The frontend is served by Vite and proxies API traffic to the backend.

## Configuration

Copy `.env.example` to `.env` and adjust the values you need.

| Variable | Purpose |
| --- | --- |
| `PORT` | Backend port, default `9470`. |
| `AUTH_TOKEN` | Enables login and remote binding when set. Empty keeps access local. |
| `DATA_DIR` | Directory for SQLite history, settings, and persisted UI state. |
| `HOST_PROJECTS_DIR` | Extra host path mounted read-only for Compose file discovery. |
| `ALLOWED_PATHS` | Colon-separated list of paths that are allowed to run container actions. |
| `ALLOW_NON_COMPOSE` | Allows actions on non-Compose containers when path restrictions are active. |

## Useful commands

```bash
bun run dev          # backend + frontend development mode
bun run build        # production frontend build
bun run start        # run the server
bun run test         # unit tests
bun run typecheck    # TypeScript checks
```

## Project layout

```text
src/server/     Docker discovery, WebSocket API, stats, events, notifications
src/client/     React dashboard, graph, panels, settings, monitoring pages
src/shared/     Shared TypeScript types
docs/           Roadmap, Docker guide, multi-host notes
scripts/        MCP setup helper
```

## Security notes

ContainerFlow uses the Docker socket. Mounting `/var/run/docker.sock` gives the application powerful host-level control over Docker. Run it only in trusted environments, use HTTPS behind a reverse proxy for remote access, and set `AUTH_TOKEN` before exposing it outside localhost.

For shared servers, combine narrow read-only host mounts with `ALLOWED_PATHS` so users can inspect containers broadly but only act on containers under approved project directories.

## License

ContainerFlow is licensed under the GNU Affero General Public License v3.0 or later. See `LICENSE` for the full terms.
