<p align="center">
  <a href="https://astreus.ai"><img src="https://astreus.ai/astreus-icon-192.png" alt="Astreus" width="72" height="72"></a>
</p>

<h1 align="center">Astreus MCP server</h1>

<p align="center">
  Sourced financial data for AI agents: company financials, filings, earnings calls, ownership,<br>
  <b>physical assets</b> and macro, with the source next to every number.
</p>

<p align="center">
  <a href="https://astreus.ai">Website</a> ·
  <a href="https://doc.astreus.ai/mcp-server">Docs</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.astreus">MCP Registry: <code>ai.astreus/api</code></a> ·
  <a href="https://astreus.ai/privacy">Privacy</a> ·
  <a href="https://astreus.ai/terms">Terms</a>
</p>

---

Astreus is a financial research company. We bridge the context and capability gap between today's AI agents and a
great research analyst. The Astreus MCP server gives Claude, ChatGPT, Cursor, VS Code and any other MCP client the
same data our terminal is built on, so an agent answers from filings and records instead of from memory or a web
search.

```
https://astreus.ai/api/mcp
```

A hosted remote server (Streamable HTTP). Nothing to install, no API key needed in Claude or ChatGPT: you connect and
approve with your Astreus sign-in (OAuth 2.1).

## Physical assets: the part nobody else serves

Every company's **physical assets**: its fabs, data centres, power plants, pipelines, malls, hotels, stores, bank
branches and satellites. Each has its country, state and city, coordinates, kind, status, capacity, the parties to it,
and its sources; many have satellite imagery over time. Questions about capacity (gigawatts, megawatts, wafers,
store counts) are answered from the assets and their statistics, not guessed from a transcript.

> "Where are TSMC's fabs outside Taiwan, and which are still under construction?"
>
> "How many gigawatts of data-centre capacity does Amazon have, and where?"
>
> "List Emaar's malls in Dubai with their size and status."

## What else it covers

| Area | What the tools return |
| --- | --- |
| Companies | Profile, standardized statements (quarterly, semiannual, annual, TTM), segments, key metrics, guidance, cited to the filing behind each figure |
| Filings and documents | SEC filings (10-K, 10-Q, 8-K, 20-F …) and the filings of Gulf, Japanese, Taiwanese, Korean and European issuers; investor presentations; earnings-call transcripts, read or searched |
| Comparisons | Comps tables across companies: multiples, margins, growth and statement lines, with a median row |
| Ownership and people | Large shareholders, insider transactions, officers and directors, other board seats |
| Markets | Commodities, currencies, bonds, indices, earnings and economic calendars |
| Macro and places | Series for countries, regions and cities (rates, inflation, labour, property, tourism …), central banks, governments |
| World events | Conflicts, international organisations, themes |

Coverage runs across the US, the Gulf, Japan, Taiwan, Korea and Europe. `get_coverage` answers what is held for any
market or data type.

## Connect

### Claude (claude.ai, desktop and mobile)

1. **Settings → Connectors → Add custom connector**
2. Paste `https://astreus.ai/api/mcp`
3. Sign in to Astreus and approve. Turn the connector on in a chat's tools menu and ask.

### ChatGPT

1. **Settings → Apps & Connectors → Advanced → Developer mode** on, then **Create**
2. Paste `https://astreus.ai/api/mcp`
3. Sign in to Astreus and approve.

### Claude Code

