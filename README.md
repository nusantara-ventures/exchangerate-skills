# exchangerate.dev Agent Skills

Official [Agent Skills](https://claude.com/blog/skills) for [exchangerate.dev](https://exchangerate.dev) — a foreign-exchange rates API for developers. 465 currency pairs across 31 currencies, live intraday repricing (~60 s) on trading days, honest freshness metadata (`source`, `market_session`) on every response, historical series back to 1999.

**No API key needed to start** — the API answers anonymous calls at the free tier's rate limit, and the free tier (10,000 calls/month) needs no credit card.

## Install

All skills:

```bash
npx skills add nusantara-ventures/exchangerate-skills
```

One skill:

```bash
npx skills add nusantara-ventures/exchangerate-skills --skill fx-rates-correctness
```

Claude Code plugin:

```
/plugin marketplace add nusantara-ventures/exchangerate-skills
/plugin install exchangerate-skills@exchangerate-skills
```

## Skills

| Skill | What it teaches |
|---|---|
| [`exchangerate-dev`](skills/exchangerate-dev/SKILL.md) | The API itself — every endpoint with real requests and responses, auth, rate limits, freshness fields, MCP server setup |
| [`fx-rates-correctness`](skills/fx-rates-correctness/SKILL.md) | The pitfalls that make FX code silently wrong — weekend gaps, forward-fill, timezone-of-record, per-pair precision, derived crosses, stale-rate detection |
| [`portfolio-currency-translation`](skills/portfolio-currency-translation/SKILL.md) | Valuing multi-market portfolios in one home currency — close-time conventions, return decomposition, dividend conversion, broker-statement mismatches |
| [`multi-currency-pricing`](skills/multi-currency-pricing/SKILL.md) | Adding localized prices to an app — display vs charge currency, caching, psychological rounding, minor units, honest estimate labeling |
| [`fx-accounting-rates`](skills/fx-accounting-rates/SKILL.md) | Rate-of-record for invoicing and bookkeeping — date conventions, realized/unrealized FX gains, month-end revaluation, audit trails |
| [`fx-dashboard-widgets`](skills/fx-dashboard-widgets/SKILL.md) | Live rate tickers, tables, and charts — session-aware polling, truthful staleness labels, daily-change math, sparklines over business-day series |

## Related

- [MCP server](https://github.com/nusantara-ventures/exchangerate-dev-mcp) — `npx exchangerate-dev-mcp`, five tools, works on every plan
- [OpenAPI spec](https://api.exchangerate.dev/openapi.json)
- [Docs](https://exchangerate.dev/docs) · [llms.txt](https://exchangerate.dev/llms.txt) · [Pricing](https://exchangerate.dev/pricing)

## License

MIT. Rates served by the API are indicative — not for settlement, regulated trading, or use as a source of record.
