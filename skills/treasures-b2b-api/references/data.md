# Data — discovery, portfolio, trades

Load when reading `/stocks/*`, `/portfolio`, `/trades`, `/settlements` or `/payouts`. None of them takes an `ownership_proof`. All are unauthenticated public reads **except** `GET /stocks/{ticker}` and `GET /settlements`, which require your integrator key (`X-API-Key`), and the `/payouts` routes, which require a general `tik_` key.

## `GET /stocks`

The whole catalog, each item carrying the `/stocks/tickers` listing blocks plus a `tradfi` and an `onchain` price block, in ticker order. Four optional query parameters turn it into a search:

- `q`: case-insensitive substring of the ticker, the name or any venue's `token_ticker` (`apple`, `TSLA`, `AAPLx`), 1 to 100 characters.
- `sort`: `market_cap`, `volume_1d`, `change_24h`, `price`, `pe` or `ticker`. A stock missing the metric sorts last in both directions.
- `order`: `asc` or `desc`; defaults to `asc` for `ticker` and `desc` otherwise. Without `sort` it orders by ticker. Ticker order, either way, is the same order the plain read returns.
- `page`: 1-based, 25 rows a page, written as a plain integer (`2`, not `2.0` or `0x2`). Only `page` adds `page`, `next_page` (null on the last page) and `total` (rows matching `q`); without it every matching row comes back.

Without any of them the response is unchanged: `{ stocks }`, the whole catalog.

## `GET /stocks/tickers`

Catalog: every tradable ticker with chain availability, per-protocol token addresses, and share multipliers. Cached 5 min server-side; cheap to poll. Use it to populate pickers, validate symbols, decide `chain`/`protocol` options, and recover token addresses for `approve()`.

```jsonc
{
  "tickers": [{
    "ticker": "AAPL",
    "name": "Apple Inc.",
    "available_chains": ["sol", "eth", "robinhood", "base"],
    "ondo":    { "sol_address": "...", "eth_address": "0x...", "bnb_address": "0x...", "share_multiplier": "0.4818", "token_ticker": "AAPLon" },  // bnb_address: see below
    "xstocks": { "sol_address": null, "eth_address": null, "share_multiplier": null, "token_ticker": null },
    "robinhood": { "address": "0x...", "share_multiplier": "1", "token_ticker": "AAPL" },
    "coinbase":  { "address": "0x...", "share_multiplier": "1", "token_ticker": "AAPL" },
    "backpack":  { "sol_address": "...", "eth_address": null, "share_multiplier": "1", "token_ticker": "AAPL" },  // optional, see below
    "bstocks":   { "address": "0x...", "share_multiplier": "1", "token_ticker": "AAPL" }  // optional, see below
  }]
}
```

A listing block with all its fields `null` means that protocol/venue doesn't list this ticker. `available_chains` is the union across every listing block (`sol` · `eth` · `robinhood` · `base` · `arbitrum` · `bnb`; `bnb` is always appended last, so the order of the others is unchanged). **The `robinhood` and `coinbase` blocks have a different shape** — Robinhood Chain (4663) and Base (8453) are single-cell venues, so each carries one `address` (decimals stay internal) instead of the `sol_address`/`eth_address` pair. `token_ticker` is the symbol that appears on `/portfolio` + `/trades` rows — Ondo `<TICKER>on`, xStocks `<TICKER>x`, bStocks `<TICKER>B` (a share class drops its dot: `BRK.B` is `BRKBB`), Robinhood, Coinbase and Backpack the **bare** `<TICKER>` — you never derive it yourself.

