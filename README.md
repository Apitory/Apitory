# Apitory

**Clean business data, pulled live at run time — data APIs and Apify Actors, pay per use.**

🌐 **Website:** [apitory.com](https://apitory.com) · 🛒 **Apify Store:** [apify.com/apitory](https://apify.com/apitory) · ✉️ **Support:** apitoryhq@gmail.com

---

## What we build

Apitory builds data tools for people who buy data to work: lead generators, recruiters, analysts, and the agencies and job boards they run. Every Actor pulls from the source at run time — the live Google Maps listing, the company's own career board, the official UK register, Telegram's public web preview — instead of serving a pre-built index that went stale last week. You get structured records with the fields the source actually publishes, and you pay only for what lands in your dataset.

## The catalog

### 🗺️ Google Maps leads

**[Google Maps Business Contact Extractor](https://apify.com/apitory/google-maps-contacts)**
Google Maps businesses with the public emails, phones, and social profiles they publish on their own websites — one record per place, deduplicated before charging.
`$0.004 / place · $0.10 / lead with a contact found`

**[Google Maps Home Services Leads](https://apify.com/apitory/google-maps-home-services-leads)**
The same extractor prefilled with a six-trade home-services pack and a 200-place cap — agency-ready lead lists for plumbers, electricians, HVAC firms, and their neighbours.
`$0.004 / place · $0.10 / lead with a contact found`

**[Google Maps Dentist Leads](https://apify.com/apitory/google-maps-dentist-leads)**
The same extractor prefilled with a five-term dental pack and a 200-place cap — complete practice lists for a city or region, contacts included.
`$0.004 / place · $0.10 / lead with a contact found`

### 💼 Jobs data

**[Career Site Jobs — Live ATS API](https://apify.com/apitory/career-site-jobs-live)**
Live job listings pulled directly from company career sites — Greenhouse, Ashby, Lever, SmartRecruiters, and Workable — through their official public board APIs. No index, no lag.
`$0.003 / job`

**[Greenhouse Jobs — Live API](https://apify.com/apitory/greenhouse-jobs-live-api)**
The Greenhouse-only edition, with a starter pack of 150 verified boards (14,001 open jobs at last verification). Run it with no input to pull the whole pack.
`$0.003 / job`

### 🏢 Company data

**[UK Companies House — Full Records](https://apify.com/apitory/uk-companies-house)**
Complete UK register records — company profile plus officers plus persons with significant control — fetched live from the official Companies House API.
`$1.00 / 1,000 full records`

### 💬 Social data

**[Telegram Channel Scraper](https://apify.com/apitory/telegram-channel-scraper)**
Full public channel history through Telegram's no-login web preview — no account, no session strings. Unservable channels come back as explicit status items, never a silent empty dataset.
`$0.0015 / post · status items free`

## How pricing works

Every Actor is **pay per result**: a minimal start fee ($0.00005) plus a per-record or per-event price, charged only for what is actually delivered. No subscription, no monthly minimum. The details differ by Actor and are on each Store listing — the pattern does not:

- **Maps Actors** charge per place, and the premium lead price applies *only* when a business's website yields at least one public email or phone. No contact found → no lead charge.
- **Jobs Actors** charge per job record delivered. Run summaries are free.
- **Companies House** charges per company record; a full record with officers and PSC is $0.001.
- **Telegram** charges per post delivered. Channel status items are always free.

## Support

Questions, requests, or a data shape you need and don't see here: **apitoryhq@gmail.com**.
