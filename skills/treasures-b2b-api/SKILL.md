---
name: treasures-b2b-api
description: Use to build an AI agent on the Treasures public B2B API — discover tokenized stocks, quote/execute trades on Solana, Ethereum, Robinhood Chain, Base and BNB Smart Chain, bridge USDC between any two of those chains (plus Arbitrum), and read portfolio + trade history for a single end-user wallet pair. Covers endpoint selection, ownership-proof signing (incl. embedded wallets), trade/bridge execution, and error handling.
metadata:
  version: "1.31.0"
tags:
  - treasures
  - b2b-api
  - tokenized-stocks
  - solana
  - ethereum
  - base
  - bnb-smart-chain
  - trading
  - bridge
  - usdc
  - ownership-proof
---

# Treasures B2B API — Agent Skill

Guide for AI agents (and any non-human caller) using the Treasures public B2B API to discover tokenized stocks, quote + execute trades, bridge USDC across chains, and read portfolio + trade history on behalf of a single end-user wallet pair.

- **Base URL:** `https://api.treasures.io/public/v1`
- **Network:** trades execute against **Ethereum mainnet + Solana mainnet-beta — real funds, not a testnet**, plus three more venues: **Robinhood Chain (4663)** — now co-ranked in unpinned quotes, not just pinned — **Base (8453)**, and **BNB Smart Chain (56)**, which carries more than one issuer (trap 11). Point your own RPCs at mainnet; the token/contract addresses in this skill are mainnet.
- **Required headers:** set `Content-Type: application/json` on every request carrying a body: a body sent with a **non-JSON** content-type (e.g. `text/plain`, which some HTTP clients default to when you don't set headers) fails `415` before any schema check. Also send `X-Treasures-Skill: treasures-b2b-api` and `X-Treasures-Skill-Version: 1.31.0` (this skill's `metadata.version`): today they're informational (the fund-moving endpoints echo `X-Treasures-Api-Revision` + `X-Min-Skill-Version` back), but once the API floor rises, an enrolled caller below it gets a clean `426 skill_version_unsupported` with upgrade instructions, plus `Deprecation`/`Sunset` warning headers during the grace window, instead of a silent break. Omitting the version header opts out of that early warning.
- **Wire format:** all token amounts, USDC, shares, prices, and bps-derived decimals are **strings** (avoid JS float drift). Integer fields (`expires_at`, `*_bps`, `quote_index`) are JSON numbers. Never round-trip a money value through JS `number`.

This entry doc is the map + the footguns. **It is not enough on its own to execute a trade** — full schemas, signing code, and error tables live in the references below. **Load the reference for the task before you act; you don't need to read them all.**

> **Schema-of-record:** an OpenAPI spec (`openapi.yaml`) is published alongside this skill in the same repository. This skill is self-sufficient for normal use — consult the spec only for exhaustive field-level validation or client codegen; you don't need to read it to operate.

## Reference index

| Load this                                          | When you're…                                                                                                |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [`references/auth.md`](references/auth.md)         | building the `ownership_proof` (esp. on embedded/managed Solana wallets)                                    |
| [`references/trading.md`](references/trading.md)   | quoting/submitting a buy or sell, signing trade legs, polling quote status, or setting first-time approvals |
| [`references/bridging.md`](references/bridging.md) | bridging USDC between chains (incl. the `nonce=0` EVM trap)                                                 |
| [`references/data.md`](references/data.md)         | reading `/stocks/*`, `/portfolio`, `/trades`, `/settlements` (your own settled trades), or `/payouts` (your fee payouts) |
| [`references/errors.md`](references/errors.md)     | handling an error code, rate limits, or simulating a tx before broadcast                                    |

## TL;DR — happy path

```
1. GET   /stocks/tickers              → supported tickers + token addresses
2. GET   /stocks/prices?tickers=AAPL  → live price snapshot
3. ONE-TIME: set ERC-20 allowances on Ethereum (see traps below)  ← CRITICAL
4. POST  /quote/buy   (or /sell)      → quote(s) + signable payload(s)
5. Sign each signable_payload with the matching wallet key
6. POST  /trade/submit                → broadcast
7. GET   /quote/{quote_id}/status     → poll until terminal
8. GET   /portfolio                   → reconciled holdings
```

Need cross-chain USDC first? Insert a bridge between steps 2 and 4: `POST /bridge/quote` → sign + broadcast it yourself → `GET /bridge/{id}/status` until `completed` or `failed`. Or quote with `delivery: "submit"` and hand the signature to `POST /bridge/{id}/submit` instead — from Ethereum, Base or Arbitrum that is one typed-data payload (one or two signatures) and no ETH. See [`references/bridging.md`](references/bridging.md).

## Before your first call — pre-flight traps

These cause silent or first-time-only failures. Handle them up front.

