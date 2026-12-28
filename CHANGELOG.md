# Changelog

Two skills ship from this repo, each with its own independent `metadata.version`:

- **`treasures-b2b-api`** — the public B2B API (discover tokenized stocks, quote, trade, bridge, read portfolio and history).
- **`treasures-wallet`** — delegated wallets (onboard, quote, async buys/sells, balances, API keys).

A skill's `metadata.version` is what the API's version gate reads. The **plugin** version
(`.claude-plugin/plugin.json`) tracks the bundle and moves on every published release.

**To update:** `npx skills add treasures-io/treasures-finance-agent-skills`, or in Claude Code
`/plugin marketplace update`. See the [README](README.md) for all install options.

Most releases are **additive on the request**: a caller on an older version keeps working unchanged.
Entries that need action from you are marked **⚠ Action**. Wallet `1.7.0` and `1.10.0` are the first
releases that can break an existing caller (a trade-only API key, an SMA wallet).

---

## 2026-12-28: b2b `1.31.0`

Describes the legs a BNB Smart Chain request returns when it resolves to USDT, and a wider `partial`
flag on `/portfolio` (`1.30.0`, which never shipped on its own). No field is added, removed or
renamed. A caller that does not send `bnb_base_asset: "usdt"` keeps trading BNB Smart Chain in
Binance-Peg USDC, with the same legs as before. One **⚠ Action** item:

- **If you send `bnb_base_asset: "usdt"`:** branch on each payload's `type`, not on `protocol`
  (below).

### treasures-b2b-api `1.30.0`: `partial` also covers BNB Smart Chain cash

- **`GET /portfolio` `partial` is also `true` when the BNB Smart Chain cash read failed.** `usdc.bnb`
  or `usdt.bnb` is then `"0"` without being a real zero. Cash on the other chains is not covered.
  Retry as you already do on `partial`.
- **Hong Kong xStocks are listed under their HKEX symbol** (`0700.HK`). The response shape is
  unchanged.

### treasures-b2b-api `1.31.0`: the legs of a USDT request on BNB Smart Chain

- **⚠ Action if you send `bnb_base_asset: "usdt"`.** Two leg shapes differ from a USDC request:
  - **`ondo`, buy or sell:** normally two `evm_legacy_tx` payloads (`approve`, then `swap`) that you
    sign and Treasures broadcasts, with `gasless: false`, gas in BNB and about 40 seconds to sign. It
    is the shape a `bstocks` leg already has. Under `execution: "user_operation"` it is one
    `evm_calls` payload. When that route has no usable price, the leg comes back as the gasless
    `evm_eip712_typed_data` order instead.
  - **`xstocks`:** still one gasless `evm_eip712_typed_data` order, but the payload carries
    `approval_spender`. The wallet's one-time allowance of the spent token goes to that contract, and
    the order lives about 192 seconds.
- **A transaction leg's `approve` grants exactly the amount the swap spends**, so it is on every
  such leg. Sign and return both payloads, in order.
- **`temporarily_unavailable` is now in the error reference** as a `no_routes` reason; the spec
  already listed it. Nothing about your order caused it: re-quote the same order after a short wait.
- A USDC request is unchanged.

---

## 2026-12-23: b2b `1.29.0`

Catches the published b2b skill up with the live API: `callGasLimit` headroom (`1.24.1`), European
listings (`1.25.0`), USDT on BNB Smart Chain (`1.26.0`), London listings quoted in pence (`1.27.0`),
and the `bnb_base_asset` choice between USDC and USDT (`1.28.0`, completed in `1.29.0`). `1.24.1` to
`1.28.0` never shipped on their own. Additive on the request: a `1.24.0` caller that sends none of the
new fields keeps trading BNB Smart Chain in Binance-Peg USDC, as before. Two **⚠ Action** items:

- **Strict response parsers:** `exchange` gains eleven European values, `/portfolio` always carries a
  new `usdt` block, and a bnb quote leg can carry `base_asset: "usdt"`. Parse these as open values.
