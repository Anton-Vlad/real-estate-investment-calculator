# Real Estate Investment ROI Calculator 🏠

A single-file web app to project the ROI of a **Romanian** real-estate investment,
year by year, comparing **long-term tenancy vs. Airbnb** under both a **realistic**
and an **optimistic** scenario.

No build step, no backend, no database. Open `index.html` in any browser.

## Features

- **Mortgage + leverage model** — down payment, annuity amortization, equity build,
  cash-on-cash, appreciation.
- **Tenancy vs Airbnb** side by side, each under **realistic & optimistic** scenarios.
- **Romanian tax defaults** (editable): 10% rental income tax, optional CASS,
  Airbnb effective tax (stand-in for *normă de venit*), notary/intabulare costs,
  *impozit pe clădiri*.
- **Sale at horizon** — resale value minus selling costs and remaining loan, folded
  into the headline ROI.
- **RON / EUR** toggle with a single editable exchange rate.
- **Charts** — cumulative ROI over time (4 series) + annual net cash-flow bars.
- **Year-by-year table** with the underlying numbers, including the exit row.
- **Save / Load** the entire scenario as a `.json` file — share it, the recipient
  opens the same `index.html` and loads it. Fully offline.

## Usage

Open `index.html` directly, or serve the folder:

```bash
python -m http.server 8123
# then visit http://localhost:8123
```

Edit the inputs on the left; results update live. Use **Save** to download your
scenario and **Load** to re-open a shared one.

## Notes

- All figures are estimates with editable assumptions. **Verify tax rules with an
  accountant** — Romanian rules change yearly. Defaults are reasonable placeholders,
  not advice.
- See [`PLAN.md`](PLAN.md) for the full model, assumptions, and the roadmap
  (single-property pro-forma with IRR, multi-property comparison).

## Tech

Vanilla HTML/CSS/JS + [Chart.js](https://www.chartjs.org/) via CDN. One file: `index.html`.
