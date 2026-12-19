# Marketplace data and pricing plan

## What is implemented in MVP 0.2

- Import listings from CSV exported by Flip AI (semicolon-delimited, UTF-8).
- Keep imported rows labelled as user-provided and unverified.
- Record price observations by exact iPhone model and storage.
- Separate completed-sale observations from asking-price observations.
- Show medians separately. Asking prices are not treated as completed sales.
- Persist observations in the current browser's local storage.

## FINN access constraint

FINN's official API is not an open marketplace search API. FINN states that API access is for advertisers/business partners and that API data access is limited to ads owned by the customer. FINN also says systematic or regular copying/collection requires explicit written permission.

Official references:
- https://www.finn.no/api/
- https://hjelpesenter.finn.no/hc/no/articles/22629030477202-API
- https://www.finn.no/vilkar/brukervilkar-finn

Therefore this project does not scrape FINN and does not claim to have a live FINN feed. Before building an automated FINN adapter, obtain written permission that explicitly covers searching and processing third-party listings for this use case. A standard advertiser API key is not sufficient for reading other people's ads.

## Recommended authorized source adapter contract

A future backend adapter should return normalized records:

```json
{
  "source": "provider-name",
  "source_listing_id": "stable-id",
  "url": "https://example.com/listing",
  "title": "iPhone 15 Pro 256 GB",
  "description": "Seller-provided listing text",
  "asking_price_nok": 4200,
  "currency": "NOK",
  "observed_at": "2026-12-19T12:00:00Z",
  "images": [],
  "source_permission": "documented-authorized-access"
}
```

Keep original source data, timestamps, and provenance. Deduplicate by source plus listing ID. Do not guess missing battery health, repair history, ownership, or defects.

## Valuation rules

1. Prefer completed-sale observations over asking prices.
2. Match exact model, storage, condition, and relevant battery-health band where sample size allows.
3. Show sample count and observation dates beside every estimate.
4. If there are too few completed sales, mark the estimate as low confidence and do not silently substitute asking prices.
5. Deduct purchase price, repair, shipping, payment fees, and a contingency reserve before ranking.
6. Display gross spread and estimated net profit separately.

## Current limitations

The current price observations are manually entered and local to the browser/device. They are not independently verified. The median is a simple descriptive statistic, not an AI valuation. No automated marketplace polling, cloud sync, notifications, or image analysis is enabled yet.