**1. Ethereum ERC-20 approvals are required before any transfer.** The API does **not** broadcast approvals for you; set them once per `(token, spender)` from the user's wallet, or your first Eth sell/bridge fails (`not_enough_balance_or_allowance` / silent forever-pending bridge). Solana has no allowances — skip on `sol` legs.

| Flow                    | Approve                                                         | Spender                                                                                 |
| ----------------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Eth buy (USDC → stock)  | USDC `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48`               | settlement `0x111111125421ca6dc452d289314280a0f8842a65`                                 |
| Eth sell (stock → USDC) | each protocol's stock token (per ticker — a sell may span both) | settlement (same)                                                                       |
| Base buy (USDC → stock) | **Base-native** USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` | settlement `0x111111125421ca6dc452d289314280a0f8842a65` — same address as Ethereum's, but allowances are **per-chain**: an Ethereum approval grants nothing on 8453 |
| Base sell (stock → USDC)| the ticker's B20 token (`coinbase` block `address`)             | settlement (same)                                                                       |
| Robinhood buy (USDG → stock) | USDG `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168` | settlement **`0x5A705DE8982235a7fa45bB83dCaCf03a211389C7`**: Robinhood Chain's own, **not** the `0x1111…0a65` the other EVM chains use |
| Robinhood sell (stock → USDG) | the ticker's 4663 token (`robinhood` block `address`) | settlement (same 4663 address) |
| Arbitrum buy (USDC → stock) | **Arbitrum-native** USDC `0xaf88d065e77c8cC2239327C5EDb3A432268e5831` | settlement `0x111111125421ca6dc452d289314280a0f8842a65`, per-chain like Base |
| Arbitrum sell (stock → USDC) | the ticker's 42161 token (`reality` block `address`) | settlement (same) |
| BNB buy (peg-USDC → stock) | **Binance-Peg** USDC `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d` (**18 decimals**) | settlement `0x111111125421ca6dc452d289314280a0f8842a65`: again the same address, and again **per-chain**, so an Ethereum or Base approval grants nothing on 56 |
| BNB buy on a request that resolves to USDT (USDT → stock) | BSC **USDT** `0x55d398326f99059fF775485246999027B3197955` (**18 decimals**): a new approval, since the peg-USDC one does not carry over | the spender named in the quote's `approve` (settlement `0x111111125421ca6dc452d289314280a0f8842a65` on most legs; a different router, approved for the exact amount, on some Ondo buys) |
| BNB sell (stock → peg-USDC)| the ticker's 56 token (`ondo`/`xstocks` `bnb_address`, or the `bstocks` block `address`) | settlement (same)                                                                       |
| bridge from an EVM chain (self-broadcast) | the source chain's base token                 | `signable_payload.approval_spender` from the bridge quote (non-null on the normal flow); none with `delivery: "submit"` |
| Robinhood / Base **speed route** (`priority:"speed"`) | **none** — the API bundles the approve | the quote itself carries a `role:"approve"` payload before the `swap` when the wallet has no allowance yet; sign both ([trap 9](#trap-9)). Exception: a sell returned under a `speed_route_fallback` warning is a gasless-route sell, so the Base / Robinhood sell row applies and the warning names the spender |

Set `allowance = max-uint256` once. Approve code + the `approval_spender` null/non-null rule: [`references/trading.md`](references/trading.md#first-time-approvals).

**2. Hold the input token on the chain you trade.** A buy spends **USDC on the chosen chain**; a sell spends the **stock token**. The server pre-checks _sell_ holdings (insufficient → `422 holdings_insufficient` at quote time) but does **NOT** pre-check _buy_ USDC: an underfunded buy passes `/quote/buy` **and** `/trade/submit`, then the on-chain swap fails at the end (`broadcast_failed` / `not_enough_balance_or_allowance`), wasting the whole flow. On `sol` the venue may refuse the quote itself (`422 no_routes`, `reason: "insufficient_balance"`); a `sol` leg that still reaches `/trade/submit` short of the token it spends is sent and fails (`failed` / `not_landed`). **Verify USDC before quoting**: read the wallet, or call `GET /portfolio` (`usdc.{sol, eth, base, bnb}`: different contracts, never one pooled figure). Need USDC on the other chain? Bridge first.

**3. Native gas: Treasures does not subsidize it.** Any operation your key broadcasts needs native balance on that chain. Eth, Robinhood and Base buys/sells are gasless **by default** (the settlement network pays), but approvals + self-broadcast bridge deposits cost native gas (a `delivery: "submit"` bridge from Ethereum, Base or Arbitrum needs none); all Solana txs cost SOL. Keep ≥ **0.02 SOL**, ≥ **0.01 ETH** on mainnet, ≥ **0.001 ETH on Base**, and ≥ **0.001 BNB on BNB Smart Chain** (approvals for `ondo` / `xstocks`, whose bnb legs are gasless; a `bstocks` leg is a signed transaction paid in BNB at every priority). ⚠ **BNB Smart Chain is the one venue whose gas token is not ETH**: an ETH float there buys you nothing. Robinhood and Arbitrum trades are gasless too, but their one-time approvals are sent with ETH **on that chain** (4663 or 42161), so keep a small float there as well; **`priority:"speed"`** (trap 9) also makes each swap's gas yours on 4663 or 8453. **A sol wallet holding (almost) no SOL is refused on `sol` with `422 no_routes`, `reason: "insufficient_gas"`** (fund SOL; a larger order will not clear it), and a sponsor that only steps in at signing comes too late: the quote itself needs the SOL. To pay it for your users, send `sol_fee_payer` (one fixed sol address you fund) on every `/quote/buy` **and** `/quote/sell` (a sponsored buy does not sponsor its later sell): a `sol` leg then either carries `sol_fee_payer` (that wallet pays the fees and any new token account's rent; sign the transaction **as issued** with both it and the user's wallet, never recompile) or is a market-maker fill without it (sign with the user's wallet alone). Every `ondo` leg is a market-maker fill, so `sol_fee_payer` never pays for one: the maker pays the fee, but a wallet's **first buy of an `ondo` token** opens its token account at the wallet's own cost, so keep about **0.01 SOL** in a wallet that buys an `ondo` token it does not hold yet. Detail: [`references/trading.md`](references/trading.md#sol-fee-payer), [`references/errors.md`](references/errors.md#gas).

**4. The EVM bridge tx ships with `nonce=0`.** You MUST inject the wallet's real nonce before signing or broadcast is rejected ("nonce too low"). `delivery: "submit"` has no nonce at all. Most common bridge footgun — see [`references/bridging.md`](references/bridging.md#evm-sign-broadcast).

**5. Solana ownership proof is base64, NOT base58.** Privy/Turnkey quickstarts show base58 (`bs58.encode`) — that's the #1 cause of `ownership_proof_sol_invalid`. See [`references/auth.md`](references/auth.md#embedded-wallets).

**6. `chain:"robinhood"` is auto-routed (no longer pin-only), priced in USDG, and liquid-names-only.** The Robinhood Chain venue (Robinhood Stock Tokens, chain id **4663**, priced in **USDG**) is **co-ranked in `chain:null` quotes** — an unpinned buy can return a USDG leg, and an unpinned sell greedy-fills robinhood positions with the rest, so **branch on each leg's `base_asset`, never on whether you sent `chain`**. Pass an array — `chain:["sol","eth"]` — to restrict the auto-route to a subset (e.g. USDC-only legs); you get up to one leg per chain in the set, and `["x"]` is the same as `"x"`. The venue uses the **same sign-only, gasless model as `eth`**: `/quote/buy` **or `/quote/sell`** with `chain:"robinhood"` returns one `evm_eip712_typed_data` order — sign it (`eth_signTypedData_v4`) and submit `{ type:"evm_eip712_signature", signature }`. You broadcast no trade and pay no trade gas, but the 4663 settlement contract pulls your USDG (buy) or Stock Token (sell), so each needs a **one-time allowance on 4663** to `0x5A70…89C7` (not the other chains' spender), sent with a little ETH on 4663 (trap 1). Three things to know: (a) amounts are **USDG** — read `base_asset` + `amount_base`, not the `_usdc`-named fields; (b) many listed names have little or no settlement liquidity: read `tradability` and `min_trade_size_usd` on `/stocks/tickers` first, because a name with none returns `422 no_routes` even though it lists; (c) you still must fund the input on 4663 (USDG to buy, Stock Tokens to sell) and **submit** each trade for it to enter `/trades` — there is no external-row reconciler here, so an unsubmitted trade never appears there regardless of your balance. `/portfolio` does not wait for that submission, though: your 4663 Stock Tokens are read for **any** wallet when you send your `tik_` integrator key (and otherwise for every wallet Treasures knows on any chain), snapshotted for 30 s and invalidated the moment a trade settles — a token transferred in from outside shows exactly like one bought here (one timing difference: on a chain where the wallet held no stock tokens, a token transferred in can take up to 10 minutes to appear; a trade through this API still appears as soon as it settles). `X-API-Key` is OPTIONAL on `/portfolio`, so an ANONYMOUS call for an `eth_wallet` Treasures has never seen gets an empty `positions` list and is not flagged `partial` — **send the key and that case disappears**; `usdg.robinhood` cash is never gated either way — it still reads live even for an unknown wallet. Buy and sell are both supported, pinned or unpinned (a sell is sized against your on-chain 4663 balance). Full flow: [`references/trading.md`](references/trading.md#robinhood).

**7. `chain:"base"` is priced in Base-native USDC and listed only once a token is minted.** The Coinbase venue (**B20 tokenized equities**, Base, chain id **8453**) is co-ranked in unpinned quotes once a ticker is minted and priceable — rare today, so treat an unpinned base leg as possible, not expected. It uses the **same sign-only, gasless model as `eth`**: `/quote/buy` or `/quote/sell` with `chain:"base"` returns one `evm_eip712_typed_data` order — sign it (`eth_signTypedData_v4`) and submit `{ type:"evm_eip712_signature", signature }`. Four things to know: (a) `base_asset` is **`"usdc"`**, but it is **Base-native USDC** (`0x8335…2913`), a *different contract* from mainnet USDC — branch on the leg's `chain`, never on `base_asset` alone; (b) the venue is **supply-gated** — Coinbase deployed its tokens unminted, and a ticker appears on `base` only once real supply exists, so **read `available_chains` from `/stocks/tickers`** instead of assuming a ticker trades there; (c) you need a **one-time allowance on 8453** (see the table above) and therefore a **small ETH float on Base** to send that approval — the trade itself is gasless; (d) `/portfolio` **does** report Base — B20 positions (`chain:"base"`, `protocol:"coinbase"`) and your Base USDC cash under **`usdc.base`**, a sibling of `usdc.sol`/`usdc.eth` but a *different contract* from mainnet USDC. Positions are read for **any** wallet when you send your `tik_` integrator key (and otherwise for every wallet Treasures knows on any chain) — snapshotted for 30 s and invalidated when a trade settles — so a token transferred in directly shows exactly like one bought here (one timing difference: on a chain where the wallet held no stock tokens, a token transferred in can take up to 10 minutes to appear; a trade through this API still appears as soon as it settles); an ANONYMOUS call for an `eth_wallet` Treasures has never seen gets an empty `positions` list and is not flagged `partial`, so **send the key**. **Cash is never gated** — it still reads live even for an unknown wallet. Still **submit** every trade: `/trades` has no external-row reconciler on this venue, so an unsubmitted trade never appears there. Full flow: [`references/trading.md`](references/trading.md#base).

**8. `MAG7X` is a basket, and it is the one ticker nothing independent price-checks.** The Ondo Intelligent Portfolio lists on `eth` only and holds **nine** constituents — AAPL, AMZN, **ETHA**, GOOGL, **IBIT**, META, MSFT, NVDA, TSLA. `IBIT` is a spot-Bitcoin ETF and `ETHA` a spot-Ether ETF, so it is **part crypto-ETF, not a pure Magnificent-7 basket** — say that to a user before they buy it, because the ticker implies otherwise. Three consequences: (a) `tradfi` is **permanently `null`** on `/stocks/prices` — a basket has no market-data profile, so this is not an outage and there is no premium to compute; (b) every other ticker's quote is checked against its reference market price, and this one **cannot be** — the only check left is the issuer's own published price; (c) when that price is stale or non-positive the **buy** is refused with **`422 basket_price_unavailable`** (transient — retry in a few minutes; no size or slippage change clears it) — **`/quote/sell` is never gated this way**, so a holder can always exit. Detail: [`references/data.md`](references/data.md#mag7x).

<a id="trap-9"></a>**9. `priority:"speed"` trades one-block settlement for your own gas and nonce — and may hand you TWO transactions to sign.** Sending `priority:"speed"` on `/quote/buy`, `/quote/sell` or `/quote/preview` asks for the **speed route** on `robinhood` and `base`: instead of a gasless order, those legs come back as **complete unsigned transactions** you sign whole (`evm_signed_tx`) and Treasures broadcasts. Consequences, all yours: the wallet must hold **native ETH on that chain** (`insufficient_native_gas` otherwise); **no pre-approval is needed** — a wallet that has not approved the router gets `signable_payloads: [ {role:"approve"}, {role:"swap"} ]` with consecutive nonces, and that approve grants the router an **unlimited allowance (`max-uint256`)** on the token being spent — you are signing that consent, so surface it to your user — and you must sign and return **both, in the order issued** (signing only `[0]` is a shape error, `incomplete_submit`; reordering them on a replay is read as a new submit, `leg_already_submitted`); and only **one speed trade per wallet per chain** can be in flight (a second collides as `nonce_conflict`; wait for the first to go terminal, then re-quote). Never re-nonce, re-estimate or re-serialize a payload — the server compares the signed bytes with the ones it issued, matching each by nonce. On a pair `tx_hash` is the swap's from the start but appears on chain only after the approve mines (seconds); `approve_failed` means the approve reverted or did not land in 10 min and the swap was never sent (`tx_hash` is then `null`, as it also is when the node refuses the approve outright with `nonce_conflict` or `provider_error`) — re-quote. It is a filter, not a preference: `eth` is never quoted on its own route under `priority:"speed"` — a buy can only reach it as a cross-chain leg ([trap 10](#trap-10)), and on `/quote/sell` `chain:"eth"` + speed is `400 invalid_request` — and a robinhood/base leg the speed route can't serve is **absent** from `quotes[]` with a `speed_route_unavailable` warning saying why. **One exception, on `/quote/sell` only:** when the speed route answers `no_routes` for a position, that leg comes back on its **gasless route** instead (one `evm_eip712_typed_data` order, even with `execution:"user_operation"`, filling in minutes rather than one block) under a `speed_route_fallback` warning. That order needs **your own approval** of the stock token (trap 1 above): when the warning says `approval_needed: true`, approve `approval_spender` first: until you do the order cannot fill, and `/trade/submit` may refuse it as `not_enough_balance_or_allowance` or leave it pending until it expires unfilled. On `execution:"user_operation"` send that approve as your own sponsored UserOperation (one `approve(approval_spender, max-uint256)` call on the stock token, from the delegated wallet): this API neither builds nor relays it. Otherwise only `sol`, speed-route and cross-chain legs can come back, so a `gasless: true` leg under speed is `sol` or that fallback — **unless you also send `execution:"user_operation"`**: then a `base` or `robinhood` speed-route leg (never a `speed_route_fallback` leg, which stays one typed-data order) comes back `gasless: true` as ONE `evm_calls` payload you pack into a sponsored ERC-4337 UserOperation from an EIP-7702-delegated (Modular Account v2) wallet, sign, and return as `evm_user_operation`; the gas is your paymaster's, there is no nonce to collide on, and a refusal to sponsor is `sponsorship_rejected`. A wallet with no code on that chain yet is quoted too: its first op carries the delegation as `eip7702Auth`. A wallet delegated to other code is `400 wallet_not_delegated`. `"speed"` is a filter, so a ticker listed only on venues it never quotes (an `eth` or `bnb` gasless order, Reality on `arbitrum`) can be `422 no_routes` under it and quote without it: when the 422's `warnings[]` carries `speed_route_unavailable` with `reason: "no_speed_venue"`, retry the same request without `priority`. Full rules: [`references/trading.md`](references/trading.md#speed) and [`#user-operation`](references/trading.md#user-operation).