- **Before the default moves to USDT** (partners get at least 14 days' notice): if you want BNB Smart
  Chain to stay on USDC afterwards, send `bnb_base_asset: "usdc"` (below).

### treasures-b2b-api `1.24.1`: leave headroom on `callGasLimit`

- **On a UserOperation leg, `swap_reverted` can also mean `callGasLimit` was too low.** The quote
  carries no gas figure; the gas a swap needs moves from block to block, and an op that runs out of
  gas is refused exactly like a price move, with nothing spent.
- **Set `callGasLimit` to about 1.5x your SDK's or paymaster's estimate.** If a fresh quote reverts
  again, raise it and re-sign. Guidance only: no field or behaviour changes.

### treasures-b2b-api `1.25.0`: European listings

- **⚠ Action if you model `exchange` as a closed enum.** `exchange` on `GET /stocks` and
  `GET /stocks/{ticker}` adds `LSE`, `XETRA`, `PAR`, `AMS`, `BRU`, `LIS`, `DUB`, `MIL`, `BME`, `HEL`
  and `VIE` (the `StockExchange` enum). Treat an unknown value as a new venue, not an error.
- **`data_delay` is per venue:** `realtime` for the US venues, `LSE` and `HEL`; `delayed_15m` for the
  others.
- **A European row quoted in euros carries a `tradfi` block in USD**, with `currency: "EUR"` and the
  euro price in `price_native`, the same fields a Hong Kong row already uses.
- US and Hong Kong responses are unchanged.

### treasures-b2b-api `1.26.0`: USDT on BNB Smart Chain

- **BNB Smart Chain can settle in USDT** (`0x55d398326f99059fF775485246999027B3197955`, 18 decimals)
  as well as Binance-Peg USDC. On a bnb leg that runs on USDT, `base_asset` is `"usdt"` and
  `amount_base` is in USDT.
- **USDT needs its own one-time approval on 56.** The peg-USDC allowance does not carry over. Read
  the spender from the quote's `approve`: most legs use the same settlement contract as before, and
  some buys approve a different router for the exact amount.
- **Trades, settlements and payouts:** a bnb trade that ran on USDT reports `amount_usd` in USDT,
  and `GET /settlements` pools USDC, USDG and USDT 1:1.

### treasures-b2b-api `1.27.0`: London listings quoted in pence

- **A London (`LSE`) row quoted in pence now carries a `tradfi` block**, where it was `null`:
  converted to USD, with `currency: "GBP"` and `price_native` in pounds, never pence. Its
  `analyst.target_price_usd` is always `null`.
- **Quotes on such a row are checked against that price**, so they can carry `off_reference` in place
  of `no_reference`, or be refused as `price_implausible`.

### treasures-b2b-api `1.28.0`: `bnb_base_asset: "usdc"`

- **`bnb_base_asset: "usdc"`** on `/quote/buy`, `/quote/sell`, `/quote/preview` and
  `POST /bridge/quote` keeps a request's bnb side in Binance-Peg USDC.

### treasures-b2b-api `1.29.0`: choose USDC or USDT on BNB Smart Chain

- **`bnb_base_asset` takes `"usdc"` or `"usdt"`** on `/quote/buy`, `/quote/sell`, `/quote/preview`,
  `POST /bridge/quote` and the `/signals-orders` bodies. It sets the stable the bnb side spends or
  receives. Send the same value on every call that belongs to one trade.
- **Omitted or `null` means the default, which is USDC today.** A caller that never sends the field
  keeps trading in Binance-Peg USDC.
- **The default will move to USDT**, announced to partners at least 14 days ahead. After that, send
  `"usdc"` to keep USDC. Send `"usdt"` now to opt in early.
- **Bridging into or out of bnb** moves the stable `bnb_base_asset` names: with `"usdt"`, a bridge
  quote delivers USDT on 56.
- **`/portfolio` always carries `usdt.bnb`**, your USDT cash on 56, next to `usdc.bnb`. They are
  separate balances: never pool them.

### Other additions in `1.29.0`

- **Typed-data legs with `approval_spender`.** An `evm_eip712_typed_data` leg may carry an
  `approval_spender`: approve it for the leg's input token once, then sign the typed data as usual.
  Such an order lives about 192 seconds. If a submit returns an indeterminate state, poll
  `/quote/{quote_id}/status` and never re-quote and submit again: the first order may still fill.
- **Submit checks on the bnb self-broadcast lane.** A refusal there stops the whole submit and
  nothing is sent: `400 incomplete_submit` (re-sign), `502 order_unexpected` (re-quote),
  `409 leg_already_submitted`, or `503 preflight_unavailable` (retry the same submit after
  `Retry-After`).
- **`too_many_open_orders`** (bnb only): the venue refused the order because the wallet already holds
  its limit of open orders. Nothing was traded; re-quote.

---

## 2026-12-04: b2b `1.24.0`

Five cost fields on cross-chain quotes and bridge quotes can now be `null`. No field is removed or
renamed, and no request changes.

### treasures-b2b-api `1.24.0`: a cross-chain cost can be `null` (unknown, not zero)

- **⚠ Action: parse five cost fields as nullable.** When a cross-chain hop cannot be valued in USD
  at quote time, these come back `null` together, where they were always numbers:
  - `swap_slippage_bps` and `total_bps`, and `swap_slippage_usdc` and `total_usdc`, on
    `cost_breakdown_*` of `POST /bridge/quote` and on `cross_chain_cost_*` of a cross-chain leg of
    `/quote/buy`, `/quote/sell` and `/quote/preview`;
  - `cost_breakdown_bps.price_impact_bps` on that cross-chain leg.
- **`null` means unknown, never zero.** Show the cost as unavailable. Do not add the remaining parts
  into a total of your own.
- **Gas and bridge fees are always numbers.** `gas_fee_*` and `bridge_fee_*` are unchanged.
- **The quote is still executable.** `estimated_amount_out_usdc` and a leg's estimated output are
  unaffected and stay the figures to act on.
- **This is rare.** Almost every quote carries all five as numbers, as before. A caller that reads
  these fields into a non-nullable number is the one that needs the change.

---

## 2026-11-25: b2b `1.23.1`

One timing change on `GET /portfolio`, and one new filter on `GET /settlements`. No field is removed
or renamed, so a `1.23.0` caller keeps working unchanged.

### treasures-b2b-api `1.23.1`: transferred-in tokens on an empty chain, and a settlements channel filter

- **A token transferred into an empty chain can take up to 10 minutes to appear on `/portfolio`.**
  `GET /portfolio` now re-reads a chain where a wallet holds no stock tokens every 10 minutes, where
  it re-read every 30 seconds. This covers Robinhood Chain, Base, Arbitrum and BNB Smart Chain.
  Solana and Ethereum are unchanged.
- **Trades through the API are not affected.** A buy appears as soon as it settles, on any chain. A
  wallet that already holds a stock token on a chain sees a transfer in within 30 seconds, as before.
- **Cash is unchanged.** `usdc` and `usdg` balances still refresh every 30 seconds.
- **If you show airdrops or transfers in**, expect up to 10 minutes before the first token appears on
  a chain where the wallet held nothing.
- **`channel` on `GET /settlements`.** `?channel=api` lists the trades made with your API key, and
  `?channel=widget` the trades made through the Treasures swap widget embedded with your integrator
  ID. Without it you get both, as before.

---

## 2026-11-18: b2b `1.23.0` (content update, version unchanged)

A spec-only refresh of the `1.23.0` skill: `openapi.yaml` now documents `chain: "bnb"` on the two
signals plan routes. The skill text does not cover those routes, so there is no `metadata.version`
bump and no gate signal fires: read this entry. Nothing changes for a caller that does not send
`chain: "bnb"`.

### treasures-b2b-api: BNB Smart Chain on the signals plan routes

- **`chain: "bnb"` on `POST /signals-orders/exit/plan` and `POST /signals-orders/rebalance/plan`.**
  The plan reads `eth_wallet`'s `ondo` and `xstocks` positions on BNB Smart Chain and its
  Binance-Peg USDC. The body takes `eth_wallet` and a proof carrying `eth_signature`, and refuses
  `sol_wallet`. New `SignalOrderChain` schema.
- **The inline routes stay Solana only.** `POST /signals-orders/exit` and
  `POST /signals-orders/rebalance` refuse `chain: "bnb"` with `400 invalid_request`. Quote each
  planned order yourself with `chain: "bnb"` and `protocol: ["ondo", "xstocks"]` (or your own
  `protocol` pin on an exit), and submit each on its own `POST /trade/submit`, never as a batch.
- **Always pin `protocol` on those quotes.** An unpinned `bnb` quote can route to bStocks, which the
  plan never reads: a name held as bStocks reads as `not_held` and is outside `nav_usdc`.
- **`approvals` on a bnb plan.** One row for USDC when the plan buys, then one per token a planned
  sell spends, each `{token, spender, approval_required}`. `true` means approve before submitting,
  `null` that the allowance could not be read. Advisory only: no approval is built. New
  `SignalOrderApproval` schema.
- **Venue floors on bnb.** `below_min_notional` uses the venue's floor per name ($10 for a name on
  xStocks alone, else $1) and also applies on `/exit/plan`. A scaled buy is held to its floor, so a
  small `amount_usdc` over many names can plan no buys, with no error.
- **New skip reason `price_unavailable`.** `SignalOrderSkipReason` gains it, on a bnb `/exit/plan`
  only: a held name with no price. If you model the skip reasons as a closed set and plan to send
  `chain: "bnb"`, add it.
- **No quote-call cap on bnb.** The 25-order cap applies; the 30 upstream quote calls do not.
- **`sol_wallet` is no longer listed as required** on the two plan request schemas, since a bnb body
  omits it. A Solana body still needs it; a body with neither `chain` nor `sol_wallet` is still
  `400 invalid_request`, with a different message.

---

## 2026-11-18: b2b `1.23.0`

A `priority: "speed"` sell can now come back on the gasless route instead of being refused, and the
stocks reads no longer serve a ticker that has no listing. The API has advertised `1.23.0` in
`X-Treasures-Skill-Latest` since 2026-11-17. One **⚠ Action** item, for callers that send
`priority: "speed"` on `/quote/sell`.

### treasures-b2b-api `1.23.0`: speed sells that fall back to the gasless route

- **⚠ Action: a speed sell can return a gasless leg.** When the speed route answers `no_routes` for
  a `robinhood` or `base` position on `/quote/sell`, that leg is now in `quotes[]` on its gasless
  route, with a new `speed_route_fallback` warning. Before, the position was absent from the quote
  or the whole quote was `422 no_routes`. The leg has `gasless: true` and one
  `evm_eip712_typed_data` payload (also when you sent `execution: "user_operation"`), and it settles
  in minutes, not one block. If your code assumes every leg of a speed quote is an `evm_signed_tx`,
  branch on `gasless` per leg.
- **`approval_needed` on that warning.** The warning carries `chain`, `protocol`,
  `reason: "no_routes"`, `approval_needed` and `approval_spender`. `true` means the order cannot
  fill until the wallet approves the stock token to `approval_spender`: the gasless route never
  bundles an approval, so send it yourself before `/trade/submit`, or the order is refused as
  `not_enough_balance_or_allowance` or expires unfilled. `false` means the allowance covers the
  sale, and `null` that it could not be read.
- **Buys are unchanged.** A `robinhood` or `base` buy the speed route cannot serve is still absent,
  with `speed_route_unavailable`.
