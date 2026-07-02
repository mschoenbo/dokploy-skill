---
name: dokploy-skill
description: Deploy repositories (incl. Turborepo/Nx monorepos) to a Dokploy instance and manage them - create projects/apps, connect git, set build type and env vars, add domains, trigger deployments, read logs. Use whenever the user mentions Dokploy or wants to deploy/manage an app on it.
---

# Dokploy Deploy

Works with any Dokploy instance (self-hosted or cloud) via its REST API - no MCP server needed.
All API calls go through the wrapper bundled with this skill, at `scripts/dokploy` **relative to this SKILL.md's directory** (the skill may be installed under different roots depending on the agent - e.g. `~/.claude/skills/`, `~/.codex/skills/`, `.agents/skills/`):

```bash
<skill-dir>/scripts/dokploy get  <endpoint> [key=value ...]
<skill-dir>/scripts/dokploy post <endpoint> ['<json-body>']
```

## Setup / first run

Credentials live in `~/.config/dokploy/env`. If the wrapper exits with "DOKPLOY_API_KEY missing", tell the user to run `<skill-dir>/scripts/dokploy setup` **in their own terminal** - it prompts for instance URL and API key (hidden input), validates them against the instance, and writes the config. Never ask the user to paste the key into the chat. `DOKPLOY_URL`/`DOKPLOY_API_KEY` environment variables override the config file (CI). Instances behind a self-signed or internal CA: `setup` detects this and offers to pin the server's certificate chain automatically; manually, `DOKPLOY_CURL_OPTS="--cacert /path/to/ca.pem"` in the config works too.

Endpoints follow `<entity>.<action>` naming: GET for reads, POST for writes. Pipe to `jq`.
Sanity check before doing anything: `<skill-dir>/scripts/dokploy get project.all | jq -r '.[].name'`.

## Deploy workflow: repo → running app

### 1. Analyze the repository
- Monorepo markers: `turbo.json`, `nx.json`, `pnpm-workspace.yaml`, `workspaces` in package.json, `lerna.json`. Deployable apps usually live in `apps/*`; `packages/*` are libraries - don't deploy them.
- Per app determine: framework, start command, listening port (check code/config, don't guess), Dockerfile present?, required env vars (`.env.example`, `process.env` usage).
- **Choosing the deployment mode - default to individual Applications.** Create one Dokploy Application per deployable app (steps 3–8) and provision databases via `postgres.create` & co. Only deploy via the `compose.*` endpoints when a root `docker-compose.yml` genuinely defines the **production** stack (app services included). A compose file that merely spins up dev dependencies (just Postgres/Redis/Mailhog for local development) is NOT a compose-first repo - ignore it for deployment and create the apps individually.
- If the repo IS compose-first, use the `compose.*` endpoints (same naming scheme, `composeId` instead of `applicationId`) - and read `references/docker-compose.md` in this skill first: stock compose files usually need adaptation (volumes, env injection, `container_name`).

### 2. Project & environment
- Reuse an existing project if the name matches (`get project.all`), else `post project.create '{"name":"<repo>"}'`.
- `get environment.byProjectId projectId=<id>` → pick the default environment (usually `production`) → `environmentId`. Applications hang off environments, not projects.

### 3. One application per deployable app
- `post application.create '{"name":"<app>","environmentId":"<envId>"}'` → `applicationId`.
- `get application.one applicationId=<id>` returns the generated `appName` (needed for domains) and `applicationStatus`.

### 4. Connect git
- Any remote (incl. self-hosted GitLab/Gitea) via custom git:
  `post application.saveGitProvider '{"applicationId":"..","customGitUrl":"<remote-url>","customGitBranch":"main","customGitBuildPath":"apps/web"}'`
  (private repos over SSH: add `customGitSSHKeyId`; keys are managed in Dokploy under Settings → SSH Keys)
- If the Dokploy GitHub app is installed: `application.saveGithubProvider` with `owner`, `repository`, `branch`, `buildPath`, `triggerType":"push"`.
- Monorepo: `buildPath` = the app's directory; set `watchPaths` (e.g. `["apps/web/**"]`) so pushes to other apps don't redeploy this one.

### 5. Build type
- App has a Dockerfile → `post application.saveBuildType '{"applicationId":"..","buildType":"dockerfile","dockerfile":"apps/web/Dockerfile","dockerContextPath":"."}'`
  Monorepo Dockerfiles almost always need the **repo root as context** (`dockerContextPath:"."`) so workspace packages resolve.
- No Dockerfile → `{"buildType":"nixpacks"}` is the solid default (alternatives: `railpack`, `heroku_buildpacks`, `paketo_buildpacks`).
- Static sites → `{"buildType":"static","publishDirectory":"apps/web/dist"}` (+ `"isStaticSpa":true` for SPAs).

### 6. Env vars
- Collect keys from `.env.example` / code. Ask the user for secret values - never invent or copy placeholder secrets.
- `post application.saveEnvironment '{"applicationId":"..","env":"KEY=value\nOTHER=x","buildArgs":"","buildSecrets":"","createEnvFile":false}'`
  `env` is one newline-joined string, not an object. This **replaces** the full env - read the current value from `application.one` first when only adding a key.

### 7. Domain
- Quick auto-domain: `post domain.generateDomain '{"appName":"<appName>"}'`
- Real domain: `post domain.create '{"host":"app.example.com","port":3000,"https":true,"certificateType":"letsencrypt","applicationId":".."}'`
- `port` must be the app's **container** port. `certificateType`: `letsencrypt` | `none` | `custom`.

### 8. Deploy & verify - never claim success without checking
- `post application.deploy '{"applicationId":".."}'`
- Poll `get deployment.all applicationId=<id>` (newest first) every ~10s until `status` is `done` or `error`; builds can take minutes.
- On `error`: `get deployment.readLogs deploymentId=<id> tail=200`, diagnose (wrong buildPath/context, missing env var, port mismatch are the usual suspects), fix the setting, `post application.redeploy`.
- Finally confirm `applicationStatus` via `application.one` and, if a domain is set, curl the URL.
- Deploy one app at a time on first setup: deploy, verify, then the next.

## Day-2 operations
- Change env: `saveEnvironment` (full replace!) then `application.redeploy`.
- Logs: `deployment.all` → `deployment.readLogs deploymentId=<id> tail=<n>`.
- Lifecycle: `application.stop` / `application.start` / `application.reload`.
- Databases: `postgres.create`, `mysql.create`, `redis.create`, `mongo.create`, `mariadb.create` - all take `name` + `environmentId` like applications.
- Full API reference: https://docs.dokploy.com/docs/api

## Rules
- Never print or log `DOKPLOY_API_KEY`; it stays in `~/.config/dokploy/env`.
- Destructive calls (`project.remove`, `application.delete`, `domain.delete`, `*.remove`) only after explicit user confirmation, and name the target you're about to delete.
- If a call returns 401/403, the key is missing or lacks permissions - tell the user to check `~/.config/dokploy/env`, don't retry blindly.
