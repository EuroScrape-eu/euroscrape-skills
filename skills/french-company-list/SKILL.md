---
name: french-company-list
description: Build a list of French companies from the official SIRENE register and annuaire-entreprises data, filtered by activity (NAF code or keywords), department, postcode, size, creation date, revenue or legal form, with directors and optional verified website and email. Use when the user wants French B2B prospects, companies by NAF code, newly created companies in France, or to enrich a list of SIREN numbers.
---

# French company list

Data comes from the EuroScrape Actor [French Companies](https://apify.com/euroscrape/france-companies?fpr=53ztcw) on Apify (official open data). Needs `APIFY_TOKEN`. Cost: $4 per 1,000 companies, $25 per 1,000 with verified contacts.

## 1. Pin down the request
- Activity: `nafCodes` (e.g. `["43.22A"]` plumbing, `["56.10A"]` restaurants) or `query` words ("boulangerie").
- Area: `departments` (`["38"]`), `postalCodes` or `regions`.
- Optional: `createdAfter` ("2026-01-01"), `employeeRanges`, `revenueMin`, `legalForms`, `onlyWithDirectors` true.
- To enrich a user's list instead: `sirens` (SIREN, SIRET or company page URLs).
- First run small: `maxItems` 50.

## 2. Run it

```bash
curl -s -X POST "https://api.apify.com/v2/acts/euroscrape~france-companies/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nafCodes":["43.22A"],"departments":["38"],"createdAfter":"2026-01-01","maxItems":50}' > companies.json
```

`findContacts` true adds a website only when the SIREN appears on its legal notice, plus emails and phones from that site (higher price, ask first).
If the call times out (more than 5 minutes), start it with `/runs` instead and read the dataset when the run has finished.

## 3. Read the result
`siren`, `name`, `nafCode`, `nafLabel`, `createdAt`, `employees`, `headquarters`, `directors`, `latestFinances`, and with contacts `website`, `primaryEmail`, `phones`.

## 4. Answer
1. Write `companies.csv` (one row per company, main fields flattened).
2. Summarize: how many, split by city or size, the newest ones first when the user asked for new companies.
3. Personal data rules apply (GDPR): directors' names come from public registers; tell the user to respect opt-outs before any outreach.