- **`speed_route_unavailable` repeats less.** It is now sent once per `chain` and `reason` (once per
  `chain`/`protocol` pair for `no_speed_venue`, once in all for `disabled`).
- **A ticker with no listing is not served.** A ticker that no venue lists a token for (every token
  unminted, say) is left out of `/stocks`, `/stocks/tickers` and every other stocks read.
- **`extension` in the spec.** The typed-data payload schema documents an `extension` field. This
  API never sends it, so there is nothing to handle.

---

## 2026-11-04: wallet `1.10.0`

Catches the published `treasures-wallet` skill up from `1.4.0` to `1.10.0`. Versions `1.5.0` to
`1.10.0` went live on the API between 2026-10-14 and 2026-10-26 without a release here, so the API's
`X-Treasures-Skill-Latest` header named versions you could not install. Each version is listed below
so you can see what changed. Two **⚠ Action** items:

- **Trade-only API keys** can no longer poll their trades (`1.7.0`).
- **SMA wallets** are no longer an agent surface (`1.10.0`).

### treasures-wallet `1.5.0`: BNB Smart Chain and bStocks (2026-10-14)

- **`protocol: "bstocks"`** on `GET /wallets/:id/quotes` and `POST /wallets/:id/trades`. bStocks lists
  on BNB Smart Chain (56) only.
- **BNB Smart Chain has no `chain` value on this plane.** Its three cells (`ondo`, `xstocks` and
  `bstocks`) are reached by auto-routing: omit `chain`, and pin `protocol: "bstocks"` to force the
  bStocks cell (with `chain` set it is `400 invalid_request`).
- **A 56-routed quote echoes `chain: "ethereum"`**, so read `protocol` there. The job view and
  `/balances` report the real chain code `bnb`.
- **18-decimal base currency.** On BNB Smart Chain the base currency is 18-decimal Binance-Peg USDC.
  Read decimals per chain, never from the asset name, and never sum it with USDC on another chain.
- **Gas is BNB on 56**, not ETH. `/balances` `native` carries a `bnb` row.
- `/balances` can report `bnb` and `bstocks` values whether or not the venue is open, and a 56
  position you hold keeps reporting and still sells.

### treasures-wallet `1.6.0`: SMA wallets (2026-10-20)

- `GET /wallets/me` gains `sma_wallets[]`. Its main-wallet fields are `null` for an identity that
  holds only SMA wallets.
- This release also added an SMA mint option to onboarding sessions. `1.10.0` removed it again
  (below).

### treasures-wallet `1.7.0`: list a wallet's trades (2026-10-22)

- **New `GET /wallets/:id/trades`**: the wallet's trade jobs, keyset-paged (`limit`, `cursor`,
  `state`), returning `{data, next_cursor, has_more}`. Scope `quote`.
- **⚠ Action: the trade poll moved to scope `quote`.** `GET /wallets/:id/trades/:job_id` needs scope
  `quote` instead of `trade`. A default key holds both scopes and sees no change. A key created with
  `trade` only now gets `403 insufficient_scope` on the poll: create a key that holds both.

### treasures-wallet `1.8.0`: withdraw pins (2026-10-20)

