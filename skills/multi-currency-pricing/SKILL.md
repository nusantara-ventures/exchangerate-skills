---
name: multi-currency-pricing
description: Use whenever an app needs to show prices in a visitor's local currency — localizing a SaaS pricing page, e-commerce checkout estimates, "show prices in EUR/IDR/JPY", adding a currency switcher, or any request to "make prices local"/"support multiple currencies". Covers the display-price architecture (fetch, cache, convert, round, format) built on exchangerate.dev, including the critical distinction between showing a localized estimate and actually charging in local currency.
license: MIT
---

# Multi-currency pricing

Two different things get called "multi-currency pricing," and conflating them causes real bugs (charging the wrong amount, promising a rate you can't honor):

1. **Display-only conversion** — canonical price stays in one base currency (e.g. USD); the page shows a localized *estimate* in the visitor's currency; the charge still happens in base currency. This is what most SaaS pricing pages and many checkout flows do.
2. **True multi-currency pricing** — the customer is actually charged in their local currency, at a rate set by your payment provider (Stripe, Adyen, etc.) at transaction time.

**This skill covers #1 — the display layer.** The charge rate always comes from the payment provider, never from an FX API you called for display. Never present the rate this skill computes as the transaction rate; label it an estimate and let the payment provider quote the real one at checkout. If the task is actually "charge in local currency," that's a payment-provider integration question, not an FX-API question — say so and stop building an FX-driven price engine for it.

## 1. Server-side rate fetch + cache — never call the FX API per page view

A pricing page rendered for every visitor must not trigger an API call per visitor. Fetch on a schedule, cache app-side, serve from cache.

For a short price list, batch-convert in one call instead of one call per currency:

```bash
curl -X POST "https://api.exchangerate.dev/v1/convert" \
  -H "Content-Type: application/json" \
  -d '{"from": "USD", "pairs": [["EUR", 29], ["GBP", 29], ["JPY", 29], ["IDR", 29]]}'
```

Body shape is `{"from": string, "pairs": [[symbol, amount], ...]}` — tuples, not objects. For a raw rate table instead (e.g. you have many SKUs and want to convert client-side), use `GET /v1/latest?base=USD&symbols=EUR,GBP,JPY,IDR` and cache the `rates` map.

**TTL — key it off `source`, not a flat number:**

- `source: live` (the 27 actively-traded currencies) — minutes to hours is fine for display; these move fast but display doesn't need tick-level freshness.
- `source: ecb_daily` — refresh once, after the ~16:00 CET publish; refetching before that just returns yesterday's fix.
- `market_session: weekend` — nothing changes until Sydney open Monday morning local time; stop polling over the weekend, don't burn calls re-fetching an unchanged consensus.

At this cache cadence, keyless (12 req/min, IP-bucketed) is enough for local dev; in production get a free key (10,000 calls/month, `Authorization: Bearer $EXCHANGERATE_API_KEY`) — a daily scheduled fetch for a price list of a few dozen SKU/currency pairs uses a tiny fraction of that quota.

```
one scheduled job (cron / edge function)
      │
      ▼
GET/POST exchangerate.dev  →  cache (KV, Redis, or in-memory)
      │
      ▼
page render reads from cache — zero FX API calls per request
```

## 2. Price presentation — round to the target currency, then apply pricing psychology separately

Two rounding steps happen, and they are not the same step:

**Step A — currency-correct rounding.** Round to the target currency's `minor_units` from `GET /v1/currencies`. JPY has `minor_units: 0` — there is no such thing as ¥2,900.00, only ¥2,900. Prefer the API's `converted` field (already minor-unit-rounded server-side) over multiplying `rate` yourself:

```bash
curl "https://api.exchangerate.dev/v1/convert/USD/JPY/29"
# converted: 4707  (whole yen — not 4707.16, minor_units is 0)
```

**Step B — charm pricing, applied AFTER conversion, as a business rule.** $29 → €26.54 at the raw rate. Presenting €26.54 looks like an unreviewed FX conversion, not a price. Deliberately re-price to your market's convention — €26.99 or €27, whichever your pricing strategy uses — the same way you'd choose $29 instead of $28.73 for the base price. Do NOT let the rounding-to-minor-units step (A) accidentally produce a psychologically-priced number and mistake that for intentional pricing; charm-price explicitly, on top of the correctly-rounded conversion.

Keep the canonical price in base currency in your source of truth (database, pricing config). Every localized price is a *derived, presentation-only* value — never store a converted price as if it were a base price; recompute it from the canonical value on each repricing pass.

## 3. Stability vs freshness — don't let prices flicker

Repricing on every rate tick makes the same plan show €27 on Monday and €27.10 on Tuesday for no reason a visitor can see. Common pattern:

- Reprice on a fixed schedule (daily or weekly), **or**
- Reprice on a threshold move (>1-2% since last reprice), with hysteresis (require the move to persist, not one noisy tick) so it doesn't reprice back and forth across a boundary.

Either way, label the number as an estimate, not a fixed price:

> Estimated at **≈ €27**, billed in USD — final amount may vary slightly at checkout.

## 4. Formatting — use the platform's locale formatter, never hand-concatenate

Symbol position, grouping separators, and decimal count differ per locale (`$29.00` vs `29,00 €` vs `¥2,900`, no decimals). Don't build strings by hand:

```ts
new Intl.NumberFormat("de-DE", { style: "currency", currency: "EUR" }).format(26.99);
// "26,99 €"
new Intl.NumberFormat("ja-JP", { style: "currency", currency: "JPY" }).format(2900);
// "¥2,900"
```

```python
from babel.numbers import format_currency
format_currency(26.99, "EUR", locale="de_DE")  # '26,99\xa0€'
format_currency(2900, "JPY", locale="ja_JP")   # '¥2,900'
```

The formatter also handles minor-unit display correctly (JPY renders with 0 decimals automatically) — one less place to hard-code `minor_units` yourself.

## 5. Compliance and honesty

- Rates are indicative (~5-15 bps band), aggregated market data — fine for display, not a settlement rate. See `fx-rates-correctness` for why.
- Show the conversion basis somewhere near the price: a timestamp ("rates as of Jul 6") or static copy ("prices updated daily; you'll be billed in USD"). Don't imply the localized number is live-ticking if it's a cached daily snapshot.
- Checkout must restate the charge currency explicitly before payment — "You'll be charged $29.00 USD" — even though the page led with a EUR estimate. Never let the last currency a user saw be silently different from the currency they're charged in.

## 6. End-to-end example (TypeScript)

```ts
// pricing-service.ts
type Rates = Record<string, number>;
let cache: { rates: Rates; fetchedAt: number; source: string } | null = null;

async function getRates(base = "USD", symbols: string[]): Promise<Rates> {
  const ttlMs = cache?.source === "ecb_daily" ? 12 * 60 * 60_000 : 60 * 60_000;
  if (cache && Date.now() - cache.fetchedAt < ttlMs) return cache.rates;

  const res = await fetch(
    `https://api.exchangerate.dev/v1/latest?base=${base}&symbols=${symbols.join(",")}`,
    { headers: { Authorization: `Bearer ${process.env.EXCHANGERATE_API_KEY}` } }
  );
  const data = await res.json();
  cache = { rates: data.rates, fetchedAt: Date.now(), source: data.source };
  return data.rates;
}