With an API key from [astreus.ai/developers](https://astreus.ai/developers). Claude Code loads tools on demand, so the
full list of 64 typed tools costs nothing up front:

```bash
claude mcp add --transport http astreus https://astreus.ai/api/mcp/full \
  --header "Authorization: Bearer pk_live_..."
```

### Cursor

`.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):

```json
{
  "mcpServers": {
    "astreus": {
      "url": "https://astreus.ai/api/mcp",
      "headers": { "Authorization": "Bearer pk_live_..." }
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "astreus": {
      "type": "http",
      "url": "https://astreus.ai/api/mcp",
      "headers": { "Authorization": "Bearer pk_live_..." }
    }
  }
}
```

### Claude API (MCP connector)

```json
{
  "mcp_servers": [{
    "type": "url",
    "url": "https://astreus.ai/api/mcp",
    "name": "astreus",
    "authorization_token": "pk_live_..."
  }]
}
```

### Any other MCP client

- **Endpoint:** `https://astreus.ai/api/mcp` (Streamable HTTP)
- **Auth:** `Authorization: Bearer pk_live_...` (or `X-API-KEY`), or OAuth 2.1 with dynamic client registration and
  PKCE, advertised at `/.well-known/oauth-protected-resource/api/mcp`
- **Discovery:** [`/.well-known/mcp.json`](https://astreus.ai/.well-known/mcp.json)

## Two tool lists, one server

| URL | Tools | Best for |
| --- | --- | --- |
| `https://astreus.ai/api/mcp` | 19, one per kind of thing; a `section` picks the dataset | Any client. Small enough to load whole. |
| `https://astreus.ai/api/mcp/full` | 64, one typed tool per dataset (`get_financials`, `get_ownership` …) | Clients that load tools on demand, and integrations that pin schemas |

Both reach the same data with the same parameter names.

## The tools

All read-only, except `send_request`, which files a request with the Astreus team when you ask it to.

| Tool | What it does |
| --- | --- |
| `search` | Find a company, place or series, or what answers a question |
| `fetch` | Open one result by its id |
| `get_guide` | How to use this server, and what is new |
| `get_coverage` | What Astreus holds, market by market |
| `get_company` | Everything held for one company |
| `compare_companies` | A table of companies against metrics (comps) |
| `read_document` | Read a filing, a call or a central-bank document |
| `search_text` | Search what was said or written |
| `get_place` | Everything held for a country, region or city |
| `compare_places` | One indicator across several places |
| `get_series` | The numbers for one or several series |
| `get_market` | Commodities and currencies |
| `get_calendar` | Earnings, economic releases, corporate events, Congress |
| `get_person` | Find a person, or read one record |
| `get_institution` | A country's central bank and government |
| `list_entities` | Lists and screens |
| `get_entity` | One theme, asset, conflict, organisation or bond |
| `send_request` | Tell the Astreus team about an error, wrong or missing data, or a feature you need |
| `list_requests` | Your requests, with their status and the team's response |

The full reference, with every parameter, is at [doc.astreus.ai/tool-reference](https://doc.astreus.ai/tool-reference).

## Try these

- *"What was Apple's gross margin over the last 8 quarters? Cite each figure."*
- *"Did NVIDIA beat its data-centre guidance last quarter? Cite the filings."*
- *"Compare Microsoft, Alphabet and Amazon on revenue growth, operating margin and P/E."*
- *"Who are Emaar Properties' largest shareholders?"*
- *"Which Gulf central bank has the highest policy rate?"*
- *"How is Dubai's property market doing this year against last?"*

## Plans and limits

A tool call is metered like the REST request it makes, on your Astreus API plan; a free plan is available.
`initialize`, `tools/list`, `send_request` and `list_requests` are free. When a call is rate limited, the result says
how many seconds to wait. Plans: [astreus.ai/developers](https://astreus.ai/developers).

## Stability

Every tool name, parameter name and accepted value that has shipped keeps working. Changes are additive, and
`get_guide` with topic `changes` lists what was added since your client loaded its tool list.

## About this repository

This repository holds the server's public description: this README and [`server.json`](server.json), the entry
published to the [official MCP Registry](https://registry.modelcontextprotocol.io) as `ai.astreus/api`. The server
itself is a hosted service run by Astreus; its source is not published here. The registry entry carries the current
version.

Found a wrong number or need something the tools don't do? Ask your agent to use `send_request`: a person reads every
request, and `list_requests` shows the answer.