- **Owner plane** (the agent's API key cannot call these): `PUT` and `GET /wallets/:id/withdraw-pins`
  set and read up to 4 EVM and 4 Solana destinations per wallet, plus optional per-transaction caps.
  A pin write must be owner-signed before it applies.
- **New withdrawal refusal codes** an agent may relay:
  - `destination_not_pinned` (422);
  - `withdraw_cap_exceeded` with `{cap: "per_tx"}` (422);
  - `pins_required` (400, `PUT` only);
  - `policies_stale` (409);
  - `withdraw_pins_unavailable` (503).

### treasures-wallet `1.9.0`: client dashboard reads (2026-10-22)

- Documents the existing reads a client dashboard needs, with no dedicated endpoint:
  - signer state, `GET /wallets/:id/delegation` (public);
  - keys, `GET /wallets/:id/api-keys` (owner);
  - policy state, `GET /wallets/:id/policy-migration/spec` (owner).
- This release also listed an SMA NAV read. `1.10.0` removed it from the skill.

### treasures-wallet `1.10.0`: SMA wallets leave the agent surface (2026-10-26)

- **⚠ Action, only if you used SMA wallets:**
  - an API key on an SMA wallet answers `404 wallet_not_found`;
  - the onboarding-session SMA mint option is gone: a mint body carrying `wallet` answers
    `410 sma_onboarding_retired`;
  - `sma_wallet_limit` leaves the error table, and `GET /wallets/:id/nav` is no longer part of the
    skill.
- A caller that never used an SMA wallet sees no change.

---

## 2026-11-04: b2b `1.22.1`

A size refusal now names its minimum even when some venues refused for another reason. Additive: a
`1.22.0` caller keeps working unchanged.

### treasures-b2b-api `1.22.1`: minimums on mixed refusals

- **`min_notional_usdc` on more `amount_too_small` refusals.** Whenever a `422 no_routes` has
  `reason: "amount_too_small"`, it now carries `min_notional_usdc` if any venue that refused for
  size has a known minimum above your order, even when other venues refused for another reason.
  Before, such a refusal could come back with the reason and no number. Applies to `/quote/buy`,
  `/quote/preview` and `/quote/sell`; on a sell it is a USDC value, never a share count.
- **The number covers only the venues that refused for size.** A venue refused for another reason,
  for example `insufficient_gas` on a Solana leg, still needs its own fix: an order at or above the
  minimum can reach the venues that refused for size, not that one.

## 2026-11-02: b2b `1.22.0`

A `422 no_routes` that used to come back bare now says why and names a minimum size where one is
known. A `priority: "speed"` refusal lists the listings it skipped, so you know a quote without
`priority` may succeed. Solana minimums are now measured with a quote bound to a wallet. Additive on
the request: a `1.21.0` caller keeps working, but see **⚠ Action** if you match `reason` or
`error_code` against a fixed list.

### treasures-b2b-api `1.22.0`: specific refusals and firm Solana minimums

- **⚠ Action: new `reason` values on `422 no_routes`.** If your client checks `reason` against a
  closed list, add them:
  - `no_market_maker_fill`: market makers declined the order at that size.
  - `insufficient_gas`: the wallet held too little SOL for fees, under 0.002 SOL (0.01 SOL when the
    trade opens a token account). Never on `quote_only`, `/quote/preview` or a request carrying
    `sol_fee_payer`.
  - `cross_chain_route_unavailable`: the cross-chain route a `priority: "speed"` buy needed could
    not be used.
- **A minimum from your own wallet.** A Solana refusal under a market maker's size may carry
  `min_notional_usdc` with the size a market maker quoted your wallet at refusal time. On
  `/quote/sell` it is a USDC value, never a share count.
- **Speed refusals name what they skipped.** A `priority: "speed"` buy or preview that ends in
  `422 no_routes` lists each listing speed never quotes (an `eth` or `bnb` gasless order, or Reality
  on `arbitrum`) in `warnings[]` as `speed_route_unavailable` with `reason: "no_speed_venue"`,
  `chain` and `protocol`. Re-quote without `priority` to reach them.
- **Speed never quotes a Solana leg your wallet cannot fund.** Under `priority: "speed"` a buy's
  `sol` leg is dropped when your `sol_wallet` reads short; when that leaves nothing and no other
  chain's wallet covers the amount, the refusal reads `insufficient_balance`. There is still no
  general USDC balance check on `/quote/buy`, and nothing is checked at `/trade/submit`.
- **⚠ Action: new Solana execution codes.** A failed same-chain `sol` leg now reports
  `market_maker_rejected` (the market maker refused the fill when the transaction was sent) or
  `not_landed` (the transaction was reported as not landing; a leg short of the token it spends also
  ends here), and keeps the reported signature on `tx_hash`. On `not_landed` with a `tx_hash`, check
  that transaction on chain before trading the same size again.
- **Firm Solana minimums.** `sol_min_trade_size_usd` on the `ondo`, `xstocks` and `backpack` blocks
  now comes, where a market maker fills the listing, from a quote bound to a wallet rather than a
  price-only preview. Expect higher minimums on many Solana xStocks listings, and none published
  where nothing filled. A Solana position worth less than its minimum may not be sellable there
  until topped up, so avoid partial sells that leave less than the minimum behind.

## 2026-10-28: b2b `1.21.0`

A wallet with no code on Robinhood Chain or Base can use `execution: "user_operation"` from its
first trade there: the quote is served, and that first UserOperation carries the wallet's EIP-7702
delegation. Additive: a `1.20.0` caller whose wallet is already delegated sees an unchanged API.

### treasures-b2b-api `1.21.0`: first-op delegation on the user-operation route

- **A wallet with no code is quoted.** Under `priority: "speed"` + `execution: "user_operation"`,
  `/quote/buy` and `/quote/sell` now serve a wallet that has never delegated on that chain.
  `400 wallet_not_delegated` (and the `speed_route_unavailable` reason of the same name) now means
  only a wallet delegated to code other than Modular Account v2.
- **`eip7702Auth` on that first op.** Send the wallet's signed EIP-7702 authorization beside the op
  as `user_operation.eip7702Auth` `{ address, chainId, nonce, r, s, yParity }`, spelled as your SDK's
  bundler call spells it (SDKs with a 7702 mode attach it on their own). It must name a Modular
  Account v2 delegate, carry the leg's `chain_id` (never `0`), be a low-s signature and be signed by
  `sender`; anything else is `invalid_signature`. It does not change the op hash. Omit it once the
  wallet is delegated. An authorization the chain skips (a stale `nonce`) leaves the wallet without
  code, and the op is refused as `swap_reverted`: re-quote and re-sign.
- **Robinhood Chain on this route.** The skill's pre-flight list no longer says Robinhood Chain is not
  served under `execution: "user_operation"`; it is, as the trading reference already said.

## 2026-10-26: b2b `1.20.0`

Catches the published b2b skill up with the live API: BNB Smart Chain (`1.18.0`), bridging between
any two chains (`1.19.0`), and SOL fees paid by a wallet you fund (`1.20.0`). `1.18.0` and `1.19.0`
never shipped on their own. The `openapi.yaml` published with the skill now also carries the
Signals API and `POST /trade/submit/batch`.
Additive on the request: a `1.17.0` caller that sends none of the new fields sees an unchanged API.
Three **⚠ Action** items:

- **Robinhood Chain approvals:** a gasless order there needs a one-time allowance to
  `0x5A705DE8982235a7fa45bB83dCaCf03a211389C7` (Robinhood Chain's own settlement contract, not the
  `0x1111…0a65` used elsewhere), sent with a little ETH on 4663. Earlier versions said none was needed.

- **Strict response parsers:** `chain: "bnb"` and `protocol: "bstocks"` can appear on held or routed
  rows, `/portfolio` `usdc` adds `arbitrum` and `bnb` keys, and every executable quote leg carries
  its own `expires_at`. Parse `chain` and `protocol` as open vocabularies (as `1.17.0` already said).
- **Echo `quotes[].quote_index`, never the array position.** A buy alternative that has already
  expired when the quote is built is dropped, so `quote_index` can skip a value. This was always the
  contract; a caller that indexed by position now gets the wrong leg.

### treasures-b2b-api `1.18.0`: BNB Smart Chain (56)

- **`chain: "bnb"`** on `/quote/buy`, `/quote/sell`, `/quote/preview` and the `/settlements`
  filters. 56 carries up to three issuers: `ondo` and `xstocks` (their third
  deployment) and **`protocol: "bstocks"`**, which lists on 56 alone. Read each leg's or position's
  `protocol`: on 56, `chain` alone does not name a cell. Quote `chain` and `preferred_chain` arrays
  now take up to six values, `protocol` arrays up to seven.
- **Not open to every caller yet.** While the venue is off for you, nothing about it reaches the
  wire: no `bnb_address` key, no `bstocks` block, no `bnb` in `available_chains`, and a `bnb` buy is
  `422 no_routes`. Selling is never gated: a 56 position you hold stays on `/portfolio` and quotes on
  `/quote/sell`.
- **Two signing models.** `ondo` and `xstocks` legs on 56 use the same sign-only, gasless model as
  `eth`, with one-time approvals paid in **BNB**, not ETH. A `bstocks` leg is a complete transaction
  at every priority (an `approve` first when one is due), broadcast by Treasures and paid in BNB; it
  is the one 56 cell served under `priority: "speed"`. `origin_chain` / `payout_chain` do not take 56.
- **The base currency is 18-decimal Binance-Peg USDC**, reported as `base_asset: "usdc"`. It is not
  Circle USDC and is not fungible with USDC on any other chain: never pool `usdc.bnb` with the rest.
- **Short signing window.** A `bnb` `ondo` / `xstocks` leg expires about 14 seconds after the quote (a
  `bstocks` leg about 40). Every executable
  leg now carries its own `quotes[].expires_at`; the top-level `expires_at` is still the earliest
  leg's, and `/trade/submit` enforces the deadline of the leg you signed (a sell signs every leg, so
  it is bound by the earliest).
- **Discovery.** `/stocks/tickers` and `/stocks` add `bnb_address` and `bnb_min_trade_size_usd` on the
  `ondo` and `xstocks` blocks and a `bstocks` block (`address`, `share_multiplier`, `token_ticker`
  `<TICKER>B`); `/stocks/prices` adds `onchain.bstocks`. Listing is a weak signal on 56: many bStocks
  tokens have no price at the execution venue and refuse with `422 no_routes` /
  `reason: "no_price_feed"`, so read `tradability` and `min_trade_size_usd` first.
- **`/portfolio`** reports 56 positions and `usdc.bnb` (and documents `usdc.arbitrum`), even while the
  trading venue is off for you.

### treasures-b2b-api `1.19.0`: bridge between any two chains

- **`/bridge/quote` takes any two distinct chains** among `sol`, `eth`, `robinhood`, `base`,
  `arbitrum` and `bnb`. Each side settles in that chain's base currency (USDG on `robinhood`,
  Binance-Peg USDC on `bnb`). `bnb` answers `400 unsupported_route` where BNB Smart Chain is not
  supported.
- **`sol_wallet` and `sol_signature` are optional** when neither side is `sol`: an eth-only
  ownership proof covers an EVM-to-EVM bridge.
- **`delivery: "submit"`** (optional; default `"self_broadcast"`, the response you already parse)
  quotes for the new **`POST /bridge/{bridge_quote_id}/submit`**. From `eth`, `base` or `arbitrum` you
  sign one `evm_permit_typed_data` payload (each of its one or two `signatures[]` items, in order): no
  approval, no ETH and no nonce. From `sol` you sign the
  transaction and Treasures broadcasts it. Other origins answer `400 unsupported_route` for now.
  Resubmitting the same body is safe for an hour.
- New refusals on `/submit`: `400 quote_not_submittable`, `400 signed_tx_mismatch`,
  `409 bridge_already_submitted`, `410 bridge_quote_expired`, `422 broadcast_rejected` and
  `502 broadcast_unavailable` (resubmit the same body; never sign a second deposit).
- **Funding a venue chain.** The Robinhood Chain, Base and BNB Smart Chain sections no longer call
  getting USDC there out-of-band: `/bridge/quote` reaches all three.

