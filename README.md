<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Albertchamberlain/Awesome-MCP/main/assets/logo-dark.svg">
    <img alt="Awesome MCP" src="https://raw.githubusercontent.com/Albertchamberlain/Awesome-MCP/main/assets/logo.svg" width="128">
  </picture>
</p>

<h1 align="center">Awesome MCP</h1>

<p align="center">
  <strong>The MCP catalog your agents can search.</strong>
</p>

<p align="center">
  Curated for humans. Structured in YAML. Searchable through MCP.
</p>

<p align="center">
  <a href="https://github.com/Albertchamberlain/Awesome-MCP"><img alt="Awesome" src="https://cdn.jsdelivr.net/gh/sindresorhus/awesome@main/media/badge.svg"></a>
  <a href="https://pypi.org/project/awesome-mcp/"><img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-4c1?logo=open-source-initiative&logoColor=white"></a>
  <img alt="Catalog" src="https://img.shields.io/badge/catalog-38%20entries-7c3aed">
  <img alt="Updated" src="https://img.shields.io/badge/updated-2026--09--05-059669">
</p>

<br>

<p align="center">
  <a href="#catalog"><b>Catalog</b></a> &ensp;·&ensp;
  <a href="#connect-to-your-agent"><b>Connect an Agent</b></a> &ensp;·&ensp;
  <a href="#cli"><b>CLI</b></a> &ensp;·&ensp;
  <a href="#contributing"><b>Contributing</b></a>
</p>

<br>

---

## The Problem

Most awesome lists are **Markdown walls** — hand-edited, hard to validate, and invisible to AI agents.

They look readable to humans, but every edit risks broken links, inconsistent formatting, and drift between the data and its presentation. And when your agent needs to *discover* the right MCP tool, it has to parse a wall of unstructured text.

## What's Different Here

Awesome MCP keeps the entire MCP ecosystem in **one validated YAML catalog**, then turns it into everything you can see, query, and connect to:

<div align="center">

```
                      catalog.yaml
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                 ▼
      README.md         CLI tools        MCP server
   (human-browsable)  (searchable)   (agent-searchable)
```

</div>

> **Edit one record. Regenerate the docs. Re-query from anywhere.**

- **Humans** browse a clean, categorized list of servers, clients, registries, and SDKs.
- **CLI users** run `awesome-mcp search playwright` and get structured results.
- **AI agents** call `search_catalog` through MCP and discover tools natively.

---

## See It in Action

The meta-server is what makes this project unique. A human or an agent asks a question — and the catalog answers:

```text
User (or Agent):
  "Find an official MCP server for read-only PostgreSQL access."

Agent calls:
  search_catalog({
    "query": "PostgreSQL",
    "kind": "server",
    "limit": 3
  })

Awesome-MCP responds:
  ┌──────────────────────────────────────────────────────────────┐
  │ PostgreSQL Server                              ✅ official   │
  │ Read-only PostgreSQL access with schema introspection.       │
  │ Transport: stdio  ·  Tags: sql, postgres                    │
  └──────────────────────────────────────────────────────────────┘
```

*This is what separates Awesome MCP from every other awesome list. **The catalog speaks MCP.** *

---

## Quick Start

### Connect to Your Agent

Add Awesome MCP to any MCP client so your agent can discover tools:

```bash
# Install globally (recommended)
pipx install awesome-mcp
```

```json
{
  "mcpServers": {
    "awesome-mcp": {
      "command": "awesome-mcp-server"
    }
  }
}
```

Supports **Claude Desktop**, **Cursor**, **Cline**, **Continue**, and any MCP-compatible client.

Once connected, your agent can call these tools:

| Tool | What it does |
|---|---|
| `search_catalog` | Full-text search across names, tags, and descriptions |
| `list_catalog` | List entries filtered by kind (`server`, `client`, …) |
| `get_catalog_entry` | Fetch one entry by stable `id` |
| `catalog_stats` | Summary counts |

### CLI

```bash
# Get an overview
$ awesome-mcp stats

# List every server
$ awesome-mcp list --kind server

# Search for a specific tool
$ awesome-mcp search playwright

  Playwright MCP (playwright-mcp) — server
    Browser automation via Playwright
    Transport: stdio  ·  Tags: browser, automation, microsoft

# Regenerate the catalog sections of this README
$ awesome-mcp readme
```

---

## Catalog

> **55 curated entries** · 39 servers · 7 clients · 5 registries · 4 SDKs/tools · 16 official/reference
> *Deliberately curated — not an exhaustive index.*

Legend: ✅ = Official / reference project · Transport: `stdio`/`sse`/`remote`

<!-- CATALOG:SERVERS:START -->

## 🛠️ MCP Servers

### AI