<a id="trap-10"></a>**10. `priority:"speed"` can now return a CROSS-CHAIN leg: check for `origin_chain` before you assume "same chain".** When you are not funded on a candidate cell's own chain, `/quote/buy` and `/quote/preview` under `priority:"speed"` may quote it as a **cross-chain** leg instead of dropping it: the leg carries `origin_chain` (the chain your stable actually leaves, present **only** on a cross-chain leg, so its presence is the marker; `chain` on the leg stays the **destination**), and `cross_chain_cost_bps`/`cross_chain_cost_usdc` disclosing the hop's own cost on top of `cost_breakdown_bps` (whose `dex_swap_fee_bps` is `null` on this leg; the hop's cost lives in the cross-chain breakdown instead). **`base_asset`/`amount_base` name what you actually SPENT: the origin's currency, not the destination cell's**: an unpinned fan-out can hand you an `eth`-destination leg whose `base_asset` reads `"usdg"` because that is where your funds started. `eth` itself only ever appears under `"speed"` as a cross-chain destination now, never on its own gasless route, and it is dropped (not served gasless) if the cross-chain attempt fails. A cell that can go cross-chain (`eth/ondo`, `sol/xstocks`, `sol/backpack`, `base/coinbase`) but could not be served that way falls back to today's plan for that cell and discloses **`cross_chain_route_unavailable {chain, protocol, reason}`** in `warnings[]`, a different code from `speed_route_unavailable`, which means "your same-chain speed leg fell back". A `sol` leg your `sol_wallet` cannot fund has no such fallback: it is dropped, never served on its own chain. That includes a `sol` cell with no cross-chain route at all (such as `sol/ondo`), which is named with `reason: "no_routes"` when another of your wallets could have funded it. If nothing is left, the quote is `422 no_routes`, carrying `reason: "cross_chain_route_unavailable"` (another wallet holds the money) or `"insufficient_balance"` (none does) when most dropped legs share it, and the refusal's own `warnings[]` names the legs dropped this way. A quote whose price sits unusually far from the reference market may also carry `cross_chain_price_deviation {chain, protocol, deviation_bps, threshold_bps}`: advisory, never a refusal; check it before executing at size. Signing differs by lane too: a sol-origin leg's transaction names **your own wallet as fee payer**: sign it as issued (one signature; the wallet pays the SOL network fee), or have a sponsor recompile it with its key as payer and co-sign; an EVM-origin leg under `execution:"transaction"` may carry a `role:"deposit"` payload (in place of `role:"swap"`) whose paired `approve` (when present) is **exact-amount**, not the unlimited allowance the same-chain speed route uses. New leg error codes on this arm: `refunded` (re-quote), `delivered_other_currency` (terminal), `cross_chain_unsettled` (**do not re-quote**; wait it out or check `/status`), `deposit_reverted` (re-quote), and a cross-chain-only use of `quote_stale` as a **per-leg** `error_code` (distinct from the top-level `410` at submit). Full rules: [`references/trading.md`](references/trading.md#cross-chain-speed). Sells never go cross-chain under `"speed"` alone; to receive a sale's USDC on another chain send `payout_chain` on `/quote/sell` ([`references/trading.md`](references/trading.md#payout-chain)), whose cross-chain leg is marked by `payout_chain`, not `origin_chain`, and is signed by you on the position's own chain, with you paying its gas there unless your paymaster sponsors it (`execution:"user_operation"`).

<a id="trap-11"></a>**11. `chain:"bnb"` carries MORE THAN ONE protocol, and its signing window is about 17 s.** BNB Smart Chain (chain id **56**) can list up to three issuers: `ondo` and `xstocks` (their third deployment) plus **`bstocks`**, which lives on 56 alone. On a USDC request (the default) `ondo` and `xstocks` use the same sign-only, gasless model as `eth`; a **`bstocks`** leg does not: at every priority it is a complete transaction you sign (an `approve` first when one is due), which Treasures broadcasts and the wallet pays for in BNB. Six things to know: **(a)** `chain` alone does **not** identify a cell here: read each leg's or position's `protocol`; an unpinned quote still returns at most one bnb leg, and pinning `protocol` picks which. **(b)** `base_asset` is `"usdc"` but the token is **18-decimal Binance-Peg USDC** (`0x8AC7…d580d`): 56 has no Circle USDC at all, the balance is **not** fungible with USDC anywhere else, and converting costs real basis points. Each request names its bnb stable with **`bnb_base_asset`** (`"usdc"` or `"usdt"`); omitted means 56's default, **USDC today**. On a `"usdt"` request bnb legs carry `base_asset:"usdt"` and the `_usdc`-named fields carry USDT; `/portfolio` always reports USDT cash in `usdt.bnb`. Resolve contracts from `chain` and `base_asset` together; never pool `usdc.bnb` or `usdt.bnb` with the other chains. **(c)** ⚠ **`expires_at` on a bnb `ondo` / `xstocks` leg is about 14 seconds from the quote** (a ~17 s auction lead-in less a safety buffer), not the ~55 s of an `eth` leg. Sign and submit at once; do not batch behind a human confirmation. Past it the order still fills along its decay curve, at a worse price. That short clock is the **leg's**, not the quote's: every leg carries its own `expires_at`, and `/trade/submit` enforces the leg you signed, so read `quotes[i].expires_at` for the leg you picked. **(d)** For a gasless `ondo` / `xstocks` order you need a **one-time allowance on 56** and therefore a small **BNB** (not ETH) float to send it; the trade itself is gasless. A `bstocks` leg carries its own `approve` and pays its gas in BNB. Under `priority:"speed"` only the `bstocks` cell is served on 56 (its leg is the same at every priority), and `origin_chain` / `payout_chain` do not take 56. **(e)** Listing is a weak signal here: bStocks cells are supply-gated, and many minted, priced tokens have no price at the execution venue at all and refuse permanently with `no_price_feed`, so read `tradability` / `min_trade_size_usd` from `/stocks/tickers` first. **(f)** **A `"usdt"` request changes leg shapes, so branch on each payload's `type`, not on `protocol`:** an `ondo` leg is then normally an `approve` + `swap` transaction pair like `bstocks` (the wallet pays BNB; about 40 s to sign), and comes back as the gasless order only when that route has no usable price; an `xstocks` leg stays one gasless order but carries **`approval_spender`**, the contract its one-time allowance must go to, and lives about 192 s. **If the venue is switched off for you, BUYING it is invisible rather than erroring**: no `bnb` in `available_chains`, no `bnb_address` key, no `bstocks` block, and a `chain:"bnb"` buy answers `422 no_routes` like any unlisted ticker, so discover it at runtime. **Selling is not gated:** a 56 position you already hold keeps reporting on `/portfolio` and still quotes on `/quote/sell`, so never read an absent `bnb_address` as "this position is stuck". Full flow: [`references/trading.md`](references/trading.md#bnb).

## Auth essentials

Three endpoints require an `ownership_proof`: `POST /quote/buy`, `POST /quote/sell`, and `POST /bridge/quote` (on bridge, `eth_signature` always; `sol_signature` too when either side is `sol`). Four more require your integrator key in `X-API-Key`: `GET /settlements`, the `/payouts` routes (general `tik_` key only), `POST /quote/preview` and `GET /stocks/{ticker}`. Everything else is unauthenticated; `/trade/submit` is gated by the per-leg signed payload itself.

Sign this exact UTF-8 byte string (lines joined with `\n`) with each wallet's key:

```
treasures-finance-quote-v1
{issued_at}
{sol_wallet|""}
{eth_wallet|""}
```

- `eth_wallet` **must be lowercased** in the challenge. Empty string (not `null`/omitted) for a side you didn't supply. No extra fields — schema is `.strict()`.
- `sol_signature`: **base64** raw Ed25519 over the challenge bytes. `eth_signature`: `0x` 65-byte **EIP-191 `personal_sign`** (not EIP-712).
- **Validity:** `issued_at` is unix seconds; accepted in `[now − 300s, now + 30s]`, else `401 ownership_proof_skewed`. One proof is reusable within that window (no nonce store) — a both-wallets proof works on all three endpoints; a single-wallet proof on `/quote/*`, or an eth-only proof on an EVM-to-EVM bridge (a bridge touching `sol` needs both).

Signing code, all-or-nothing per-proof rules, embedded-wallet troubleshooting, and deterministic test vectors: [`references/auth.md`](references/auth.md).

## Critical contracts — read before trading

- **`broadcast_unknown` → do NOT retry.** Lost upstream response; the order may have landed. Poll `/quote/{id}/status` (or `/trades`) to confirm on-chain outcome before re-quoting. Retrying risks a double-fill.
- **`cross_chain_unsettled` → do NOT re-quote.** A cross-chain speed leg ([trap 10](#trap-10)) went 6 hours without a terminal outcome after your deposit left the origin wallet. It may still fill or refund on its own — a late fill is healed automatically. Re-quoting spends twice.
- **Slippage bounds:** `max_slippage_bps` ∈ `[10, 5000]` for `/quote/*`, `[10, 500]` for `/bridge/*`. Out of range → `400 invalid_slippage` (response echoes the cap).
- **Quote TTLs are tight, and they are PER LEG.** Each `quotes[]` entry carries its own `expires_at` (unix seconds): about **14 s on a `bnb` leg** and ~25–55s on the other chains, with ~30s for a bridge quote. The response's top-level `expires_at` is the earliest leg's: safe for any leg, but it under-reports the others on a multi-chain quote. `/trade/submit` returns `410 quote_stale` when the leg you signed is past its own deadline; a **sell** signs every leg, so a sell is bound by the earliest one. A leg already expired when the quote is built is dropped, so `quote_index` can skip a value: always echo `quotes[].quote_index`. Re-quote on `410`.
- **Buy = pick ONE `quote_index`; sell = submit ALL of them.** Buy with >1 leg → `400 quote_index_mismatch`; sell subset → `400 incomplete_submit`.
- **Check `tradability`/`warn_reason` before submitting.** Quote legs, `/stocks/tickers` and `/stocks` carry them; a leg can price normally and still be warned (`settlement_failure` = quotes fine, settles never). Action table in [`references/trading.md`](references/trading.md).
- **`chain` and `protocol` are open vocabularies.** New values are added whenever Treasures supports a new chain, issuer or protocol, and they can appear on `/portfolio`, `/trades`, `/settlements` and quote legs before you upgrade this skill; a new protocol can also add its own listing block on `/stocks/tickers`. Never fail a parse on an unlisted value: show the row as-is, and don't trade it until this skill documents it.
- **Read `warnings[]` on every quote.** Always present (`[]` when clean); a non-empty set comes with `warnings_ack_token`. A warned quote is still executable — this API discloses and does not gate — and `acknowledged_warnings` on `/trade/submit` is **optional**, recording your acknowledgement when echoed and refusing (`422 warnings_not_acknowledged`) only when you send a token that matches nothing we served. What you tell your own end user, and the evidence that you did, is yours to decide and to keep. Codes and the ack contract: [`references/trading.md`](references/trading.md#warnings).
- **Must-handle errors** (full matrix + backoff policy in [`references/errors.md`](references/errors.md)):

| HTTP      | `error`                                                                       | Action                                                        |
| --------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------- |
| 426       | `skill_version_unsupported`                                                   | STOP — skill too old for the current API; do **not** trade or retry. Relay the response's `upgrade` command (see Version & compatibility) |
| 403       | `address_blocked`                                                             | Wallet tied to a sanctioned entity — do not retry that wallet |
| 410 / 404 | `quote_stale` / `quote_not_found`                                             | Re-quote                                                      |
| 422       | `holdings_unknown` / 502 `provider_unavailable` / 503 `screening_unavailable` | Transient — backoff policy B, cap 5 attempts                  |
| 503       | `portfolio_busy`                                                              | `/portfolio` only — honour `Retry-After`                      |
| 429       | `Too many requests`                                                           | Honor `Retry-After` (delta-seconds)                           |

## Endpoint index

| Endpoint                                         | Auth                                | Method |
| ------------------------------------------------ | ----------------------------------- | ------ |
| `/stocks/tickers` · `/stocks/prices?tickers=…`   | none                                | GET    |
| `/stocks/{ticker}`                               | `X-API-Key` (required)              | GET    |
| `/quote/buy` · `/quote/sell`                     | `ownership_proof`                   | POST   |
| `/quote/preview`                                 | `X-API-Key` (required)              | POST   |
| `/quote/{quote_id}/status`                       | none                                | GET    |
| `/trade/submit`                                  | signed payload (per leg)            | POST   |
| `/bridge/quote`                                  | `ownership_proof`                   | POST   |
| `/bridge/{bridge_quote_id}/submit`               | signed payload (`delivery: "submit"` quotes) | POST   |
| `/bridge/{bridge_quote_id}/status`               | none                                | GET    |
| `/portfolio?sol_wallet=&eth_wallet=&source=`     | none                                | GET    |
| `/trades?sol_wallet=&eth_wallet=&limit=&offset=&source=` | none                        | GET    |
| `/settlements?limit=&cursor=&chain=&protocol=&ticker=&side=&token_out_address=&settled_from=&settled_to=&payout_id=&payout_status=` | `X-API-Key` (required) | GET |
| `/payouts/accrued` · `/payouts?limit=&cursor=` · `/payouts/{payoutId}` | `X-API-Key` (`tik_` required) | GET |
| `/payouts` (pay out everything owed; empty body) | `X-API-Key` (`tik_`) + `Idempotency-Key` | POST |

## Version & compatibility

Sending your skill version opts you into a version gate: deprecation warnings while it
ages, then a hard stop once stale. Route **every** call through one helper that attaches it:

```ts
const SKILL_NAME = 'treasures-b2b-api';
const SKILL_VERSION = '1.31.0'; // = SKILL.md metadata.version

// Route EVERY Treasures API call through this — don't call fetch() directly. It attaches the
// skill version and applies the gate to every response: 426 hard-stops, deprecation warns.
async function apiFetch(url: string, init: RequestInit = {}): Promise<Response> {
  const res = await fetch(url, {
    ...init,
    headers: {
      'Content-Type': 'application/json',
      'X-Treasures-Skill': SKILL_NAME,
      'X-Treasures-Skill-Version': SKILL_VERSION,
      ...init.headers,
    },
  });
  if (res.status === 426) {                                 // blocking — skill too old
    const body = await res.json().catch(() => ({}));        // {error, min_skill_version, api_revision, upgrade}
    throw { status: 426, ...body };                         // STOP: relay body.upgrade, do NOT retry or trade
  }
  const sunset = res.headers.get('Sunset'), warning = res.headers.get('Warning');   // non-blocking — aging skill (finish, then warn user)
  if (res.headers.get('Deprecation') || sunset || warning)
    console.warn(`skill deprecated — sunset ${sunset ?? '?'}; update: ${res.headers.get('Link') ?? 'see SKILL.md'}${warning ? ` — ${warning}` : ''}`);
  notifyIfNewer(res);                                       // informational — an update exists
  return res;
}

// `X-Treasures-Skill-Latest: treasures-b2b-api=<ver>; treasures-wallet=<ver>` rides every quote,
// trade and bridge response, whether or not you send a skill header. News, not policy: nothing here
// may block, retry or change a trade decision. Warn once.
let updateNotified = false;
function notifyIfNewer(res: Response): void {
  if (updateNotified) return;
  const header = res.headers.get('X-Treasures-Skill-Latest');
  const latest = header?.split(';')
    .map((pair) => pair.trim().split('='))
    .find(([skill]) => skill === SKILL_NAME)?.[1];
  if (!latest || latest === SKILL_VERSION) return;
  updateNotified = true;
  console.warn(
    `A newer ${SKILL_NAME} skill is available (${latest}; you have ${SKILL_VERSION}). ` +
    `What's new: https://github.com/treasures-io/treasures-finance-agent-skills/blob/main/CHANGELOG.md`
  );
}
```

- **`X-Treasures-Skill-Latest` response header → informational, never blocking.** Present on every
  quote / trade / bridge response including the `426`, listing the published version of each skill
  (`treasures-b2b-api=<ver>; treasures-wallet=<ver>`). If it names a version above your
  `SKILL_VERSION`, an update exists — tell the user once and point them at the
  [CHANGELOG](https://github.com/treasures-io/treasures-finance-agent-skills/blob/main/CHANGELOG.md).
  It is **not** a deprecation: nothing has stopped working, and you must not retry, block or alter
  a trade because of it. Releases are additive, so an older skill keeps working — but new chains,
  new response fields and widened request shapes are announced here and in the changelog only.
- **`Deprecation` / `Sunset` / `Warning` response headers → non-blocking.** Finish the
  current operation, then tell the user this skill is deprecated, the `Sunset` date,
  and to update (use the `Link` URL). A `Sunset` may be absent while no window is open — the
  deprecation still stands, it just has no published deadline yet.
- **`426 skill_version_unsupported` → blocking.** The server fails closed **before**
  any fund move. Do **not** submit or retry — surface the response's `upgrade` command
  and stop.
- **Standard-versioning signals → treat as possible staleness.** A `Sunset` on the
  versioned path, an unexpected `410`/`404` on a documented endpoint, or a new
  `400 invalid_request` on a body that used to validate → stop and check for a skill
  update; don't blindly retry.