### treasures-b2b-api `1.20.0`: SOL fees paid by a wallet you fund (`sol_fee_payer`)

- **`sol_fee_payer`** on `/quote/buy` and `/quote/sell`: one fixed sol wallet you fund. A wallet
  holding almost no SOL (under about 0.003) is refused on `sol` with `422 no_routes`; with
  `sol_fee_payer`, each same-chain `sol` leg comes back either carrying `sol_fee_payer` (your wallet
  pays the fees and the rent of any token account the trade opens; the leg reads `gasless: false`
  with `estimated_gas_usd`) or as a market-maker fill without it (the maker pays the fee). Every
  `ondo` leg is a market-maker fill, so the field never pays for one: a first buy of an `ondo` token
  still needs about 0.01 SOL in the user's wallet for the new token account.
- **Sign a leg carrying `sol_fee_payer` as issued, with both keys**: the `sol_fee_payer` and the
  user's `sol_wallet`. Never recompile it.
- **Send it on sells as well as buys.** It covers only the quote it rides on: a wallet still under
  about 0.003 SOL is refused on the sell unless the sell carries it too. Once sent, a pool-filled leg
  is only ever the sponsored one, so keep the sponsor funded.
- Requires `sol_wallet` and must differ from it; refused (`400 invalid_request`) beside
  `quote_only: true` and on `/quote/preview`; screened like your wallets. Cross-chain `sol` legs are
  unchanged.

### Corrections and additions in `1.20.0`

- **⚠ Action, Robinhood Chain approvals.** A gasless order on Robinhood Chain needs a one-time
  ERC-20 allowance like every other EVM chain (USDG to buy, the stock token to sell), sent with a
  little ETH on 4663. Its spender is `0x5A705DE8982235a7fa45bB83dCaCf03a211389C7`, Robinhood
  Chain's own settlement contract, not the `0x1111…0a65` used elsewhere. Earlier versions said the
  venue needed no native float at all.
- **Arbitrum (Reality) section.** The live `chain: "arbitrum"` venue is now documented: Arbitrum-native
  USDC, approvals to `0x1111…0a65` on 42161, buys gated on the market week, no speed route, cross-chain leg,
  `origin_chain` or `payout_chain`.
- **Robinhood Chain liquidity.** No longer named as four fillable tickers: read `tradability` and
  `min_trade_size_usd` on the `robinhood` listing block.
- **bStocks on BNB Smart Chain** (not open yet). Earlier text called every 56 leg gasless and said 56
  had no speed route. A `bstocks` leg is a complete transaction paid in BNB at every priority, with a
  signing window of about 40 seconds.

### Spec: Signals API and batch submit

- `openapi.yaml` now carries the `Signals` tag (`/signals/strategies*` and `/signals-orders/*`,
  general integrator key required) and `POST /trade/submit/batch` (up to 25 submits in one request,
  integrator key required). Both were already live; neither changes the skill's own flows.

---

## 2026-10-26: b2b `1.17.0` (content update, version unchanged)

A documentation-only refresh of the `1.17.0` skill: the parameters below are already live on the
API, and the skill text now says so. No `metadata.version` bump, so no gate signal fires: read this
entry.

### treasures-b2b-api: search, sort and paging on `GET /stocks`

- Four optional query parameters: `q` (case-insensitive substring of the ticker, the name or any
  venue's `token_ticker`, 1 to 100 characters), `sort` (`market_cap`, `volume_1d`, `change_24h`,
  `price`, `pe` or `ticker`; a stock missing the metric sorts last), `order` (`asc` or `desc`) and
  `page` (1-based, 25 rows a page). New `StockSortKey` schema.
- Only `page` changes the response shape: it adds `page`, `next_page` (`null` on the last page) and
  `total`. Without any of the four, the response is the whole catalog, as before.
- These four are the only query parameters `/stocks` takes; any other is still
  `400 invalid_request`.

---

## 2026-10-06: b2b `1.17.0`, wallet `1.4.0`

Adds Backpack Securities tokenized stocks as a third stock protocol on Solana, in both skills, and
an optional `origin_chain` on b2b buy quotes and previews. Additive on the request. Two
**⚠ Action** items:

- **Strict response parsers:** `backpack` can appear as a `protocol` or `issuer` on response rows for
  any wallet that holds the tokens, whatever skill version you run. Both skills now state that
  `chain`, `protocol` and `issuer` are open vocabularies: never fail a parse on an unlisted value.
- **Unpinned Solana buys widen:** while the venue is offered, a request that names no `protocol` can
  now route to a listed Backpack cell. To keep the old routing, send `protocol` as an array of the
  protocols you want.

### treasures-b2b-api `1.17.0`: Backpack, a third stock protocol on Solana

- **`protocol: "backpack"`** on `/quote/buy`, `/quote/sell` and `/quote/preview`, alone or in a
  `protocol` array (arrays now take one to six values). Solana only: it pairs with `chain: "sol"`,
  and there is no Ethereum cell.
- **Co-ranked, not opt-in.** An unpinned Solana buy ranks a listed `backpack` cell against `ondo`
  and `xstocks`, and an unpinned sell fills from a held `backpack` position like any other.
- **Discovery.** `/stocks` and `/stocks/tickers` gain an optional `backpack` listing block
  (`BackpackListing`: the `ondo`/`xstocks` shape, `eth_address` always `null`). The key is absent,
  not `null`, while the venue is not offered, and a cell is listed only once its token has supply.
  `/stocks/{ticker}` lists a `backpack` entry in `listings[]` on the same terms. `/stocks/prices`
  carries no `onchain.backpack`: compare a Backpack leg against `tradfi`.
- **Bare `token_ticker`.** Backpack positions report the plain stock symbol (`"MU"`, no suffix) on
  `/portfolio`, `/trades` and `/settlements`, with `protocol: "backpack"` and `chain: "sol"`. A bare
  symbol no longer implies a single-cell venue: branch on `protocol` and `chain`.
- **Cross-chain, like `sol/xstocks`.** Under `priority: "speed"`, a `sol/backpack` cell you are not
  funded for on Solana can be bought from your USDC on another chain as one leg (marked by
  `origin_chain`), and a held Backpack position sells cross-chain with `payout_chain`.
- New refusal: `422 no_routes` on a buy pinned to a `backpack` cell that is not listed.
- `/settlements` filters list every value: `chain` adds `arbitrum`, `protocol` adds `reality` and
  `backpack`.
- `SettlementFeeCost.amount_usd`: the note on which recorded notionals are already net of the fee
  now includes a Solana buy.

### treasures-b2b-api `1.17.0`: rank by where your money is (`origin_chain`)

- **`origin_chain`** (`sol`, `eth`, `robinhood` or `base`) on `/quote/buy` and `/quote/preview`
  names the chain the stable you will pay with sits on. Optional: omit it for today's behaviour
  exactly. `/quote/sell` rejects it as an unknown field.
- **Default route: ranking only.** Every leg on another chain ranks as if it also paid the measured
  cost of moving your money there, so `quotes[0]` is the cheapest leg for money held on that chain.
  No leg is added, dropped or repriced, and a leg on another chain is still a same-chain leg: fund
  that chain (for example through `/bridge/quote`) before you submit it. The transfer cost excludes
  the gas you pay to send the transfer, which matters most on `eth`.
- **Under `priority: "speed"` it also picks the origin.** A cross-chain leg spends only from
  `origin_chain`, so its `origin_chain` field always equals the value you sent. A cell already
  funded on its own chain still trades there; if `origin_chain` does not cover the amount, no
  cross-chain leg is offered.
- **`/quote/preview`** reads no balance, so under `"speed"` it prices as if the whole amount sits on
  `origin_chain` (`sol` when you omit it, as before).
