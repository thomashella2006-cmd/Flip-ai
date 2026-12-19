# Flip AI — MVP 0.3

A lightweight, no-build iPhone resale opportunity dashboard. The MVP runs locally in a browser and stores entries in `localStorage`.

## Run

Open `index.html` in a modern browser. No dependencies, API keys, paid services, or build step required.

## Included

- Demo iPhone opportunities (clearly labelled as examples)
- Manual listing entry with URL, model, storage, condition, battery, purchase price, expected resale price, and costs
- Net profit, margin, and simple risk-adjusted ranking
- Search, filters, sorting, CSV export
- Local browser persistence (deals, budget, and price observations)
- Deal lifecycle: considering, purchased, and sold
- Realized estimated profit for sold entries
- Editable investment budget and capital tied up in purchased phones
- Delete entries from the watchlist

## Important limitations

- No live marketplace feed is connected.
- Demo prices and listings are illustrative, not real offers or verified valuations.
- The current risk score is a transparent placeholder heuristic, not an AI inspection.
- Do not scrape FINN or another marketplace without permission. Implement a source adapter only for an authorized API/feed or another permitted data source.
- Actual resale proceeds, fees, shipping, repairs, fraud risk, tax, and consumer obligations must be considered before buying.

## Current data model notes

- A sold entry's profit is calculated from its estimated resale price minus purchase price and costs; it is not confirmed cash received.
- The app remains browser-local. Data is not synced across devices and can be lost if browser storage is cleared. Export CSV regularly.
- The budget is a planning input, not a bank balance or live account connection.

## Next engineering steps

1. Add a backend (FastAPI or Next.js route handlers) and persistent database.
2. Implement a `ListingSource` adapter for a source with explicit automated-access permission.
3. Add listing normalization, duplicate detection, and source timestamps.
4. Build comparable-price data from verified completed sales where access is permitted; keep asking prices separate from sold prices.
5. Add AI extraction for listing text/images, with confidence and evidence fields. Never infer battery health or hidden faults from photos.
6. Add notifications only after source freshness and false-positive rates are measured.

## Suggested structure as the project grows

```text
flip-ai/
  app/                 # dashboard UI
  backend/
    sources/           # authorized marketplace adapters
    extraction/        # listing parsing and AI schema
    valuation/         # comparable pricing
    ranking/           # profit and risk scoring
    storage/           # database layer
  tests/
  docs/
```
