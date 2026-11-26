---
name: no-website-leads
description: Build a call list of local businesses that have no website, from Google Maps, for web design agencies, SEO freelancers and marketers. Use when the user wants web design leads, businesses without a website, local prospects in a city, or a cold call list for a trade (plumbers, hair salons, restaurants…).
---

# Local businesses with no website

Data comes from the EuroScrape Actor [Google Maps No Website Leads](https://apify.com/euroscrape/google-maps-no-website-leads?fpr=53ztcw) on Apify. Needs `APIFY_TOKEN`. Cost: $3 per 1,000 leads; places that have a website are read for free.

## 1. Pin down the request
- `searches`: what you would type in Google Maps ("hair salon", "plumber").
- `locations`: cities, districts or postcodes ("Leeds, UK"). Add `countryCode` when a city name exists in several countries.
- First run small: `maxLeads` 20.

## 2. Run it

```bash
curl -s -X POST "https://api.apify.com/v2/acts/euroscrape~google-maps-no-website-leads/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"searches":["hair salon"],"locations":["Leeds, UK"],"maxLeads":20,"minReviews":5}' > leads.json
```

Useful filters: `minRating` ("4"), `onlyWithPhone` true, `maxReviews` (skip well-known places), `pitchLanguage` ("en", "fr", "de"…).
If the call times out (more than 5 minutes), start it with `/runs` instead and read the dataset when the run has finished.

## 3. Read the result
`name`, `category`, `phoneInternational`, `address`, `rating`, `reviewsCount`, `websiteStatus`, `leadScore`, `leadReasons`, `openingLine`, `googleMapsUrl`.

## 4. Answer
1. Write `leads.csv` sorted by `leadScore`, best first.
2. Show the top 10: name, phone, rating, reviews, why it scores (`leadReasons`).
3. Offer the `openingLine` of each lead as a starting point for the call or email; never invent facts about a business.

For a weekly feed of new businesses only, the Actor accepts `monitorName` plus a Telegram, Discord, Slack or webhook target; the user schedules it in the Apify Console.