- New refusal: `400 invalid_request` (`origin_chain "eth" requires eth_wallet`) when `/quote/buy`
  names an `origin_chain` whose wallet the request does not carry.

### treasures-wallet `1.4.0`: Backpack on the wallet API

- **`protocol: "backpack"`** on `GET /wallets/:id/quotes` and `POST /wallets/:id/trades`. Solana
  only: pair it with `chain: "solana"` or omit `chain`; with `ethereum` it is `400 invalid_request`.
- An unpinned buy resolves across `{solana, ethereum} × {ondo, xstocks}` plus `solana × backpack`
  when that venue lists the asset. A sell fans out across every venue the wallet holds, Backpack
  included.
- **`/balances`:** `issuer` adds `backpack` and `reality`, `chain` and `native` add `arbitrum`, and
  `needs_funding` is true only when every `native` entry is zero. Only `sol`/`eth` positions with
  issuer `ondo`, `xstocks` or `backpack` trade on this plane; the rest are reported for
  completeness. A Backpack position carries the bare ticker as its token symbol on the reads routes.

---

## 2026-09-29: b2b `1.16.0`

Folds in b2b `1.15.0`, which did not ship standalone, and publishes integrator fees and payouts for
the first time. Additive on the request: a caller that sends none of the new fields gets the same
routing it got on `1.14.0`. The one **⚠ Action** is for strict response parsers.

### treasures-b2b-api `1.16.0`: sell and receive USDC on another chain

- **`payout_chain` on `POST /quote/sell`** (`"sol"`, `"eth"` or `"base"`; absent or `null` keeps the
  old behaviour). The sale's USDC lands on that chain, in your own wallet there. A `sol/xstocks`,
  `base/coinbase` or `eth/ondo` position held on another chain sells cross-chain as **one leg**,
  marked by `payout_chain` on the leg, whatever the `priority`. A position that cannot pay out there
  is left out with a `cross_chain_route_unavailable` warning; it is never sold on its own chain
  instead. Sell-only: `/quote/buy` and `/quote/preview` answer `400 invalid_request`.
- **You fund the gas on a cross-chain sell leg**, on the position's own chain (`gasless: false`
  whatever the `priority`), unless you send `execution: "user_operation"`, where your paymaster pays. On `eth` / `base` it is always two `evm_signed_tx` payloads, an exact-amount
  `approve` then a `role: "deposit"`; under `execution: "user_operation"` it is one `evm_calls`
  payload holding the same two calls; on `sol` it is a `solana_versioned_tx` that uses
  address-lookup tables.
- **`/quote/{quote_id}/status` legs** gain `payout_chain` and `payout_tx_hash`. On `completed`,
  `payout_chain` names where the USDC actually landed, which is the sale's own chain if the payout
  was returned there.
- **`/settlements`** reports such a sale as two transactions: the sale (`sending`) and the payout
  (`receiving`).
- New refusals: `400 invalid_request` with a `payout_chain: ` message prefix (the payout wallet is
  missing, or nothing in scope can pay out there), and `422 no_routes` with
  `reason: "payout_route_unavailable"`.
- `/quote/{quote_id}/status` asks for `poll_after_ms: 3250` (was `10250`) when only gasless or
  Solana legs remain; their upstream status now syncs every 3 s.
- `/settlements` `dex_fee` on a speed-route leg the server broadcast is measured from the settled
  transaction rather than taken from the quote.

### treasures-b2b-api `1.16.0`: integrator fees and payouts (integrator key required)

- **`integrator_fee_bps` on `/quote/buy`, `/quote/sell` and `/quote/preview`**: your own fee on the
  quote, in net bps, overriding the default Treasures configured for your key, up to your ceiling.
  Omit it to use the default. It is stacked into the same on-wire fee as Treasures' and already
  reflected in `estimated_output_*`; on Solana the venue keeps half of that fee, so the trader is
  charged twice the figure for you to net it.
- Every quote leg reports **`cost_breakdown_bps.integrator_fee_bps`** (`0` on an anonymous quote).
- **A quote carrying your fee must be submitted with the key that quoted it**: anything else is
  `403 quote_integrator_mismatch` and nothing is broadcast. Zero-fee quotes are unaffected.
- New refusals: `400 invalid_integrator_fee` (above your ceiling, or a venue cannot carry it; `reason`
  says which), `400 integrator_fee_requires_api_key`, and `503 integrator_fee_misconfigured`.
- **`/settlements`** gains an `integrator_fee` entry in `fee_costs`, carrying the `payout_id` it went
  out in, and two filters: `payout_id` and `payout_status` (`unpaid` / `processing` / `paid`).
- **Payouts**, general `tik_` key only: `GET /payouts/accrued` (what you are owed now, where it will
  be paid, the limits and `next_eligible_at`), `POST /payouts` (claim everything owed to your
  registered address; empty body, `Idempotency-Key` required), `GET /payouts` and
  `GET /payouts/{payoutId}`. The payout address is set by Treasures only. Refusals include
  `409 payout_in_progress` / `payout_cooldown` / `address_hold` / `payout_address_missing` /
  `nothing_to_pay`, `422 below_minimum` / `requires_review` and `503 payouts_unavailable`.

### treasures-b2b-api `1.15.0`: cross-chain buy legs under `priority:"speed"`

- Under `priority: "speed"`, `/quote/buy` and `/quote/preview` may quote a cell you are **not
  funded on** as a cross-chain leg instead of dropping it: one signature set moves your stable off
  its origin chain and into the destination stock. The leg carries **`origin_chain`** (present only
  on this kind of leg; `chain` stays the destination), `cross_chain_cost_bps` /
  `cross_chain_cost_usdc`, and `base_asset` / `amount_base` in the **origin's** currency.
- **⚠ Action (strict response parsers only):** `cost_breakdown_bps.dex_swap_fee_bps` is now
  nullable. It is `null` only on a cross-chain leg (a `"speed"` buy, or a `payout_chain` sell from
  `1.16.0`), so a caller that sends neither never sees it.
- `chain: ["eth"]` with `"speed"` on `/quote/buy` and `/quote/preview` is no longer an
  unconditional `400`: it returns a cross-chain leg or `422 no_routes`. On `/quote/sell` it is still
  `400 invalid_request`, unless `payout_chain` names another chain.
- Signing: an EVM-origin leg may carry a `role: "deposit"` payload whose paired `approve` is
  **exact-amount**; a sol-origin leg names your own sol wallet as fee payer; an `evm_calls` payload
  may carry `chain_id: 1`.
- New `warnings[]`: `cross_chain_route_unavailable` and `cross_chain_price_deviation` (advisory,
  never a refusal). New per-leg `error_code`s: `refunded`, `deposit_reverted`,
  `delivered_other_currency`, `cross_chain_unsettled` (**do not re-quote**, it may still settle),
  and a per-leg `quote_stale`. `422 no_routes` may carry `reason: "cross_chain_wallet_missing"`:
  the buy could only be served cross-chain from a chain whose wallet you did not send.
- Enums widen for an upcoming venue: `Chain` gains `arbitrum` and `Protocol` gains `reality`, and
  `/stocks` / `/stocks/tickers` gain a `reality` listings block that is `null` until the venue
  opens.
- `/stocks/{ticker}` `onchain.*`: a venue whose on-chain price sits more than 1.5x from the tradfi
  price reads `share_price_usd: null` (volume is still reported).

---

## 2026-09-19 — b2b `1.14.0` (content update, version unchanged)

A documentation-only refresh of the `1.14.0` skill: the API contract below was already live, the
skill text now says so. No `metadata.version` bump, so no gate signal fires — read this entry.

