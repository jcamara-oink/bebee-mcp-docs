# Installing beBee Jobs & Salaries MCP (`llms-install.md`)

Connect any MCP client to **beBee Jobs & Salaries** over remote **Streamable HTTP**. No local install, API key, OAuth flow, or account is required.

## Connection Details

- **Endpoint:** `https://bebee.com/mcp`
- **Transport:** `Streamable HTTP` (`streamableHttp` / `http`)
- **Authentication:** `None` (public, read-only, Zero-PII, zero cookies)
- **Tools:** 13 read-only labor-market, salary, cost-of-living, skill-premium, job-search, and local-services tools across **99 countries** and **41 languages**
- **Icon (400×400 PNG):** `https://raw.githubusercontent.com/jcamara-oink/bebee-mcp-docs/main/assets/bebee-mcp-icon-400.png`
- **Open Research & Datasets (CC BY 4.0):** `https://bebee.com/us/research/global-salary-skills-index-2026` · `https://bebee.com/api/ai/datasets/index.json`

---

## Cline (`cline_mcp_settings.json`)

Add to `cline_mcp_settings.json` (ready-to-copy file: [`configs/cline-mcp.json`](./configs/cline-mcp.json)):

```json
{
  "mcpServers": {
    "bebee-jobs-salaries": {
      "type": "streamableHttp",
      "url": "https://bebee.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "bebee-jobs-salaries": {
      "url": "https://bebee.com/mcp"
    }
  }
}
```

## Claude Desktop & Claude Code

- **Claude.ai / Claude Desktop (Custom Connector):** Open **Settings → Connectors → Add Custom Connector**, set URL to `https://bebee.com/mcp`, Authentication `None`.
- **Claude Desktop (`claude_desktop_config.json` via `mcp-remote`):**

```json
{
  "mcpServers": {
    "bebee-jobs-salaries": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://bebee.com/mcp"]
    }
  }
}
```

- **Claude Code CLI:**

```bash
claude mcp add --transport http bebee-jobs-salaries https://bebee.com/mcp
```

## VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "bebee-jobs-salaries": {
      "type": "http",
      "url": "https://bebee.com/mcp"
    }
  }
}
```

## Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "bebee-jobs-salaries": {
      "serverUrl": "https://bebee.com/mcp"
    }
  }
}
```

## ChatGPT (Remote MCP & Custom GPT Actions)

- **Native Remote MCP:** Open **ChatGPT → Settings → Apps / Connectors → Add Custom MCP**, set URL to `https://bebee.com/mcp`, Transport `Streamable HTTP`, Authentication `None`.
- **Custom GPT Actions (OpenAPI 3.1):** In **GPT Editor → Configure → Actions → Import from URL**, enter `https://bebee.com/api/ai/openapi.json` (`Authentication: None`, Privacy Policy: `https://bebee.com/us/privacy`). Full instructions and starters: [`configs/chatgpt-custom-gpt.md`](./configs/chatgpt-custom-gpt.md).

---

## Smoke Test (`curl`)

```bash
curl -sS -X POST https://bebee.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_salary_benchmark","arguments":{"country":"es","occupation":"Software Engineer","city":"Madrid"}}}'
```