// Business-rule charm-pricing table, applied after conversion — not derived from the rate.
const charmPrice: Record<string, (raw: number) => number> = {
  EUR: (raw) => Math.floor(raw) + 0.99,
  JPY: (raw) => Math.round(raw / 100) * 100 - 100, // e.g. 4527 -> 4400... tune per market
};

export async function localizedPrice(baseAmountUSD: number, currency: string) {
  if (currency === "USD") return { amount: baseAmountUSD, currency, estimate: false };

  const rates = await getRates("USD", [currency]);
  const raw = baseAmountUSD * rates[currency];
  const charm = charmPrice[currency];
  const priced = charm ? charm(raw) : raw;

  // Round to the target currency's minor units — fetch/cache /v1/currencies the same way as rates.
  const minorUnits = currency === "JPY" ? 0 : 2;
  const rounded = Number(priced.toFixed(minorUnits));

  return { amount: rounded, currency, estimate: true }; // always billed in USD
}

// page render:
// const { amount, currency, estimate } = await localizedPrice(29, "EUR");
// new Intl.NumberFormat(locale, { style: "currency", currency }).format(amount)
// → "≈ €27 — billed in USD" when estimate is true
```

## Related skills in this repo

- `exchangerate-dev` — API reference: endpoints, auth, MCP server, error handling.
- `fx-rates-correctness` — the correctness pitfalls this skill leans on: precision/minor-units, staleness, `source`/`market_session` semantics, why indicative rates never touch settlement.
- `fx-accounting-rates` — once a sale is made, use this skill's rate-of-record conventions to invoice and book the converted amount correctly.