### treasures-b2b-api — `portfolio_busy` and the rewritten rate limits

- **`GET /portfolio` can now answer `503 portfolio_busy`** with a `Retry-After` header
  (delta-seconds). It means the server is already computing as many fresh snapshots as it safely
  can and yours was not cached. Sleep `Retry-After` and retry the same request; a cached snapshot
  is never refused. The `apiFetch` helper's transient-error branch is the right place to handle it.
- **Rate limits, restated.** Anonymous `/portfolio` calls have their own per-IP row (600/min). With
  a general `tik_` key, `/portfolio` is not bucketed by IP at all: your organisation bucket is the
  bound, sized for one request every 5 s per active end-user. The blanket per-IP ceiling across all
  endpoints is now set per environment (always at or above the per-endpoint rows) and no longer
  covers `/portfolio`. `/trades` keeps 60/min.
- **`/portfolio` snapshots refresh on a 30 s cadence** (`as_of`, `is_cached`). Polling faster
  returns the same snapshot.
- **Not included:** the backend spec already carries integrator-fee fields (`integrator_fee_bps`
  and its error codes). They were left out of this publication and ship in `1.16.0`, above.

## 2026-09-11 — b2b `1.14.0`

Folds in b2b `1.11.0`, `1.12.0` and `1.13.0`, none of which shipped standalone. Every item is
additive on the request unless marked **⚠ Action**; the only actions are inside `priority:"speed"`,
a shape that first appeared in `1.11.0`.

### treasures-b2b-api `1.14.0` — `/portfolio` reads any wallet with your key

- **⚠ Action — send your `tik_` key on `GET /portfolio`.** Positions on the two single-cell venues
  (Robinhood Chain 4663, Base 8453) are read for **any** `eth_wallet` when a verified general key is
  presented. Without it, only a wallet Treasures already has a row for is read, and an end-user
  wallet that merely *holds* a token (an airdrop, a transfer in) comes back with an empty
  `positions` list and is not flagged `partial`. Anonymous calls are byte-identical to before; cash
  (`usdc.base`, `usdg.robinhood`) was never gated either way.

### treasures-b2b-api `1.13.0` — sponsored user-operation lane

- Optional `execution` request field on `/quote/buy`, `/quote/sell` and `/quote/preview`:
  `"transaction"` (the default, byte-identical to `1.12.0`) or `"user_operation"`. Only meaningful
  with `priority:"speed"`; sending it alone is `400 invalid_request`.
- Under `"user_operation"` a `base` speed leg returns **one `evm_calls` signable payload** instead
  of a signed-transaction pair. Pack it into a sponsored ERC-4337 UserOperation from an
  EIP-7702-delegated (Modular Account v2) wallet, sign, and submit as `evm_user_operation`. The leg
  is then `gasless: true` with `estimated_gas_usd: "0"`; there is no nonce to collide on.
- New response keys: `user_op_hash` on submit results and `/status` legs (`null` elsewhere). New
  refusals on that lane only: `sponsorship_rejected`, `wallet_not_delegated`. `robinhood` is not
  served on this lane yet.

### treasures-b2b-api `1.12.0` — speed route hardened (actions only if you send `priority:"speed"`)

- **⚠ Action — `role` is now required on every `SignableEvmTx`** (`"approve"` or `"swap"`), and a
  speed leg on an unapproved wallet returns **two payloads** with consecutive nonces: sign and
  return both, in the order issued. Signing only `[0]` is `incomplete_submit`; reordering on a
  replay is `leg_already_submitted`. The bundled approve grants the router an unlimited
  (`max-uint256`) allowance on the token being spent, so surface that consent to the user.
- **⚠ Action — `approval_spender` is nullable** on the speed route (the approve rides inside the
  quote). `allowance_required` left both the `no_routes` reason enum and the
  `speed_route_unavailable` reason list; a client that branched on it can drop that branch.
- **`priority:"speed"` is a filter, not a preference.** `eth` is never quoted under it; a one-element
  `chain:"eth"` (or `["eth"]`) with speed is `400 invalid_request`; a `robinhood`/`base` leg the
  speed route cannot serve is **absent** from `quotes[]` with a `speed_route_unavailable` warning,
  never handed back on its relayed route.
- `approve_failed` on a pair means the approve reverted or did not land in 10 min and the swap was
  never sent (`tx_hash` is `null`). Re-quote.

### treasures-b2b-api `1.11.0` — routing controls, preview, ticker details

- `protocol` on the quote routes accepts an array (1–4, unique: restrict the auto-route to a
  protocol subset, exactly as `chain` already did). New `preferred_chain`: a preference, not a
  pin. The leg on that chain becomes `quote_index: 0` when the plan has one; nothing is added or
  dropped, and naming a chain outside a sent `chain` set is `400 invalid_request`.
- **`priority:"speed"`** asks for the speed route on `robinhood` and `base`: a single on-chain swap
  that settles in one block, returned as a complete unsigned transaction you sign and Treasures
  broadcasts against **your** native gas on that chain. Absent or `null` is unchanged routing.
