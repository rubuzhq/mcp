# Rubuz MCP Server

Official Model Context Protocol (MCP) server plugin, skill, and registry metadata for [Rubuz](https://rubuz.com) (`https://cloud.rubuz.com/mcp`).

Connect Claude, Cursor, VS Code, Antigravity, ChatGPT, or any MCP-compatible AI assistant to inspect servers, read logs, deploy repositories or Docker images, manage databases, and roll back deployments—using OAuth 2.1 with PKCE directly in your browser.

---

## Quick Connect

**MCP Endpoint (Streamable HTTP):**

```text
https://cloud.rubuz.com/mcp
```

### Cursor (1-Click)

[Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=rubuz&config=eyJ1cmwiOiJodHRwczovL2Nsb3VkLnJ1YnV6LmNvbS9tY3AifQ==)

Or add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "rubuz": {
      "url": "https://cloud.rubuz.com/mcp"
    }
  }
}
```

### VS Code (1-Click)

[Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22rubuz%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fcloud.rubuz.com%2Fmcp%22%7D)

Or add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "rubuz": {
      "type": "http",
      "url": "https://cloud.rubuz.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http rubuz --scope user https://cloud.rubuz.com/mcp
```

Then run `/mcp` inside Claude Code and select **Authenticate** to sign in via browser OAuth.

### Google Antigravity

Install this repository as an Agent Plugin, or add to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "rubuz": {
      "url": "https://cloud.rubuz.com/mcp"
    }
  }
}
```

### Claude / ChatGPT (Web & Desktop)

- **Claude**: **Settings → Connectors → Add custom connector** → paste `https://cloud.rubuz.com/mcp`.
- **ChatGPT**: Enable **Developer Mode**, then **Add custom MCP server** → paste `https://cloud.rubuz.com/mcp`.

### Headless / CI (API Token)

If you are running on a machine without a browser, create an API token under **Settings → AI & API** in [cloud.rubuz.com](https://cloud.rubuz.com) and pass:

```text
Authorization: Bearer rbz_...
```

---

## Available Tools

### Read & Inspection (`read` scope)
- `list_servers` — List connected VPS servers and their status
- `list_apps` — List apps, databases, and catalog apps with health and URLs
- `get_app` — Inspect an app's config, environment variable names, and recent deploys
- `get_app_logs` — Read recent container logs (including specific processes)
- `list_deployments` — View deploy history for GitHub-backed apps
- `get_deployment` — Inspect build and release logs for a deployment
- `get_operation` — Poll status of background operations
- `list_github_repositories` — List connected GitHub repositories
- `list_catalog` — Browse one-click open-source catalog apps (n8n, Ghost, Metabase, Umami, Chatwoot, etc.)
- `list_engines` — List supported database, cache, and search engines
- `get_backup_status` — Check server backup setup, last run, and restore drill verdict

### Deploy & Manage (`deploy` scope)
- `deploy_github_repo` — Build and deploy a GitHub repository with optional DB/cache and SSL
- `deploy_docker_image` — Pull and run a container image with optional DB/cache and SSL
- `create_database` — Provision Postgres, MySQL, MongoDB, Valkey, Meilisearch, and more
- `install_app` — Install an open-source app from the Rubuz catalog
- `redeploy_app` — Trigger a fresh deploy or update container image tag
- `rollback_app` — Roll back a GitHub-backed app to an earlier commit
- `restart_app` — Restart app containers and wait for health check
- `set_app_env` — Set or remove environment variables (with secret support)
- `set_app_domain` — Update an app's domain and issue SSL once DNS points to the server

*(Destructive actions such as deleting apps/servers, restoring backups, or opening an interactive shell are excluded from MCP and stay in the Rubuz console.)*

---

## Security & Authentication

- **Transport:** Stateless Streamable HTTP (`POST https://cloud.rubuz.com/mcp`)
- **Auth:** OAuth 2.1 with PKCE (`S256`), RFC 9728 Protected Resource Metadata, RFC 8414 Authorization Server Metadata, Dynamic Client Registration (RFC 7591), and Client ID Metadata Documents
- **Permissions:** Actions obey your account role and token scope (`read` or `deploy`), and every action is recorded in your Rubuz activity log.

## License

MIT
