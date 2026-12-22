# Competitor Price Tracker (Shopify Price Tracker)

## Goal

Competitor Price Tracker is a low-cost price monitoring service for small and medium Shopify store owners.
Users add competitor product URLs and follow price changes without paying for large market-intelligence suites.
The project matters because it turns daily manual price checks into automated tracking and history.

## Existing Features

- Marketing site with landing, features, how-it-works, pricing, terms, and privacy pages; plans are Free (1 URL), Pro at $19/month (25 URLs), and Premium at $50/month (100 URLs).

- Email and password signup and login with JWT auth, plus protected dashboard, profile, and subscription routes.

- Tracker dashboard where users add a URL with a product nickname, see current and previous price, percent change, last-checked time, and delete entries; the URL limit follows the user's plan (1, 25, or 100).

- Per-URL price history modal and a "Sync Now" button that starts a scrape on demand.

- Go + Gin REST API on PostgreSQL with auth, URL CRUD, history, sync, and health endpoints.

- Background scraper worker that runs every 30 minutes and selects due URLs in small batches; a Node Playwright stealth scraper converts product pages to Markdown and can route requests through FlareSolverr for CAPTCHA handling.

- Price extraction with an OpenAI-compatible LLM (OpenRouter or NVIDIA settings) and a regex fallback for `itemprop="price"` and currency patterns; results are saved in `price_logs` and `tracked_urls`.

- Stripe billing integration: Checkout session creation, customer portal, subscription status, plan switching, webhook handling, two-way plan sync using `saas_id` and `plan_type` metadata, subscription reconciliation, and a price migration worker.

- Deployment setup: Vite + React frontend on Cloudflare Workers through Wrangler, Go backend binary with systemd on `web1`, Jenkins pipeline, and Docker Compose for local services.

## Next Steps

1. **Working price-change alerts**
   Send instant email alerts when a scrape detects a price change, and add an optional daily digest. The pricing pages promise email alerts, but the backend only records history today.

2. **Plan-based check frequency**
   Schedule checks to match plan promises (daily, four times daily, hourly) with priority for paid users. The current worker runs on one fixed interval for all URLs.

3. **Price charts and exports**
   Show price history as a chart with date filters and percentage change, and allow CSV export. Visual trends help users act faster and share data with their team.

4. **Shopify App Store integration**
   Offer an embedded Shopify app that imports products and suggests competitor URLs automatically. The App Store is a direct adoption channel for Shopify sellers.

5. **Reliable scraper status and retries**
   Show per-URL status, last error, retry count, and CAPTCHA/proxy health, and add automatic retries. Clear failure states reduce support requests and protect scrape success rates.

6. **Onboarding and account recovery**
   Add a guided first URL flow, sample competitors, email verification, and password reset. These basics reduce signup drop-off and account lockouts.

7. **Stock and shipping signals**
   Track availability, shipping cost, and currency alongside price, and detect when a product page structure changes. Extra signals make the tool more useful for pricing decisions.

8. **Shared workspaces and webhooks**
   Support multiple stores or team members per account, plus outgoing webhooks/API access. This fits agencies and larger sellers who monitor many products.
