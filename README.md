# beBee Jobs & Salaries — Public Remote MCP Server & Open Labor Market Data (99 Countries)

Official public documentation, client configs, and **CC BY 4.0 Open Labor Market Data (2026)** for **beBee Jobs & Salaries**, operated by **BEBEE PLATFORM SL** (`https://bebee.com`).

- **Remote MCP Endpoint (Streamable HTTP):** `https://bebee.com/mcp`
- **Authentication:** None required (public, read-only, zero PII, zero cookies)
- **Tools:** **13 live read-only tools** across **99 countries** (including `us`, `es`, `gb`, `de`, `fr`, `mx`, `br`, `pt`, `ao`, `ca`, `au`, `jp`, `in`, and 86 more)
- **OpenAPI 3.1 Spec (Custom GPTs / Copilot / Gemini):** `https://bebee.com/api/ai/openapi.json`
- **NLWeb Ask Endpoint:** `https://bebee.com/api/nlweb/ask`
- **Grok / Agent Live Data Feed (JSON & Atom):** `https://bebee.com/api/ai/grok-feed` (`?format=atom`)
- **Discovery Manifests:** `https://bebee.com/.well-known/mcp.json` · `https://bebee.com/.well-known/agent.json` · `https://bebee.com/llms.txt`

---

## Quick Connect (1-Minute Setup)

### Claude Desktop / Claude.ai / Claude Code
- **Claude.ai Connectors Directory:** Search **`beBee Jobs & Salaries`** or add Custom Remote MCP URL `https://bebee.com/mcp` (Auth: None).
- **Claude Code CLI:**
  ```bash
  claude mcp add --transport http bebee-jobs-salaries https://bebee.com/mcp
  ```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "bebee-jobs-salaries": {
      "url": "https://bebee.com/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)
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

### ChatGPT / OpenAI Agents SDK
- **Endpoint:** `https://bebee.com/mcp` (`streamable-http`, `auth: none`).
- **Reviewer Walkthrough Video (62s HD, live MCP session):**
  [`bebee-mcp-walkthrough-2026.mp4`](https://github.com/jcamara-oink/bebee-mcp-docs/releases/download/v1.0.0/bebee-mcp-walkthrough-2026.mp4)

---

## 13 Live Read-Only MCP Tools

| Tool | What it returns |
|---|---|
| `get_salary_benchmark` | Annual salary percentiles (`p10`, `p25`, `p50`, `p75`, `p90`) in local currency and USD across 99 countries, with optional city cost-of-living multiplier. |
| `compare_city_purchasing_power` | Cost-of-living index, salary multiplier, quality of life, tech hub score, and equivalent salary between two global cities. |
| `get_skill_salary_premium` | Salary premium `%`, demand score, YoY growth trend, average USD pay, and related skills. |
| `calculate_take_home_salary` | Illustrative annual net pay model from local gross salary or country benchmark. |
| `compare_countries_salary_power` | Cross-country nominal USD salary comparison for an occupation. |
| `compare_cost_of_living_and_pay` | Cross-country salary comparison adjusted for national cost of living. |
| `get_in_demand_skills_by_country` | Top in-demand skills matched to occupations with estimated local annual pay. |
| `get_industry_hiring_snapshot` | Industry occupation coverage and global skill demand indicators. |
| `get_career_transition_roadmap` | Prioritized skills for a target occupation, estimated pay, and ATS readiness checklist. |
| `get_ats_resume_readiness_guide` | ATS formatting checklist plus top global skill premiums with published pay data. |
| `build_job_search_action` | Canonical, traceable beBee job search deep-link for any of the 99 supported markets. |
| `find_local_service_action` | Canonical beBee Services directory and quote-request deep-links for verified local pros. |
| `get_country_labor_hub` | Complete directory of canonical labor-market hubs, research reports, grounding JSON, and open datasets for a country. |

---

## Live Verification (`curl`)

```bash
curl -sS -X POST https://bebee.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_salary_benchmark","arguments":{"country":"es","occupation":"Software Engineer","city":"Madrid"}}}'
```

---

## Open Labor Market Datasets (CC BY 4.0)

This repository also mirrors beBee's **Global Salary & Skills Benchmarks 2026** open data package under **Creative Commons Attribution 4.0 International (CC BY 4.0)** inside [`datasets/`](./datasets/):

- [`datasets/bebee-global-salary-benchmarks-2026.csv`](./datasets/bebee-global-salary-benchmarks-2026.csv)
- [`datasets/bebee-skill-premiums-2026.csv`](./datasets/bebee-skill-premiums-2026.csv)
- [`datasets/datapackage.json`](./datasets/datapackage.json)
- [`datasets/CITATION.cff`](./datasets/CITATION.cff)

### Legal, Support & Attribution
- Website: https://bebee.com
- Methodology: https://bebee.com/us/methodology
- Support: https://bebee.com/us/help
- Privacy Policy: https://bebee.com/us/privacy
- Terms of Service: https://bebee.com/us/terms
- Official X: https://x.com/beBee · Wikidata: `Q22928411`