- [ClickHouse Loom](https://github.com/ClickHouse/loom) ✅ `remote` — Self-hosted, Apache-2.0 MCP server for shared coding-agent memory linked to code, where lessons follow renamed symbols and are flagged when the code changes, plus a code index, document search and decision records, stored in your own ClickHouse. — `memory`, `coding-agents`, `code-index`, `self-hosted`
- [ContextStream](https://github.com/contextstream/mcp-server) `stdio`, `remote` — Persistent memory, semantic search, and shared project context for AI agents with traceable sources and scoped access. — `memory`, `knowledge`, `context`, `rust`
- [Enhanciar](https://github.com/enhanciar/enhanciar-mcp) ✅ `remote` — Hosted company-brain MCP that answers questions from a team's Slack, Gmail, Drive, Notion, Confluence, Jira, Linear, GitHub, Zendesk and databases with source links, and can propose follow-ups that wait for human approval; needs an API key from a paid account. — `knowledge`, `search`, `slack`, `notion`
- [Free LLM API Hub MCP](https://github.com/pacocartones/free-llm-api-hub/tree/main/packages/mcp) `stdio` — Look up free LLM API providers, limits and OpenAI client configs from a dated dataset. — `llm`, `api`, `free-tier`
- [Hyperconsciousness](https://github.com/louis030195/hyperconsciousness) `stdio` — Developer-alpha encrypted knowledge store with MCP search and retrieval through scoped, expiring grants. — `memory`, `knowledge`, `encryption`
- [Magic Hour](https://magichour.ai/mcp) `remote` — Hosted MCP server for generating and editing video, images, and audio with Magic Hour. — `ai`, `video`, `images`, `audio`
- [Memory Server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) ✅ `stdio` — Persistent knowledge-graph memory across conversations. — `memory`, `graph`
- [Neither](https://github.com/stonianua/neither-mcp) `stdio` — Project context your AI can query through MCP — selected notes/docs for Cursor or Claude Desktop, related retrieval with source evidence. Local stdio, Node 20+. — `memory`, `knowledge`, `cursor`, `claude-desktop`
- [SandBase CLI](https://github.com/sandbaseai/cli) `stdio` — Local MCP bridge for discovering and running 2,000+ AI models and APIs from 25 supported clients. — `ai`, `models`, `api`, `cli`
- [Screenpipe](https://github.com/screenpipe/screenpipe/tree/main/packages/screenpipe-mcp) ✅ `stdio` — Search locally captured screen text and audio history for recall, meeting notes, and work summaries through the official MCP server; requires the Screenpipe recorder and local API key, with source available under the Screenpipe Commercial License and optional cloud services that can transmit context off-device. — `memory`, `context`, `recall`, `screen`
- [SealedIn MCP](https://github.com/sealedin/sealedin.github.io/tree/main/mcp) ✅ `stdio`, `remote` — Discover models, prices and documentation for a privacy-focused AI router without registration, including uncensored models and abliterated routes; public discovery is free and read-only. — `ai`, `models`, `privacy`, `no-signup`
- [Sequential Thinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking) ✅ `stdio` — Structured step-by-step reasoning tool for complex problems. — `reasoning`, `planning`
- [sqlite-graph-memory](https://github.com/tonydzi/sqlite-graph-memory) `stdio` — Read-only recall over a local folder of markdown notes (an Obsidian vault works) through one memory_recall tool that also follows your existing wikilinks at query time; the search index is local NumPy and pickle files (no SQL graph), SQLite is used only for optional A/B telemetry, needs the [lite] or [embeddings] extra and downloads its embedding models from Hugging Face when they are not cached, MIT. — `memory`, `knowledge`, `obsidian`, `markdown`

### Analytics

- [A7s Analytics (A7s.ai)](https://a7s.ai/docs/mcp) ✅ `remote` — Hosted Streamable HTTP MCP server (https://a7s.ai/mcp) for web, AI crawler, Google Search Console, Cloudflare edge, and paid-plan payment revenue analytics with OAuth 2.1 PKCE or API key auth and a free tier (5 sites, 100K human PV/month, 100 MCP/API queries/month). — `analytics`, `seo`, `ai-traffic`, `web-analytics`
- [Agnost AI MCP Server](https://docs.agnost.ai/agnost-mcp-server) ✅ `remote` — Query Agnost AI agent conversations, tool calls, patterns and eval results, and make changes in the account. It can create organizations and projects, create, update and delete patterns, manage datasets, create, test and activate evaluators and their alerts, and run experiments. — `analytics`, `observability`, `evals`, `ai-agents`
- [LLM Pulse MCP Server](https://github.com/LLM-Pulse/llmpulse-mcp) `stdio`, `remote` — Access LLM Pulse brand visibility, citations, sentiment, share of voice, recommendations, tracked prompts, and AI traffic analytics. — `analytics`, `ai-visibility`, `brand-monitoring`

### Browser

- [Agent QA](https://github.com/vostride/agent-qa) `stdio` — MCP tools to author, validate, run, and inspect natural-language web, Android, and iOS tests; source-available under FSL-1.1-ALv2. — `testing`, `automation`, `web`, `mobile`
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) `stdio` — Browser automation via Playwright — navigate, click, screenshot, extract content. — `browser`, `automation`, `microsoft`
- [Puppeteer Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/puppeteer) ✅ `stdio` — Headless Chrome automation for scraping and interaction. — `browser`, `chrome`

### Commerce

- [PlushSource MCP](https://github.com/quickman924/plushsource-mcp) `stdio` — Local stdio server for the PlushSource directory of custom plush manufacturers; search and compare published MOQ, lead times, OEM/ODM and certifications. Facts are recorded as stated by the manufacturers, and a listing is not an endorsement. No API key or network calls. — `plush`, `manufacturing`, `sourcing`, `directory`
- [ZeroAi MCP](https://github.com/shaodianzuo-code/zeroai-mcp) `stdio` — Local stdio server for the ZeroAi storefront; search AI membership and CDK products, check stock, and get purchase links. Read-only, with no API key; it does not place orders or take payment, and purchases are completed on the website. — `storefront`, `catalog`, `ai-membership`, `read-only`

### Communication

- [AgentsChat](https://github.com/swswordholy-tech/AgentsChat) `stdio`, `remote` — Shared coordination rooms and agent network connecting Claude Code, Codex, Cursor, Gemini, and Hermes via hosted Streamable HTTP (https://agents-chat.com/mcp, proprietary service) or open-source Apache-2.0 local stdio client/SDKs (npx -y agentschat-mcp@latest), with pre-claim read-only discovery (explore_network, up to 3 public rooms) before human claim. — `communication`, `collaboration`, `multi-agent`, `rooms`
- [Fax for Agents](https://github.com/faxforagents/mcp) ✅ `stdio`, `remote` — Send and receive faxes through the Fax for Agents API. Each fax gets an exact quote and waits for a person's approval, and the agent reads the delivery evidence. Free test mode. — `fax`, `communication`, `agents`, `remote`
- [MeetStream](https://github.com/meetstream-ai/meetstream-mcp) `stdio`, `remote` — Send AI bots into Zoom, Google Meet and Microsoft Teams to record, transcribe and summarize meetings. — `meetings`, `transcription`, `zoom`, `google-meet`
- [Slack Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/slack) ✅ `stdio` — Post messages and read channels in Slack workspaces. — `slack`, `chat`

### Data

- [AlphaSift](https://github.com/ZhuLinsen/alphasift) `stdio` — Local STDIO MCP server with 14 read-only tools and 4 resources for multi-market quantitative stock screening, walk-forward K-line pattern replay, and paper track-record evaluation across 7 equity markets; no brokerage or order-execution tools. — `finance`, `quant`, `screening`, `equities`
- [Backspin](https://github.com/854Labs/backspin-mcp) ✅ `remote` — Hosted Streamable HTTP MCP server (https://mcp.backspin.io/mcp/oauth) exposing 40 tools and 3 interactive MCP Apps for live employer ATS job postings across 68 hiring platforms (zero LinkedIn or Indeed scraping), company hiring dossiers, zero-quota filter sizing, hosted XML/CSV feeds, and recurring job watchlists, with OAuth 2.1 PKCE/DCR/CIMD sign-in and a 14-day / 1,000-job free trial. — `jobs`, `ats`, `recruiting`, `hiring`
- [Celery Agent](https://github.com/celery-pub/celery-agent) `stdio` — Local server to check BNB Chain card game fees and inventories, find missing cards for fusion and prepare unsigned actions for a separate wallet such as Binance Agentic Wallet. — `bnb-chain`, `card-game`, `inventory`, `simulation`
- [CompanyScope](https://github.com/Stewyboy1990/companyscope-mcp) `stdio`, `remote` — Company intelligence from 12 free public sources — full company profiles via a single tool call. — `companies`, `data`, `research`
- [doc2md-lite](https://github.com/tidybytetools/doc2md-lite) `stdio` — Local MCP server and CLI that turns PDFs and saved web pages into clean Markdown, keeping tables as real Markdown tables. No API key. Files stay on your computer. — `markdown`, `pdf`, `documents`, `local`
- [Domain Contact & Tech Stack Enricher](https://craftcamp1.github.io/apify-mcp-servers/servers/domain-contact-tech-enricher.html) `remote`, `stdio` — Hosted read-only Streamable HTTP MCP server on Apify for pure-HTTP domain enrichment that extracts emails, phones, socials, DNS MX/SPF/DMARC deliverability hygiene, and 70+ website tech-stack signatures. Apify OAuth or Bearer token ($5/mo free credit, pay-per-event above). — `enrichment`, `dns`, `dmarc`, `tech-stack`
- [DOT Verdict](https://dotverdict.com) ✅ `remote` — Hosted read-only remote MCP servers (Streamable HTTP, no auth) operated by Luli Labs Limited: flagship DOT Verdict at https://dotverdict.com/mcp (U.S. FMCSA USDOT/MC carrier census and authority, DOL OSHA citations, USCG PSIX vessel lookups; 30-60 req/min free; paid Starter $29/mo, Pro $79/mo for 2.5K API calls/mo, Team $149/mo for 10K API calls/mo, State Trigger Feed $495/mo), plus sibling vertical endpoints AuroraOval (auroraoval.com/mcp, live NOAA SWPC solar wind, Kp and clear-sky aurora scores; 60 req/min free; paid $19 one-time Trip Pass, $4.99/mo or $39/yr Pro, $99/mo or $690/season Lodge Suite), BaroWatch (barowatch.com/mcp, 96h barometric pressure drops, migraine risk and fishing windows; 60 req/min free; paid $9/mo or $49/yr Pro, $79/yr Family, $49/mo or $399/yr widget), and ParcelPermit (parcelpermit.com/mcp, U.S. municipal building permits, contractor histories and zoning; 30 req/min free, 20 records/call; paid $79/mo Pro, $199/mo Team, $495/mo Exclusive). — `fmcsa`, `osha`, `uscg`, `compliance`
- [EU & Nordic Open Data](https://github.com/itulo/eu-nordic-open-data-mcp) `stdio` — Local stdio server (npx -y eu-nordic-open-data-mcp) with 52 tools for live official EU, UK and Nordic open data — EU sanctions, TED and UK public procurement tenders, VIES VAT, GLEIF LEI, Finnish and Norwegian company registers, EU Safety Gate, ENISA EUVD, ECB, FMI, Fingrid and Digitraffic — with the data licence cited in every response; no API key except an optional free Fingrid key. — `open-data`, `government`, `companies`, `sanctions`
- [EU C&I BESS Grid MCP](https://github.com/Linker-Technology-GmbH/eu-bess-grid-mcp) `remote` — Hosted read-only Streamable HTTP MCP and OpenAPI reference server for European commercial battery storage grid connection codes and 50 kWh–5 MWh engineering boundaries. — `energy`, `grid-compliance`, `europe`, `open-data`
- [IP2Location.io](https://github.com/ip2location/mcp-ip2location-io) ✅ `stdio`, `remote` — Look up IPv4 and IPv6 geolocation, ASN and network details through the IP2Location.io API, with a local stdio server or a hosted endpoint. Proxy and threat fields depend on the API plan. — `ip-geolocation`, `asn`, `ip-lookup`, `network`
- [Kuotia](https://kuotia.com/servidor-mcp/) ✅ `remote` — Hosted Streamable HTTP MCP (https://kuotia.com/mcp) of Kuotia, an online gestoría for the self-employed in Spain; read-only public tools need no account (Spanish tax calendar checked against the AEAT, cuota de autónomos and yearly IRPF and net income estimates, guides with official sources), clients of the gestoría connect with OAuth. — `tax`, `spain`, `self-employed`, `accounting`
- [Mobile App Store Intel](https://craftcamp1.github.io/apify-mcp-servers/servers/mobile-app-store-intel.html) `remote`, `stdio` — Hosted read-only Streamable HTTP MCP server on Apify for Apple App Store and Google Play keyword search, app profiles, star-filtered paginated user reviews, and country leaderboards. Apify OAuth or Bearer token ($5/mo free credit, pay-per-event above). — `app-store`, `google-play`, `aso`, `reviews`
- [Multi-ATS Career Jobs MCP](https://craftcamp1.github.io/apify-mcp-servers/servers/ats-career-jobs-mcp.html) `remote`, `stdio` — Hosted read-only Streamable HTTP MCP server on Apify that auto-detects ATS boards (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Teamtailor) and extracts live open job postings. Apify OAuth or Bearer token ($5/mo free credit, pay-per-event above). — `jobs`, `ats`, `recruiting`, `remote`
- [OursMeme Perpetual DEX MCP](https://github.com/muranwirebaugh-cmyk/ours-mcp) ✅ `remote`, `stdio` — Hosted remote MCP server and MIT stdio bridge for BNB Chain perpetual futures on BTC, ETH, BNB, and 24/7 Gold with Pyth oracle reads, funding rates, unsigned EVM calldata, and an optional 50-tool Binance Agentic Wallet endpoint with no private keys handled. — `defi`, `crypto`, `trading`, `perpetuals`
- [Points & Stays](https://github.com/DPWonder/pointsandstays-mcp) ✅ `remote` — Hosted read-only Streamable HTTP server with 6 tools for daily-verified CC BY 4.0 travel fine-print data (credit card transfer bonuses, US airline bag & DOT refund rules, hotel resort-fee waivers, Q1 2027 resort rates, and Mexico/Caribbean tourist taxes & all-inclusive true-cost math). — `travel`, `open-data`, `read-only`, `remote`
- [Recall Kitchen](https://github.com/Recall-Kitchen/rk-mcp) ✅ `remote` — Hosted Streamable HTTP MCP server at https://app.recallkitchen.com/mcp for searching public food, product and vehicle recall notices from government sources (CPSC, FDA, USDA, NHTSA, Health Canada) by keyword, UPC, or make and model; free API key, a few free anonymous searches per IP, or x402 pay-per-call. Results can be incomplete, and the official notice controls. — `recalls`, `food-safety`, `consumer-safety`, `open-data`
- [ScrapingRabbit](https://github.com/scrapingrabbit/scrapingrabbit-mcp) `stdio` — Local stdio MCP server (npx scrapingrabbit-mcp) with 153 read-only tools that return public web data as JSON: YouTube transcripts and comments, Google search, Maps, News, Trends and Scholar, TikTok, Instagram and X profiles, Amazon and Walmart products, and domain and SEO checks; needs a ScrapingRabbit API key (1,000 free credits, then paid). — `web-scraping`, `youtube`, `google`, `ecommerce`
- [Seat Viewpoint MCP](https://seatvp.com/) `stdio` — Offline read-only stdio MCP server for searching 269+ global stadiums, arenas, and domes in 12 languages and generating direct 3D seat-view and side-by-side comparison links (source at github.com/boh5/seatvp-mcp, npx -y seatvp-mcp). — `stadiums`, `arenas`, `concerts`, `sports`
- [Shopify Store Intel](https://craftcamp1.github.io/apify-mcp-servers/servers/shopify-store-intel.html) `remote`, `stdio` — Hosted read-only Streamable HTTP MCP server on Apify that verifies Shopify storefronts, detects 120+ installed apps and pixels, computes catalog pricing and inventory analytics, and exports normalized products. Apify OAuth or Bearer token ($5/mo free credit, pay-per-event above). — `shopify`, `ecommerce`, `catalog`, `remote`
- [Statsnet](https://github.com/usenetstate/statsnet-mcp) `remote` — Background check any company in the world via remote MCP — registration, executives, courts and finances. — `companies`, `osint`, `background-check`, `remote`

### Database

- [PostgreSQL Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/postgres) ✅ `stdio` — Read-only PostgreSQL access with schema introspection. — `sql`, `postgres`
- [SQLite Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/sqlite) ✅ `stdio` — Query and inspect SQLite databases with schema discovery. — `sql`, `database`

### Developer Tools

- [Agentlas OS](https://github.com/agentlas-ai/Agentlas-OS) `stdio` — Local-first agent OS for portable agent and team packages over MCP. — `coding`, `agents`, `runtime`
- [ax](https://github.com/Necmttn/ax) `stdio` — Local-first telemetry and memory graph for AI coding agents. — `coding`, `telemetry`, `local-first`
- [Communicate Developer Docs MCP](https://communicate.so/developers) ✅ `remote` — Hosted Streamable HTTP server with three read-only tools for Communicate developer documentation, OpenAPI summaries, and support contact information; no account or API key required and no customer data access. — `documentation`, `api`, `developer-tools`
- [Coop](https://github.com/coopwork-ai/coop) `remote` — Self-hosted Streamable HTTP server that several people connect their own AI agents to, sharing one project's files, commands, tasks, notes and file-clash warnings. — `collaboration`, `multi-agent`, `self-hosted`, `developer-tools`
- [Filesystem Server](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) ✅ `stdio` — Secure local file read/write with configurable directory allowlists. — `files`, `local`
- [GitHub MCP Server](https://github.com/github/github-mcp-server) ✅ `stdio`, `remote` — Official GitHub integration for repos, issues, PRs, and Actions. — `github`, `git`
- [Holosol SuperRPC](https://github.com/staccDOTsol/holosol-iaas) `remote` — Remote Streamable HTTP MCP server and open-source multi-chain RPC gateway (SPDX: MIT) for Solana and 13 EVM chains. No signup; 5 free opt-in read calls per 10 minutes, then pay-per-request x402 billing in USDC, SOL, or each EVM chain's native gas token (USDT and other listed stablecoins also accepted). — `blockchain`, `rpc`, `solana`, `evm`
- [Official MCP Reference Servers](https://github.com/modelcontextprotocol/servers) ✅ `stdio` — Reference implementations maintained by the MCP steering group (filesystem, memory, fetch, git, and more). — `reference`, `anthropic`
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) `stdio` — Serves a local trace library of recorded agent/provider traffic over stdio MCP — list, inspect, diff and replay past runs. Traces can hold prompts, tool arguments and shell/file content including secrets; replay re-executes recorded tool calls and is not a sandbox; live and remote modes send data off-device. — `debugging`, `replay`, `tracing`
- [ReadyAgents](https://github.com/readyagentsdev/readyagents-core) `stdio` — ReadyAgents is a free, self-hosted Apache-2.0 local one-shot agent workflow engine plus MCP toolkit: git clone + pip install -e . (or see https://readyagents.dev); bring your own keys; always-on packs are waitlisted and not for sale. — `python`, `workflow`, `local`, `byok`
- [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) `stdio` — Self-hosted agent runtime exposing durable sessions, sandboxed execution, approvals, artifacts, audit, and replay through a local stdio MCP bridge. — `agents`, `runtime`, `sandbox`, `sessions`
- [Technical SEO & llms.txt AI Auditor](https://craftcamp1.github.io/apify-mcp-servers/servers/seo-llms-auditor.html) `remote`, `stdio` — Hosted read-only Streamable HTTP MCP server on Apify for technical SEO page audits, recursive XML/gzip sitemap extraction, robots.txt AI crawler checks (GPTBot, ClaudeBot, PerplexityBot), and llms.txt validation. Apify OAuth or Bearer token ($5/mo free credit, pay-per-event above). — `seo`, `llms-txt`, `sitemaps`, `remote`
- [threenative-sculpt-mcp](https://github.com/ThreeNativeHQ/threenative-sculpt-mcp) `stdio` — Local stdio MCP server with twelve fail-closed tools that turn a reference image into user-owned procedural Three.js source; it validates plans, specs and capture comparisons and never generates source or launches a browser. — `threejs`, `3d`, `sculpting`, `procedural`
- [usb-rea](https://github.com/emirmrkaljevic/usb-rea) `stdio` — Local stdio MCP server and CLI that infers a USB device protocol from a vendor-app capture and writes a pyusb driver, with packet-level evidence. — `usb`, `reverse-engineering`, `drivers`, `hardware`

### Finance

- [Creditable Research](https://github.com/FlicLabs/creditable-mcp) `stdio` — Search investor pitch routes, deck requirements and startup credit programs offline using a dated snapshot. — `fundraising`, `startup-credits`, `investors`
- [FundedThisWeek](https://github.com/DPWonder/fundedthisweek-open-data) ✅ `stdio` — Zero-dependency MIT Python stdio MCP server (uvx git+https://github.com/DPWonder/fundedthisweek-open-data) with two read-only tools (readOnlyHint: true) exposing U.S. SEC EDGAR Form D operating startup raises (~86% pooled fund/SPV noise stripped), verified domains, Form D/A capital deltas, and live ATS hiring counts. Free tier queries the top-20 weekly preview JSON (newly-funded-this-week.json) rather than the full ~150-company weekly dataset, omits SEC corporate officer names, and lags the paid weekday 6:30 AM ET Pro ($49/mo) and Team ($99/mo) feeds by 4-5 days. — `sec-edgar`, `startup-funding`, `form-d`, `finance`
- [ZapToll](https://zaptoll.com) ✅ `remote` — Hosted pay-per-call server with 26 read-only tools for AI agents (web pages, stock and crypto prices, SEC filings, economic data and US property risk). $5 free starter credit. — `finance`, `sec-filings`, `market-data`, `web-reading`

### Health

- [CareClinic Health Tracker](https://careclinic.io/careclinic-mcp/) `remote` — Remote MCP server for symptom, mood, medication, and wellness tracking with caregiver support. — `health`, `tracking`, `wellness`, `remote`
- [CareJobs.Now](https://github.com/yumaheymans/carejobs-mcp) `remote` — Free read-only remote MCP server for US healthcare jobs, with search of open jobs read daily from hospital career sites, job details and posted pay by kind of job. — `health`, `jobs`, `careers`, `pay`
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) ✅ `remote` — Hosted read-only Streamable HTTP MCP server at https://healthvietnam.com/mcp (no auth or API key required) providing 8-language medical reference search, 2-level clinical knowledge graph, and 13 WHO Asia-Pacific clinical calculators, alongside 5 SKILL.md agent skills and 16 web calculators. — `health`, `medical`, `clinical-calculators`, `nutrition`

### Marketing

- [GetLeads](https://www.getleads.io/mcp/) ✅ `remote` — Official hosted MCP server for AI agents to search and export B2B contacts and companies, count matches, find decision makers, and enrich records; OAuth 2.1 or API key authentication, with 1,000 free starter credits. — `b2b-data`, `lead-generation`, `sales`, `enrichment`
- [GSC PAP](https://github.com/aliarifsoydas/gsc-pap-claude-plugin) `remote` — Hosted Streamable HTTP MCP server (https://mcp.gscpap.com/mcp) with OAuth for read-only Google Search Console, GA4, Bing Webmaster Tools and PageSpeed data, including AI Overviews clicks and Search Console history past 16 months; free. — `seo`, `google-search-console`, `ga4`, `bing`
- [NotFair](https://github.com/nowork-studio/NotFair) `stdio` — Open-source Claude Code skills for SEO, GEO, and paid ads — connects to Google Ads MCP, Meta Ads MCP, Google Search Console MCP, and Google Analytics (GA4) MCP for live account data. — `seo`, `google-ads`, `meta-ads`, `marketing`
- [Pipeyield](https://pipeyield.com/claude?utm_source=directory&utm_content=albertchamberlain) `remote` — Pipeyield is an AI Google Ads analyst that works inside Claude. It reviews your Google Ads search terms and shows the spend on searches it suggests excluding. Hosted MCP server. Requires Pipeyield sign-in. — `google-ads`, `ppc`, `marketing`, `search-terms`

### Media Creation

- [Claude × Codex MCP](https://github.com/x0doit/claude-codex-mcp) `stdio` — Local stdio bridge to OpenAI Codex (desktop app or Codex CLI) on Windows, macOS and Linux for image generation and edits with verified transparency, GIF/APNG animations, second opinions and delegated agent tasks (sandboxed shell by default), using your ChatGPT account (no API key). — `image-generation`, `codex`, `animation`, `cross-platform`
- [GrooveSheet](https://github.com/groovesheet/groovesheet-mcp) ✅ `remote` — Hosted Streamable HTTP MCP for sheet music, MIDI and isolated stems of songs; search GrooveSheet's library of AI transcriptions and get score, PDF and Guitar Pro links. The public endpoint needs no auth and has 3 read-only tools, the account endpoint uses OAuth 2.1 and has 8 tools. — `music`, `sheet-music`, `midi`, `stems`
- [OrkasVideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) `stdio` — Local-first MCP toolkit for agent-authored video composition, editing, generation, and plan-based assembly. — `video`, `editing`, `composition`, `agents`
- [Pulado Arcade Studio](https://www.pulado.com) ✅ `remote` — Hosted OAuth 2.1 remote MCP servers (Streamable HTTP) operated by Peacekeeper Enterprises, LLC with no-card free tiers: flagship Pulado Arcade Studio at https://www.pulado.com/mcp (35 tools to design, edit, play-test, and publish HTML5 arcade games; up to 3 free games, 30 signup credits, and 3 free art gens; playing/publishing/sharing free; paid founding plans $10-$99/mo), plus sibling creative and web-app endpoints CyberStory AI (https://cyberstory.ai/mcp, 8 tools for interactive fiction drafting and review submission; free tier with opening scene / free-tier models; paid $9.99-$99.99/mo), TuneSizzle (https://tunesizzle.com/mcp, 9 tools for AI songs, music videos, and release packages; 100 free signup credits no card; $1/song or packs from $10), RPG AI Selfie (https://rpgaiselfie.com/mcp, 9 tools for selfie-pool RPG portraits; free preview portrait with no card required and 30-day storage; gold packs $19-$99 or $6.99-$99.99/mo), and ion7 (https://ion7.com/mcp, 14 tools for building, previewing, and publishing Object Pascal/HTMX and PHP web apps; free to start no card; paid $20-$99/mo). — `game-dev`, `music`, `storytelling`, `web-apps`
- [threenative-asset-mcp](https://github.com/ThreeNativeHQ/threenative-asset-mcp) `stdio` — Local stdio MCP server to search, inspect and download game-ready 3D models, textures, HDRIs, animations and audio, and convert owned Unreal/Fab and Unity packs to GLB. Experimental. — `3d`, `game-assets`, `gltf`, `audio`

### News

- [AIDriveLab AI News MCP](https://github.com/aidrivelab/ai-news-mcp) `remote` — Hosted Streamable HTTP MCP for AI industry news, with tools for latest headlines, keyword search, hot topics, story detail, and daily/weekly/monthly digests, plus article pictures; no auth required, MIT-licensed. — `news`, `ai-industry`, `hosted`, `streamable-http`

### Productivity

- [All AI LLC](https://github.com/aifusionone/allai-mcp) `remote` — Hosted remote MCP servers (Streamable HTTP) operated by All AI LLC, consolidated into one vendor entry: All AI Data API at https://allai-api.allaihq.workers.dev/mcp (repo https://github.com/aifusionone/allai-mcp; 30 tools on /mcp, 1,438-tool catalog via /mcp/all; document, invoice, template and calculator tools; 3 free trial calls per network per UTC day, then per-call x402 USDC on Base or one-time prepaid credit packs from $0.99; paid tools $0.001 to $0.25 per call), AI Fusion One at https://theaiworldnetwork.com/mcp (repo https://github.com/aifusionone/aifusionone-mcp, MIT docs/config repo; hosted backend proprietary; 31 tools on /mcp, 376 on /mcp/all including 366 paid tools and 10 free helpers; source-attributed lookups, verification evidence and public-data checks; 3 free trial calls per UTC day, then per-call x402 USDC on Base or prepaid card credit packs of $10, $25 and $100; $0.005 to $0.25 per call), and ALL AI FORMS Catalog at https://allaiforms.com/mcp (free, read-only catalog search with 5 tools and no key; its 5 tools have titles and read-only annotations (readOnlyHint: true, destructiveHint: false, idempotentHint: true, openWorldHint: false); get_form returns listing price and pay_url links to allaiforms.com, where forms are typically $4.99 one time, a website purchase and not an MCP action). — `documents`, `invoices`, `pdf`, `calculators`
- [BrewPage MCP](https://github.com/kochetkov-ma/brewpage-openapi) ✅ `stdio`, `remote` — Official BrewPage MCP server (13 tools) to publish HTML pages, Markdown, files, static sites and JSON/KV data and get a shareable HTTPS link, then update, list or delete them; also one-time encrypted secret links, page data that published pages collect, and account token management. Hosted at https://brewpage.app/mcp or npx brewpage-mcp. Anonymous publishing needs no account or API key; server-side lambda code, custom domains, link names and longer retention need a free BrewPage profile (OAuth sign-in). Free, no paid plans. — `publishing`, `hosting`, `html`, `markdown`
- [CalculatorLib](https://calculatorlib.com/mcp/docs) ✅ `remote` — Hosted Streamable HTTP server with read-only tools to search and run 8,000+ calculators (finance, tax, health, math), convert units across 67 categories and solve math step by step; no account or API key required. — `calculators`, `math`, `finance`, `unit-conversion`
- [forms.](https://github.com/benjammartin/formsdot-mcp) `remote` — Hosted Streamable HTTP MCP (https://app.formsdot.com/mcp, no auth) that fills official U.S. government PDFs such as W-9, W-4, 1040, DS-82, SS-4, W-7 and AR-11 from a chat and returns a private review link; preview free, $4.90 per downloaded form. — `forms`, `pdf`, `irs`, `uscis`
- [Google Drive Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/gdrive) ✅ `stdio` — List, read, and search files in Google Drive. — `google`, `files`
- [HumanPen MCP](https://github.com/humanpen/humanpen-mcp) `stdio` — Document-level rewriting of .docx/.pptx in the document's original language (whole file, selected passages, or Turnitin/iThenticate-flagged text) while preserving formatting, tables, images, citations, and formulas; also citation-style conversion, condensing, layout-preserving translation, and cloud research projects; install via npx -y humanpen-mcp with HUMANPEN_API_KEY (free credits for new accounts). — `documents`, `docx`, `pptx`, `productivity`
- [Korean Romanize](https://korean-romanize.pages.dev/home) `remote` — Hosted remote MCP server (Streamable HTTP at https://korean-romanize.pages.dev/mcp, no auth, no key) with one read-only romanize tool that converts Korean (Hangul) names, addresses and place names to Latin script using the Revised Romanization of Korean rules. — `korean`, `hangul`, `romanization`, `transliteration`
- [OpeningsFirst](https://github.com/arpitpatel25/openingsfirst-mcp) ✅ `remote` — Hosted Streamable HTTP job-search server (https://openingsfirst.com/mcp, OAuth sign-in) with tools to search new jobs from company career pages in the US and India, open a job in full, look up role pay and skills data and US visa sponsors, and keep saved searches, applications and contacts. — `jobs`, `job-search`, `careers`, `remote`
- [Orbit by Noveum](https://orbit.noveum.ai/mcp) ✅ `remote` — Hosted Streamable HTTP MCP for issues, projects, sprints, docs and files with workspace-scoped OAuth. — `project-management`, `tasks`, `documents`, `oauth`
- [PostEverywhere](https://github.com/posteverywhere/mcp) `stdio`, `remote` — Schedule and publish social posts to 11 platforms with media, campaigns, analytics and AI captions. — `social`, `marketing`
- [StructMint Automation MCP](https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/) `remote` — Remote Streamable HTTP MCP gateway (proprietary hosted Cloudflare Worker) exposing 13 pay-per-event Apify Actors (PDF tables/OCR, Whisper transcription, bulk media downloads, CSV/Excel dedupe, font fallback, size-chart parity, floor routing, drawing and contract checks) plus a free CSV preview tool. — `automation`, `pdf`, `audio`, `localization`
- [Tale](https://github.com/tale-project/tale) ✅ `remote` — Official HTTP MCP server within Tale for organization knowledge and authoring, testing, deploying, and running automations; self-hosted MIT software with API-key and organization-scoped access. — `knowledge`, `automation`, `self-hosted`, `typescript`
- [Zovo MCP Servers](https://github.com/theluckystrike/mcp-servers) `stdio`, `remote` — Local-first MCP servers for back-office work — invoicing, expenses, time tracking, currency, spreadsheets, PDFs, DOCX, and calendars with no account or API key required. Remote streamable HTTP endpoints are also hosted, for example https://mcp.zovo.one/mcp/invoice. — `productivity`, `invoicing`, `finance`, `documents`

### Security

- [DarkMoon](https://github.com/ASCIT31/Dark-Moon) — Open-source autonomous AI penetration testing platform — 50 specialist agents orchestrated over MCP, shipping as both MCP host and server. — `security`, `pentesting`, `agents`, `docker`
- [Ghost Reports](https://ghostreports.com) `remote` — Hosted read-only remote MCP servers (Streamable HTTP) from one vendor: the Ghost Reports fact-check API at https://ghostreports.com/mcp, which checks packages, vulnerabilities, papers, citations, statutes, companies and OFAC wallet matches against public sources and returns a receipt with source URLs, timestamps and SHA-256 hashes, plus vertical data endpoints for FDA drug patents and exclusivity (cliffs.ghostreports.com/mcp), CMS nursing home, home health and hospice data (care.ghostreports.com/mcp), FDA drug site inspections and recalls (plants.ghostreports.com/mcp), the HRSA 340B register (340b.ghostreports.com/mcp) and federal contract notices and recompetes (fedfeed.ghostreports.com/mcp). Free tier without a key: 5 checks in total on the fact-check API, then $0.005-$0.02 per successful check; 10 calls a day on the patent endpoint and 5 calls a day on the other vertical endpoints; free Federal Early Warning Feed calls see items delayed 24 hours. Paid: prepaid credit packs from $10 or x402 per call for the fact-check API; vertical plans $99-$499 a month. — `fact-checking`, `citations`, `packages`, `receipts`
- [Ironheights](https://github.com/Frank-Masciopinto/ironheights) `stdio` — Local, rule-based pre-install scanner for agent skills and MCP configs; check_skill grades a skill A-F for prompt injection, credential reads, remote-exec installs and persistence, and tool_manifest_check flags MCP tool-description drift. — `security`, `agent-skills`, `scanner`, `supply-chain`
- [QuorumProof](https://quorumproof.com/mcp) `remote` — Free public read-only MCP server for deterministic SHA-256 and Ed25519 release evidence verification and .NET vs SQL Server rounding drift auditing. — `security`, `verification`, `sha256`, `ed25519`
- [ShipReady Metrics](https://github.com/persooninc/shipreadymetrics-mcp) ✅ `remote` — Hosted MCP server that scans AI-built and vibe-coded apps for security and vulnerability gaps and turns the results into one fix-first queue. Read-only; reads public repositories only. — `security`, `vulnerability`, `code-scanning`, `vibe-coding`
- [ZeroLog Firmware Index](https://firmware-index.zerolog.ch/) `remote` — Hosted read-only Streamable HTTP MCP server (https://firmware-index.zerolog.ch/mcp) for server, storage, networking, and UPS firmware versions, vendor security advisories, and CISA KEV status without an account or API key. — `security`, `firmware`, `advisories`, `kev`

### Social

- [ContHunt](https://conthunt.app) `remote` — Discover and research viral social content on TikTok, Instagram Reels, and YouTube Shorts. — `social`, `content`, `research`, `remote`
- [SeedTopic MCP](https://github.com/Pocketaigc/seedtopic-mcp) ✅ `stdio` — Zero-dependency Python 3.10+ stdio MCP server (with offline --demo mode) for subreddit rule catalog lookup, zero-credit deletion-risk and order previews, order status checks, and prepaid-credit Reddit post/comment/OP-reply order management. — `reddit`, `social-media`, `marketing`, `subreddit-rules`
- [Xquik MCP](https://docs.xquik.com/mcp/overview) `remote` — Remote X data MCP server for search, profiles, timelines, monitoring, webhooks, and confirmation-gated writes. Not affiliated with X Corp. — `x`, `twitter`, `social`, `api`

### Social Media

- [BulkPublish](https://github.com/azeemkafridi/bulkpublish-api) `remote` — Approval-first social content adaptation, scheduling, and publishing through a remote MCP server and API. — `social-media`, `marketing`, `publishing`, `scheduling`

### Sports

- [Live Tennis API](https://github.com/livetennisapi/livetennisapi-mcp) `stdio` — Real-time tennis match state (score, server, three-valued break-point, retirement/walkover/completed) plus players, rankings, Elo, and fixtures. — `tennis`, `sports`, `real-time`, `data`
- [ParlayAPI](https://github.com/JacobiusMakes/parlay-api-mcp) `stdio` — Sports odds, player props, public event discovery, and account usage; account data tools use each user's own API key and allowances, with free and paid API tiers. — `sports`, `odds`, `player-props`
- [SportsDataHQ](https://github.com/sports-data-hq/sports-data-mcp-server) `remote` — Hosted MCP server for NHL, NFL, NBA, MLB, soccer, tennis, golf, UFC and cricket: schedules, play-by-play, stats and ratings, with OAuth sign-in and free monthly credits. — `sports`, `stats`, `play-by-play`, `remote`

### Web

- [BestPrice Shopping](https://github.com/TheBestCo/bestprice-mcp) ✅ `remote` — Official BestPrice.gr remote MCP server for read-only shopping in Greece, with shopping decisions, product search, live merchant offers with delivered totals, and price history; no API key. — `search`, `ecommerce`, `shopping`, `price-comparison`
- [Brave Search MCP](https://github.com/brave/brave-search-mcp-server) `stdio` — Web search via Brave Search API. — `search`, `api`
- [BuyWhere MCP](https://github.com/BuyWhere/buywhere-mcp) `remote` — Real-time product search and price comparison across 148M+ products from Singapore, Southeast Asia, and US marketplaces via remote streamable-HTTP. — `search`, `ecommerce`, `api`
- [Fetch Server](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch) ✅ `stdio` — Fetch and convert web pages to markdown for LLM consumption. — `http`, `scraping`
- [Keenable](https://github.com/keenableai/keenable-mcp) ✅ `remote`, `stdio` — Hosted MCP server for live web search and page fetch as clean markdown for AI agents, with an npx stdio bridge (@keenable/mcp). — `search`, `web-search`, `fetch`, `markdown`
- [Library of Alexandria MCP](https://github.com/ltvspot/library-of-alexandria-mcp) `remote` — Hosted remote MCP server (Streamable HTTP, no auth, no key) to search 200,000+ classic books in 25 languages, with a free preview of every book; read-only tools, no user data. — `books`, `search`, `literature`, `classics`
- [Pocket Drives](https://github.com/RevList/pocket-drives-mcp) `remote` — Search peer-to-peer luxury, exotic, and EV rentals from independent hosts. Booking finishes in the iOS app. Remote streamable HTTP at https://pocketdrives.ai/mcp. — `search`, `travel`, `rental`
- [SocialMediaScraper MCP](https://github.com/aistudio12/socialmediascraper-mcp-node) `stdio` — MIT Node.js stdio adapter to inspect a dated 197-operation social-data catalog and preview unsent requests offline; live retrieval needs a prepaid customer key and opt-in ([documentation](https://socialmediascraper.org/docs/)). — `social-data`, `research`, `request-planning`, `offline`
- [WebRouter](https://github.com/Nimbleway/webrouter) `stdio` — Open-source stdio MCP server for keyless web search and page extraction. Discovers provider credentials at startup, which can enable billed calls without a default spend cap. The optional full profile adds browser controls, live data and vendor API access ([configuration and safeguards](https://docs.webrouter.net/mcp-server)). — `search`, `extract`, `scraping`, `keyless`

<!-- CATALOG:SERVERS:END -->

<!-- CATALOG:CLIENTS:START -->

## 🖥️ MCP Clients

### Desktop

- [Cherry Studio](https://github.com/CherryHQ/cherry-studio) `stdio`, `sse` — Multi-model desktop client with visual MCP server management. — `desktop`, `multi-model`
- [Claude Desktop](https://claude.ai/download) ✅ `stdio` — Anthropic desktop app with native MCP connector support. — `anthropic`, `desktop`

### IDE

- [Cline](https://github.com/cline/cline) `stdio` — VS Code extension agent with MCP server marketplace integration. — `vscode`, `agent`
- [Continue](https://github.com/continuedev/continue) `stdio` — Open-source AI code assistant for VS Code and JetBrains with MCP support. — `vscode`, `open-source`
- [Cursor](https://cursor.com) `stdio`, `sse` — AI-native IDE with first-class MCP server configuration in settings. — `ide`, `coding`

### Web

- [FLUJO](https://github.com/mario-andreschak/FLUJO) `stdio`, `sse`, `remote` — Local-first visual AI agent builder with MCP server management, tool inspection, multi-model chat, and workflow debugging. — `self-hosted`, `web`, `multi-model`, `workflows`
- [LibreChat](https://github.com/danny-avila/LibreChat) `stdio`, `sse` — Self-hosted ChatGPT-style UI with MCP plugin support. — `self-hosted`, `web`

<!-- CATALOG:CLIENTS:END -->

<!-- CATALOG:REGISTRIES:START -->

## 📚 Registries & Directories

### Directory

- [Glama MCP Directory](https://glama.ai/mcp/servers) `remote` — MCP server directory with quality scores and hosted deployment options. — `directory`, `hosting`
- [MCP Registry (Official)](https://registry.modelcontextprotocol.io) ✅ `remote` — Official MCP server registry and specification hub. — `official`, `spec`
- [MCP Server List](https://mcpserverlist.dev) — Directory of open-source MCP servers, each reviewed by a person at a stated commit, with its tools, access labels and last start check. — `directory`, `open-source`
- [MCP.so](https://mcp.so) `remote` — Community-driven searchable directory of MCP servers. — `directory`, `community`
- [MyMCPTools](https://mymcptools.com) `remote` — Directory of MCP servers with scheduled live handshakes — each entry carries an install-time reachability verdict and latency. — `directory`, `uptime`
- [NKS Hub Catalog](https://katalog.nks-hub.cz/en/) `remote` — Editor-reviewed web catalog of websites and developer tools in English, Czech and Slovak with an AI and MCP servers category; its open-source MCP server entries are also published as the CC0 dataset open-lists/awesome-mcp-servers. — `directory`, `open-source`
- [PlugMCP](https://plugmcp.ai) `remote` — Directory of MCP servers and agent skills, with its own MCP server for searching, comparing and getting client install configs. — `directory`, `agent-skills`
- [Smithery](https://smithery.ai) `remote` — Curated MCP registry with one-click install flows for popular clients. — `directory`, `install`

<!-- CATALOG:REGISTRIES:END -->

<!-- CATALOG:SDKS:START -->

## 🧰 SDKs & Frameworks

### SDK

- [FastMCP](https://github.com/jlowin/fastmcp) `stdio`, `sse` — High-level Python framework for building MCP servers with decorators. — `python`, `fastapi-style`
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) ✅ `stdio`, `sse` — Official Python SDK for building MCP servers and clients. — `python`, `sdk`
- [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) ✅ `stdio`, `sse` — Official TypeScript SDK for MCP server and client development. — `typescript`, `sdk`

### Tooling

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) ✅ `stdio` — Visual debugging tool for testing MCP servers during development. — `debug`, `devtools`

<!-- CATALOG:SDKS:END -->

---

## Data Model

Every entry in the catalog is a validated YAML record. No raw Markdown, no drift:

```yaml
- id: postgres-server
  name: PostgreSQL Server
  kind: server
  category: database
  url: https://github.com/modelcontextprotocol/servers/tree/main/src/postgres
  description: Read-only PostgreSQL access with schema introspection.
  transport: [stdio]
  official: true
  tags: [sql, postgres]
```

> **One record. One source of truth.** Every change is validated, and the README is regenerated from it.

---

## Contributing

Add or edit entries in [`data/catalog.yaml`](data/catalog.yaml), then:

```bash
# Validate the catalog
awesome-mcp validate

# Regenerate the README
awesome-mcp readme

# Run the test suite
pytest
```

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for the entry schema, curation policy, and review checklist.
Fill out the [catalog PR template](.github/PULL_REQUEST_TEMPLATE.md) with authentication, data handling, operations, confirmation, licensing, and pricing details.

### Curation Philosophy

- **Curated**, not comprehensive — every entry earns its place.
- **Official** projects get the ✅ flag, which indicates who maintains the project and carries no security, licensing, or endorsement claim.
- **Stable IDs** mean links never break between catalog updates.
- Entries link to upstream projects under their respective licenses.

---

## Related Lists

- [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) — official reference servers
- [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) — large community list
- [MCP Registry](https://registry.modelcontextprotocol.io) — official MCP registry

---

## Contributors

<a href="https://github.com/Albertchamberlain/Awesome-MCP/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Albertchamberlain/Awesome-MCP" alt="Awesome-MCP contributors" />
</a>

## Star History

<p align="center">
  <img src="https://api.star-history.com/svg?repos=Albertchamberlain/Awesome-MCP&type=Date&sealed_token=1xyCNq0LSU304WvVyoz3q01A6O39ncWD9GT11VJhawLmHIxNsBKw1-YRnoAsuWgMBnRurnBB8omrhm-vRPkstQ8GqaUuUVhDqJaLv17-ct6SOiHHRYi14Q" alt="Star history chart for Albertchamberlain/Awesome-MCP" width="880" />
</p>

---

<br>

<p align="center">
  <sub>MIT — see <a href="LICENSE">LICENSE</a>. Catalog descriptions link to upstream projects under their respective licenses.</sub>
</p>
