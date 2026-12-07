# LIBER TRADES

Browser-first open-data research terminal for market monitoring, adaptive workforce pricing and WallT procurement intelligence.

## Modules

- **Market monitor:** background Web Worker polls public exchange endpoints while the browser tab is open. Binance is primary; Coinbase public ticker/stat endpoints are fallback for supported pairs. Poll interval and symbols are configurable. No order execution.
- **Talent intelligence:** qualification-adjusted compensation model with diminishing experience returns, bounded education/certification/portfolio/scope coefficients and location multipliers. Baseline figures are explicitly illustrative until replaced by a connected wage benchmark.
- **Adaptive job discovery:** builds user-directed search links for LinkedIn, Indeed, Google Jobs and ZipRecruiter. If a permitted job-data adapter is configured, the app can query it for structured postings.
- **WallT project sourcing:** create separate design projects, import multi-PDF drawing/specification sets, extract selectable PDF text in-browser, flag likely specification/material lines, review a project-specific BOM with sheet references, search manufacturer/supplier/technical-data sources, record supplier matches and export project BOM / procurement CSVs. Project data is stored locally in browser storage; the PDF binaries themselves are not uploaded or retained. Scanned sheets need OCR; automatic quantity takeoff and server-side Revex synchronization are not yet implemented.

## Run locally

Requires Python 3 or Node.js; no frontend package install is required.

```bash
git clone https://github.com/nvberegovykh/LIBER-Trades.git
cd LIBER-Trades
python -m http.server 8080
# Open http://localhost:8080
```

Alternatively: `npx serve .`

The browser monitor runs only while the page is open. Browsers can throttle background tabs and stop workers when the tab closes or the device sleeps. For always-on monitoring, run a server-side worker on a machine or cloud instance that remains online.

## WallT PDF sourcing workflow\n\n1. Open **WallT · Project sourcing** and create a project record.\n2. Import its PDF drawing, schedule and specification set. PDF.js extracts selectable text locally; likely specification lines are proposed as BOM rows and tagged with the source filename / sheet page.\n3. Review every candidate, enter quantities and units, and add missing components manually.\n4. Select a BOM item to open manufacturer, technical-data and supplier-pricing searches. Record supplier, price, product URL, review status and compliance notes.\n5. Export the project BOM or consolidated procurement schedule.\n\nThis is not yet a full drawing takeoff engine: image-only/scanned PDFs are flagged for OCR, and detected lines are suggestions rather than verified specifications or quantities. Browser storage is local to that browser/device; use a future secured project API for shared teams and Revex synchronization.\n\n## Optional salary / jobs adapter

In **Data & monitor setup**, configure your own server base URL. The frontend expects these endpoints:

- `GET /health` → JSON health response.
- `POST /salary/benchmark` with `{ "role": "...", "location": "NYC|US|REMOTE", "experience": 4 }` → `{ "median_annual": 95000, "p25_annual": 80000, "p75_annual": 112000, "source": "BLS OEWS / provider", "as_of": "2026-05" }`. `median_annual` is required; range/source/date are recommended.
- `POST /jobs/search` with role, location, seniority, work mode and salary floor → `{ "jobs": [{ "title": "...", "company": "...", "location": "...", "salary": "...", "source": "...", "url": "https://..." }] }`.

The API base is a proxy you operate. Keep provider credentials in server environment variables, not in this public frontend. Add CORS rules for the GitHub Pages origin and local development origin. Validate source timestamps, deduplicate postings, normalize currency/periods, and preserve source URLs.

## Data sources and LinkedIn boundary

- **BLS OEWS:** official occupation and geographic wage estimates; suitable as a statistical benchmark, not an individual offer.
- **O*NET:** occupation, skill, task, education and experience taxonomy for normalizing roles and qualifications.
- **LinkedIn:** the app opens LinkedIn's own job-search interface. LinkedIn's Talent Job Posting API is a restricted partner API for publishing jobs, not a general public read/search API. Do not scrape authenticated pages, bypass controls or put LinkedIn credentials in the browser. Use approved access if your organization has it; otherwise aggregate permitted public job-board APIs and employer career-site feeds.
- **Job-posted salary:** retain the exact posting, location, employment basis, pay period, posted date and salary disclosure. Do not mix hourly and annual figures without normalization.

## Employee pricing model

Current model is transparent and deliberately modest:

`annual estimate = role benchmark × experience × education × credentials × portfolio × scope × location`

Experience factor has diminishing returns across 0–5, 5–10 and 10+ year bands. Education, credentials, portfolio and technical scope are bounded percentage adjustments. Contractor basis applies an explicit uplift for self-funded benefits, non-billable time and business overhead; it is not a tax calculation.

This is a planning model, not a validated wage equation. Calibrate coefficients against observed postings and BLS/O*NET benchmarks by role and geography. Do not infer a person's worth from protected characteristics or use this as an automated hiring decision.

## Deployment

GitHub Actions publishes the repository root to GitHub Pages on pushes to `main`. In repository Settings → Pages, choose **GitHub Actions** as the deployment source.

## Safety and limitations

Research mode only. No trading, betting, job applications or supplier orders are executed. Salary fallback assumptions are not live market medians; net pay is not estimated as a tax determination. Public endpoints can be unavailable, rate-limited or changed. Source availability and observation date should be displayed with any production benchmark.