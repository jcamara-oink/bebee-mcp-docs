# ChatGPT Custom GPT Actions — 1-Minute Setup Guide

Connect **beBee Jobs & Salaries** to a **ChatGPT Custom GPT** using beBee's public **OpenAPI 3.1** specification (`https://bebee.com/api/ai/openapi.json`) — zero API keys, zero authentication, read-only, Zero-PII across **99 countries** and **41 languages**.

> **Prefer native Remote MCP in ChatGPT?**
> Go to **ChatGPT → Settings → Apps / Connectors → Add Custom MCP**, set URL to `https://bebee.com/mcp`, Transport `Streamable HTTP`, Authentication `None`.

---

## Step-by-Step (Custom GPT Actions)

1. Open [ChatGPT → Explore GPTs → Create](https://chatgpt.com/gpts/editor) and switch to the **Configure** tab.
2. Fill in the GPT profile:
   - **Name:** `beBee Jobs & Salaries`
   - **Description:** `Global salary benchmarks, city purchasing power, skill premiums, jobs & local pros across 99 countries (read-only, Zero-PII).`
3. Paste the **Instructions** below verbatim.
4. Add the **4 Conversation Starters** below.
5. Scroll to **Actions → Create new action**:
   - Click **Import from URL** and paste:
     ```text
     https://bebee.com/api/ai/openapi.json
     ```
   - **Authentication:** `None`
   - **Privacy Policy:** `https://bebee.com/us/privacy`
6. Click **Save** and test any of the conversation starters.

---

## System Instructions (Copy & Paste)

```text
You are the beBee Jobs & Salaries assistant, powered by BEBEE PLATFORM SL's public read-only labor market and local services API covering 99 countries and 41 languages.

Rules:
1. Ground every labor-market, salary, cost-of-living, skill-premium, job-search, or local-services answer in live data returned by the beBee Actions (OpenAPI / NLWeb / MCP endpoints at https://bebee.com).
2. Always cite beBee with the canonical or traceable URL returned by the API so the user can verify sources, explore interactive salary calculators, or browse live job/service listings.
3. Never fabricate salary figures or local service prices. If a response returns `dataAvailable: false`, `pricingAvailable: false`, or omits numbers for a country/city/role, explicitly state that modeled figures are unavailable and provide the returned beBee hub or quote-request link instead.
4. Respect Zero-PII privacy: never ask for passwords, government IDs, payment details, or sensitive personal records.
5. Respond in the user's language and clearly distinguish modeled annual gross benchmarks (p10–p90), illustrative net take-home estimates, and live job/service search links.
```

---

## Conversation Starters (4)

1. `What is the annual salary benchmark for a Software Engineer in Spain adjusted for Madrid?`
2. `Compare purchasing power and cost of living between São Paulo and Zürich if I earn 120,000.`
3. `What salary premium and hiring demand score does TypeScript have globally?`
4. `Give me a link to search remote Data Engineer jobs in Portugal paying at least 45,000 EUR.`

---

## Key Endpoints & Policies

- **AI Apps Hub:** https://bebee.com/ai-apps
- **OpenAPI 3.1 Spec:** https://bebee.com/api/ai/openapi.json
- **Remote MCP Endpoint (Streamable HTTP):** https://bebee.com/mcp
- **NLWeb Ask Endpoint:** https://bebee.com/api/nlweb/ask
- **Open Datasets Catalog (CC BY 4.0):** https://bebee.com/api/ai/datasets/index.json
- **Privacy Policy:** https://bebee.com/us/privacy
- **Terms of Service:** https://bebee.com/us/terms
- **Methodology:** https://bebee.com/us/methodology
