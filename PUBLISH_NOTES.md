StockPulse v6.5.1 — Use the real Edge Function slug

- The Run Full Refresh button now calls /functions/v1/bright-endpoint, the slug Supabase gave the deployed trigger-scraper function (slugs cannot be renamed). Change SCRAPER_FUNCTION_SLUG in notification.js if the function is redeployed under another slug.
- Service-worker cache v6.5.1.

StockPulse v6.5.0 — Run Full Refresh via Supabase Edge Function (no more Pipedream)

- The dashboard "Run Full Refresh" button now calls the new Supabase Edge Function supabase/functions/trigger-scraper, which verifies the Firebase login token and the admin email on the server and then starts the GitHub full-refresh workflow. The real result (started / already running / error) is shown in the app.
- Pipedream is no longer used (Pipedream Workflows shuts down on March 31, 2027). The old public webhook URL is removed from the code.
- A second run cannot be started while one is queued or running.
- Setup steps: supabase/functions/trigger-scraper/README.md. The button will report an error until the function is deployed and its secrets are set.
- Service-worker cache v6.5.0.

StockPulse v6.4.10 — Honest scraper-trigger message

- Run Full Refresh no longer claims success: because the request is sent in no-cors mode the HTTP status cannot be read, so the message now says the request was sent and to confirm in GitHub Actions.
- Note: Pipedream Workflows shuts down on March 31, 2027; replace this trigger before then.
- Service-worker cache v6.4.10.

StockPulse v6.4.9 — Scraper trigger diagnostics

- When Run Full Refresh fails, the message now includes the code version, the phone's online state and the Pipedream host, so a screenshot shows whether the new build is running and what failed.
- Service-worker cache v6.4.9.

StockPulse v6.4.8 — Fix "Trigger failed: Failed to fetch" on Run Full Refresh

- The Run Full Refresh button now sends a simple no-cors POST to the Pipedream webhook. The old request used a JSON Content-Type, which forces a CORS preflight that Pipedream answers without CORS headers, so the browser blocked it before it was sent.
- The response is opaque, so the app can confirm the request was sent but not the workflow result; check GitHub Actions for the run.
- Service-worker cache v6.4.8.

StockPulse v6.4.4 — Dynamic tickers, Trade History search fix, Transfer commission fix

- New DSE/CSE codes saved by the scrapers now reach search, Market Watch, Scanner, Smart Signals, Advanced Charts and trade validation automatically (list refreshed from Supabase after login, cached up to 6 hours; built-in list stays as fallback).
- Trade History (Buy and Sell) search: suggestions now come from the user's own shares first, then the market list; any typed code can be searched with Enter; matching is case-insensitive; "Main Portfolio" now includes older rows with an empty portfolio_id and "Grand Portfolio" shows all; Sell History now reads its own portfolio selector and reacts to changing it.
- Share Transfer (Sidebar > Manage Portfolios > Transfer Shares): commission now moves with the transferred shares, so the source lot no longer keeps the full commission.
- Empty Trade History results now explain why: the same code exists in another portfolio, or similar codes you own (e.g. BDTHAI vs BDTHAIFOOD).
- New file history-search-helpers.js; service-worker cache v6.4.4.
- Menu > Trade History (date-range page) now reads from Supabase (Firebase is backup-only and does not receive new buys, which is why it showed "No transactions in this period"). Each row shows its portfolio; Edit/Delete work on Supabase records; default range is the last 30 days and is no longer reset after an edit.
- Trade History (Buy and Sell) now opens on Grand Portfolio by default, so a share bought in any portfolio shows up; in that view each record is labelled with its portfolio name.

StockPulse v6.1.7 — Advanced Charts Touch/Cache Fix

- Bumped the service-worker cache namespace so mobile browsers receive the current chart scripts instead of stale cached code.
- Added Advanced Charts and chart-extra scripts to the service-worker static cache.
- Added mobile tap handling hints to chart controls to avoid gesture delay on touch devices.

StockPulse v6.1.6 — Publishable QA Fixes

- Fixed Advanced Charts startup error caused by core code referencing controls before the extras script loaded.
- Restored working PNG chart export on Advanced Charts.
- Wrapped authentication and password-change inputs in accessible forms with autocomplete metadata.
- Added screen-reader-only labels for password and email fields.

StockPulse v6.1.5 — Smart Suggestion + Theme Polish

- Smart Suggestion no longer fails on short 1-month trading windows; it works with 14+ valid price points and falls back safely when longer indicators are unavailable.
- Smart Suggestion and Deep Analysis colors now follow light/dark theme variables instead of hard-coded white text.
- Suggestion cards use accessible theme-aware backgrounds, borders, and muted text.

# StockPulse Release Notes — UX Polish Build

This build includes a production-oriented UX polish pass:

- Simplified sidebar labels and navigation grouping.
- Clearer stored-data vs live-data controls.
- Market-data freshness / delay notice.
- Financial-information disclaimer around technical signals.
- Custom accessible Buy/Sell confirmation modal with trade totals.
- Removed silent hardcoded demo-price fallback in production; demo prices are now opt-in only.
- Removed the duplicate hardcoded Supabase fallback configuration.
- Bumped the service-worker cache version to force updated frontend assets.
- Updated PWA title/description for StockPulse.

## Before public launch

1. Verify Supabase Row Level Security (RLS) for every user-owned table.
2. Verify Firebase/Firestore security rules for user-owned documents.
3. Confirm market-data source timestamps and delayed-data behavior.
4. Test Buy/Sell, logout/login, refresh, mobile layout, offline mode and service-worker updates.
5. Keep production demo-price fallback disabled (`ALLOW_DEMO_PRICE_FALLBACK: false`).

The frontend ZIP cannot verify or change your Supabase/Firebase backend rules; those must be checked in their respective consoles/migrations before launch.


## v6.1.2 security update
- Metadata sync no longer writes to Firebase or Supabase directly from the browser.
- Deploy `supabase/functions/sync-metadata` with the service-role secret stored only in Edge Function secrets.
- Keep `stock_metadata` RLS read-only for authenticated clients.
- `config.js` now loads before `supabase-config.js` on Advanced Charts.
- Supabase uses one client per page with dynamic Firebase JWT injection.