**The `backpack` block is optional; model it as an optional key, not a nullable one.** Backpack Securities tokenized stocks (Solana) use the `ondo`/`xstocks` shape, but the venue is Solana-only, so `eth_address` is always `null` and the `eth_*` keys never appear. The key is **absent** from the item while the venue is switched off. When it is present, a cell is listed only once its token has real supply: until then `sol_address` and `token_ticker` are `null` and it adds nothing to `available_chains`. A ticker that only this venue carries is omitted from this endpoint, `/stocks` and `/stocks/prices` (and is a `404` on `/stocks/{ticker}`) while its cell is unlisted. Trading rules: [`trading.md`](trading.md#backpack).

<a id="bnb-listing"></a>**BNB Smart Chain (56) keys are optional too, and ABSENT, not null, while that venue is switched off for you.** 56 carries up to three issuers: `ondo` and `xstocks` (their third deployment, as a flat `bnb_address` + `bnb_min_trade_size_usd` beside their sol/eth pair) and **`bstocks`**, which lists on 56 alone and so takes the single-address shape of `coinbase` (`address`, `share_multiplier`, and a `token_ticker` of `<TICKER>B`, e.g. `TSLAB`). While the venue is off, the `ondo` and `xstocks` blocks carry **no `bnb_address` key at all**, there is **no `bstocks` block**, `bnb` is missing from `available_chains`, and `/stocks/prices` carries no `onchain.bstocks`; with the venue on but bStocks off, only the bStocks-derived keys are absent. Write your parser so an absent key and a `null` key mean the same thing, "not listed", and **discover the venue at runtime rather than hardcoding it**. Because three protocols share 56, `chain` alone does not identify a cell there: read `protocol` on any bnb leg or position. Trading rules: [`trading.md`](trading.md#bnb).

**This endpoint is the authority on where a ticker trades — especially for `base` and `bnb`.** The Coinbase B20 contracts were deployed unminted, and Treasures hides a cell until real supply exists: an unminted ticker shows `coinbase.address: null`, omits `base` from `available_chains`, and returns `422 no_routes` if you quote it anyway. The listed set therefore **grows over time** as Coinbase mints. The `bstocks` block carries the identical supply gate. Re-read this endpoint (5-min cache) instead of hardcoding a venue list.

⚠ **On `bnb`, being listed here is a weaker signal than elsewhere.** Many bStocks tokens are minted and priced yet have **no price at the execution venue at all**, and refuse permanently with `422 no_routes` / `reason: "no_price_feed"`. Read `tradability` and `min_trade_size_usd` on this endpoint before quoting a bnb cell.

<a id="mag7x"></a>
### `MAG7X` — a basket, not a stock

One listing in the catalog is not a single company: **`MAG7X`**, the Ondo Intelligent Portfolio. It is a **basket of nine constituents: AAPL, AMZN, ETHA, GOOGL, IBIT, META, MSFT, NVDA, TSLA** — so despite the ticker it is **part crypto-ETF**: `IBIT` is a spot-Bitcoin ETF and `ETHA` a spot-Ether ETF. Do not present it as "the Magnificent 7", and do not treat it as equity exposure.

Four things follow, and none of them apply to any other ticker:

- **`eth` only.** It lists on Ethereum and nowhere else — `available_chains` is `["eth"]`.
- **No `tradfi` block, ever.** A basket has no single underlying and no market-data profile, so `/stocks/prices` returns `tradfi: null` for it permanently. That is not an outage; do not poll for it to appear, and do not compute a premium against a missing reference.
- **It is not on the retail catalog.** `MAG7X` is exposed on this API only.
- **A `/quote/buy` can be refused with `422 basket_price_unavailable`.** Because there is no reference price for a basket, the only sanity check available is the issuer's own published price — if that is stale (older than an hour) or non-positive, the buy is refused rather than served unchecked. Transient: retry in a few minutes. **`/quote/sell` is never refused this way** — an exit is never gated on the issuer's price feed, so you can always get out. See [`errors.md`](errors.md).

The honest disclosure: for `MAG7X` nothing independent is verifying the price you are quoted. Every other ticker is checked against its reference market price before a quote is issued.

<a id="tradability-warnings"></a>
### Tradability warnings

A background probe quotes a ladder of buy sizes against every listed venue — and watches whether real orders settle — then publishes what it found. Its verdicts ride `/stocks/tickers` (and the `/stocks` list, same fields) at **two grains at once** — per venue cell inside the listing blocks, and per ticker at the top level of the item:

| Field | Values | Meaning |
| --- | --- | --- |
| `min_trade_size_usd` | integer USD | The smallest size measured to actually fill. On a Solana cell (`sol_min_trade_size_usd` on the `ondo`, `xstocks` and `backpack` blocks) it is firm: where a market maker fills the cell, the size comes from a quote bound to a wallet, the kind a market maker honours, not a price-only preview it may decline to fill. On a venue cell, the venue's own floor where it is known before measurement, when higher. Advisory: a smaller order is still accepted and still sent to the venue. |
| `tradability` | `"thin"` \| `"untradable"` | `thin` = fills, but not at every size. `untradable` = a full measurement window passed with no fill at any size. **Neither is a block** — both are still quotable and submittable. |
| `warn_reason` | `"settlement_failure"` \| `"no_price_feed"` \| `"no_fill_window"` \| `"no_settlements"` \| `"low_volume"` | Why the warning was raised. Per-reason action table: [`trading.md`](trading.md#tradability). Open vocabulary — see the note below. |
| `thin_since` | ISO-8601 string | When the warning was first raised. Cell grain only, and present exactly when that cell's `tradability` is. |

Which keys appear where:

| Grain | Where | Keys |
| --- | --- | --- |
| cell | `ondo`, `xstocks` blocks — each spans **two** cells (sol + eth) | chain-suffixed: `sol_min_trade_size_usd`, `sol_tradability`, `sol_warn_reason`, `sol_thin_since`, and the four `eth_*` twins |
| cell | `backpack` block (when present): one Solana cell | the four `sol_*` keys only, published only while the cell is listed |
| cell | `ondo`, `xstocks` blocks on BNB Smart Chain (when the venue is open) | `bnb_min_trade_size_usd` only: the warn trio is not published for the 56 cells of these two blocks |
| cell | `robinhood`, `coinbase`, `bstocks` (when present) blocks — one cell each | bare: `min_trade_size_usd`, `tradability`, `warn_reason`, `thin_since` |
| ticker | top level of the item, beside `ticker`/`name` | `min_trade_size_usd`, `tradability`, `warn_reason` — **no `thin_since`** (one stamp cannot date several cells' warnings) |

- **The ticker-level roll-up is deliberately asymmetric.** `min_trade_size_usd` is the **cheapest floor across cells** (a buy routes to whichever cell can serve it), and the word follows that floor — `thin` beside a floor, `untradable` without one. `tradability` is emitted only when **every measured cell is warned**, never when just one is: a ticker with one unwarned cell is healthy somewhere, and labelling the whole ticker would hide a live listing. `warn_reason` at this grain is the **strongest** reason across the warned cells, not the cheapest cell's. So read the per-cell keys, not the ticker keys, to decide which venue to trade.
- **Absent ≠ null, everywhere these fields appear.** They are omitted rather than sent as `null`. An absent `min_trade_size_usd` means no minimum is known (fall back to $3), never that there is none — and an absent `tradability` means unmeasured or unwarned, never "healthy". `warn_reason` can be absent beside a *present* `tradability` too: that warning predates the reason field, so read it as "reason not recorded", never "no reason".
- <a id="small-positions"></a>**A Solana minimum bears on the exit too.** It is published as a buy floor, but a market maker that declines a buy under its size usually declines a sell under it as well. A Solana position worth less than its cell's minimum may not be sellable on that chain until you top it up, so avoid partial sells that leave less than the minimum behind. A sell refused for its size can name what it needed: `min_notional_usdc` on the `422 no_routes` body, a USDC value of the shares it could not place at the reference price, never a share count ([`errors.md`](errors.md)).
- **`available_chains` is untouched by any of this.** It answers "where does this token exist", so a warned venue still appears there — and a holder's chain never vanishes from a sell flow.
- **Not stable over a cell's lifetime.** A `low_volume` warning flips to `settlement_failure` once a real order dies on that cell. Re-read (5-min cache) rather than caching the value yourself.
- **`warn_reason` is an open vocabulary.** New values are added over time; an unrecognised one means "warned, reason unknown" — treat it like any listed reason rather than ignoring it.
- The same three warning fields ride **every quote leg** ([`trading.md`](trading.md#tradability)) and **portfolio positions** (below).

## `GET /stocks/prices?tickers=AAPL,TSLA,MSFT`

Live price snapshot for a targeted set. Comma-separated, up to **50 per call**. Server enforces `/^[A-Z0-9.-]{1,10}$/i` per item, uppercased server-side.

```jsonc
{
  "prices": [{
    "ticker": "NFLX",
    "tradfi": {   // null when the tradfi feed is unavailable
      "current_price_usd": "89.33", "change_24h_pct": "-0.35694",
      "market_cap_usd": "376150764000", "pe_ttm": "28.21",
      "volume_shares": "3412088",   // current-session shares traded; null when the feed omits it
      "volume_1d_usd": "304801821", // = volume_shares × current_price_usd; null exactly when volume_shares is null
      "as_of": 1779220801
    },
    "onchain": {   // per-protocol/venue; any side null when no listing or no price-feed data
      "ondo":      { "share_price_usd": "88.8680", "premium_vs_anchor_pct": "-0.517", "anchor_source": "tradfi_live", "premium_vs_tradfi_pct": "-0.517", "volume_24h_usd": "4732002" },
      "xstocks":   { "share_price_usd": "88.3500", "premium_vs_anchor_pct": "-1.097", "anchor_source": "tradfi_live", "premium_vs_tradfi_pct": "-1.097", "volume_24h_usd": "2649" },
      "robinhood": { "share_price_usd": "88.5000", "premium_vs_anchor_pct": "-0.930", "anchor_source": "tradfi_live", "premium_vs_tradfi_pct": "-0.930", "volume_24h_usd": "1200" },
      "coinbase":  { "share_price_usd": "88.6100", "premium_vs_anchor_pct": "-0.807", "anchor_source": "tradfi_live", "premium_vs_tradfi_pct": "-0.807", "volume_24h_usd": "9400" },
      "bstocks":   { "share_price_usd": "88.4200", "premium_vs_anchor_pct": "-1.021", "anchor_source": "tradfi_live", "premium_vs_tradfi_pct": "-1.021", "volume_24h_usd": "3100" }  // optional, see below
    }
  }]
}
```

`onchain.ondo`, `onchain.xstocks`, `onchain.robinhood` and `onchain.coinbase` are independent — pick any or all. There is no `onchain.backpack`: Backpack cells carry no on-chain price here, so compare them against `tradfi`. `onchain.coinbase` carries the same supply gate as the listing: an unminted B20 cell prices `null`. `onchain.bstocks` does the same for bStocks, and is **ABSENT (not null) while bStocks is switched off for you**, matching the listing blocks' rule; when present it is emitted last. ⚠ **A `bstocks` price is not a promise of a fill**: on 56 a price routinely exists for a cell the execution venue cannot quote at all, so use `tradability` / `min_trade_size_usd` on `/stocks/tickers` for that question. A venue whose on-chain price sits more than 1.5× from the tradfi price, in either direction, reads `share_price_usd: null` (with null premiums) while `volume_24h_usd` is still reported: a thin pool can price one venue's listing far off the underlying, and a missing price is safer to act on than a wrong one. Use for quote-time comparison, P&L marks, "current price" UX.

- **`premium_vs_anchor_pct`** (negative = on-chain cheaper) — the premium against the reference named by `anchor_source`. `null`, with `anchor_source` absent, when no reference resolves at all.
- **`anchor_source`** — `"tradfi_live"` (the regular-session print), `"tradfi_extended"` (the aftermarket print while it is still printing) or `"tradfi_frozen"` (the frozen regular-session close). Never the on-chain mark: the premium measures an on-chain price, so anchoring it there would measure that price against itself.
- **`premium_vs_tradfi_pct` is deprecated** — it is measured against `tradfi.current_price_usd`, which freezes at the regular-session close, so it overstates the premium overnight and at weekends. Read `premium_vs_anchor_pct` instead, which names the reference it used.

## `GET /stocks/{ticker}`

Everything the catalog knows about one ticker, in one call — the route behind a company page. **Requires your integrator key**: send `X-API-Key: tik_…`. No key is `401 invalid_api_key`; a read-only `trk_` reporting key is `403 insufficient_scope` (it reaches the reporting routes and nothing else). Unknown or delisted ticker → `404`. Cached 60s server-side; the path segment is uppercased for you.

```jsonc
{
  "ticker": "AAPL",
  "name": "Apple Inc.",
  "description": "Apple Inc. designs, manufactures and markets smartphones…",
  "sector": "Technology",
  "industry": "Consumer Electronics",
  "website": "https://www.apple.com",
  "logo_url": "https://…/AAPL.png",   // null until a logo has been mirrored for this ticker
  "available_chains": ["sol", "eth", "robinhood", "base"],
  "exchange": "NASDAQ",               // absent (never null) when unresolved; with it, exchange_country + data_delay
  "exchange_country": "US",
  "data_delay": "realtime",           // or "delayed_15m", per venue — absent does NOT mean realtime
  // "display_ticker": "SAP.DE",      // absent for a US row; render `display_ticker ?? ticker`
  "listings": [
    { "protocol": "ondo", "chain": "sol", "address": "…", "share_multiplier": "0.4818", "token_ticker": "AAPLon" },
    { "protocol": "xstocks", "chain": "eth", "address": "0x…", "share_multiplier": "1", "token_ticker": "AAPLx",
      "min_trade_size_usd": 25, "tradability": "thin", "warn_reason": "low_volume", "thin_since": "2026-08-21T02:11:04.000Z" }
  ],
  "tradfi": { "current_price_usd": "228.14", "currency": "USD", "price_native": "228.14",
              "change_24h_pct": "0.61", "market_cap_usd": "3471000000000", "pe_ttm": "34.9",
              "volume_shares": "41200311", "volume_1d_usd": "9401000000", "as_of": 1779220801 },
  "extended_hours": { "price_usd": "228.90", "change_usd": "0.76", "change_pct": "0.333",
                      "session": "post", "as_of": 1779238800 },
  "market_session": "post",           // regular | pre | post | closed
  "is_holiday": false,
  "holiday_name": null,
  "analyst": { "rating": "Buy", "target_price_usd": "252.00" },
  "analyst_grades": [{ "firm": "Morgan Stanley", "grade": "Overweight", "action": "buy", "date": "2026-09-02" }],
  "earnings": { "next_date": "2026-10-29", "eps_estimate": "1.61" },
  "news": [{ "title": "…", "url": "https://…", "publisher": "Reuters", "published_at": "2026-09-05T13:02:11.000Z",
             "type": "stock", "snippet": "…" }]   // no image field: the vendor image host is not published here
}
```

- **Every block may be `null`, independently.** The blocks are assembled in parallel and each is fault-isolated, so `tradfi`, `extended_hours`, the `market_session`/`is_holiday`/`holiday_name` trio, `analyst`, `analyst_grades`, `earnings` and `news` degrade one at a time — any of them can be null purely because its fetch failed. **For `tradfi`, `extended_hours`, `analyst`, `analyst_grades` and `earnings`, null also means "there is no such value for this ticker right now"**: no analyst coverage, no report inside the 30-day horizon, no extended print (or a regular session, when the extended feed is deliberately withheld), no reference price. The response does not tell you which of the two it was, so do not render "unavailable" and "none" differently off these fields.
- **`news` is the one block that separates the two.** `[]` means we hold no headlines for the ticker; `null` means the read failed. It is therefore the only block worth re-reading on an empty answer rather than caching the absence. Each item carries `title`, `url`, `publisher`, `published_at`, `type` and `snippet` — **no image field**: the story image is served from the news vendor's own host, which this plane does not publish.
- **`listings[]` is per cell, and its `chain` is the quote vocabulary.** Each entry is one real `(protocol, chain, address)` deployment — forward `protocol` + `chain` straight to `/quote/buy` / `/quote/sell`. A combination the ticker does not list is simply absent from the array, so treat it as the authoritative "where can I trade this". A `backpack` entry is always `chain: "sol"` and appears only while that venue is on and the cell has supply. The advisory `min_trade_size_usd` / `tradability` / `warn_reason` / `thin_since` fields ride each entry with the same rules as everywhere else (absent ≠ null; advisory, never a gate).
- **No `onchain` block here.** This route is the profile + reference-price view. For per-protocol on-chain prices and premiums, call `GET /stocks/prices` (section above) — the two are meant to be used together.
- **`logo_url` is ours to serve**, an absolute `https` URL you can hot-link or cache. `null` means no logo has been mirrored for this ticker yet.
- **`extended_hours` is a sibling of `tradfi`, never a replacement.** `tradfi` stays anchored to the regular session; the extended print is null during `regular`, and it holds its last value overnight and at weekends — label staleness from its `as_of` rather than assuming it is live. `market_session` is global (US-equity, holiday/half-day aware), not per-ticker: overnight it reads `closed` while `extended_hours.session` still says `post`.
- **`exchange` is the listing venue**: `NASDAQ`, `NYSE`, `AMEX`, `CBOE`, `HKSE`, and the European venues `LSE`, `XETRA`, `PAR`, `AMS`, `BRU`, `LIS`, `DUB`, `MIL`, `BME`, `HEL`, `VIE` (the openapi `StockExchange` enum). The list grows without notice, so treat an unknown value as a new venue, not an error. `data_delay` is per venue: `realtime` for the US venues, `LSE` and `HEL`, `delayed_15m` for the others. A European row quoted in euros has a `tradfi` block in USD, converted from the euro price, with `currency: "EUR"` and the euro figure in `price_native`. A London (`LSE`) row quoted in pence works the same way with `currency: "GBP"`: `price_native` is in pounds, never pence, and its `analyst.target_price_usd` is always `null`.
- **`analyst_grades` is latest-per-firm**, most recent first, capped at 15 firms — not a full history. `earnings` names the nearest report inside a 30-day horizon and is `null` when none falls in it.

## `GET /portfolio?sol_wallet=...&eth_wallet=...&source=all|internal`

Live reconciled USDC + tokenized-stock holdings for a wallet pair. Cached 30s per pair. Pass **either or both** wallets (single-wallet valid; neither → `400 invalid_request`). `source` (default `all`) is a **column toggle, not a row filter** — positions are always the on-chain holdings; `internal` additionally populates the three cost-basis columns below.

```jsonc
{
  "positions": [{
    "ticker": "AAPL", "token_ticker": "AAPLon", "chain": "sol", "protocol": "ondo", "token_address": "...",
    "tokens": "0.4988",
    "shares": "0.4988",                    // null when catalog row is missing share_multiplier
    "usd_per_token": "234.78",             // null when the price feed has no spot for this mint
    "usd_per_share": "234.78",             // null when usd_per_token null OR share_multiplier missing
    "usd_value": "117.10",                 // null when usd_per_token null
    "shares_internal_only": "0.4988",      // null in source=all; internal-lot shares (Treasures-bought, still held)
    "avg_entry_price_per_share": "210.00", // null in source=all; weighted-avg cost basis per share
    "unrealized_pnl": "12.35"              // null in source=all or when usd_per_token null
  }],
  "usdc": { "sol": "53.21", "eth": "0.00", "base": "12.50", "arbitrum": "0.00", "bnb": "4.00" },  // five DIFFERENT tokens, see below
  "usdg": { "robinhood": "100.00" },
  "usdt": { "bnb": "25.00" },        // always present: BSC USDT on bnb (see below)
  "partial": false,                        // true → a balance read failed; `positions` or bnb cash is short (see below)
  "as_of": 1730000050, "is_cached": true
}
```

**`partial` — the row list itself may be short.** The nullable columns below cover a cell we *read* but couldn't *price*. `partial` covers the other case: a cell we couldn't read at all (an RPC blip on the sol/eth side, or on an EOA-read venue chain: Robinhood Chain 4663, Base 8453, Arbitrum 42161 or BNB Smart Chain 56). Such a cell is **dropped** from `positions` rather than reported as a zero — an unreliable balance must never look like a real one — so on `partial: true` the list omits holdings the wallet may have and **any total you sum from `usd_value` undercounts**. It is otherwise a normal `200`: retry rather than treat it as authoritative, and don't overwrite a good cached view with a partial one. `partial` can be `true` with `is_cached: true` (the 30s snapshot captured the failure); a retry inside that window returns the same partial answer, so back off past it. It is also `true` when the BNB Smart Chain cash read failed: `usdc.bnb` or `usdt.bnb` then shows `"0"` without being empty, and `positions` may be complete. **Other cash is not covered** — `usdc.sol`/`eth`/`base`/`arbitrum` and `usdg` independently fall back to `"0"` on a failed read with nothing to mark it, so never treat their `"0"` as proof of an empty balance.

`shares`, `usd_per_token`, `usd_per_share`, `usd_value` are each independently nullable — a position with a price-feed outage still surfaces with `tokens` populated so you can hold the row and re-render USD next poll. **Default any null to "unknown", never "0".** Tokens acquired outside Treasures reconcile in on the next read and emit a synthetic `external` row in `/trades`. **Exception — neither single-cell venue has an external-row reconciler:** you must **submit** each Robinhood-chain and Base trade via `/trade/submit` for it to appear in `/trades` at all — it enters as `broadcast` and reaches `completed` via the same status poll / backfill as `eth` (see [`trading.md`](trading.md#robinhood) and [`trading.md`](trading.md#base)). An **unsubmitted** trade on either venue never appears in `/trades` and carries no cost basis; its balance still shows on `/portfolio` like any held cell — provided you send your integrator key, or Treasures already knows this wallet on some chain — snapshotted for 30 s (below).

**Positions can carry a tradability warning.** A position may include `tradability`, `warn_reason` and `thin_since` for its own `(ticker, protocol, chain)` cell, but only when the reason is **side-neutral** (`low_volume`, `no_price_feed` or `no_settlements`), since those bear on an exit as much as on an entry. A cell warned for a buy-sided reason (`no_fill_window`, `settlement_failure`), or one whose reason was never recorded, emits **nothing** here. `min_trade_size_usd` is never published on a position: it is a USD **buy** floor and this is an exit surface. Advisory as everywhere else: it never marks a holding unsellable (though a small Solana position can be hard to sell, see [Tradability warnings](#small-positions)). Field meanings: [Tradability warnings](#tradability-warnings).

The three `source=internal` columns are derived from **completed internal trades only** (see [Internal-only P&L](#internal-only-pl) below). Caveat: because off-platform transfers are ignored by the basis, `shares_internal_only` can exceed the on-chain balance after you move tokens out — treat it as "shares bought via Treasures and not yet sold via Treasures", not a custody figure.

**Single-cell venue rows (Robinhood Chain 4663 · Base 8453).** Both venues report on `/portfolio`, and they behave identically — a wallet holding Robinhood Stock Tokens or Coinbase B20 tokens surfaces extra positions with a **bare** `token_ticker` (no `on`/`x` suffix): `chain: "robinhood"`, `protocol: "robinhood"` and `chain: "base"`, `protocol: "coinbase"` respectively. **Positions** read through their own 30s held-cells snapshot off the caller's own EOA on that chain (keyed off `eth_wallet`) — the 30s reconciler cache and the `is_cached` flag cover only the sol/eth cells, so this snapshot is independent of them — and that read happens for **any** `eth_wallet` when you send a valid `tik_` integrator key. **Send your integrator key on this call.** With a valid `tik_` key, positions are read for **any** `eth_wallet` you ask about. `X-API-Key` is OPTIONAL on `/portfolio`, so without it you are anonymous and only a wallet Treasures already knows returns positions — and your end-user wallets are not ones it knows until they have **traded** through us, so a wallet that merely holds (an airdrop, a transfer in) reads as empty. Send the key and that distinction disappears. For an ANONYMOUS caller the read only happens **for a wallet Treasures already knows on some chain**: an `eth_wallet` that is not in Treasures's own custody, is not a B2C wallet, and has no B2B ledger row anywhere gets an empty `positions` list for that venue with **no RPC and no snapshot access**, and is **not** flagged `partial`, since nothing was owed to an address with no record. **Idle cash is never gated this way** — it still reads live for an unknown wallet exactly as for a known one (below). For a known wallet, an RPC blip on either chain omits that venue's positions rather than failing the response — flagged `partial: true` (above), so an omitted row stays distinguishable from a wallet that holds none.

**BNB Smart Chain rows (56).** 56 positions are read the same way, off the same EOA and under the same integrator-key rule, but up to **three** cells share the chain: `chain: "bnb"` with `protocol` **one of `ondo`, `xstocks`, `bstocks`**. Read `protocol` there rather than deriving it from `chain`; `token_ticker` carries each issuer's suffix: `on`, `x` and `B` respectively. 56 positions and `usdc.bnb` are reported **even while the bnb trading venue is switched off for you**: a portfolio reports what a wallet holds.

Each venue's **idle cash** is read from the same EOA and reported alongside:

| Venue | Cash field | Asset |
|---|---|---|
| Robinhood Chain (4663) | `usdg.robinhood` | USDG — the 4663 base currency |
| Base (8453) | `usdc.base` | **Base-native USDC** (`0x8335…2913`) |
| Arbitrum (42161) | `usdc.arbitrum` | **Arbitrum-native USDC** — read the same way, from the caller's own 42161 EOA |
| BNB Smart Chain (56) | `usdc.bnb` | **Binance-Peg USDC** (`0x8AC7…d580d`): 18 decimals, and not a Circle deploy |
| BNB Smart Chain (56) | `usdt.bnb` | **BSC USDT** (`0x55d3…7955`): 18 decimals. Always present; `usdc.bnb` reports the Binance-Peg USDC the wallet holds |

> ⚠️ **`usdc.base`, `usdc.arbitrum` and `usdc.bnb` are different contracts from mainnet USDC.** `usdc` carries `sol`, `eth`, `base`, `arbitrum` **and `bnb`**; treat the five as separate balances on separate chains, never as one pooled figure. `usdc.bnb` is 18-decimal Binance-Peg USDC (BNB Smart Chain has no Circle-issued USDC at all), so converting it is a swap that costs real basis points, not a transfer. The values here are human-decimal strings, so the 18-dp scale never leaks into this field. `usdt.bnb`, when present, is one more separate balance: never pool it either.

A wallet holding only cash (no stock tokens yet) still shows it — **cash reads live regardless of whether the wallet is otherwise known to Treasures**. Cash serves from a 30s snapshot that a settled trade invalidates, so a post-trade read reflects the new balance rather than waiting out the TTL; a failed read is never cached. `"0"` when there is no `eth_wallet`, the venue lists no cells, or the chain read fails — a failed cash read is flagged `partial` on BNB Smart Chain only; elsewhere its `"0"` is indistinguishable from a real zero.

> Positions on both venues are read for **any** wallet when you send your integrator key, and otherwise for every wallet Treasures knows on any chain (snapshotted for 30 s and invalidated when a trade settles) — a token transferred into your wallet from outside shows exactly like one bought here (one timing difference: on a chain where the wallet held no stock tokens, a token transferred in can take up to 10 minutes to appear; a trade through this API still appears as soon as it settles). To an ANONYMOUS caller, an `eth_wallet` Treasures has never seen gets an empty `positions` list here and is not flagged `partial`, so it is indistinguishable from a wallet holding nothing — **send `X-API-Key` and that case disappears.** Idle cash on these venues always reads live, unaffected by either check.

Two caveats specific to the position cells:

- **Cost basis is on-chain-observed.** `tokens`/`shares` are exact (live `balanceOf`), and the `source=internal` P&L columns (`avg_entry_price_per_share`, `unrealized_pnl`, and `realized_pnl` on `/trades`) are realized from the **mined fill** — the same fidelity as `eth`, not a quote-time estimate. Both venues' trades are recorded, so their basis replays like the sol/eth cells.
- **Discoverable via `/stocks/tickers`.** Each venue's listing block (`address`, `share_multiplier`, `token_ticker`: bare on Robinhood and Coinbase, `<TICKER>B` on bStocks) and its entry in `available_chains` are surfaced by [`/stocks/tickers`](#get-stockstickers); `/stocks/prices` carries `onchain.robinhood` and `onchain.coinbase` price cells, plus `onchain.bstocks` where that venue is enabled for you — so these stocks are discovered and valued the same way as sol/eth. (Funding the venue is still your own: USDG onto 4663, USDC onto 8453, peg-USDC onto 56, or USDT for requests that send `bnb_base_asset: "usdt"` — see [`trading.md`](trading.md#robinhood), [`trading.md`](trading.md#base) and [`trading.md`](trading.md#bnb).) Note: listing does **not** imply tradeable — on Robinhood many listed names have little or no settlement liquidity (read `tradability`), on Base only minted-and-priceable tickers do, and on 56 many bStocks cells have no price at the execution venue at all (others → `no_routes`).

> **A held position is never hidden by a supply gate or a venue switch.** The Base and bStocks supply gates, and the bnb venue switch, can refuse to *open* a position, never to show or close one — so a held B20 or 56 token stays visible on `/portfolio` and sellable even if its listing stops quoting.

## `GET /trades?sol_wallet=...&eth_wallet=...&limit=50&offset=0&source=all|internal`

History for the wallet pair: Treasures-executed (`source: "internal"`) + reconciler-detected drift (`source: "external"` — transfers in/out, dividend rebases on xStocks-eth). Pass **either or both** wallets (same rule as `/portfolio`). `limit` 1–200 (default 50), `offset` 0–5000 (default 0). The `source` **query param** (default `all`) is a column toggle — it does **not** filter which rows return (don't confuse it with the per-row `source` field); `internal` populates the three P&L columns below.

```jsonc
{
  "trades": [{
    "trade_id": "trd_...",
    "source": "internal",
    "side": "buy" | "sell" | null,       // ALWAYS null for source=external (reconciler never classifies drift); buy/sell only on internal
    "ticker": "AAPL", "token_ticker": "AAPLon", "chain": "sol", "protocol": "ondo",
    "tx_hash": "...", "order_hash": null, // tx_hash/order_hash split — see trading.md; external rows: both null
    "tokens": "0.4988",                  // signed for source=external (negative = out)
    "shares": "0.4988",                  // same sign as tokens on source=external
    "usdc_amount": "100",                // null for source=external
    "usd_per_share": "200.48",           // null in source=all and on non-completed rows; settled execution price (usdc_amount / shares)
    "avg_entry_price_per_share": "180.00", // null in source=all; running internal cost basis per share at this row
    "realized_pnl": "10.24",             // null in source=all, on buys, and on external rows — see P&L below
    "submitted_at": 1730000000,
    "status": "completed" | "broadcast" | "failed" | "external"
  }],
  "next_offset": 50                      // number when more pages exist; null on the last page
}
```

> `/trades` uses its own status enum (`completed | broadcast | failed | external`) — it surfaces in-flight trades as `broadcast` directly rather than collapsing to `pending` like `/quote/{id}/status` does. Loop with `while (next_offset !== null)`.

Robinhood-Chain trades appear here too — `chain: "robinhood"`, `protocol: "robinhood"`, bare `token_ticker`, `tx_hash` = the settlement hash (in-flight rows carry `order_hash` instead) — but only once you submit them (`/trade/submit`); there is no reconciler to backfill an unsubmitted Robinhood trade (see the `/portfolio` note above).

Base trades behave identically — `chain: "base"`, `protocol: "coinbase"`, bare `token_ticker`, amounts in Base-native USDC — and carry the same submit-or-it-never-exists rule, for the same reason (no external-row reconciler on a single-cell venue).

BNB Smart Chain trades likewise: `chain: "bnb"`, `protocol` **one of `ondo` / `xstocks` / `bstocks`** (`token_ticker` carries the issuer's suffix: `on`, `x` or `B`), amounts in 18-decimal Binance-Peg USDC (18-decimal USDT for a trade that ran on USDT), same submit-or-it-never-exists rule. Because 56 carries three protocols, a row's cell is `(chain, protocol)`: grouping 56 rows by `chain` alone merges three different positions.

Backpack rows are the exception to "bare `token_ticker` means a single-cell venue": `chain: "sol"`, `protocol: "backpack"`, bare `token_ticker`. They are ordinary Solana cells, so they reconcile like `ondo`/`xstocks` on `sol`, `external` rows included, on `/trades` and `/portfolio` alike.

## `GET /settlements?limit=50&cursor=...` — your own settled trades, filterable

**Requires an integrator API key** (`X-API-Key`), and returns *only* trades submitted with that key
presented. This is the one endpoint a read-only `trk_` reporting key may call; a `tik_` general key
works too and returns the same rows. Unlike `/trades` (which is wallet-scoped and public), this is
**organisation-scoped** — it answers "what did my integration do", not "what happened to this wallet".

Three things that will otherwise surprise you:

1. **Send `X-API-Key` on `/trade/submit`.** A submit without it is attributed to nobody and will
   *never* appear here — there is no way to recover it afterwards.
2. **Settled fills only.** A trade shows up once it reaches `completed`. On every EVM venue
   (`eth`, `robinhood`, `base`) that is when the order fills, which can be minutes after you submitted. Until then
   the recorded amounts are quote-time estimates, so they're withheld rather than reported as fact —
   poll `/quote/{quote_id}/status` for in-flight legs.
3. **`has_more` is authoritative, not `data.length`.** A short page does *not* mean the end.
   Every amount, price and fee is **truncated, never rounded up**, so a figure here is always at or
   below the true value — safe to reconcile or re-spend against without a buffer.
4. **Re-scan a trailing ~2h window if your totals must be exact.** A few Solana trades are settled
   by a recovery job that records the on-chain block time, typically minutes earlier than when the
   row appeared — so they can land *behind* a cursor you already passed. `trade_id` is stable, so
   re-scanned rows deduplicate cleanly. ~2h covers normal operation but is not a guaranteed bound:
   a delayed recovery job backdates by as long as it was delayed, so back exact balances with a
   periodic wider re-scan.

```jsonc
{
  "data": [{
    "trade_id": "trd_01J8...",
    "status": "DONE",
    "side": "buy",
    "ticker": "NVDA",
    "protocol": "ondo",
    "chain": "sol",
    "from_address": "7xKX...",           // EVM addresses come back EIP-55 checksummed
    "to_address": "7xKX...",             // a swap returns output to the same wallet
    "recipient": "7xKX...",              // alias of to_address
    "timestamp": 1785340800,             // settlement time, unix seconds
    "tx_hash": "5Uf...",
    "token_out_address": "So1...",       // mirrors receiving.token.address
    "amount": "1500000000",              // raw base units, mirrors receiving.amount
    "amount_usd": "250.420000",          // string, like every money field; USDG on "robinhood", Base-native USDC on "base", USDT on a "bnb" trade that ran on USDT
    "shares": "1.500000000",
    "sending":   { "tx_hash": "5Uf...", "tx_link": "https://solscan.io/tx/5Uf...",
                   "chain": "sol", "timestamp": 1785340800,
                   "amount": "250420000",
                   "transfer_amount": "250420000",  // raw movement on this leg; see note below
                   "tokens": "250.420000",
                   "token": { "address": "EPjF...", "symbol": "USDC", "name": "USDC",
                              "price_usd": "1", "price_usd_per_share": null } },
    "receiving": { "tx_hash": "5Uf...", "tx_link": "https://solscan.io/tx/5Uf...",
                   "chain": "sol", "timestamp": 1785340800,
                   "amount": "1500000000",
                   "transfer_amount": "1500000000", // differs from amount only on xStocks/Ethereum
                   "tokens": "1.500000000",
                   "token": { "address": "So1...", "symbol": "NVDAon",
                              "name": "NVIDIA Corporation", "price_usd": "166.946666666666",
                              "price_usd_per_share": "166.946666666666" } },
    // dex_fee is the venue's take, net of ours. Absent (not 0) on trades settled before it was
    // recorded; a recorded 0 is emitted and means the venue charged no fee.
    // integrator_fee is YOUR fee on the trade, present only when it carried one — your payouts are
    // the sum of these entries, truncated exactly as shown here.
    "fee_costs": [{ "name": "treasures_fee", "percentage": "0.0025",
                    "amount_usd": "0.626050", "included": true },
                  { "name": "dex_fee", "percentage": "0.0010",
                    "amount_usd": "0.250420", "included": true },
                  { "name": "integrator_fee", "percentage": "0.0020",
                    "amount_usd": "0.500840", "included": true }]
  }],
  "next_cursor": "MjAyNi0wNy0zMFQx...",  // pass back as ?cursor= ; null on the last page
  "has_more": true
}
```

On a single-chain swap `sending` and `receiving` share one `tx_hash`, chain and timestamp; only the
token and amount differ. A sell quoted with [`payout_chain`](trading.md#payout-chain) is the exception:
`sending` is the sale on the entry's `chain` and `receiving` is the payout, its own transaction on the
chain the USDC landed on (the sale's own `chain` if the payout was returned there). The top-level
`chain` and `tx_hash` are the sale's, as on `/trades`; `token_out_address` and `amount` still mirror
`receiving`. Use `tokens` rather than assuming a decimal scale;
token precision is not part of the contract. Loop with `while (has_more)`, passing `next_cursor`.

`price_usd` is per *token*, matching `amount`/`tokens` on the same leg; `price_usd_per_share` is the
same fill priced per equity share. Prefer the per-share figure when comparing against a market or
tradfi reference — on the xStocks/Ethereum venue `price_usd` is a price per conserved internal unit
and matches no market quote. It is `null` on the stablecoin leg.

Each leg also carries `transfer_amount`: the raw figure the on-chain transfer moved, i.e. what a
block explorer renders. It equals `amount` everywhere except xStocks on Ethereum and BNB Smart Chain, whose token rebases
and emits *two* events — a standard `Transfer` (this field) and a shares-transfer event carrying
`amount`, the conserved internal unit. Both are on-chain; only the first is what an explorer shows,
so diffing `amount` against Etherscan reports a phantom mismatch of exactly the share multiplier.
Reconcile explorer movement on `transfer_amount`, equity on `shares`, internal accounting on
`amount`. A `null` means the trade settled before the field was recorded — unknown, not zero. Note
on the stablecoin leg, whether `fee_costs` is already netted out is venue-dependent — on a buy it is
the full spend; on an eth/Robinhood sell the venue skims from that leg so it already equals the wallet
credit; on a Solana sell the referral fee is a separate transfer so it sits above the credit. Treat it
as the raw movement on the leg and do not blanket-subtract `fee_costs` from it.

`token.address` is `null` in the rare case the catalog entry is unavailable; the trade is still
returned, because omitting a settled fill would understate your volume.

One user-facing sell can fan out across several venues, producing several entries with distinct
`trade_id`s and hashes — sum them rather than expecting one row per instruction. On a `400` with
`cursor: malformed`, restart from the first page instead of retrying the cursor.

### Filtering

Every filter is optional and they combine with AND. `chain`, `protocol` and `ticker` take a
comma-separated list, which is an OR *within* that one parameter:

```
GET /settlements?chain=sol,eth&ticker=AAPL,MSFT&side=buy&settled_from=1785412800&settled_to=1785499200
```

reads as "AAPL or MSFT, bought on Solana or Ethereum, settled in that 24-hour window".

`chain` accepts `sol` · `eth` · `robinhood` · `base` · `arbitrum` · `bnb`; `protocol` accepts `ondo` · `xstocks` ·
`robinhood` · `coinbase` · `reality` · `backpack` · `bstocks`. The two axes are ANDed, so an impossible pair (`?chain=base&protocol=ondo`)
is a valid request that simply matches nothing — it is not a `400`. `?chain=bnb&protocol=ondo` is **not**
impossible: 56 carries three protocols, so filtering it by `chain` alone spans three cells. These filters
always accept `bnb` / `bstocks`, whether or not the trading venue is currently open, so a historical row
stays queryable.

- **Repeating a parameter is not additive.** `?chain=sol&chain=eth` is read as `sol` alone — always
  use the comma form. Repeats within one list are fine (`?chain=sol,sol` is just `sol`).
- **Casing follows the response.** `ticker` is reported uppercase and is the one filter accepted in
  any case; it matches the response's `ticker` field, not the venue-suffixed `token.symbol`.
  `chain`, `protocol` and `side` are reported lowercase and matched exactly, so `?side=BUY` is a
  `400` — don't uppercase your whole query builder. EVM `token_out_address` values are
  case-insensitive; Solana addresses are base58 and case-sensitive.
- **`settled_from` / `settled_to` are Unix seconds and both inclusive.** They compare against the
  same `timestamp` each entry reports, so an entry whose `timestamp` equals `settled_to` is always
  included. An inverted range is a `400`.
- **`token_out_address` is side-aware**, because the field it filters is. Pass a stock token's
  address to get *buys* of that token; pass a base currency's address to get *sells* on that chain.
  **A base currency's address selects one chain, not "all sells"** — each chain has its own USDC
  contract (Solana `EPjF…Dt1v`, Ethereum `0xA0b8…eB48`, Base `0x8335…2913`, BNB Smart Chain
  `0x8AC7…d580d`), Robinhood Chain uses USDG, and BNB Smart Chain sells paid in USDT settle in
  USDT (`0x55d3…7955`; the peg address returns the sells paid in Binance-Peg USDC), so filtering on mainnet USDC returns Ethereum sells
  only. An address we don't carry returns
  an empty page, not an error.
- **A cursor belongs to the filters that produced it.** Keep the filter parameters identical for
  every page of a loop. Changing any of them returns `400` with `cursor: filters_changed` — start
  that new query from the first page. Changing `limit` mid-loop is fine.
- **`payout_id` / `payout_status` tie trades to your fee payouts.** Each `integrator_fee` entry in
  `fee_costs` carries `payout_id` — the payout it went out in, `null` while it's still owed.
  `?payout_id=ipo_…` lists exactly the trades a payout covered (their `integrator_fee.amount_usd`
  sums to its `amount_usd`); `?payout_status=unpaid` lists what you're owed now, summing exactly to
  `GET /payouts/accrued`; `processing` / `paid` follow the payout's own status. Only trades that
  carried an integrator fee match.
- **`channel` separates your API trades from your swap-widget trades.** `?channel=api` lists the
  trades made with your API key; `?channel=widget` the trades made through the Treasures swap widget
  embedded with your integrator ID. Without it you get both, as before. Your integrator ID is public
  once it is in a page, so a widget trade can come from a site you don't run: it still pays your
  widget fee to you and appears here with its wallet and transaction, like any other trade.

```jsonc
// paging a filtered query
let cursor = null;
do {
  const qs = new URLSearchParams({ chain: "sol", side: "buy", limit: "100" });
  if (cursor) qs.set("cursor", cursor);          // filters stay identical every page
  const page = await get(`/settlements?${qs}`);
  cursor = page.next_cursor;
} while (cursor);                                 // or drive it off has_more
```

## `/payouts` — your fee payouts

**Require your general `tik_` key** (a `trk_` reporting key is refused — reconcile through
`/settlements?payout_id=` with it instead). Scoped to your organisation; another organisation's
payout id is a `404`, the same as one that doesn't exist.

- `GET /payouts/accrued` → `{ amount_usd, trade_count, payout_chain, payout_address,
  previous_payout_address, payout_address_updated_at, payouts_enabled, minimum_usd, maximum_usd,
  next_eligible_at }` — what you're owed now, pooled across every chain (USDC, USDG and USDT 1:1), where it
  will be paid, and whether you can trigger a payout now. Only Treasures can set or change the payout
  address; `previous_payout_address` shows the last change so an unexpected one is visible to you.
- `POST /payouts` (empty body, **`Idempotency-Key` required**) pays out *everything* you're owed to
  your registered address. `202` → poll `GET /payouts/{payout_id}` until `paid` or `failed`. A repeated
  key returns the original payout whatever its status, so retry a `failed` one with a **new** key.
  Refusals: `409 payout_in_progress` (one at a time), `409 payout_cooldown` / `address_hold` (with
  `retry_after` and a `Retry-After` header), `409 payout_address_missing` (ask Treasures to register
  one), `409 nothing_to_pay`, `422 below_minimum` / `requires_review` (above
  `maximum_usd` Treasures pays on request), `503 payouts_unavailable` (paused — retry later).
- `/payouts` → `{ data: Payout[], next_cursor, has_more }`, newest first; page with `cursor`.
- `/payouts/{payoutId}` → one `Payout`: `{ payout_id, status, amount_usd, trade_count, chain,
  to_address, tx_hash, created_at, paid_at }`. `status` is `processing` · `paid` · `failed` (nothing
  was sent; the fees are owed to you again) · `cancelled` (withdrawn before sending). Times are unix
  seconds.

## Internal-only P&L

Passing `source=internal` to `/portfolio` or `/trades` computes cost basis from a replay of **completed internal trades only** — external (reconciler drift) and in-flight/failed rows are excluded. `realized_pnl` matches **[Hyperliquid's `closedPnl`](https://hyperliquid.gitbook.io/hyperliquid-docs/trading/entry-price-and-pnl)**:

- **Entry price** is the weighted average of your internal buys; a buy re-weights it, a sell leaves it unchanged.
- **Buys** carry `realized_pnl: null` (P&L is realized only when you close).
- **Sells** realize `(execution_price − avg_entry) × shares_closed`, **gross of fees** (fees are not subtracted, matching Hyperliquid's field).
- Selling more than you bought via Treasures (possible after depositing tokens from elsewhere) realizes only the covered portion; the excess realizes nothing.

To total realized P&L over a period, sum `realized_pnl` across the sell rows in the window (it's per-trade, not cumulative).
