# Real Estate Investment ROI Calculator — Plan

> A single-file web app to project the ROI of a Romanian real-estate investment,
> year by year, comparing **long-term tenancy vs. Airbnb**, under both a
> **realistic** and an **optimistic** scenario.

---

## 1. Goal & Scope

**MVP (build now):**
- Input property + financing + rental parameters.
- Compute year-by-year cash flow, equity, and cumulative ROI.
- Compare **Tenancy vs Airbnb** side by side.
- Show each strategy under **two scenarios: Realistic & Optimistic**.
- Visual output: charts + summary KPIs + per-year table.
- **Save / Load** the entire app state as a `.json` file (shareable, no database).

**Deferred (architecture should not block these):**
- Single-property deep pro-forma (IRR/NPV/refinance/exit).
- Multi-property comparison (evaluate several deals at once).

**Out of scope:** databases, backends, user accounts, login.

---

## 2. Tech Architecture

- **One file:** `index.html` — HTML + CSS + vanilla JS, no build step.
- **Charts:** Chart.js via CDN (single `<script>` tag).
- **State:** one plain JS object `state` holding all inputs. All calculations are
  pure functions of `state` → results. No globals mutated mid-calc.
- **Persistence:**
  - **Export** → serialize `state` to JSON, trigger download `roi-<name>-<date>.json`.
  - **Import** → `<input type="file">`, parse JSON, replace `state`, re-render.
  - Include a `schemaVersion` field so future versions can migrate old files.
- **Layout:** left = inputs panel, right = results (KPIs + charts + table).
- **Currency:** toggle RON / EUR. Single exchange-rate input (default editable).
  All money stored internally in one base currency; display converts.

```
index.html
 ├─ <style>            theming, layout (CSS grid: inputs | results)
 ├─ markup             input panel + results panel + toolbar (save/load/currency)
 └─ <script>
     ├─ state {}                  // all inputs
     ├─ DEFAULTS_RO {}            // Romanian default rates/rules (editable in UI)
     ├─ calcStrategy(state, strategy, scenario) -> yearly[]   // pure
     ├─ buildResults(state) -> { tenancy:{realistic,optimistic}, airbnb:{...} }
     ├─ render()                  // KPIs, charts, table from results
     ├─ exportJson() / importJson(file)
     └─ event wiring
```

---

## 3. Input Parameters

### A. Property & Purchase
| Param | Default (editable) | Notes |
|---|---|---|
| Purchase price | — | RON or EUR |
| Currency | EUR | RON / EUR toggle |
| RON↔EUR rate | 5.0 | for display conversion |
| Renovation / furnishing budget | 0 | Airbnb usually needs more |
| Acquisition costs % | ~1.5% | notary + land registry (intabulare) |
| Agency commission % | ~2% (+VAT) | if buying via agent |

### B. Financing (mortgage + leverage)
| Param | Default | Notes |
|---|---|---|
| Down payment % | 25% | RO banks typically 15–25% |
| Interest rate (annual) | 6.5% | editable; RON loans differ from EUR |
| Loan term (years) | 25 | |
| Amortization | standard annuity | equal monthly payment |

### C. Rental — Tenancy (long-term, *chirie*)
| Param | Default | Notes |
|---|---|---|
| Monthly rent | — | |
| Vacancy rate | 5% | months empty per year |
| Annual mgmt / maintenance % | ~8% of rent | |
| Rent growth = inflation | linked | see scenarios |

### D. Rental — Airbnb (short-term, *regim hotelier*)
| Param | Default | Notes |
|---|---|---|
| Avg nightly rate | — | |
| Occupancy rate | 55% | realistic; higher in optimistic |
| Platform fee % | 15% | Airbnb/Booking |
| Cleaning + linen / month | — | |
| Utilities + internet / month | — | landlord pays in Airbnb |
| Furnishing depreciation | — | from renovation budget |
| Management % | 15–20% | if co-hosted |

