# Rubuz MCP Server

Official Model Context Protocol (MCP) server plugin, skill, and registry metadata for [Rubuz](https://rubuz.com) (`https://console.rubuz.com/mcp`).

Connect Claude, Cursor, VS Code, Antigravity, ChatGPT, or any MCP-compatible AI assistant to inspect account/plan standing, monitor server health, run one-shot app diagnostics, check DNS, read logs, deploy repositories or Docker images, manage databases, trigger backups, apply updates, configure edge rules, and roll back deployments—using OAuth 2.1 with PKCE directly in your browser.

<p align="center">
  <a href="https://rubuz.com/ai/">
    <img src="https://rubuz.com/images/ui/dashboard.webp" alt="Rubuz cloud console managed via MCP" width="840" />
  </a>
</p>

---

## Quick Connect

**MCP Endpoint (Streamable HTTP):**

```text
https://console.rubuz.com/mcp
```

### Cursor (1-Click)

[Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=rubuz&config=eyJ1cmwiOiJodHRwczovL2NvbnNvbGUucnVidXouY29tL21jcCJ9)

Or add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rubuz": {
      "url": "https://console.rubuz.com/mcp"
    }
  }
}
```

### VS Code (1-Click)

[Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22rubuz%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fconsole.rubuz.com%2Fmcp%22%7D)

Or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "rubuz": {
      "type": "http",
      "url": "https://console.rubuz.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http rubuz --scope user https://console.rubuz.com/mcp
```

Then run `/mcp` inside Claude Code and select **Authenticate** to sign in via browser OAuth.

### Google Antigravity

Install this repository as an Agent Plugin, or add to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "rubuz": {
      "url": "https://console.rubuz.com/mcp"
    }
  }
}
```

### Claude / ChatGPT (Web & Desktop)

- **Claude**: **Settings → Connectors → Add custom connector** → paste `https://console.rubuz.com/mcp`.
- **ChatGPT**: Enable **Developer Mode**, then **Add custom MCP server** → paste `https://console.rubuz.com/mcp`.

### Headless / CI (API Token)

If you are running on a machine without a browser, create an API token under **Settings → MCP** in [console.rubuz.com](https://console.rubuz.com) and pass:

```text
Authorization: Bearer rbz_...
```

---

## Available Tools (34 Total)

### Read, Diagnostics & Monitoring (`read` scope — 17 tools)
- `get_account_status` — Plan name, status, trial/subscription expiry, days remaining, server quota, and role
- `list_servers` — List connected VPS servers and their reachability
- `get_server_health` — CPU, RAM, disk usage, uptime, OS, kernel, and public IPv4/IPv6 from cached snapshots
- `list_apps` — List apps, databases, and catalog apps with health and URLs
- `get_app` — Inspect an app's config, environment variable names, and recent deploys
- `diagnose_app` — Single-call diagnostic bundle (status, DNS check, edge settings, failed deploy log, recent logs)
- `get_app_logs` — Read recent container logs (including specific processes)
- `check_domain_dns` — Verify whether a domain's A/AAAA record points at the server IP with actionable next steps
- `list_deployments` — View deploy history for GitHub-backed apps
- `get_deployment` — Inspect build and release logs for a deployment
- `get_operation` — Poll status of background operations
- `list_github_repositories` — List connected GitHub repositories
- `list_catalog` — Browse one-click open-source catalog apps (n8n, Ghost, Metabase, Umami, Chatwoot, etc.)
- `list_engines` — List supported database, cache, and search engines
- `list_updates` — List pending OS package updates, reboot flags, and catalog app updates
- `get_backup_status` — Check server backup setup, last run, and restore drill verdict
- `get_activity_log` — View recent team and AI actions on the account

### Deploy, Lifecycle, Backups, Updates & Edge (`deploy` scope — 17 tools)
- `deploy_github_repo` — Build and deploy a GitHub repository with optional DB/cache and SSL
- `deploy_docker_image` — Pull and run a container image with optional DB/cache and SSL
- `create_database` — Provision Postgres, MySQL, MongoDB, Valkey, Meilisearch, and more
- `install_app` — Install an open-source app from the Rubuz catalog
- `redeploy_app` — Trigger a fresh deploy or update container image tag
- `rollback_app` — Roll back a GitHub-backed app to an earlier commit
- `cancel_deployment` — Cancel an in-progress GitHub build without affecting the running version
- `start_app` — Start a stopped app and wait for health check
- `stop_app` — Stop a running app without deleting its data or config
- `restart_app` — Restart app containers and wait for health check
- `set_app_env` — Set or remove environment variables (with secret support)
- `set_app_domain` — Update an app's domain and issue SSL once DNS points to the server
- `set_app_redirects` — Add or remove HTTP redirects on the edge router
- `set_app_security_headers` — Toggle HSTS, nosniff, and Referrer-Policy headers
- `set_app_alerts` — Configure downtime alerts (channels/webhook) and automatic catalog updates
- `take_backup_snapshot` — Trigger an immediate on-demand backup snapshot
- `apply_app_updates` — Apply pending digest-pinned catalog app updates

*(Destructive actions such as deleting apps/servers, restoring or wiping backups, and opening an interactive shell are intentionally excluded from MCP and stay in the Rubuz console.)*

---

## Built-in MCP Prompts & Resources

### Prompts (`prompts/list`, `prompts/get`)
- `deploy-project` — Guided GitHub repository deployment with DNS check and operation polling
- `debug-app` — Single-shot troubleshooting and recovery workflow using `diagnose_app`
- `fleet-audit` — Account standing, server health, pending updates, unhealthy apps, and backup verdict audit
- `safe-release` — Backup-first release and verification workflow with rollback readiness

### Live Resources (`resources/list`, `resources/read`)
- `rubuz://account` — Account plan, expiry, and server quota (`application/json`)
- `rubuz://servers` — Connected VPS server fleet (`application/json`)
- `rubuz://apps` — Deployed apps, databases, and catalog services (`application/json`)

---

## Security & Authentication

- **Transport:** Stateless Streamable HTTP (`POST https://console.rubuz.com/mcp`)
- **Auth:** OAuth 2.1 with PKCE (`S256`), RFC 9728 Protected Resource Metadata, RFC 8414 Authorization Server Metadata, Dynamic Client Registration (RFC 7591), and Client ID Metadata Documents
- **Permissions:** Actions obey your account role and token scope (`read` or `deploy`), and every action is recorded in your Rubuz activity log.

## License

MIT
