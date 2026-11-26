---
name: secondhand-price-check
description: Check what a used product is worth across European second-hand marketplaces (Kleinanzeigen, Vinted, Subito, Marktplaats, Wallapop, OLX, Willhaben, Blocket… 18 countries) and find listings priced below market. Use when the user asks what something sells for used, where it is cheapest in Europe, whether a listing is a good deal, or wants deals for reselling or flipping.
---

# Second-hand price check (Europe)

Data comes from the EuroScrape Actor [Second-Hand Marketplace Europe](https://apify.com/euroscrape/eu-marketplace-deals?fpr=53ztcw) on Apify. Needs `APIFY_TOKEN`. Cost: about $1 per 1,000 listings.

## 1. Pin down the request
- One precise product per search, with the model and storage when relevant ("iphone 13 128gb", not "iphone").
- Countries as two-letter codes. Default: `["DE","FR","IT"]`. Empty list = all 18.
- First run small: `maxItemsPerMarketplace` 30.

## 2. Run it

```bash
curl -s -X POST "https://api.apify.com/v2/acts/euroscrape~eu-marketplace-deals/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searchQueries":["nintendo switch oled"],"countries":["DE","FR","IT"],"maxItemsPerMarketplace":30,"includeMarketSummary":true}' > listings.json
```

Optional: `minPrice` / `maxPrice` (euros), `excludeKeywords` (e.g. `["lite"]`), `minDealScore` (70 ≈ 20 % below market), `includeVinted` true.
If the call times out (more than 5 minutes), start it with `/runs` instead and read the dataset when the run has finished.

## 3. Read the result
- Items with `type` = `summary`: median price per country in euros, cheapest and most expensive country. Lead with this.
- Listings: `title`, `priceEur`, `country`, `condition`, `dealScore` (50 = market price, higher = cheaper), `priceVsMarketPct`, `url`.

## 4. Answer
1. One line: the European median and the cheapest country.
2. A small table: country, median €, number of listings.
3. The 5 best deals (highest `dealScore`), each with its link.
4. Say when a country has fewer than 5 comparable listings: its median is weak.

To be told about new deals later, the Actor accepts `monitorName` plus a Telegram, Discord, Slack or webhook target; the user schedules it in the Apify Console.
