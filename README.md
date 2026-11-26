# EuroScrape Skills for AI Agents

Four agent skills that turn a plain request into a finished file, using [EuroScrape Actors](https://apify.com/euroscrape?fpr=53ztcw) on Apify as the data layer.

| Skill | Ask your agent… | You get |
|---|---|---|
| [`secondhand-price-check`](skills/secondhand-price-check/SKILL.md) | "What is a used Nintendo Switch OLED worth in Germany, France and Italy?" | Median price per country, cheapest country, best current deals |
| [`no-website-leads`](skills/no-website-leads/SKILL.md) | "Find hair salons in Leeds with no website, for my web agency." | Call list CSV with phone, rating, lead score and an opening line |
| [`french-company-list`](skills/french-company-list/SKILL.md) | "List the plumbing companies created this year in Isère." | Company list CSV from the official French register (SIREN, NAF code, directors) |
| [`french-supplier-insolvency-check`](skills/french-supplier-insolvency-check/SKILL.md) | "Is any of these French suppliers in liquidation?" | Insolvency notices per company from the official BODACC journal, with court, date and source link |

## Install

```bash
npx skills add EuroScrape-eu/euroscrape-skills
```

Works with Claude Code, Cursor, Codex, Gemini CLI and other agents that read the [Agent Skills](https://agentskills.io) format.

## Setup

```bash
export APIFY_TOKEN=your_token   # https://console.apify.com/settings/integrations
```

Runs are billed to your own Apify account, per result (the free Apify plan includes monthly credit). Each skill tells the agent to keep the first run small.

More: [euroscrape.com](https://euroscrape.com/) · [MCP server](https://github.com/EuroScrape-eu/euroscrape-mcp) · [Python examples](https://github.com/EuroScrape-eu/apify-examples)

## License

MIT

<sub>Links to apify.com carry EuroScrape's Apify affiliate code: if you take a paid Apify plan, Apify may pay EuroScrape a commission, at no cost to you.</sub>
