# LIBER TRADES

A browser-first normalization workspace for market observations, workforce pricing and project procurement.

## Core data model

LIBER TRADES is designed to turn heterogeneous source records into comparable, traceable records:

- **Markets:** normalize symbol, asset class, last price, quote currency, percentage change, provider and observation time.
- **Talent:** normalize job titles into a broad architecture / engineering / construction / BIM / energy / software role catalogue; compare compensation on an annual, monthly and hourly basis, with geography, experience, credentials and employment basis kept explicit.
- **WallT:** normalize each PDF design project into its own document register, source-sheet references, reviewable BOM and supplier / price / technical-data records.

The application is research and planning software. It does not execute trades, place orders, submit job applications or purchase materials.

## Market monitor and forecasts

The monitor covers crypto, equities and ETFs, indices, commodity futures, rates / bond proxies and FX. It uses public endpoints:
- Binance, with Coinbase public ticker/stat fallback for supported crypto pairs.
- Yahoo Finance chart endpoint for equities, ETFs, indices, commodity futures and bond proxies, with an AllOrigins CORS fallback.
- Frankfurter / ECB reference rates for FX (daily reference rates, not tick-by-tick quotes).

Provider access, rate limits, browser CORS and quote delays can vary. The watchlist remains visible when a provider fails and the status/log report source errors rather than silently presenting empty panels. Only returned provider values are treated as live observations.

The rolling forecast engine uses repeated observations collected locally in the browser. It calculates recent returns, trend, momentum and realized volatility, then estimates the direction and magnitude of the next polling-interval move. After subsequent observations arrive, it scores prior directional forecasts and displays a simple observed hit rate. This is an experimental heuristic, not a calibrated probability model, investment recommendation or out-of-sample validation. The forecast requires at least six observations per instrument; keep the page open and the monitor running. Local series and forecast scores are stored in browser localStorage.

## Talent intelligence

The role catalogue includes BIM / VDC, architecture, interiors, urban and landscape design, structural / civil / MEP engineering, estimating, quantity surveying, project controls, permitting, code, building performance, sustainability, facade, computational design, software, data, GIS and research roles.

The employee pricing model calculates:

`annual estimate = role benchmark × experience × education × credentials × portfolio × scope × location`

Contractor basis applies an explicit planning uplift. The current fallback role benchmarks and multipliers are illustrative assumptions, not verified wage medians. The UI supports a server-side `POST /salary/benchmark` adapter and a `POST /jobs/search` adapter. Job search links are available without an adapter; connected job-feed records must retain source URLs and disclosed pay details. Do not represent illustrative estimates as live compensation evidence.

## WallT project sourcing

1. Create a separate project workspace for each design package.
2. Import multiple PDFs for that project. Selectable PDF text is extracted locally in the browser.
3. Likely specification / material lines are proposed as BOM rows with source filename and sheet-page references.
4. Review candidates, add quantities and units, and enter missing components manually.
5. Search manufacturer, technical-data and supplier-pricing sources; record supplier matches, prices, URLs and review status.
6. Export project BOM and procurement CSVs.

Scanned PDFs require OCR. Extracted lines are suggestions, not verified specifications or quantities; automatic takeoff and Revex synchronization are not implemented. Project data is stored in browser localStorage and is not shared across devices.

## Run locally

Requires Python 3 or Node.js; no frontend package installation is required.

```bash
git clone https://github.com/nvberegovykh/LIBER-Trades.git
cd LIBER-Trades
python -m http.server 8080
# Open http://localhost:8080
```

The browser worker runs only while the page is open. Mobile browsers may throttle background tabs, and closing the tab or sleeping the device stops polling.

## Optional server adapters

Configure your own API base URL in **Data & monitor setup**. Expected endpoints:

- `GET /health` → health response.
- `POST /salary/benchmark` with `{ role, location, experience }` → `{ median_annual, p25_annual, p75_annual, source, as_of }`.
- `POST /jobs/search` with role, location, seniority, work mode and salary floor → `{ jobs: [{ title, company, location, salary, source, url }] }`.

Keep provider credentials on the server, not in this public frontend. Configure CORS for the Pages origin, validate and timestamp source records, deduplicate job listings, normalize currency and pay periods, and preserve source URLs.

## Important limitations

- Market quotes depend on third-party public endpoints; they may be delayed, blocked or rate-limited.
- FX is a daily reference rate. Yahoo market data may be delayed.
- Forecast scores are heuristic and based on locally collected snapshots; they are not calibrated probabilities.
- Salary fallback coefficients are illustrative until replaced with a real wage benchmark.
- Job-search links open provider websites; no unauthorized scraping is performed.
- WallT PDF extraction is not OCR or automatic quantity takeoff.
- Data is browser-local unless a separately operated backend is connected.
- No trading, hiring decisions, job applications, supplier orders or payments are executed.

## Deployment

GitHub Actions publishes the repository root to GitHub Pages on pushes to `main`. In repository Settings → Pages, choose **GitHub Actions** as the deployment source.
