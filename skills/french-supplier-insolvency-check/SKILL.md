---
name: french-supplier-insolvency-check
description: Check whether French companies (suppliers, customers, partners) have insolvency notices in the BODACC, the official French journal of commercial announcements. Takes SIREN or SIRET numbers, or a department and a period, and returns one row per notice (safeguard, receivership, liquidation, closed for insufficient assets) with the court, the judgment date and a link to the official notice. Use when the user wants to know if a French supplier is in liquidation, to run a KYB or credit check on French companies, to monitor insolvencies in a département, or to clean a French lead list.
---

# French supplier insolvency check

Data comes from the EuroScrape Actor [BODACC Scraper](https://apify.com/euroscrape/bodacc-scraper?fpr=53ztcw) on Apify (official open data from the BODACC, DILA). Needs `APIFY_TOKEN`. Cost: $0.003 per notice plus $0.003 per run, the first 10 notices of every run are free.

## 1. Pin down the request
- A list of companies: `sirens` (SIREN 9 digits or SIRET 14 digits, spaces removed).
- Or an area: `departments` (`["75"]`, `["2A"]`), optionally `keywords` (words in company name, activity or notice text).
- Always `noticeTypes: ["insolvency"]` for this check (other types: `creation`, `sale`, `modification`, `deregistration`, `accounts`).
- `daysBack`: 1 to 365. For a supplier check use 365.
- First run small: `maxItems` 100.

## 2. Run it

```bash
curl -s -X POST "https://api.apify.com/v2/acts/euroscrape~bodacc-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"noticeTypes":["insolvency"],"daysBack":365,"sirens":["552032534","383657741"],"maxItems":100}' > notices.json
```

If the call times out (more than 5 minutes), start it with `/runs` instead and read the dataset when the run has finished.

## 3. Read the result
One row per notice: `siren`, `companyName`, `publicationDate`, `insolvencyEvent`, `judgmentNature`, `judgmentSummary`, `judgmentDate`, `cessationOfPayments` when published, `court`, `city`, `department`, `sourceUrl` (the official notice on bodacc.fr).

A company with no row has no insolvency notice in the period. That is not a guarantee: a notice can be published days after the judgment.

## 4. Answer
1. Write `insolvency_notices.csv` (one row per notice).
2. Say how many companies were checked, which have a notice (name, event, judgment date, court) and which are clear.
3. Give the `sourceUrl` of each notice. A notice is a public record, not a verdict: tell the user to read it before acting.
4. Companies only: sole traders (individuals) are never returned, and no manager or liquidator names. To watch a list every day, schedule the Actor with a `monitorName`: each run then returns only new notices.
