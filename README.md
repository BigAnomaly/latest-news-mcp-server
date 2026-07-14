[Latest News Mcp Server](https://apify.com/mrbridge/latest-news-mcp-server?fpr=data)

Connect AI assistants to **real-time global news, crypto markets, weather, earthquakes, and more** via the Model Context Protocol (MCP). This server aggregates **27 free APIs** into **14 powerful tools** — **no API keys required**.

Your AI assistant gets instant access to Reuters, AP, BBC, CNN, Al Jazeera, The New York Times, The Guardian, Bloomberg, Hacker News, Reddit, TechCrunch, Wikipedia, cryptocurrency markets, earthquake data, weather forecasts, prediction markets, and much more.

**No API keys required, no accounts, no configuration.** Your AI assistant gets instant access to global news.

## What can Latest News MCP Server do?

- 🛠️ **14 MCP tools** covering news, tech, finance, science, weather, and trends
- 🔌 **27 free APIs** aggregated — zero API keys needed
- ⚡ **Real-time data** with intelligent multi-tier caching (60s–900s TTL)
- 🌍 **Global coverage** — news from 100+ countries via Reuters, AP, BBC, CNN, Al Jazeera, GDELT & thousands more
- 🤖 **LLM-optimized** — plain text responses minimize token usage
- ♻️ **Stateless architecture** — reliable on Apify Standby mode
- 💰 **Pay-per-event billing** — only pay for what you use ($0.008–$0.015/call)

## What tools are available?

| Tool | Description | Data Sources |
| --- | --- | --- |
| `get_global_events` | Global media monitoring across 100+ countries — press, broadcast, and online news from multiple aggregators | Reuters, Associated Press, BBC, CNN, Al Jazeera, The New York Times, The Guardian, Bloomberg, The Washington Post, NPR, France 24, Deutsche Welle + thousands more via GDELT Project (65+ languages) |
| `search_reddit` | Search Reddit posts and discussions | Reddit Public JSON API |
| `get_hackernews` | Hacker News stories (top/new/best/ask/show) | HN Firebase API |
| `get_space_news` | Space & astronomy news + NASA APOD + ISS | Spaceflight News, NASA, Open Notify |
| `get_crypto_market` | Real-time crypto prices and market data | CoinLore, Coinpaprika |
| `get_finance_signals` | WSB trending tickers, SEC filings, forex | Tradestie, SEC EDGAR, ExchangeRate |
| `get_earthquakes` | Real-time global earthquake data | USGS |
| `get_weather` | Current weather and 16-day forecast | Open-Meteo |
| `get_wikipedia_trending` | Wikipedia featured content & trending pages | Wikipedia REST, Wikimedia Pageviews |
| `get_predictions` | Prediction market probabilities | Manifold Markets, Metaculus |
| `get_trending_searches` | Trending searches on Google & YouTube | Google Autocomplete, YouTube |
| `get_health_data` | Global epidemiological data | Disease.sh |
| `get_tech_news` | Technology news from AI, software, hardware, cybersecurity, startups | TechCrunch, HackerNews, Google News Technology, Google News Search |
| `get_top_news` | Aggregated top news from multiple sources | HackerNews, Reddit, TechCrunch, Wikinews, GDELT |

## What data does it return?

Each tool returns structured, LLM-friendly text. Here are examples of data points available:

| Category | Data Points |
| --- | --- |
| **News** | Title, source, date, URL, excerpt, score, comments |
| **Crypto** | Price, 24h change %, market cap, volume, rank |
| **Earthquakes** | Magnitude, location, depth, coordinates, tsunami alerts |
| **Weather** | Temperature, humidity, wind, precipitation, 16-day forecast |
| **Predictions** | Question, probability %, bettors, volume, resolution date |
| **Finance** | Ticker, sentiment (bull/bear), SEC filings, forex rates |

## Quick Start — Connect in 2 minutes

### Step 1: Get your Apify API Token

Sign up at [Apify](https://console.apify.com/) and copy your API token from [Settings → Integrations](https://console.apify.com/settings/integrations).

### Step 2: Connect to Claude Desktop

Go to **Settings → MCP Servers → Add custom connector** and paste:

```
https://mrbridge--latest-news-mcp-server.apify.actor/mcp?token=YOUR_APIFY_TOKEN
```

Replace `YOUR_APIFY_TOKEN` with your actual token. All 14 tools will be available immediately.

### Step 3: Connect to Claude Code

Add the MCP server in your Claude Code settings:

```
{
    "mcpServers": {
        "latest-news": {
            "type": "url",
            "url": "https://mrbridge--latest-news-mcp-server.apify.actor/mcp?token=YOUR_APIFY_TOKEN"
        }
    }
}
```

### Step 4: Connect to Cursor / VS Code

Add to your MCP configuration:

```
{
    "mcpServers": {
        "latest-news": {
            "url": "https://mrbridge--latest-news-mcp-server.apify.actor/mcp?token=YOUR_APIFY_TOKEN"
        }
    }
}
```

### Step 5: Start Using

Ask your AI assistant things like:

- *"What are the top news stories right now?"*
- *"Show me the crypto market"*
- *"Any significant earthquakes today?"*
- *"What's the weather in Paris?"*
- *"What's trending on Reddit about AI?"*
- *"Get me the latest tech news about cybersecurity"*
- *"What do prediction markets say about the next election?"*

## How much does it cost?

| Tier | Cost | What you get |
| --- | --- | --- |
| **Per call** | $0.008-$0.015 | Single-source reads cost less, multi-source aggregations cost more |
| **Free tier** | $5 free credits/month | ~333-625 tool calls for free every month |
| **Starter plan** | $49/month | ~3,300-6,200 tool calls/month |

This MCP server uses Apify's pay-per-event pricing. You only pay when your AI assistant uses a tool — no idle costs. [Start with $5 free credits](https://apify.com/mrbridge/latest-news-mcp-server?fpr=mrbridge).

> Estimates based on event pricing only. Actual costs may include minimal platform compute fees. The free $5 credit covers both.

### Detailed pricing

| Event | Price | Description |
| --- | --- | --- |
| `tool-read` | $0.008 | Single-source data retrieval |
| `tool-enriched` | $0.015 | Multi-source aggregated data |

## How do I configure the server?

```
{
    "cacheTtlSeconds": 300
}
```

The only configurable input is the cache TTL for semi-static data. Live data (crypto prices, earthquakes) always uses 60-second caching.

## What does the output look like?

### get_top_news

```
TOP NEWS (aggregated from 4 sources)
============================================================

Hacker News — TOP stories (10):

1. Show HN: I built an open-source AI code editor (342 pts) — by johndoe — 89 comments
   https://github.com/example/editor

2. The Fall of Moore's Law (287 pts) — by janedoe — 145 comments
   https://example.com/moores-law

----------------------------------------

Reddit — r/news (10 posts):

1. Major earthquake hits Pacific Ring of Fire (15234 pts, 2341 comments)
   r/news — u/seismowatcher [Breaking News]
   https://reddit.com/r/news/comments/...
```

### get_crypto_market

```
Crypto Market (20 assets, live):

1. Bitcoin (BTC) — $67,432.15 +2.34% | MCap: $1,324.56B
2. Ethereum (ETH) — $3,521.87 +1.89% | MCap: $423.12B
3. BNB (BNB) — $612.45 -0.56% | MCap: $94.23B
```

### get_earthquakes

```
USGS Earthquakes (15):

1. M6.2 — 45km NNE of Hualien City, Taiwan
   Time: 2025-01-15T08:23:45.000Z | Depth: 15.3km | Coords: 24.12, 121.65
   Alert: YELLOW | Felt by: 2341 people
   https://earthquake.usgs.gov/earthquakes/eventpage/...
```

## Which news APIs does it use?

| API | Rate Limit | Data |
| --- | --- | --- |
| HackerNews Firebase | Unlimited | Top/new/best stories |
| Reddit Public JSON | 60 req/min | Posts, comments |
| TechCrunch WordPress | Variable | Tech articles |
| Spaceflight News v4 | Unlimited | Space articles |
| Wikipedia REST | Unlimited | Featured, trending |
| Wikimedia Pageviews | Unlimited | Most viewed pages |
| Wikinews | Unlimited | News articles |
| Google News RSS | Moderate | Global news (Reuters, AP, BBC, CNN, NYT, Bloomberg, etc.) |
| GDELT Project | Unlimited | Global media monitoring (65+ languages) |
| CoinLore | Unlimited | 13k+ crypto tickers |
| Coinpaprika | Unlimited | Crypto events |
| ExchangeRate API | Unlimited | 150+ forex rates |
| SEC EDGAR | 10 req/sec | SEC filings |
| Tradestie | Unlimited | WSB sentiment |
| USGS Earthquakes | Unlimited | Real-time seismic data |
| Open-Meteo | Unlimited | Weather forecasts |
| NASA APOD | 50 req/day | Astronomy picture |
| Open Notify | Unlimited | ISS position |
| Disease.sh | Unlimited | Epidemiological data |
| Google Autocomplete | Moderate | Trending searches |
| YouTube Suggestions | Unlimited | Trending videos |
| Manifold Markets | Unlimited | Prediction markets |
| Metaculus | Rate limited | Community predictions |

## Connect from Windsurf

In Windsurf, go to **Settings → MCP** and add a new server with the URL:

```
https://mrbridge--latest-news-mcp-server.apify.actor/mcp?token=YOUR_APIFY_TOKEN
```

All 14 tools become available in Windsurf's AI assistant.

---

## Connect from VS Code (Copilot, Cline, Continue)

### GitHub Copilot (VS Code)

Add to your `.vscode/mcp.json`:

```
{
  "servers": {
    "latest-news": {
      "type": "http",
      "url": "https://mrbridge--latest-news-mcp-server.apify.actor/mcp?token=YOUR_APIFY_TOKEN"
    }
  }
}
```

### Cline Extension

In Cline settings, go to **MCP Servers → Remote Servers** and add:

```
https://mrbridge--latest-news-mcp-server.apify.actor/mcp?token=YOUR_APIFY_TOKEN
```

### Continue Extension

Add to your `.continue/config.yaml`:

```
mcpServers:
  - name: latest-news
    url: https://mrbridge--latest-news-mcp-server.apify.actor/mcp?token=YOUR_APIFY_TOKEN
```

---

## Integrate with Zapier, Make & n8n

Latest News MCP Server runs on Apify, which integrates natively with popular automation platforms.

### Zapier

Use the [Apify Zapier integration](https://zapier.com/apps/apify):

1. Add "Apify" as a trigger app in your Zap
2. Select "Run Actor" action with Actor ID `mrbridge/latest-news-mcp-server`
3. Connect to Gmail, Slack, Google Sheets, Notion, or 5,000+ other apps

**Example Zap:** Every morning at 8 AM → Run get_top_news → Send Slack digest to #news channel

### Make (Integromat)

Use the [Apify Make integration](https://www.make.com/en/integrations/apify):

1. Add "Apify" module → "Run an Actor"
2. Route news data to Google Sheets, email, Telegram, or any Make module

### n8n

Use the [Apify n8n node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.apify/) or HTTP Request node:

```
POST https://api.apify.com/v2/acts/mrbridge~latest-news-mcp-server/runs?token=YOUR_APIFY_TOKEN
```

---

## Use via Apify API

Call this MCP server programmatically without an MCP client:

### JavaScript

```
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('mrbridge/latest-news-mcp-server').call();
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("mrbridge/latest-news-mcp-server").call()
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

> **Note:** For real-time AI conversations, use the MCP connection (see Quick Start). The Apify API is best for batch jobs and automation pipelines.

---

## Other MCP servers by mrbridge

| Server | Category | Tools | Best for |
| --- | --- | --- | --- |
| [ESPN MCP Server](https://apify.com/mrbridge/espn-mcp-server?fpr=mrbridge) | Sports | 12 tools | Live scores, standings & stats for 25+ leagues |
| [LoL MCP Server](https://apify.com/mrbridge/lol-mcp-server?fpr=mrbridge) | Gaming | 25 tools | League of Legends AI coaching & live data |
| [TFT MCP Server](https://apify.com/mrbridge/teamfight-tactics-mcp-server---ai-game-analysis?fpr=mrbridge) | Gaming | 10 tools | Teamfight Tactics comp analysis & coaching |
| [Todoist AI Assistant](https://apify.com/mrbridge/todoist-ai-assistant?fpr=mrbridge) | Productivity | 16 actions | Smart task management & AI prioritization |

All servers use pay-per-event pricing. $5 free credits/month included.

## Changelog

- **v0.1** (2026-03-20) — SEO-optimized headings, anti-friction messaging, cross-sell table, input schema sections

## FAQ