### E. Operating (both)
| Param | Default | Notes |
|---|---|---|
| Property tax (impozit pe clădiri) | ~0.1%/yr of value | local, editable |
| Insurance / year | — | |
| HOA / building fees / month | — | *întreținere* |
| Inflation (general) | 5% realistic | drives cost & rent growth |

### F. Horizon & Exit
- Projection length: **N years** (default 10).
- **Sale at year N (included in MVP):** resale value = property_value(N) − selling
  costs (agency %, notary). Net sale proceeds = resale value − remaining loan balance.
  Added into total return so ROI reflects the realized gain, not just paper equity.
  | Param | Default | Notes |
  |---|---|---|
  | Selling costs % | ~3% | agency + notary at sale |
  | Seller transfer tax | per RO rule, editable | income tax on property sale |

---

## 4. Romanian Tax & Financial Rules (encoded as editable defaults)

> ⚠️ These are baked in as **defaults you can override in the UI**, and the README
> will state "verify with an accountant — rules change yearly." Encoding them as
> editable fields keeps the app correct even when the law changes.

- **Tenancy income tax:** 10% flat on rental income (impozit pe venit din chirii).
- **CASS (health contribution):** 10%, owed on a capped base only if annual rental
  income exceeds the thresholds tied to the minimum wage (6 / 12 / 24 × min wage).
  Modeled as an editable on/off + threshold.
- **Airbnb income:** modeled as a **single editable "effective tax %"** field with a
  tooltip explaining it stands in for *normă de venit* (per-room fixed norm) or the
  real-income system + VAT. Keeps the MVP simple and transparent; full per-room
  modeling is deferred.
- **Acquisition:** notary + intabulare (~1–1.5%); Romania has **no buyer stamp duty
  / IMT**. Seller pays the transfer income tax, so it's excluded from buyer ROI.
- **Property tax:** annual *impozit pe clădiri*, ~0.08–0.2% of taxable value (local).

---

## 5. Calculation Model

For each **strategy** (Tenancy, Airbnb) × **scenario** (Realistic, Optimistic),
produce an array of yearly results.

**Scenario knobs** (what differs between Realistic vs Optimistic):
| Driver | Realistic | Optimistic |
|---|---|---|
| Property appreciation /yr | 3% | 6% |
| Rent / nightly growth /yr | = inflation | inflation + 2% |
| Vacancy (tenancy) | 5% | 2% |
| Occupancy (Airbnb) | 55% | 70% |
| Inflation on costs | 5% | 4% |

**Per year `t` (1..N):**
```
gross_income(t)   = rental income grown by scenario growth, × occupancy/(1-vacancy)
operating_costs(t)= mgmt + maintenance + property tax + insurance + HOA
                    (+ Airbnb: cleaning, utilities, platform fee), inflated
mortgage(t)       = fixed annuity (interest + principal split tracked)
taxable_income(t) = gross_income − deductibles per RO rules
tax(t)            = income tax + CASS (if applicable)
net_cash_flow(t)  = gross_income − operating_costs − mortgage_payment − tax
principal_paid(t) = mortgage principal portion (builds equity)
property_value(t) = purchase price grown by appreciation
equity(t)         = property_value(t) − loan_balance(t)
```

**Returns:**
```
cash_invested        = down payment + acquisition costs + renovation
cash_on_cash(t)      = net_cash_flow(t) / cash_invested
cumulative_cash(t)   = Σ net_cash_flow(1..t)
total_return(t)      = (cumulative_cash(t) + equity(t) − cash_invested) / cash_invested

// Final year includes the sale:
net_sale_proceeds(N) = property_value(N) − selling_costs − seller_transfer_tax
                       − loan_balance(N)
final_total_return   = (cumulative_cash(N) + net_sale_proceeds(N) − cash_invested)
                       / cash_invested
```
KPIs surfaced: **Total ROI %**, **avg cash-on-cash %**, **gross yield**,
**net yield**, **break-even year** (when cumulative cash ≥ 0).

---

## 6. Visual Output (rough sketch)

