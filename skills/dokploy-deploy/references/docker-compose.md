# Dokploy Docker Compose gotchas

Read this before deploying a compose-first repo via the `compose.*` endpoints. Dokploy runs
compose stacks behind Traefik and redeploys via fresh `git clone` — several patterns that work
locally break here. (Condensed from community field experience, notably trfi/skills.)

## Hard rules

- **Never set `container_name:`** — it breaks Dokploy's logs, metrics and monitoring. Use the
  service name for inter-container DNS instead.
- **Relative `./` bind mounts are wiped on every deploy** (each AutoDeploy re-clones the repo).
  **Absolute host paths (`/opt/...`) are cleaned up too.** Use instead:
  - **Named volumes** — for databases and large data; the only option that supports Dokploy's
    automated volume backups.
  - **`../files/` bind mounts** — a per-project folder that persists across deploys; good for
    config files (`- ../files/my-config:/etc/app/config`).
  - **File Mounts** (UI: Advanced → Mounts) — paste small config file contents directly.
- **Env vars are not auto-injected.** Variables from the Environment tab (or
  `compose.saveEnvironment`) land in a `.env` file next to the compose file — each service must
  load them explicitly via `env_file: [.env]` or `VAR=${VAR}` entries. With explicit
  `environment:` lists, unlisted vars are silently ignored.

## Domains & networking

- Prefer the Domains tab / `domain.create` (with `composeId`) — Dokploy injects the Traefik
  labels automatically. Use `expose:` (container port only), not `ports:`. Add the domain
  **after** the first deploy; the service must exist.
- `getaddrinfo EAI_AGAIN <service>` = startup race: give every dependency (DB, cache, queue) a
  `healthcheck` and use `depends_on: <svc>: condition: service_healthy`.
- Running multiple instances of the same stack needs **Isolated Deployments** (UI toggle) so
  each gets its own network.
- Docker **Stack/Swarm** mode: no `build:` allowed (pre-built images only), Traefik labels go
  under `deploy.labels`.

## Misc

- `$` in compose commands/heredocs must be escaped as `$$`.
- Adapting a stock docker-compose.yml: drop `container_name:`, drop `user: "${UID}:${GID}"`,
  replace `./` volumes, add healthchecks, wire env loading — then deploy.
