# Apify + n8n B2B Lead Generation & Intelligence Workflows

Ready-to-import **n8n V2 workflow templates** powered by high-signal public B2B data Actors on [Apify Store](https://apify.com/johnmontilla). Each workflow pulls live structured records via Apify's synchronous API, filters high-intent leads, drafts personalized B2B outreach with a model-agnostic LLM chain, and outputs CRM-ready fields for Google Sheets, HubSpot, Clay, or Slack.

## Included Workflows

| Workflow | Data Source | Best For | Apify Actor | Template |
| --- | --- | --- | --- | --- |
| **SEC Form D Startup Funding Alerts** | SEC EDGAR XML filings | B2B SaaS sales, VCs, recruiting agencies targeting freshly funded startups | [SEC Startup Funding, Form D, Form 4 & 8-K Scraper](https://apify.com/johnmontilla/sec-startup-funding-insider-scraper) | [`sec-form-d-startup-funding-v2.json`](./workflows/sec-form-d-startup-funding-v2.json) |
| **FMCSA Trucking Carrier Intelligence** | 4 US DOT / FMCSA datasets (Census, L&I, Authority, Inspections) | Commercial trucking insurance brokers, freight factoring, compliance teams | [FMCSA Trucking Carrier, Safety & Insurance Intelligence](https://apify.com/johnmontilla/fmcsa-trucking-carrier-intelligence) | [`fmcsa-trucking-carrier-leads-v2.json`](./workflows/fmcsa-trucking-carrier-leads-v2.json) |
| **DOL Form 5500 ERISA 401(k) & Benefits** | US Dept. of Labor Form 5500 + Schedules H & A | Benefits brokers, 401(k) advisors, HRTech & PEO sales teams | [DOL Form 5500 ERISA 401(k), Benefits & Broker Intelligence](https://apify.com/johnmontilla/dol-form-5500-erisa-intelligence) | [`dol-form-5500-erisa-leads-v2.json`](./workflows/dol-form-5500-erisa-leads-v2.json) |
| **US Healthcare NPI & CMS Provider Leads** | 5-in-1 NPPES NPI + CMS Doctors + Medicare PECOS + Order & Referring + Opt-Out | Healthcare SaaS, medical device sales, pharma, telehealth & credentialing | [US Healthcare NPI, Clinics & CMS Medicare Intelligence](https://apify.com/johnmontilla/us-healthcare-npi-cms-intelligence) | [`healthcare-npi-cms-leads-v2.json`](./workflows/healthcare-npi-cms-leads-v2.json) |

## Quick Setup (3 Steps)

1. **Import the JSON into n8n:** Download any `.json` file from `./workflows/` and import it in n8n via **Workflow Menu → Import from File**.
2. **Add your Apify Bearer Token:** Open the **Fetch Apify Dataset** HTTP Request node, create a **Bearer Auth** credential, and paste your Apify API token (from *Apify Console → Settings → API & Integrations*).
3. **Attach your preferred LLM & destination:** Connect any chat model (OpenAI, Google Gemini, Anthropic Claude, or Ollama) to the **Basic LLM Chain** node, then connect the final **Format CRM Lead** node to Google Sheets, HubSpot, Airtable, Slack, or Gmail.

## Design Standards

- **Zero hardcoded secrets:** All templates use standard n8n `Bearer Auth` credentials.
- **Model-agnostic AI:** Built with n8n's `Basic LLM Chain` so you can swap LLM providers without rewriting prompts.
- **Loose type validation:** Filter nodes use `typeValidation: "loose"` and bracket notation (`$json["field"]`) for resilient execution across nullable public-registry fields.
- **Pay-per-event friendly:** Default inputs are pre-tuned to `maxItems: 25` for fast, low-cost test runs before scaling schedules.

## More B2B Data Actors

Explore the full suite of 11+ public B2B & regulatory intelligence Actors at [apify.com/johnmontilla](https://apify.com/johnmontilla), including:
- [SAM.gov Federal Contracts, RFPs, Grants & Exclusions Scraper](https://apify.com/johnmontilla/sam-gov-contracts-scraper)
- [US New Business Registry & KYB Scraper (6 States)](https://apify.com/johnmontilla/us-new-business-registry-scraper)
- [Clutch.co B2B Agency Leads & Email Enricher](https://apify.com/johnmontilla/clutch-b2b-leads-enricher)
- [Workable Jobs, Remote Roles & Company Hiring Signals Scraper](https://apify.com/johnmontilla/workable-jobs-scraper)

## License

MIT License — see [LICENSE](./LICENSE).
