# Businesses Without Websites MCP: US leads for web designers

An MCP (Model Context Protocol) tool your AI assistant can call to find US businesses that have no website, by industry and city: "hair salons in Austin, TX without a website", "contractors in Ohio", "restaurants in ZIP 78701". Each lead has:

- **name, category and full address** (street, city, state, ZIP, latitude and longitude);
- **phone**, in international and US display format;
- **social pages** (Facebook, Instagram, LinkedIn, X, YouTube, TikTok), often the business's main online home;
- **business emails** when the data has one: shared inboxes and the business's own inbox, never employees' personal addresses;
- **web presence**: `none`, or the weak page it has instead of a website.

It can also return businesses with only a **weak web presence**: their only page is on someone else's platform (Facebook, Yelp, a booking or ordering app), a free-builder subdomain (Wix, Square, GoDaddy), or a dead Google business.site page.

Results come back in seconds from open map data (Overture Maps), not from Google Maps: no Google scraping and no waiting for a crawl. It runs on Apify, so there is nothing to install or host: connect once, sign in to Apify, and pay per lead.

## Price

| What | Price |
|---|---|
| Lead without a business email | $3.00 per 1,000 ($0.003 each) |
| Lead with at least one business email | $5.00 per 1,000 ($0.005 each) |

No start fee. Apify's free plan includes monthly credit to try it (up to 25 leads per run); paid plans return up to 50,000 per run.

## Connect

```
https://mcp.apify.com/?tools=waypost-data/businesses-without-websites
```

On first connection your client opens a browser to sign in to Apify (OAuth). Clients without OAuth can send your Apify API token instead: `Authorization: Bearer <APIFY_TOKEN>`.

### Claude (claude.ai and Claude Desktop)
Settings → Connectors → **Add custom connector** → paste the URL above.

### Claude Code
```bash
claude mcp add --transport http no-website-leads "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites"
```

### Cursor (`~/.cursor/mcp.json`)
```json
{ "mcpServers": { "no-website-leads": { "url": "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites" } } }
```

### VS Code (`.vscode/mcp.json`)
```json
{ "servers": { "no-website-leads": { "type": "http", "url": "https://mcp.apify.com/?tools=waypost-data/businesses-without-websites" } } }
```

More client examples are in [`examples/`](examples/).

## Example prompts

- "Find 100 hair salons and barbers in Austin, TX that have no website."
- "Which restaurants in ZIP 78701 have only a Facebook page or a free Wix site?"
- "List contractors in Ohio without a website that have a business email."
- "Find nail salons in Miami, FL whose only web page is on a booking app."

## Tool and inputs

`waypost-data--businesses-without-websites`:
- `industries`: plain words, one per entry (hair salon, barber, auto repair, contractor, restaurant, nail salon...); over 100 common industries are recognized, plus any of the 2,000 business categories in the data
- `locations`: a state (`TX`), a city with its state (`Austin, TX`) or a ZIP code
- `webPresence`: `no-website` (default), `no-website-or-weak`, `weak-presence-only`, `platform-page-only` (social, directory or booking page only), `free-builder-only` (free-builder or dead Google page only)
- `maxResults`, `onlyWithEmail`, `independentOnly` (skip chains; on by default), `matchBusinessNames`, `minConfidencePercent`

One row per business. Full documentation and sample output: https://apify.com/waypost-data/businesses-without-websites

## How many, and how accurate

- **2.6 million** independent US businesses in the data list no website. All have a phone; about 7 in 10 have a social page.
- **About 350,000 more** have only a weak web presence.
- **In our check of 200 random "no website" listings, 79% had no working website of their own**; 20% had a site the map data doesn't list; 1% couldn't be told. In a second check of 100 weak-presence businesses, 80% of the kind the tool returns had no real website of their own. So about 4 in 5 leads are what they say: glance at a lead before you pitch it.

## Data policy

Data from the Overture Maps Foundation (overturemaps.org); source licenses are in the tool's documentation. Business emails only: shared inboxes and the business's own inbox; addresses that look like an employee's name and other companies' addresses are removed. Businesses can ask to be left out: support@waypostdata.com. You are responsible for using the results lawfully, including anti-spam and telemarketing laws such as CAN-SPAM and the TCPA.

## More from Waypost Data

B2B data tools over MCP: business emails and phones from websites, US leads by industry and city, website tech stacks, company data and brand visibility in AI. See https://github.com/waypost-data/business-leads-mcp

Website: https://waypostdata.com · Apify: https://apify.com/waypost-data · Support: support@waypostdata.com

This repository holds documentation and connection examples only. The tool is hosted on Apify.
