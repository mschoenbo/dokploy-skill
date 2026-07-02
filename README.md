# dokploy-skill

An [agent skill](https://skills.sh) that lets coding agents (Claude Code, Codex, Cursor,
OpenCode, and 70+ others) deploy and operate applications on any
[Dokploy](https://dokploy.com) instance through its REST API - **no MCP server required**.

After installing, a single prompt like **"deploy this repo to Dokploy"** is enough: the agent
analyzes the repository, creates the project and applications, connects git, configures the
build type and env vars, sets up a domain, deploys, and verifies the result via deployment logs.

## Highlights

- **Monorepo-aware** - detects Turborepo/Nx/pnpm workspaces, creates one Dokploy application
  per deployable app with the correct `buildPath`, Docker build context, and `watchPaths`.
- **No MCP, no context tax** - a ~100-line `curl` wrapper instead of hundreds of MCP tool
  schemas. Works in any agent that can run shell commands (`bash`, `curl`, `jq`).
- **Verified workflow knowledge** - build-type selection, env-var pitfalls
  (`saveEnvironment` replaces the full env), domain/port mapping, deploy polling, and log-based
  debugging, plus a Docker Compose gotchas reference.
- **Safe by design** - the API key never appears in chat, prompts, or shell history; destructive
  operations require explicit user confirmation.

## Install

```bash
npx skills add mschoenbo/dokploy-skill -g
```

Or target specific agents: `npx skills add mschoenbo/dokploy-skill -g --agent claude-code --agent codex`

Then run the one-time setup **in your own terminal** (the API key is read with hidden input,
validated against your instance, and stored in `~/.config/dokploy/env`, mode 600):

```bash
~/.agents/skills/dokploy-skill/scripts/dokploy setup
```

`~/.agents/skills/` is the shared directory the skills CLI uses for Codex and most other
agents. Some agents keep their own copy instead (Claude Code:
`~/.claude/skills/dokploy-skill/...`) - any copy works, they all share the same config in
`~/.config/dokploy/`. Not sure where it landed? Just ask your agent to "set up dokploy";
the skill tells it to point you to the right path.

Generate the API key in Dokploy under Settings → Profile → API/CLI.
`DOKPLOY_URL` / `DOKPLOY_API_KEY` environment variables override the config file (useful in CI).

**Self-signed or internal CA?** `setup` detects untrusted certificates and offers to fetch and
pin the server's certificate chain automatically (trust-on-first-use; pass `--pin-ca` to skip
the prompt). Manual alternative: add `DOKPLOY_CURL_OPTS="--cacert /path/to/ca.pem"` to
`~/.config/dokploy/env`.

## Contents

| Path | Purpose |
|-|-|
| `skills/dokploy-skill/SKILL.md` | Workflow knowledge for the agent (deploy flow, monorepo mapping, verification) |
| `skills/dokploy-skill/scripts/dokploy` | REST wrapper: `dokploy setup` / `dokploy get\|post <endpoint> ...` |
| `skills/dokploy-skill/references/docker-compose.md` | Dokploy-specific Docker Compose gotchas |

## Requirements

- A running Dokploy instance (self-hosted or cloud) and an API key
- `bash`, `curl`, `jq` on the machine running the agent

## License

MIT
