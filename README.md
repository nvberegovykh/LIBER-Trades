# LIBER TRADES

Browser-first workspace for market research, compensation planning and WallT sourcing.

## Modules
- **Market desk:** public Binance ticker snapshots and manual probability comparison. Research only; no trading or betting execution.
- **Salary intelligence:** editable compensation calculator, monthly/hourly conversions, role assumptions and saved scenarios. Presets are illustrative, not live salary quotes.
- **WallT sourcing:** local procurement register with supplier references and CSV export. Secure Revex/WallT API integration requires a server-side adapter; never expose API tokens in browser code.

## Run locally
Open `index.html` in a modern browser or serve this directory with a static web server.

## Deploy
GitHub Actions deploys the repository root to GitHub Pages on pushes to `main`. Enable Pages with **GitHub Actions** as the build and deployment source in repository Settings → Pages.

## Data limitations
Binance public API availability depends on network/CORS. Salary estimates are user-editable planning assumptions; no live job-posting provider is connected. Take-home calculations are simplified estimates, not payroll or tax advice. WallT supplier-catalog endpoints have not yet been verified.