```
┌──────────────────────────────────────────────────────────────────────────┐
│  🏠 RE Investment ROI            [ RON | EUR ]   [💾 Save]  [📂 Load]       │
├───────────────────────────┬──────────────────────────────────────────────┤
│  INPUTS (scroll)          │  RESULTS                                       │
│                           │                                                │
│  ▸ Property & Purchase    │  ┌── KPI cards (Tenancy vs Airbnb) ──────────┐ │
│    price [______] EUR     │  │ TENANCY        │ AIRBNB                   │ │
│    reno  [______]         │  │ ROI  +84% real │ ROI  +131% real          │ │
│  ▸ Financing              │  │ ROI  +120% opt │ ROI  +190% opt           │ │
│    down% [__] rate [__]   │  │ break-even y6  │ break-even y4            │ │
│    term  [__]             │  └────────────────┴──────────────────────────┘ │
│  ▸ Tenancy                │                                                │
│    rent  [______]         │  Cumulative ROI over time                      │
│    vacancy [__]           │   %│                              ____Airbnb-opt│
│  ▸ Airbnb                 │    │                        _____/             │
│    nightly [____]         │    │                  _____/  ___ Airbnb-real   │
│    occ% [__] fee% [__]    │    │            _____/____/___ Tenancy-opt      │
│    cleaning [__]          │    │      _____/_____/____ Tenancy-real         │
│  ▸ Operating              │    │ ____/____/                                 │
│    inflation [__]         │   0└──────────────────────────────── years     │
│    propTax% [__]          │      1   2   3   4   5   6   7   8   9   10     │
│  ▸ Scenarios (real/opt)   │                                                │
│  ▸ Horizon  [10] yrs      │  Annual net cash flow (grouped bars)           │
│                           │   ▇▇ tenancy  ▇▇ airbnb  per year              │
│                           │                                                │
│                           │  Year-by-year table (expandable)               │
│                           │  Yr│Income│Costs│Mortg│Tax│NetCF│Equity│ROI    │
│                           │  1 │ ...  │ ... │ ... │...│ ... │ ...  │ ...    │
└───────────────────────────┴──────────────────────────────────────────────┘
```

**Charts:**
1. **Cumulative ROI line chart** — 4 lines (tenancy/airbnb × realistic/optimistic).
2. **Annual net cash-flow bars** — grouped per year, tenancy vs airbnb.
3. **Equity vs debt stacked area** (optional, nice-to-have).
4. **KPI cards** at top — the headline "which wins" answer.
5. **Expandable per-year table** — the underlying numbers for trust/debugging.

---

## 7. Save / Load (sharing)

- **Save:** button serializes `state` → pretty JSON → browser download.
  Filename `roi-<propertyName>-<YYYYMMDD>.json`.
- **Load:** file picker → parse → validate `schemaVersion` → replace state →
  re-render. Invalid/old files show a friendly message.
- The JSON is the **only** artifact exchanged — email it, AirDrop it, USB it;
  the recipient opens the same `index.html` and loads it. Fully offline.

---

## 8. Build Steps (suggested order)

1. Scaffold `index.html` layout (inputs grid + results panel) + Chart.js CDN.
2. `state` object + `DEFAULTS_RO` + two-way bind inputs ↔ state.
3. `calcStrategy()` pure function (mortgage annuity, growth, tax, equity).
4. `buildResults()` over both strategies × both scenarios.
5. Render KPI cards + cumulative-ROI line chart.
6. Add net-cash-flow bar chart + per-year table.
7. Currency toggle (RON/EUR conversion on display).
8. Save/Load JSON.
9. Polish: input validation, tooltips with the RO-rule notes, responsive layout.

---

## 9. Decisions Locked & Assumptions to Confirm Later

**Locked:**
- Airbnb tax → single editable "effective tax %" with explanatory tooltip.
- Sale/exit at year N → **included** in MVP (simple resale, see §3F and §5).

**Still placeholder (tune in-app, no rework needed):**
- Exact CASS thresholds & whether to model them precisely vs. a simple toggle.
- Default appreciation / inflation numbers.
- Seller transfer-tax rate at sale.