- New response keys on every leg: `gasless` (who pays this leg's gas) and `estimated_gas_usd`
  (speed-route legs only; `null` with a `speed_route_unpriced_gas` warning when no USD gas price was
  available). New drop reason `speed_route_unavailable`; new submit refusals `insufficient_native_gas`,
  `nonce_conflict`.
- **Two new routes, both `tik_` key required:** `POST /quote/preview` (wallet-less price preview:
  the buy-quote legs minus `quote_id`, `expires_at`, `signable_payloads` and `warnings_ack_token`;
  nothing persisted; capped at 1,000,000 USDC; a route-wide shared rate ceiling, so honour
  `Retry-After`) and `GET /stocks/{ticker}` (profile, listings, tradfi snapshot, extended hours,
  market session, analyst consensus and grades, next earnings, latest news; every block best-effort
  and `null` on its own; cached 60 s; no `onchain` block).

## 2026-09-02 — b2b `1.10.0`, wallet `1.3.0`

Published together. Folds in b2b `1.7.0`, `1.8.0` and `1.9.0`, and wallet `1.2.0`, none of which
shipped standalone.

### treasures-wallet `1.3.0` — withdrawals are no longer size-capped

- `POST /wallets/:id/withdrawals` **no longer enforces a per-transaction or rolling-24h size cap.**
  `422 withdraw_cap_exceeded` (with `cap: per_tx|daily`) and `503 withdraw_cap_unavailable` are gone
  — if you branch on either, that code is now unreachable and can be removed.
- `422 unsupported_withdrawal` remains, for an asset/chain pairing the wallet cannot withdraw.
- Nothing else about the endpoint changes: it still returns an **unsigned** transaction for the owner
  to sign client-side.

### treasures-wallet `1.2.0` — the sell contract, corrected

- **⚠ Action — a sell returns N legs, not one job. If you built a sell flow from `1.0.1` or `1.1.0`,
  it is mis-parsing every sell.** Those releases said the server "does NOT split" a sell, told you to
  reproduce a greedy split client-side, and documented `job_id` at the top level of the `202`. That
  stopped being true on 2026-07-18. The server has since planned and executed the split itself:

  ```json
  { "order_status": "pending",
    "legs": [ { "job_id": "job_s0", "chain": "sol", "protocol": "ondo",     ... },
              { "job_id": "job_s1", "chain": "eth", "protocol": "xstocks", ... } ] }
  ```

  Read `job_id` from each `legs[]` entry and poll them all — legs settle at different speeds, so the
  order is not done when the first one lands. A **buy** keeps the flat top-level shape; branch on the
  `side` you sent, not on inspecting the body. `order_status` is `pending` while any leg is
  non-terminal, else `confirmed` / `partially_filled` / `failed`, and it is a submit-time snapshot —
  re-derive it from the polled legs. `partially_filled` is a real outcome, not an error.
- **Delete the client-side greedy-split helper.** One `POST /trades` with one `Idempotency-Key`
  replaces it. Pinning `chain`+`protocol` still narrows to a single venue and still `422`s
  `quote_unavailable` if that cell holds less than the requested size.
- **The skill now sends `X-Treasures-Skill` / `X-Treasures-Skill-Version`,** so wallet agents enrol
  in the version gate for the first time — deprecation warnings while the skill ages, and a clean
  `426` with upgrade instructions instead of a silent break. Nothing is gated today.

### treasures-b2b-api `1.10.0` — update notifications

- Reads the new **`X-Treasures-Skill-Latest`** response header and tells you once when a newer skill
  exists, pointing here. Informational only: it never blocks, retries, or changes a trade decision.
  Both skills read it, and the wallet skill does so without needing to enrol in the gate.
- `Sunset` may now be **absent** on a deprecation. The deprecation still stands; it simply has no
  published deadline yet. `Link` always carries the upgrade pointer, so follow that regardless.

### treasures-b2b-api `1.9.0` — foreign listings, exchange axis, two-tier quote guardrail

- **Non-US listings are first-class.** Read surfaces carry `currency` and `price_native` beside the
  USD figure. Hong Kong (HKEX) listings resolve today.
- **`exchange` browse axis** on the listing endpoints — filter the catalog by listing venue.
- **Exchange-keyed market sessions.** Sessions follow the listing's own venue: the HKEX lunch break,
  venue-local weekends, and forward-looking holiday calendars per exchange.
- **A warned quote now returns instead of refusing.** Quotes that previously failed closed on a
  missing or stale reference price now come back carrying `warnings[]` and a `warnings_ack_token`.
  Echo the token back on submit to trade on a warned quote. Absent token → the quote proceeds with
  no consent recorded; a present-but-mismatched token is rejected `422`.
- **New warn reason `no_settlements`** — the venue quotes normally but no on-chain settlement has
  been observed for it. Advisory: it never hides or blocks a listing.
- **⚠ Action — two fields that were published as non-nullable can now be `null`.** Both are on the
  B2B surface and both were declared required and non-nullable in the `1.6.0` OpenAPI, so a client
  that modelled them from the published spec was following our documentation. Guard both before
  parsing:
  - `tradfi_reference` on a quote response. An asset with no reference price to check against used
    to be refused outright with `422 reference_unavailable`; it is now priced, returned on a `200`
    with `tradfi_reference: null`, and disclosed as a `no_reference` entry in `warnings[]`. The
    field is still published, so a client that models it does not break — but do not build a flow
    around always receiving a value. `premium_vs_anchor_pct` is omitted when it is null.
  - `market_cap_usd` on the tradfi block — a foreign line or a fund can quote without one rather
    than dropping the whole block.

  Neither field gates or prices a trade. Nothing else in this release loosens a published type.
- **⚠ Action — ticker charset widened** to `^[A-Z0-9][A-Z0-9.]{0,9}$` so HKEX board codes (`700` =
  Tencent) parse. If you validate tickers client-side with a letter-leading pattern, widen it or you
  will reject valid symbols.

### treasures-b2b-api `1.8.0` — `chain` accepts a set

- `POST /quote/buy` and `POST /quote/sell` take `chain` as a single chain (a pin, as before) **or**
  an array of 1–4 unique chains, auto-routing within that subset only — at most one leg per chain.
- `["sol"]` is exactly equivalent to `"sol"`. A member the ticker has no listing on is dropped. An
  empty intersection returns `422 no_routes`.
- `null` or omitted is unchanged: every chain the ticker lists.

### treasures-b2b-api `1.7.0` — tradability advisories

- `tradability`, `warn_reason` and `thin_since` on quote legs, list surfaces and portfolio positions.
- A listing can price normally and still be warned — check the fields before submitting rather than
  inferring health from a successful quote.
- `warn_reason` is an **open vocabulary**. Treat a value you don't recognize as "warned, reason
  unknown", never as an error.
- Ticker-grain `tradability` warns when *every* measured venue for that ticker warns.

### treasures-wallet `1.1.0` — sell preview shape, advisories

- **⚠ Action — the sell preview's real shape is documented for the first time.**
  `GET /wallets/:id/quotes` on a **sell** returns
  `{side, asset, route_type, legs:[{chain, protocol, shares_consumed, max_amount_in, min_amount_out}]}`
  — one entry per listing the sell draws from. A **buy** keeps the flat top-level shape. If you were
  reading `max_amount_in` off the top level of a sell preview, read it off `legs[]` instead.
- `tradability` / `warn_reason` / `thin_since` on buy previews (top level, for the resolved listing),
  on each sell `legs[]` entry (side-neutral reasons only), and on `/portfolio` positions.
- **New behavior #7** — read the preview's tradability before every trade, with a per-reason action
  table in [`references/endpoints.md`](skills/treasures-wallet/references/endpoints.md#tradability).
  Advisories never make a holding unsellable.

---

## 2026-08-25 — b2b `1.6.0`, wallet `1.0.1`

### treasures-b2b-api `1.6.0` — Base holdings on `/portfolio` (corrective)

- **⚠ Action — this retracts guidance from `1.5.0`.** `1.5.0` said Base holdings are *not* on
  `/portfolio` and told you to read them from your own 8453 RPC. They are now reported there,
  including `usdc.base`. **If you followed the `1.5.0` instruction, stop** — reading both and summing
  them double-counts your Base position.

### treasures-b2b-api `1.5.0` — Coinbase B20 venue on Base

- New venue: `chain: "base"` with `protocol: "coinbase"`. Opt-in and chain-pinned — a caller that
  never asks for Base sees an identical API.

### treasures-b2b-api `1.4.0` — `GET /settlements` filters

- Optional query filters on the settlements ledger. Additive on the request: send none and you get
  the unfiltered ledger you already expected.
- **⚠ Action — the settlements cursor changed shape.** It gained a filter fingerprint and is parsed
  by exact arity. A cursor issued by `1.3.0` that you are mid-loop on returns `400 cursor: malformed`;
  restart that pagination from page 1. Cursors live seconds, so this only bites an in-flight loop.

### treasures-b2b-api `1.3.0` — `GET /settlements`

- New endpoint: the settlement ledger. Purely additive.

### treasures-wallet `1.0.1`

- Resync alongside b2b `1.6.0` — Base venue reflected on `/portfolio`.

---

## 2026-07-11 — b2b `1.2.0`

- **Sign-only Robinhood venue.** That opt-in venue's execution contract changed; `sol` and `eth`
  callers were unaffected.

## 2026-07-07 — b2b `1.1.0`

- **Robinhood stock reads** — `chain: "robinhood"`, `protocol: "robinhood"`.
- **Opt-in API version gate.** The b2b skill's fetch helper now sends `X-Treasures-Skill` and
  `X-Treasures-Skill-Version`, and handles the response side: `426 skill_version_unsupported` is a
  hard stop, `Deprecation`/`Sunset`/`Warning` are non-blocking notices. Sending the version header is
  the opt-in — omit it and you are treated as a generic client, never gated, but you also lose the
  early warning. Spec: [`docs/skill-version-compatibility.md`](docs/skill-version-compatibility.md).

## 2026-06-25 — wallet `1.0.0`

- First release of the delegated-wallet skill: onboarding, quotes, async buys/sells, balances,
  API-key management.

## 2026-06-09 — b2b `1.0.0`

- First release of the B2B API skill.

---

## Known limitations

- **No `X-Min-Skill-Version` floor has ever been raised.** It sits at `1.0.0`, so no version of
  either skill has been blocked or deprecated.
