# Trading — quote, submit, status

Load when quoting/submitting trades or polling status. Pre-flight traps (approvals, gas, slippage, TTLs) and the buy-one/sell-all rule are summarized in [`../SKILL.md`](../SKILL.md); this file is the schemas, signing code, and status contracts.

> **`tx_hash` vs `order_hash` (defined once, applies everywhere).** Exactly one is non-null at a time. **Solana legs** and **`completed` Eth / Robinhood / Base** legs: `tx_hash` carries the on-chain hash, `order_hash = null` (on a `failed` sol leg, `tx_hash` is the signature the execution venue reported, which may not exist on chain). **Any EVM venue in-flight** (Eth, Robinhood, Base — all gasless): `tx_hash = null`, the gasless EVM order hash sits on `order_hash`; once it fills, `tx_hash` flips to the settlement hash and `order_hash → null`. **The one exception is a [speed-route](#speed) leg** (`priority:"speed"` on robinhood/base): it is an on-chain transaction from the start, so `tx_hash` is populated the moment it is accepted, `order_hash` is always `null`, and there is no flip. External `/trades` rows: both null.

<a id="first-time-approvals"></a>
## First-time approvals (before first Eth trade or bridge)

Ethereum requires ERC-20 `approve()` allowances **before** any transfer; the API does not broadcast them for you. Set once per `(token, spender)` from the user's wallet. Solana has no allowances — skip on `sol` legs. (Spender addresses + the summary table are in [`../SKILL.md`](../SKILL.md#before-your-first-call--pre-flight-traps); the `eth → sol` bridge spender comes from `signable_payload.approval_spender` — see [`bridging.md`](bridging.md#approval-spender).)

Set `allowance = max-uint256` once, then never re-approve unless the user revokes:

```ts
import { createWalletClient, http, maxUint256 } from "viem";
import { privateKeyToAccount } from "viem/accounts";
import { mainnet } from "viem/chains";

const ERC20_APPROVE_ABI = [{
  type: "function", name: "approve", stateMutability: "nonpayable",
  inputs: [{ name: "spender", type: "address" }, { name: "amount", type: "uint256" }],
  outputs: [{ type: "bool" }],
}] as const;

const walletClient = createWalletClient({
  account: privateKeyToAccount(ETH_PRIVATE_KEY), chain: mainnet, transport: http(ETH_RPC_URL),
});

// writeContract auto-fetches the nonce (unlike the bridge tx — see bridging.md).
const approveErc20Max = (token: `0x${string}`, spender: `0x${string}`) =>
  walletClient.writeContract({ address: token, abi: ERC20_APPROVE_ABI,
    functionName: "approve", args: [spender, maxUint256] });
```

**If you skip it:** Eth buy/sell of an unapproved token → `/trade/submit` returns 200 with `status: "broadcast_failed"`, `error_code: "not_enough_balance_or_allowance"` (gasless, so the wallet pays no gas) — re-quote after approving. `eth → sol` bridge without USDC allowance → silent forever-pending (see [`bridging.md`](bridging.md#missing-allowance-trap)).

**Eth sells can span both protocols.** A sell greedy-fills across both protocols, each a **distinct token address**, and the *quote* (not you) decides which fill. Quote TTLs (per leg: ~25–55s on `eth`, about 14s on `bnb`) are too short to land an on-chain `approve()` between quote and submit — so **pre-approve the stock token for every protocol the ticker lists** (read both `eth_address`es from `/stocks/tickers`) before your first Eth sell of that ticker. Approving only one protocol's token risks `not_enough_balance_or_allowance` on the other leg.

## Shares vs tokens

Quantity responses emit both raw `tokens` and equity-exposure `shares` side-by-side (`estimated_output_*`, `*_consumed`, `filled_*`, and `tokens`/`shares` on portfolio + trades). Use `shares` for "how much equity", `tokens` for "on-chain units". The server converts; you never need to. The per-protocol multiplier (Ondo ~0.5, xStocks 0.5–10 after corporate actions) is invisible to the contract — read `share_multiplier` from `/stocks/tickers` only if you need exact-amount `approve()` instead of max-uint256.

**`base_asset` + `amount_base` are on _every_ quote leg** — the base currency and its human amount (spent on a buy, received on a sell): `usdc` on sol/eth/base, `usdg` on Robinhood, and on bnb `usdc` or `usdt`, whichever stable the request resolves to (see the BNB Smart Chain section). To detect the Robinhood venue, test `base_asset === "usdg"`; **do not** treat the field's mere presence as the signal (it's present on the other legs too, as `"usdc"`).

> ⚠️ **`base_asset:"usdc"` does not identify a contract.** Solana, Ethereum and Base each settle in *their own* USDC — same symbol, three different mints/contracts. Always pair `base_asset` with the leg's **`chain`** before you resolve an address, size an allowance, or aggregate balances.

## `POST /quote/buy`

USDC → shares. Returns up to one quote per chain the ticker lists (or per chain in your `chain` array, when you send one) — sol/eth, plus robinhood (and base, where minted) — sorted best-rate-first. Mixed-currency candidates are ranked on **comparable** cost (a USDG leg is marked up by what acquiring USDG costs), never on nominal per-share parity — so an unpinned request can return a **USDG-denominated robinhood leg** when it genuinely prices best. Always read each leg's `chain` + `base_asset` before interpreting amounts.

```jsonc
// request
{
  "ticker": "AAPL",
  "amount_usdc": "100",                  // exactIn, string, 6 decimals max
  "chain": "sol" | "eth" | "robinhood" | "base" | "arbitrum" | "bnb" | ["sol", "eth"] | null,  // one chain = pin; an array (one or more, unique) = auto-route within those chains only (["x"] ≡ "x"); null = every chain the ticker lists, robinhood/base included (see #robinhood, #base)
  "protocol": "ondo" | "xstocks" | "robinhood" | "coinbase" | "reality" | "backpack" | "bstocks" | ["ondo", "xstocks"] | null, // one protocol = pin; an array (one to seven, unique) = auto-route within those protocols only (["x"] ≡ "x"); null = every protocol the ticker lists. To exclude one, send the others. "robinhood" only pairs with chain:"robinhood", "coinbase" only with chain:"base", "reality" only with chain:"arbitrum", "backpack" only with chain:"sol" (see #backpack), "bstocks" only with chain:"bnb" (see #bnb)
  "preferred_chain": "sol" | null,       // put this chain first — a PREFERENCE, not a filter: it reorders, it never narrows. Buy: that chain's leg becomes quote_index 0. Sell: it is filled from first, then the rest. Must be one of the chains in `chain` when you send `chain` (else 400); a chain with nothing to offer falls back to normal ordering. Sell guarantee: preferred-chain holdings that cannot be priced on the first attempt rejoin the rest of the fill, so the preference can never leave a sell short — see POST /quote/sell
  "origin_chain": "sol" | "eth" | "robinhood" | "base" | null, // buy + preview only: where the stable you'll pay with sits — see "Ranking by where your money is" below. null/omitted = today's ranking
  "priority": "speed" | null,            // null/omitted = today's routing. "speed" asks for the speed route on robinhood/base — see below
  "bnb_base_asset": "usdc" | "usdt" | null, // optional, bnb only: the stable the bnb leg runs on; omitted = 56's default, USDC today (see #bnb, item 2); also on /quote/sell and /quote/preview
  "max_slippage_bps": 50,                // 10 ≤ value ≤ 5000
  "integrator_fee_bps": 25,              // optional, needs your X-API-Key (tik_): YOUR fee on this quote in net bps, overriding your configured default up to your ceiling; omit to use the default. A quote carrying it must be submitted with the same key (403 quote_integrator_mismatch). Paid out via /payouts (see data.md)
  "sol_wallet": "...", "eth_wallet": "0x...",   // at least one
  "ownership_proof": { /* see auth.md */ },
  "quote_only": false                    // true = price-only preview (see below); buy-only
}

// response 200
{
  "quote_id": "qte_<nanoid>",
  "side": "buy",
  "ticker": "AAPL",
  "expires_at": 1730000040,              // unix seconds: the EARLIEST leg's; each leg carries its own
  "tradfi_reference": { "price_usd": "232.45", "market_status": "open", "as_of": 1730000000 },  // always present on a 200; market_status: opaque string — don't branch on specific values
  "quotes": [
    {
      "quote_index": 0,                  // stable handle referenced at /trade/submit
      "chain": "sol",
      "protocol": "ondo",
      "price_usdc_per_share": "234.20",
      "estimated_output_shares": "0.4988",
      "estimated_output_tokens": "0.4988",
      "base_asset": "usdc",              // spend currency: "usdc" on sol/eth, "usdg" on robinhood, "usdc" or "usdt" on bnb
      "amount_base": "100",              // base spent, human-decimal (= amount_usdc on a buy)
      "expires_at": 1730000047,          // THIS leg's deadline: submit enforces it, not the top-level
      "cost_breakdown_bps": {
        "treasures_fee_bps": 30,
        "dex_swap_fee_bps": 8,
        "integrator_fee_bps": 0,        // YOUR fee on this leg: your configured default, or the
                                        // `integrator_fee_bps` you send (needs your X-API-Key). Already
                                        // in estimated_output; submit the quote with the same key.
        "estimated_slippage_bps": 12,
        "slippage_vs_tradfi_bps": 75     // signed; positive = unfavorable. Always present on a 200
                                         // (a quote with no reference is refused, not returned).
      },
      "signable_payloads": [{ "type": "solana_versioned_tx", "tx_base64": "..." }],
      "tradability": "thin",             // optional: probe-tier warning for this leg's venue
      "warn_reason": "low_volume",       // optional: why — see the action table below
      "thin_since": "2026-08-24T16:30:00.025Z"
    },
    {
      "quote_index": 1, "chain": "eth", "protocol": "xstocks",
      "price_usdc_per_share": "235.10", "estimated_output_shares": "0.4969", "estimated_output_tokens": "0.4969",
      "base_asset": "usdc", "amount_base": "100",
      "cost_breakdown_bps": { "treasures_fee_bps": 30, "dex_swap_fee_bps": 5, "estimated_slippage_bps": 18, "slippage_vs_tradfi_bps": 114 },
      "gasless": true,                   // who pays this leg's gas — see "Gas on a quote leg" below
      // Eth legs return EIP-712 typed data for the gasless order, NOT a raw tx:
      "signable_payloads": [{ "type": "evm_eip712_typed_data", "typed_data": { /* domain, types, primaryType, message */ } }]
    }
  ]
}
```

**Buy submission rule.** Each `quote_index` is a **mutually-exclusive alternative** — sign + submit one index only. >1 leg → `400 quote_index_mismatch`. No chain preference → just take `quotes[0]` (best rate) or re-quote with the `chain` you want. To favour a chain **without** excluding the others, send `preferred_chain`: `quotes[0]` is then that chain's leg when the plan has one, and the remaining legs stay in price order behind it — so you can still fall back to a cheaper chain by reading `quotes[1]`.

<a id="origin-chain"></a>
**Ranking by where your money is (`origin_chain`).** By default the legs are ranked as if your stable already sat on each leg's own chain, so `quotes[0]` can be a leg on a chain you hold nothing on. Send `origin_chain` with the chain your USDC (USDG on `robinhood`) actually sits on, and every leg on another chain is ranked as if it also paid the measured cost of moving the money there — `quotes[0]` becomes the cheapest leg **for money held on that chain**. It is buy- and preview-only (`/quote/sell` rejects it as an unknown field), and on `/quote/buy` the wallet for that chain must be in the request (`sol_wallet` for `sol`, `eth_wallet` otherwise) or it is `400 invalid_request`.

- **Ranking only, on the default route.** The transfer cost used for ranking is the route's measured fee; it excludes the gas you pay to send the transfer on your origin chain, which matters most on `eth`. No leg is added, dropped or repriced: `price_usdc_per_share` and every other per-leg figure are unchanged, and a leg on another chain is still a same-chain leg. To submit it, fund its chain first (for example via [`/bridge/quote`](bridging.md)), then re-quote.
- **Under `priority:"speed"` it also picks the origin.** It is the only chain a [cross-chain leg](#cross-chain-speed) may spend from, so `origin_chain` on such a leg always equals the value you sent. A cell already funded on its own chain still trades there. If `origin_chain` doesn't cover the amount, no cross-chain leg is offered at all — you never get a leg spending from a different chain.
- **`/quote/preview`** reads no balance, so under `"speed"` it prices as if the whole amount sits on `origin_chain` (`sol` when you omit it).
- A single-chain `base` or `robinhood` pin is never cross-chain, so `origin_chain` changes nothing there.

<a id="gas-on-a-leg"></a>
**Gas on a quote leg (`gasless`, `estimated_gas_usd`).** Every leg carries `gasless`. `true` = you sign an order, a settlement network broadcasts it, and the trade costs you **no native gas** — that is every `eth`, `robinhood` and `base` leg by default. `false` appears only on a [**speed-route** leg](#speed) (`priority:"speed"`), which you sign as a whole transaction that is then broadcast against **your own** native balance; those legs also carry `estimated_gas_usd`, the estimated USD cost of that broadcast (`null` when no USD gas price was available). The key can be **absent** on a Solana leg, where nothing upstream reports it — **absent is not `false`**; read `signable_payloads[0].type` when you need certainty. A `sol` leg carrying [`sol_fee_payer`](#sol-fee-payer) is `false` with `estimated_gas_usd` set: your user's wallet spends no SOL, but your sponsor does. Note `price_impact_bps` reads `0` on a speed-route leg: that route reports no impact, and `0` is already this field's "favorable or unreported" value, not a measured zero.

<a id="sol-fee-payer"></a>
**Sponsoring SOL gas (`sol_fee_payer`).** Every same-chain `sol` transaction needs SOL for its network fee, and a wallet holding almost none is refused at quote time with `422 no_routes`, `reason: "insufficient_gas"` (under 0.002 SOL, or under 0.01 SOL when the trade opens a token account); a sponsor that would co-sign later never gets the chance. Send `sol_fee_payer`, a sol wallet **you** fund, on `/quote/buy` and `/quote/sell` and each `sol` leg comes back one of two ways:

- **With `sol_fee_payer` on the leg** (echoing your address): that wallet is the transaction's fee payer and pays the network fees plus the rent of any token account the trade opens for your user (roughly 0.0016 to 0.0021 SOL on a first buy of a token; the account, and its rent, stay with the user's wallet). The leg reads `gasless: false` with `estimated_gas_usd` = what your sponsor pays. Sign the `solana_versioned_tx` **as issued** with **both** keys, the `sol_fee_payer` and the user's `sol_wallet`, and submit it as usual. **Never recompile it** (unlike a [cross-chain sol leg](#cross-chain-speed)): the quote is for exactly that transaction, and a recompiled one can be refused at broadcast.
- **Without it**: a market maker fills the order and pays its own fee. Sign with the user's wallet alone. Every `ondo` leg on `sol` comes back this way, so `sol_fee_payer` never pays for one: on a wallet's **first buy of an `ondo` token** the new token account's rent is the wallet's own, and a wallet short of it (keep about 0.01 SOL) loses the `ondo` leg.

Rules: one **fixed** address from quote to submit (a fee payer that changes address between the two cannot sign what was quoted); it needs `sol_wallet` and must differ from it; it is refused (`400 invalid_request`) beside `quote_only: true`, on `/quote/preview`, and is screened like your wallets. Naming it grants nothing: the transaction does nothing until it signs. Keep it funded for rent as well as fees: once it cannot cover them, its `sol` legs are refused and the quote reads `422 no_routes`. Cross-chain `sol` legs are unchanged.

**Send it on sells as well as buys.** It covers only the quote it rides on, and a sponsored buy leaves the user's SOL where it was: a wallet still holding almost no SOL is refused on its sell too unless that sell also carries `sol_fee_payer`. Once you send it, a leg that is not a market-maker fill is only ever the sponsored one, so a sponsor that cannot cover the fees and rent fails the leg even when the user's own wallet holds enough SOL (the quote drops it like a market-maker no-fill: `422 no_routes` with `reason: "no_market_maker_fill"` when that is the dominant reason, never `insufficient_gas`): keep the sponsor funded, or leave the field off for wallets that pay their own way.

**Price preview (`quote_only: true`).** Returns prices without an executable quote — for an estimate before committing. The wallet need **not** hold the funds, but you still pass `ownership_proof`. The response **omits** `quote_id`, `expires_at`, and every leg's `signable_payloads`; nothing is persisted, so there's no `/quote/{quote_id}/status` to poll and nothing to submit. Buy-only — sending `quote_only` to `/quote/sell` is rejected (`400 invalid_request`). Omit it (or set `false`) for a normal executable quote.

<a id="warnings"></a>
### `warnings[]` and the advisory acknowledgement

Every quote response — buy, sell and `quote_only` preview — carries a top-level `warnings[]`. It is **always present**, `[]` when there is nothing to disclose, so an empty list never means "an older build". On an executable quote a non-empty set is accompanied by `warnings_ack_token`, a 32-hex-character digest bound to that `quote_id` and that exact set. **A `quote_only` preview never carries the token**, warned or not: it has no `quote_id` to bind one to and nothing to submit it against — read its `warnings[]`, then re-quote executably when you want to trade.

```jsonc
{
  "quote_id": "qte_...",
  "tradfi_reference": null,
  "warnings": [
    { "code": "no_reference" },
    { "code": "low_volume", "thin_since": "2026-08-24T16:30:00.000Z" }
  ],
  "warnings_ack_token": "3f2a...c91b",
  "quotes": [ /* ... */ ]
}
```

Each entry has a `code` plus whatever material values that code carries. Two codes come from the price check; every other value is the routed venue's own `warn_reason` from the table below, so you learn **one** vocabulary rather than two — and, as there, an unrecognised code means "warned, reason unknown", not a schema violation.

| `code` | What it means | What to do |
|---|---|---|
| `no_reference` | No reference market price could be obtained for this asset, so nothing independent checked the quote's price. Permanent for assets our market-data provider does not cover; transient during a feed outage | Decide on the venue price alone, or skip the ticker. `tradfi_reference` is `null` on these quotes |
| `off_reference` | A reference exists and the quote sits beyond its band, in the direction that costs you | Re-quote in 30–60s; the band is not caller-tunable, so a bigger `max_slippage_bps` will not clear it |

**Warned quotes are executable — this API discloses, it does not gate.** `POST /trade/submit` accepts an **optional** `acknowledged_warnings`: echo the quote's `warnings_ack_token` and the acknowledgement is recorded beside the trade; omit it and the submit proceeds exactly as before. Sending a value that does not match the warnings served with that `quote_id` is refused with `422 warnings_not_acknowledged` rather than recorded — clear it by omitting the field, or by re-quoting and echoing the fresh token. On a clean quote (`warnings: []`) the field is ignored.

**Whether your own end users are shown any of this is your call and your record.** Treasures records what it served you on every trade, echo or not; it records nothing about what you told anyone downstream.

Beyond a plausibility bound the price check stops disclosing and refuses outright — `422 no_routes` with `reason: "price_implausible"`, no quote issued, no acknowledgement possible. See [`errors.md`](errors.md).

<a id="tradability"></a>
### Tradability warnings on quote legs

Any leg may carry three optional advisory fields describing **that leg's own venue** (its `ticker` + `protocol` + `chain`), raised by a background probe that quotes a ladder of buy sizes against every listed venue and watches whether real orders settle:

| Field | Values | Meaning |
| --- | --- | --- |
| `tradability` | `"thin"` \| `"untradable"` | `thin` = the venue fills, but not at every size. `untradable` = a full measurement window passed with no fill at any size. |
| `warn_reason` | `"settlement_failure"` \| `"no_price_feed"` \| `"no_fill_window"` \| `"no_settlements"` \| `"low_volume"` | Why the warning was raised — act per the table below. |
| `thin_since` | ISO-8601 string | When the warning was first raised. Present exactly when `tradability` is. |

**Advisory, never a block.** A warned leg is still planned, still priced, and still submittable — no leg is dropped, no quote is refused, and there is no request param to exclude warned venues. `untradable` means "nothing filled across a full measurement window", **not** "disabled". Decide with the reason:

| `warn_reason` | What it means | What to do |
|---|---|---|
| `settlement_failure` | A real order on this venue recently expired without settling — quotes here can look fine and still never fill | Prefer another `quote_index` / venue; if this is the only venue, warn the user before submitting |
| `no_price_feed` | The venue holds no price for this pair at all | Do not submit to this venue at any size; pick another venue or skip the ticker |
| `no_fill_window` | No probe size has filled here for weeks | Treat as likely-to-fail; prefer another venue |
| `no_settlements` | No value-bearing on-chain settlement observed for this venue in the census window | Treat as likely-to-fail; prefer another venue |
| `low_volume` | Measured on-chain trading volume is below a floor | Expect poor pricing on entry AND exit; keep sizes small or prefer another venue |

- **Absent ≠ null.** All three keys are omitted, never sent as `null`. An absent `tradability` means the venue is **unmeasured or unwarned** — never "healthy, value null". `warn_reason` can also be absent beside a *present* `tradability`: that warning predates the reason field, so read it as "reason not recorded", never "no reason".
- **`warn_reason` is an open vocabulary.** New values are added over time; an unrecognised one means "warned, reason unknown" — treat it like any reason above rather than ignoring it.
- **Sell legs publish side-neutral reasons only.** `/quote/sell` legs carry the same three fields, but only when the reason is `low_volume`, `no_price_feed` or `no_settlements`. A venue warned for `no_fill_window` or `settlement_failure` — both buy-sided — emits **nothing at all** on a sell, and so does a warning whose reason was never recorded. Nothing here ever marks a holding unsellable.
- **The value is not stable over a venue's lifetime.** A `low_volume` warning flips to `settlement_failure` once a real order dies there. Re-read it per quote; don't cache it.
- Same fields, venue-by-venue and per ticker before you quote: [`data.md`](data.md#tradability-warnings). A whole-quote refusal is a different tier — see `422 no_routes` in [`errors.md`](errors.md).

### Signable payload shapes

A leg's `chain` determines the variant:

| `chain` | `type` | Payload field | Sign / submit as |
| --- | --- | --- | --- |
| `sol` | `solana_versioned_tx` | `tx_base64` — unsigned `VersionedTransaction` | sign with Solana key → `{ type: "solana_versioned_tx", signed_tx_base64 }`; on a leg carrying `sol_fee_payer`, also sign with that wallet, as issued ([sponsoring SOL gas](#sol-fee-payer)) |
| `eth` | `evm_eip712_typed_data` | `typed_data` — full EIP-712 object | sign typed data (`eth_signTypedData_v4`) → `{ type: "evm_eip712_signature", signature: "0x..." }` |
| `robinhood` | `evm_eip712_typed_data` (one per leg, chain 4663) | `typed_data` — full EIP-712 object (gasless order) | sign typed data (`eth_signTypedData_v4`) → `{ type: "evm_eip712_signature", signature: "0x..." }` — **same as `eth`** (see [Robinhood](#robinhood)) |
| `base` | `evm_eip712_typed_data` (one per leg, chain 8453) | `typed_data` — full EIP-712 object (gasless order) | sign typed data (`eth_signTypedData_v4`) → `{ type: "evm_eip712_signature", signature: "0x..." }` — **same as `eth`** (see [Base](#base)) |
| `robinhood` / `base` **with `priority:"speed"`** | `evm_eip1559_tx` (8453) or `evm_legacy_tx` (4663) — **one or two of them** | `tx_hex` — a **complete** unsigned transaction (nonce, gas, fees already set), plus `role` (`approve` \| `swap`), `approval_spender` (null on the approve), `chain_id`, `nonce`, `gas` and the fee fields | sign each payload's bytes as-is (`signTransaction`) → one `{ type: "evm_signed_tx", signed_tx_hex: "0x..." }` per payload, **all of them**; **Treasures broadcasts them** — see [speed route](#speed) |
| `robinhood` / `base` **with `priority:"speed"` + `execution:"user_operation"`** | `evm_calls` (exactly one per leg) | `calls[]` — one or two `{ role, to, data, value:"0" }` (`approve` first when present, then `swap`), plus `sender`, `chain_id`, `entry_point` (v0.7) and `approval_spender` | pack the calls into ONE ERC-4337 v0.7 UserOperation from your MAv2-delegated wallet, or one with no code yet plus its `eip7702Auth` (`execute` / `executeBatch` in order), sponsor with your paymaster, sign, return `{ type: "evm_user_operation", user_operation }`; **Treasures submits it to a bundler** — see [user operation](#user-operation) |
| any `chain` **with `priority:"speed"` + `origin_chain` present (cross-chain)** | `solana_versioned_tx` (sol origin) or `evm_eip1559_tx`/`evm_legacy_tx` (EVM origin, `role` may be `"deposit"`) or `evm_calls` (EVM origin, `execution:"user_operation"`) | same field shapes as the matching same-chain row above, keyed on **`origin_chain`**, not `chain` | sign per the origin's shape — see [cross-chain speed](#cross-chain-speed) |

> By default the `eth`, `robinhood` and `base` quote payloads are **all** `evm_eip712_typed_data` — off-chain order signatures you sign but **never broadcast**. The `typed_data.domain.chainId` tells you which network the order settles on (`1` / `4663` / `8453`) — sign it as given, never rewrite it. A [speed-route](#speed) leg is the one trade payload that is a real transaction (`evm_eip1559_tx` / `evm_legacy_tx`): you still don't broadcast it — you sign the given bytes and Treasures sends them. **The only EVM payload you broadcast yourself is the bridge payload** (`evm_eip1559_tx`, see [`bridging.md`](bridging.md)) — and unlike a speed-route payload, the bridge one carries **no nonce**, which you must set. Branch on `type`, never on `chain` alone.

**A typed-data leg that carries `approval_spender`.** An `evm_eip712_typed_data` leg may include an `approval_spender` next to `typed_data`. Approve that spender for the leg's input token once (an on-chain allowance, paid with the chain's native gas), then sign the typed data and submit the signature as `{ type: "evm_eip712_signature", signature }`, as above. Such an order lives about **192 seconds**, and the leg's own `expires_at` is the time to sign by. If a submit returns an indeterminate state rather than a clean refusal, **poll `/quote/{quote_id}/status` and never re-quote and submit again**: the first order may still fill. If an order expires unfilled, the leg is `failed` with `quote_expired`, and a re-quote of the same wallet and token may be served by a different venue for about 10 minutes.

```ts
// Solana: deserialize, sign in place, re-serialize.
import { Keypair, VersionedTransaction } from "@solana/web3.js";
function signSol(payload: { tx_base64: string }, keypair: Keypair) {
  const tx = VersionedTransaction.deserialize(Buffer.from(payload.tx_base64, "base64"));
  tx.sign([keypair]);
  return { type: "solana_versioned_tx" as const,
    signed_tx_base64: Buffer.from(tx.serialize()).toString("base64") };
}

// Ethereum: EIP-712 over the order typed data. Strip EIP712Domain — viem auto-injects it.
import { privateKeyToAccount } from "viem/accounts";
async function signEvm(payload: { typed_data: any }, account: ReturnType<typeof privateKeyToAccount>) {
  const { domain, types, primaryType, message } = payload.typed_data;
  const { EIP712Domain: _omit, ...typesNoDomain } = types;
  const signature = await account.signTypedData({ domain, types: typesNoDomain, primaryType, message });
  return { type: "evm_eip712_signature" as const, signature };
}
```

> **Embedded / managed wallets:** the EVM path works unchanged — `signTypedData` is universal across embedded EVM wallets. For **Solana** you won't hold a raw `Keypair`: pass the deserialized `VersionedTransaction` to your wallet's **transaction signer** — **not** `signMessage` (that's only for the ownership proof). Most managed signers (incl. Privy `signTransaction`) return the **signed transaction** — re-serialize it to `signed_tx_base64`. The `addSignature` path — `tx.addSignature(new PublicKey(walletPubkey), sigBytes)` before `serialize()` — is the fallback **only** for signers that hand back a raw 64-byte signature instead of a signed tx. Sign **without** broadcasting; `/trade/submit` does the broadcast. The wallet handle is the same one you use in [`auth.md`](auth.md#embedded-wallets).

Both output shapes drop straight into `/trade/submit` as `signed[i].signed_payloads`.

## `POST /quote/sell`

Shares → USDC. Server reads holdings across every chain × protocol — sol/eth from indexed holdings, robinhood/base sized live against your own on-chain balance — then greedy-fills `amount_shares` from the best-priced pools. Robinhood (and base) positions **join the unpinned fill**: a `sell all` no longer needs a `chain:"robinhood"` pin to reach a robinhood position. Mixed-currency pools are ranked on comparable USD proceeds (net of what converting USDG back costs), never nominal parity. A pinned `chain` still narrows the sell to **that one venue**; an array narrows it to **those venues** (see [Robinhood](#robinhood) / [Base](#base)). **Same response shape as `/quote/buy`**, with these differences:

- request: `amount_shares` (18 decimals max) replaces `amount_usdc`.
- `chain` and `protocol` accept the same one-value / array / null shapes as `/quote/buy`.
- `preferred_chain` names the chain to sell from **first** — a preference, not a filter: the remaining chains still fill whatever is left, in the usual best-price order. Must be one of the chains in `chain` when you send `chain`. The preferred chain's holdings are priced first; whatever it does not fill continues over the remaining chains **and** over any preferred-chain holding that could not be priced on that first attempt, so the preference costs at most one extra pricing attempt and can never leave a sell short of what the same sell would have covered without it.
- `priority: "speed"` works the same way as on a buy — robinhood/base legs come back as [speed-route](#speed) transactions you sign whole, `eth` holdings are never part of the fill, and a chain the speed route can't serve is dropped from it (`speed_route_unavailable`). On a sell the spent token is the **stock token**; if it is not yet approved to the router, the leg's first payload is the bundled `approve` for it — sign both. One sell-only exception: a position the speed route answers `no_routes` for comes back on its gasless route under a [`speed_route_fallback`](#speed) warning, and that order needs your own approval first.
- `payout_chain` (`"sol"` | `"eth"` | `"base"`, default `null`) pays the sale's USDC out on that chain, to your own wallet there. A position held on another chain can then sell **cross-chain as one leg** (marked by `payout_chain` on the leg), whatever the `priority`; its `eth` / `base` payloads are `evm_signed_tx` pairs rather than `evm_eip712_typed_data`. See [payout chain](#payout-chain).
- each quote carries `shares_consumed` + `tokens_consumed` + `estimated_output_usdc` instead of `estimated_output_*`.
- response adds `"totals": { "shares_total": "0.5", "usdc_total_estimated": "117.10" }`.
- `signable_payloads` shapes are identical (sol → `solana_versioned_tx`, eth / robinhood / base / arbitrum / bnb → `evm_eip712_typed_data`).
- all other buy fields carry over unchanged: `quote_index`, `chain`, `protocol`, `price_usdc_per_share`, `base_asset`, `amount_base`, `expires_at` (per leg, but a sell signs every leg, so the earliest binds: the top-level value), `cost_breakdown_bps`, `tradfi_reference`. On a sell, `amount_base` equals `estimated_output_usdc` base-denominated (USDG on robinhood).
- a sell refused for its size (`422 no_routes`) may carry `min_notional_usdc`: a **USDC value**, not a share count, that the shares it could not place fell short of at the reference price. Re-quote a share amount worth at least that much. A Solana position worth less than its cell's minimum may not be sellable there until topped up ([small positions](data.md#small-positions)).

**Sell submission rule.** Sell legs are **additive** — sign + submit **every** `quote_index` returned. Subset → `400 incomplete_submit`. To sell from one chain only, re-quote with `chain` pinned; to sell from a subset, send an array.

<a id="preview"></a>
## `POST /quote/preview` — indicative prices, no wallet

Prices a buy with **no wallet and no ownership proof** — the route for a screen, a watchlist, or "what would this cost?". Unlike every other quote route it **requires your integrator key**: send `X-API-Key: tik_…`. No key is `401 invalid_api_key`; a read-only `trk_` reporting key is `403 insufficient_scope` (it reaches the reporting routes and nothing else).

- **Body = the `/quote/buy` body minus `sol_wallet`, `eth_wallet`, `ownership_proof` and `quote_only`.** All four are rejected as unknown fields (`400 invalid_request`) — there is no wallet to bind, so there is nothing to prove and nothing to execute. `ticker`, `amount_usdc` and `max_slippage_bps` are required; `chain`, `protocol` and `preferred_chain` behave exactly as on `/quote/buy`, and so does [`origin_chain`](#origin-chain), except that under `"speed"` the preview assumes the whole amount sits on it (`sol` when omitted).
- **Response = the `/quote/buy` shape minus `quote_id`, `expires_at`, every leg's `signable_payloads`, and `warnings_ack_token`.** Everything else is there, including `warnings[]` (always present, `[]` when clean) and each leg's `chain`, `protocol`, `base_asset` and `cost_breakdown_bps` — so read a preview leg's amounts with the same `chain` + `base_asset` care as a real one.
- **Nothing is stored and nothing is executable.** No `/quote/{quote_id}/status` to poll, nothing to submit, and no `expires_at` to race. **Use this for indicative prices; use `/quote/buy` for anything you intend to sign** — the price you preview is not a price you hold.
- **10-second cache + a shared ceiling.** Identical requests inside a 10-second window are answered from one upstream fan-out; a refusal is never cached. "Identical" is judged on the request's meaning, not its bytes: `amount_usdc` is matched **exactly**, so a one-cent change is a different request, while `chain` and `protocol` are compared as **sets** — a single value and its one-element array (`"sol"` and `["sol"]`) are the same request. On top of the usual per-IP and per-organisation limits this route carries a **global ceiling shared by every caller**, so a `429` here can be someone else's traffic rather than your own quota — honour `Retry-After` and re-check, don't assume you are throttled for the minute.
- **`priority: "speed"` is accepted here** and prices what an executable speed request would route. There is no wallet, so the conditions that depend on one — your token balance, and whether the leg will carry a bundled `approve` — can't be known; they surface only on `/quote/buy` or `/quote/sell`.
- `422 no_routes` and `422 basket_price_unavailable` mean exactly what they mean on `/quote/buy`.

## `POST /trade/submit`

Atomic submission of signed payloads. No `ownership_proof` — the signed payloads are the auth.

```jsonc
// BUY — exactly ONE quote_index (>1 → 400 quote_index_mismatch)
{ "quote_id": "qte_...", "signed": [
  { "quote_index": 0, "signed_payloads": [{ "type": "solana_versioned_tx", "signed_tx_base64": "..." }] }
] }

// SELL — ALL quote_index values (subset → 400 incomplete_submit)
{ "quote_id": "qte_...", "signed": [
  { "quote_index": 0, "signed_payloads": [{ "type": "solana_versioned_tx", "signed_tx_base64": "..." }] },
  { "quote_index": 1, "signed_payloads": [{ "type": "evm_eip712_signature", "signature": "0x..." }] }
] }

// A speed-route leg (priority:"speed") replies with the whole signed transaction — see #speed.
// A leg that issued TWO payloads (approve + swap) gets both back, IN THE ORDER THEY WERE ISSUED.
// The server matches each by nonce, but idempotency hashes the array — a replay that reorders the
// entries is treated as a new submit (409 leg_already_submitted), so keep the issued order.
{ "quote_id": "qte_...", "signed": [
  { "quote_index": 0, "signed_payloads": [
    { "type": "evm_signed_tx", "signed_tx_hex": "0x02f8..." },   // role: approve (nonce n)
    { "type": "evm_signed_tx", "signed_tx_hex": "0x02f8..." }    // role: swap    (nonce n+1)
  ] }
] }

// response 200
{
  "results": [
    { "quote_index": 0, "trade_id": "trd_...", "status": "completed", "tx_hash": "<sol sig>", "order_hash": null, "error_code": null },
    { "quote_index": 1, "trade_id": "trd_...", "status": "broadcast",  "tx_hash": null, "order_hash": "<eth order hash>", "error_code": null }
  ],
  "failed_legs": []   // populated if a sibling leg's internal invariant broke;
                      // each entry: { quote_index, error_code: "internal_error" }
}
```

`POST /trade/submit/batch` runs up to 25 of these in one request, answered per item in request order — see operation `submitTradeBatch` in the `openapi.yaml` published with this skill.

### Submit-time leg statuses → how they map to `/quote/{id}/status`

| Chain | Submit `status` | Meaning | `/status` leg `status` | Agent action |
| --- | --- | --- | --- | --- |
| sol | `completed` | confirmed on-chain | `completed` (terminal) | none |
| sol | `failed` | upstream rejected (bad sig, expired, a market maker declined the fill, or the transaction did not land: read `error_code`) | `failed` (terminal) | re-quote (on `not_landed` with a `tx_hash`, check that transaction on chain first) |
| sol | `broadcast_unknown` | lost upstream response: may or may not have landed | `pending` | **DO NOT retry.** Poll status |
| eth | `broadcast` | gasless order accepted and live | `pending` | poll until fill/fail |
| eth | `broadcast_unknown` | submit transport failed but order may be live | `pending` | poll; upstream resolves either way |
| eth | `broadcast_failed` | upstream 4xx reject (bad allowance/sig) | `broadcast_failed` (terminal) | re-quote after fixing root cause |
| robinhood | `broadcast` \| `broadcast_unknown` \| `broadcast_failed` | same gasless model as `eth` — the server relayed your signed order to the 4663 settlement network | `pending` until the order fills → `completed`/`failed` | poll `/status` (server also backfills; see [Robinhood](#robinhood)) |
| base | `broadcast` \| `broadcast_unknown` \| `broadcast_failed` | same gasless model as `eth` — the server relayed your signed order to the 8453 settlement network | `pending` until the order fills → `completed`/`failed` | poll `/status` (server also backfills; see [Base](#base)) |
| bnb | `broadcast` \| `broadcast_unknown` \| `broadcast_failed` | same gasless model as `eth`: the server relayed your signed order to the 56 settlement network | `pending` until the order fills → `completed`/`failed` | poll `/status` (server also backfills; see [BNB Smart Chain](#bnb)) |
| robinhood / base with `priority:"speed"` | `broadcast` \| `broadcast_unknown` \| `broadcast_failed` | your signed transaction was broadcast (`tx_hash` set — on a two-payload leg the approve went out and `tx_hash` is the swap's, sent once the approve mines), or refused before it was sent (`broadcast_failed` — bind, balance, native gas, simulation revert, nonce, `approve_failed`; nothing reached the chain except, on `approve_failed` after the approve was sent, the approve itself — and on `approve_failed` `tx_hash` is `null`, because the swap was never broadcast) | `pending` until the receipt lands, then `completed`/`failed` | poll; on `broadcast_failed` act per `error_code`, then re-quote |

`/status` legs **never** carry `broadcast`, `broadcast_unknown`, or `in_progress` (the latter is an `aggregate_status` value only). Only `broadcast_failed` survives untouched as a terminal failure.

- **Idempotency.** `(quote_id, quote_index)` is the dedup key, cached **24h**. Same `(quote_id, quote_index)` + same signed payload → cached prior result (200, same `tx_hash`). Different payload for an already-broadcast leg → `409 leg_already_submitted` carrying the original handle — `tx_hash` for a landed sol / completed EVM leg, or `order_hash` for an EVM leg still in-flight (read whichever is non-null). Safe to retry on network glitch.
- **`error_code` at submit** (when a leg is `failed`/`broadcast_failed`): same per-leg enum as `/status` below. `failed_legs[]` uses `internal_error` only.
- **Atomicity.** Validation (shape, signer recovery, payload-type) is all-or-nothing pre-broadcast → any leg fails to validate, none broadcast (`400 incomplete_submit` / specific error). After validation, broadcast is best-effort per leg: legs that landed stay irreversibly on-chain even if later ones fail. Re-quote any `failed_legs[]` indices on a fresh `quote_id`.
- **A leg on the bnb self-broadcast lane** (a `bnb` leg you sign as whole transactions or as one UserOperation, which Treasures sends for you) can be checked before any leg of the submit is sent. Where it is, a refusal stops the whole submit and nothing is sent or recorded: signed bytes or an op that do not match the quote are `400 incomplete_submit` (re-sign); a stored leg that no longer fits its route is `502 order_unexpected` (re-quote); signed bytes or an op another quote already holds are `409 leg_already_submitted`; a leg that could not be checked yet is `503 preflight_unavailable` (retry the same submit after `Retry-After`). These checks then never arrive as a per-leg `broadcast_failed` with `invalid_signature`. Balance, allowance, native gas, simulation and bundler refusals stay per leg.

## `GET /quote/{quote_id}/status`

Aggregate + per-leg view. Poll at `poll_after_ms`: `1250` while a [speed-route](#speed) leg is in flight (it settles by receipt within a block or two), `3250` when only gasless or Solana legs remain (their upstream status is synced at most every 3 s per leg, so polling faster only returns the cached view) or a speed-route leg has sat unmined past 5 min. On a cached response (`is_cached: true`) the value is the time left on that cached view rather than the full window, so a client that polls late is not asked to wait another one — it is still never below 1000. Never faster than 1 Hz.

```jsonc
{
  "quote_id": "qte_...",
  "aggregate_status": "in_progress" | "completed" | "partial_failed" | "all_failed",
  "is_cached": false,
  "poll_after_ms": 1250,                 // while in_progress: the window, or what is left of a cached one; null once terminal (stop polling)
  "legs": [{
    "quote_index": 0, "trade_id": "trd_...", "ticker": "AAPL",
    "chain": "sol" | "eth" | "robinhood" | "base" | "arbitrum" | "bnb", "protocol": "ondo" | "xstocks" | "robinhood" | "coinbase" | "reality" | "backpack" | "bstocks", "side": "buy" | "sell",
    "tx_hash": "...", "order_hash": null,   // see tx_hash/order_hash split at top of file
    "status": "pending" | "completed" | "failed" | "broadcast_failed",
    "error_code": null,
    "filled_shares": "0.3", "filled_tokens": "0.3", "filled_usdc": "70.26",  // "0" unless status=="completed" — a terminal failed/broadcast_failed leg also reads "0"
    "last_synced_at": 1730000050
  }]
}
```

Per-leg `error_code` (when `status` is `failed`/`broadcast_failed`):

| Code | Meaning | Action |
| --- | --- | --- |
| `invalid_signature` | Payload malformed or doesn't recover to the quote-bound wallet | re-sign with the correct wallet |
| `quote_expired` | Cached quote / order / blockhash no longer valid | re-quote |
| `not_enough_balance_or_allowance` | (any EVM venue) wallet lacks token balance, or allowance to that chain's settlement contract; on a single-payload [speed-route](#speed) leg the target is the payload's own `approval_spender`, checked before anything is sent (a two-payload leg checks balance only: its approve is what fixes the allowance) | set the allowance **on that chain** ([approvals](#first-time-approvals)) or fund, then re-quote |
| `provider_error` | Other upstream rejection; also, on a [speed-route](#speed) leg, a pre-flight read or simulation that never came back. Nothing was sent in that case | re-quote; retry on persistent failure |
| `status_check_exhausted` | Eth order sat > 1h unresolved, or a speed-route transaction > 6h (operator handoff) | re-quote |
| `nonce_conflict` | Speed route only: another transaction from this wallet took the nonce, and yours never mined | Wait for your earlier trade on that chain to reach a terminal status, then re-quote (only a new quote issues a new nonce) |
| `insufficient_native_gas` | Speed route only: the signed gas × fee exceeds the wallet's native balance on that chain | Fund native ETH on that chain, then re-quote |
| `swap_reverted` | Speed route: the swap reverted, in simulation (nothing sent, no gas spent) or on chain. The market moved past the quote's minimum return, or, on a UserOperation leg, your `callGasLimit` was too low for the calls. Same-chain `sol` leg: reported as failed by the execution venue with an on-chain program error; its signature is on `tx_hash` | re-quote; on a UserOperation leg, if the fresh quote reverts again, raise `callGasLimit` (see UserOperation legs) and re-sign |
| `market_maker_rejected` | Same-chain `sol` only: the market maker refused the fill when the transaction was sent | re-quote, possibly at another size |
| `too_many_open_orders` | `bnb` only: the venue refused the order because this wallet already holds its limit of open orders. Nothing was traded | re-quote, which may route elsewhere |
| `not_landed` | Same-chain `sol` only: the transaction was reported as failing to land. Whether it can still land later is not established. A wallet holding less of the token the leg spends than its input also ends here: the balance is not checked before sending | when the leg carries a `tx_hash`, check that transaction on chain before trading the same size again; check the wallet holds the leg's input; then re-quote |
| `tx_dropped` | Speed route only: the transaction was accepted, then evicted without mining, and a re-send did not recover it | re-quote and re-sign |
| `approve_failed` | Speed route only, two-payload leg: the bundled `approve` reverted (in simulation — nothing sent — or on chain), or did not land within 10 minutes; the swap was never sent | re-quote — if the approve did mine, the new quote is single-payload |
| `sponsorship_rejected` | [`execution:"user_operation"`](#user-operation) only: your paymaster refused to sponsor the op (deposit / stake / rate limit / policy signature / paymaster revert) — nothing was submitted | fix the sponsorship under your Gas Manager policy, re-sign, re-submit (the quote is still valid inside its window) |
| `quote_stale` | [Cross-chain speed](#cross-chain-speed) only, sol origin: the deposit's blockhash expired before broadcast — nothing left the wallet. Per-leg code, distinct from the top-level `410` at submit | re-quote |
| `deposit_reverted` | [Cross-chain speed](#cross-chain-speed) only, EVM origin: the deposit reverted past the retry window | re-quote |
| `refunded` | [Cross-chain speed](#cross-chain-speed) only: the intent could not fill; your deposit was returned to the origin wallet | re-quote |
| `delivered_other_currency` | [Cross-chain speed](#cross-chain-speed) only: you were delivered a stablecoin instead of the destination token | terminal — nothing to retry |
| `cross_chain_unsettled` | [Cross-chain speed](#cross-chain-speed) only: 6 hours with no terminal outcome after the deposit left your wallet | do NOT re-quote — it may still settle; wait it out |

> `internal_error` is `/trade/submit`-only (in `failed_legs[]`); never appears here. Re-quote those indices on a fresh `quote_id`.

Stop polling once `aggregate_status` ∈ `{completed, partial_failed, all_failed}` — equivalently, once `poll_after_ms` is `null`:

| Condition | `aggregate_status` |
| --- | --- |
| Any leg still `pending` | `in_progress` |
| All terminal **and all** `completed` | `completed` |
| All terminal, ≥1 `completed` + ≥1 failed | `partial_failed` |
| All terminal, **none** `completed` | `all_failed` |

`completed` is reachable **only** when every leg is `completed` — one `broadcast_failed` always demotes to `partial_failed`/`all_failed`. Don't trust aggregate alone for "did all legs land"; check per-leg too.

<a id="robinhood"></a>
## Robinhood Chain (`chain:"robinhood"`) — sign-only, gasless, priced in USDG

A venue that trades **Robinhood Stock Tokens** on **Robinhood Chain** (chain id **4663**), priced in **USDG**. **Execution is byte-identical to the [`eth` venue](#signable-payload-shapes):** the quote returns one `evm_eip712_typed_data` order — sign it with `eth_signTypedData_v4` (the same `signEvm` helper; strip `EIP712Domain`), submit `{ type:"evm_eip712_signature", signature }`, then poll `/status` (`order_hash` while in-flight → `tx_hash` on fill; the server also backfills stuck orders). **You broadcast no trade, pay no trade gas, and need no 4663 RPC to trade**; the one on-chain step is a one-time allowance (point 5). (Short version: pre-flight trap #6 in [`../SKILL.md`](../SKILL.md).)

Five things differ from `eth` — everything else carries over unchanged:

1. **Priced in USDG, not USDC.** Read `base_asset:"usdg"` + `amount_base`; the `_usdc`-named fields (`amount_usdc`, `price_usdc_per_share`, `estimated_output_usdc`, …) all carry **USDG** here. Detect the venue with `base_asset === "usdg"` — never the field's mere presence (it's on sol/eth legs too, as `"usdc"`).
2. **Auto-routed — no longer pin-only.** A `chain:null` request co-ranks robinhood against sol/eth (on comparable cost, so a USDG leg never wins on a nominal artifact), and an unpinned sell greedy-fills robinhood positions alongside the rest. Pass `chain:"robinhood"` only to force the venue. **Consequence: code written when this venue was pin-only may receive a USDG leg it never expects — branch on `base_asset`, not on whether you sent `chain`.** Your `eth_wallet` (the same 0x EOA) is the signer on 4663.
3. **Listing is not liquidity.** Many listed Robinhood tokens have little or no settlement liquidity and return `422 no_routes` even though they list on `/stocks/tickers`. Read `tradability` and `min_trade_size_usd` on the `robinhood` block first, and treat `no_routes` as "not fillable right now".
4. **No external-row reconciler — you MUST submit to get a `/trades` row.** For `sol`/`eth`, tokens acquired outside Treasures reconcile in as a synthetic `external` row; Robinhood positions do **not** (holdings read live from your 4663 balance), so an unsubmitted trade is **absent from `/trades`** with **no cost basis** no matter what. `/portfolio` does not wait for submission, though: your 4663 Stock Tokens are read for **any** wallet when you send your `tik_` integrator key (and otherwise for every wallet Treasures knows on any chain) — snapshotted for 30 s and invalidated the moment a trade settles — so a token transferred in from outside shows exactly like one bought here (one timing difference: on a chain where the wallet held no stock tokens, a token transferred in can take up to 10 minutes to appear; a trade through this API still appears as soon as it settles). `X-API-Key` is OPTIONAL on `/portfolio`, so an ANONYMOUS call for an `eth_wallet` Treasures has never seen gets an empty `positions` list and is not flagged `partial` — **send the key and that case disappears**; `usdg.robinhood` cash is never gated either way — it still reads live even for an unknown wallet. Submitted trades get **on-chain-observed** cost basis + P&L (realized from the fill, same fidelity as `eth`).
5. **One-time allowance on 4663, to a different spender.** The settlement contract pulls your USDG (buy) or Stock Token (sell), so the wallet needs an ERC-20 allowance on 4663 to **`0x5A705DE8982235a7fa45bB83dCaCf03a211389C7`**, Robinhood Chain's own limit-order contract. Unlike Ethereum, Base, Arbitrum and BNB Smart Chain it is **not** `0x1111…0a65`, so an approval made for those chains' address grants nothing here. Sending it is an ordinary 4663 transaction, so keep a small ETH float on 4663. Skipping it surfaces as `not_enough_balance_or_allowance`. (A [speed-route](#speed) leg bundles its own approve, to the router named in its payload.)

**Funding:** hold **USDG** on 4663 to buy, or **Stock Tokens** to sell. [`/bridge/quote`](bridging.md) can move USDC from any other supported chain into USDG on 4663 (that bridge is also the USDC→USDG swap); getting Stock Tokens onto 4663 is out-of-band. Buy and sell are both supported; a sell trades Stock Token → USDG, sized against your on-chain 4663 balance.

The single quote leg (`chain`/`protocol` both `"robinhood"`):

```jsonc
{
  "quote_index": 0,
  "chain": "robinhood",
  "protocol": "robinhood",
  "base_asset": "usdg",            // spend currency — the _usdc-named fields carry USDG on this venue
  "amount_base": "100",            // USDG spent (read this, not amount_usdc)
  "price_usdc_per_share": "325.98",
  "estimated_output_shares": "0.3067", "estimated_output_tokens": "0.3067",
  "cost_breakdown_bps": { "treasures_fee_bps": 10, "dex_swap_fee_bps": 30, "estimated_slippage_bps": 45 },
  "expires_at": 1730000060,        // THIS leg's signing deadline: submit enforces it, not the top-level
  "signable_payloads": [
    { "type": "evm_eip712_typed_data", "typed_data": { "domain": {}, "types": {}, "primaryType": "Order", "message": {} } }
  ]
}
```

<a id="base"></a>
## Base (`chain:"base"`) — sign-only, gasless, priced in Base-native USDC

A co-ranked venue that trades **Coinbase B20 tokenized equities** on **Base** (chain id **8453**), priced in **Base-native USDC**. **Execution is byte-identical to the [`eth` venue](#signable-payload-shapes):** the quote returns one `evm_eip712_typed_data` order — sign it with `eth_signTypedData_v4` (the same `signEvm` helper; strip `EIP712Domain`), submit `{ type:"evm_eip712_signature", signature }`, then poll `/status` (`order_hash` while in-flight → `tx_hash` on fill; the server also backfills stuck orders). **You broadcast no trade, pay no trade gas, and need no 8453 RPC to trade.** (Short version: pre-flight trap #7 in [`../SKILL.md`](../SKILL.md).)

Five things differ from `eth` — everything else carries over unchanged:

1. **`base_asset` is `"usdc"`, but not *that* USDC.** Base settles in **Base-native USDC `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`** — a different contract from mainnet's `0xA0b8…eB48`. The `_usdc`-named fields are genuine USDC amounts, so no unit translation is needed (unlike Robinhood's USDG), but **resolve the contract from the leg's `chain`, never from `base_asset`**. Balances on the two chains are not fungible and do not aggregate.
2. **Joins `chain:null` selection once minted + priceable.** Like robinhood, a base cell is co-ranked in the unpinned selection — but only for tickers with minted supply (point 3), and a listing that can't be priced drops out silently, so unpinned base legs are rare in practice today. Pass `chain:"base"` to force the venue. Your `eth_wallet` (the same 0x EOA) is the signer on 8453. A `protocol` pin is optional, but the only valid value is `"coinbase"`; any other → `422 no_routes`.
3. **Supply-gated listings — trust `/stocks/tickers`, not a hardcoded list.** Coinbase deployed its B20 contracts **unminted**, and Treasures hides a cell until real supply exists. Until a ticker is minted it is absent from `available_chains`, its `coinbase` listing block carries `address: null`, and it contributes no price — a buy returns `422 no_routes`. The set grows as Coinbase mints, so **discover it per-ticker at runtime**. (Sells are never supply-gated: an existing holder can always exit.)
4. **One-time allowance on 8453 — and a small ETH float to send it.** The order is filled by a settlement contract that pulls your input token, so the wallet needs an ERC-20 allowance **on Base**: USDC to buy, the B20 token to sell. The spender is `0x111111125421ca6dc452d289314280a0f8842a65` — textually the same address as Ethereum's, but **an Ethereum approval grants nothing on Base**; allowances are per-chain. Sending that `approve()` is an ordinary Base transaction, so keep a **small ETH float on 8453** (Base runs sub-gwei — a few dollars covers many approvals). Skipping it surfaces as `not_enough_balance_or_allowance`. The trade itself remains gasless.
5. **On `/portfolio` for any wallet when you send your key; cash reads live regardless — but no reconciler, so you MUST submit to get a `/trades` row.** `/portfolio` reports B20 positions (`chain:"base"`, `protocol:"coinbase"`) and your Base USDC cash under **`usdc.base`** — Base-native USDC, a *different contract* from mainnet USDC. Positions are read for **any** wallet when you send your `tik_` integrator key (and otherwise for every wallet Treasures knows on any chain) — snapshotted for 30 s and invalidated when a trade settles — so a token transferred in directly shows exactly like one bought here (one timing difference: on a chain where the wallet held no stock tokens, a token transferred in can take up to 10 minutes to appear; a trade through this API still appears as soon as it settles); an ANONYMOUS call for an `eth_wallet` Treasures has never seen gets an empty `positions` list and is not flagged `partial`, so **send the key**. **Cash is never gated** — it still reads live even for an unknown wallet. Native ETH on 8453 is not reported — read that from your own RPC. A Base trade you never submit is still absent from `/trades` and `/settlements` with no cost basis, regardless of what `/portfolio` shows. Submitted trades do get on-chain-observed cost basis + P&L and appear in both.

**Funding:** hold **USDC on Base** to buy, or **B20 tokens** to sell. [`/bridge/quote`](bridging.md) can move USDC onto 8453 from any other supported chain. Buy and sell are both supported; a sell trades B20 → USDC, sized against your on-chain 8453 balance.

The single quote leg (`chain:"base"`, `protocol:"coinbase"`):

```jsonc
{
  "quote_index": 0,
  "chain": "base",
  "protocol": "coinbase",
  "base_asset": "usdc",            // Base-native USDC — resolve the contract from `chain`, not this
  "amount_base": "100",            // USDC spent on 8453
  "price_usdc_per_share": "325.98",
  "estimated_output_shares": "0.3067", "estimated_output_tokens": "0.3067",
  "cost_breakdown_bps": { "treasures_fee_bps": 10, "dex_swap_fee_bps": 30, "estimated_slippage_bps": 45 },
  "expires_at": 1730000060,        // THIS leg's signing deadline: submit enforces it, not the top-level
  "signable_payloads": [
    { "type": "evm_eip712_typed_data", "typed_data": { "domain": { "chainId": 8453 }, "types": {}, "primaryType": "Order", "message": {} } }
  ]
}
```

<a id="arbitrum"></a>
## Arbitrum (`chain:"arbitrum"`): sign-only, gasless, Reality stock tokens

A co-ranked venue that trades **Reality** tokenized stocks (`protocol:"reality"`) on **Arbitrum One** (chain id **42161**), priced in **Arbitrum-native USDC `0xaf88d065e77c8cC2239327C5EDb3A432268e5831`**. Execution is the [`eth` venue's](#signable-payload-shapes): one `evm_eip712_typed_data` order to sign with `eth_signTypedData_v4`, submitted as `{ type:"evm_eip712_signature", signature }`, then `/status` (`order_hash` while in flight, `tx_hash` on fill). What differs:

1. **One cell.** `reality` pairs only with `chain:"arbitrum"`, and its listing block has the single-address shape of `coinbase` (`address`, `share_multiplier`, `token_ticker`). A cell is listed once its token has supply, so read `available_chains` rather than assuming; the `_usdc`-named fields are genuine USDC, but resolve the contract from `chain`.
2. **One-time allowance on 42161, and a small ETH float to send it.** USDC to buy, the stock token to sell, to `0x111111125421ca6dc452d289314280a0f8842a65`. Allowances are per-chain: an approval on Ethereum or Base grants nothing here. Skipping it surfaces as `not_enough_balance_or_allowance`. The trade itself remains gasless.
3. **Buys follow the market week.** A buy pinned to `arbitrum` outside the continuous week (Sunday 20:00 to Friday 20:00 ET) is `422 no_routes` with `reason: "market_closed"`; on an unpinned buy the `arbitrum` leg is simply absent. Sells are not gated on the clock by Treasures.
4. **The plain gasless route only.** There is no speed route (`priority:"speed"` pinned to `arbitrum` is `400 invalid_request`), no cross-chain leg into it, and `origin_chain` / `payout_chain` do not take it. Fund it with [`/bridge/quote`](bridging.md), which reaches 42161.
5. **No on-chain price cell.** `/stocks/prices` carries no `onchain.reality`: compare a leg against `tradfi`.
6. **On `/portfolio` like Base, but no reconciler.** Positions report as `chain:"arbitrum"`, `protocol:"reality"`, cash as `usdc.arbitrum`, under the same integrator-key rule as [Base](#base). A trade you never submit is absent from `/trades` and `/settlements`.

<a id="bnb"></a>
## BNB Smart Chain (`chain:"bnb"`): three protocols, two signing models

A venue chain carrying **three** tokenized-equity issuers at once on **BNB Smart Chain** (chain id **56**): `ondo` and `xstocks` (their third deployment, after Solana and Ethereum) plus **`bstocks`**, which lists on 56 and nowhere else. **On a USDC request (the default), an `ondo` or `xstocks` leg executes exactly like the [`eth` venue](#signable-payload-shapes):** the quote returns one `evm_eip712_typed_data` order. Sign it with `eth_signTypedData_v4` (the same `signEvm` helper; strip `EIP712Domain`), submit `{ type:"evm_eip712_signature", signature }`, then poll `/status` (`order_hash` while in-flight, `tx_hash` on fill; the server also backfills stuck orders). **You broadcast no trade, pay no trade gas, and need no 56 RPC to trade.** **A `bstocks` leg is the exception, at every priority:** it carries `SignableEvmTx` payloads (`evm_legacy_tx`, an `approve` first when one is due, then the `swap`), which you sign and submit like a [speed-route leg](#speed); Treasures broadcasts them and the wallet pays the gas in **BNB**, and its `expires_at` is about 40 seconds rather than 14. (Short version: pre-flight trap #11 in [`../SKILL.md`](../SKILL.md).)

**A request that resolves to USDT (`bnb_base_asset: "usdt"`, item 2) changes those shapes, so branch on each payload's `type`, never on `protocol`:**

- **`ondo`, buy or sell:** normally a swap the wallet pays for, in the `bstocks` shape: two `evm_legacy_tx` payloads (`approve`, then `swap`) that you sign and Treasures broadcasts, with `gasless: false`, gas in **BNB** and an `expires_at` of about 40 seconds. Under `execution:"user_operation"` it is one `evm_calls` payload instead, which a request pinned to `chain:"bnb"` and `protocol:"ondo"` may ask for without `priority:"speed"`. When that route has no usable price at quote time, the leg comes back as the gasless `evm_eip712_typed_data` order instead, on item 3's short deadline.
- **`xstocks`:** still one gasless `evm_eip712_typed_data` order, signed and submitted the same way, but the payload carries **`approval_spender`**: the wallet's one-time allowance of the spent token goes to that contract, not to the address in item 5, and the order lives about 192 seconds, not item 3's 14 (see [signable payload shapes](#signable-payload-shapes)). When that route has no usable price, the leg comes back without `approval_spender`: the usual order, approved to item 5's address.
- **`bstocks`:** the same two-payload shape as on USDC, with a different spender in its `approve`.

On a USDT request a transaction leg's `approve` grants **exactly the amount the swap spends**, so it is on every such leg whatever allowance the wallet already holds: sign and return both payloads, in order.

Six things differ from `eth`; everything else carries over unchanged:

1. **`chain:"bnb"` does NOT identify a cell: read `protocol`.** Like `sol` and `eth`, 56 carries more than one protocol. An unpinned request still returns **one best leg per chain**, so you get at most one bnb leg and the server picks which of the three protocols it came from: read `quotes[].protocol`, never assume it. A `chain:"bnb"` pin without `protocol` means "the best of the three"; pin both to force one cell.
2. **`base_asset` is `"usdc"` or `"usdt"`, whichever stable the request resolves to, and neither is Circle USDC or any other chain's.** `"usdc"` on 56 is **Binance-Peg USDC `0x8AC76a51cc950d9822D68b83fE1Ad97B32Cd580d`**, an **18-decimal** bridged token: BNB Smart Chain has no Circle-issued USDC at all. The `_usdc`-named fields are human-decimal strings, so the 18-dp scale does not leak into a quote, but **the token is not fungible with USDC on any other chain**, and converting to or from it is a cross-chain swap costing roughly 31 bps inbound and 7 to 9 bps outbound. `base_asset` is a wire enum, not a fungibility signal: **resolve the contract from the leg's `chain` and `base_asset` together**, and never aggregate `usdc.bnb` with the other chains' `usdc` into one figure. **Choosing the stable: `bnb_base_asset`.** Send **`bnb_base_asset: "usdc"`** or **`"usdt"`** on `/quote/buy`, `/quote/sell`, `/quote/preview`, [`/bridge/quote`](bridging.md) or the signals-orders routes, and that request's bnb side runs on that stable; `"usdt"` is **BSC USDT `0x55d398326f99059fF775485246999027B3197955`** (also 18 decimals). Omit it or send `null` for 56's default, **USDC today**. The default moves to USDT at a change Treasures announces to partners at least 14 days ahead; from then, send `"usdc"` to keep USDC. Anything else is `400 invalid_request`. Send the same value on every call that belongs to one trade (preview, quote, bridge quote, signals orders): nothing stores it between calls. On a request that resolves to USDT, bnb legs carry `base_asset:"usdt"`, `amount_base` carries the USDT amount, and the `_usdc`-named fields keep their names and carry the USDT value, exactly as they carry USDG on Robinhood. Buys spend USDT and sells pay out USDT; `/settlements` shows `USDT` with the USDT address for those trades, except that a sell or a refund that settles cross-chain may still land in Binance-Peg USDC, shown as `USDC` with the peg address. `/portfolio` always reports `usdt.bnb` beside `usdc.bnb`. Some bnb routes trade only from USDT, so a request that resolves to USDC is not offered them and its price can be worse. Read `base_asset` on each leg rather than hardcoding either.
3. **⚠ The signing deadline is about 14 seconds, not about 55, and it is the LEG's, not the quote's.** `expires_at` on a gasless bnb `ondo` / `xstocks` order is roughly a quarter of what an `eth` leg allows, because the venue's price auction starts sooner (a transaction leg allows about 40 seconds and an order that carries `approval_spender` about 192; either way the leg's own `expires_at` is the authority). **Sign and submit a bnb leg immediately**: do not batch it behind a human confirmation, a hardware-wallet round trip, or a queue. Missing it is not fatal (the auction is live and still fillable along its decay curve), but you fill at a worse price. If your client cannot reliably sign inside that window, prefer another chain. Read the deadline off `quotes[i].expires_at` for the leg you picked: on a ticker also listed on 56 the response's top-level `expires_at` is the bnb leg's short one, and the `sol`/`eth` alternatives beside it stay submittable long after it passes.
4. **Supply-gated bStocks listings, and listing ≠ tradeable.** A `bstocks` cell stays hidden until real supply exists: until then it adds nothing to `available_chains`, its `bstocks` listing block carries `address: null`, and a buy returns `422 no_routes`. (Sells are never supply-gated: an existing holder can always exit.) Separately, and more importantly: **many bStocks tokens are minted, priced, and still unbuyable.** They have no price at the execution venue at all and refuse **permanently** with `422 no_routes` / `reason: "no_price_feed"`; no size and no retry clears that. Read `tradability` and `min_trade_size_usd` from `/stocks/tickers` before quoting, and treat that endpoint as the authority on where a ticker trades.
5. **One-time allowance on 56, and a small BNB float to send it.** As on Base, the settlement contract pulls your input token, so the wallet needs an ERC-20 allowance **on 56**: peg-USDC to buy (USDT on a request that resolves to USDT, a new one-time approval), the equity token to sell. The spender is `0x111111125421ca6dc452d289314280a0f8842a65` on most legs (read it from the quote's `approve`, which wins; some Ondo buys approve a different router for the exact amount instead), textually the same address as Ethereum's and Base's, but **allowances are per-chain and an approval elsewhere grants nothing here**. Sending that `approve()` is an ordinary BNB Smart Chain transaction, so keep a **small BNB float on 56**: this is the one venue whose gas token is **BNB, not ETH** (56 runs at about 0.05 gwei, so cents cover many approvals). Skipping it surfaces as `not_enough_balance_or_allowance`. A gasless order leg costs no trade gas. A transaction leg (`bstocks` always, `ondo` on a request that resolves to USDT) bundles its own `approve` and pays its gas in BNB, so it needs no allowance in advance. An `xstocks` order on a request that resolves to USDT names its own allowance target in `approval_spender`: approve the spent token (USDT to buy, the stock token to sell) to that contract once, before you submit. Under `priority:"speed"` only the `bstocks` cell is served on 56, and `origin_chain` / `payout_chain` do not take `bnb`.
6. **On `/portfolio` like Base, but no reconciler, so you MUST submit to get a `/trades` row.** `/portfolio` reports 56 positions (`chain:"bnb"`, `protocol` one of `ondo`/`xstocks`/`bstocks`) and your peg-USDC cash under **`usdc.bnb`** and your USDT cash under **`usdt.bnb`**, both always present, under the same key rule as [Base](#base) (send your integrator key). Native **BNB** gas is not reported: read that from your own RPC. A 56 trade you never submit is absent from `/trades` and `/settlements` with no cost basis.

**Funding:** hold **peg-USDC on 56** to buy, or the equity token to sell. [`/bridge/quote`](bridging.md) can move USDC from any other supported chain into peg-USDC on 56. Buy and sell are both supported; a sell trades the equity token for peg-USDC, sized against your on-chain 56 balance. On a request that resolves to USDT, read USDT for peg-USDC throughout this paragraph: the bridge then delivers USDT on 56 (item 2).

> **If the venue is not open for you, BUYING it is invisible rather than erroring, and selling is not affected.** While BNB Smart Chain is switched off, `bnb` does not appear in `available_chains`, the listing blocks carry **no** `bnb_address` key at all (absent, not null), there is **no** `bstocks` block, `/stocks/prices` carries no `onchain.bstocks`, and a `chain:"bnb"` **buy** returns `422 no_routes` exactly as it would for a ticker that never listed on 56. bStocks can be switched off on its own while `ondo`/`xstocks` on 56 stay open.
>
> **Your existing 56 positions stay tradeable.** `/portfolio` keeps reporting them and `usdc.bnb`, and `/quote/sell` still returns a bnb leg for a cell you hold, pinned or unpinned. So the venue being off means "no new 56 positions", not "56 is gone". **Discover the venue from `/stocks/tickers` at runtime; never hardcode it**, and never infer from an absent `bnb_address` that a position you hold cannot be closed.

The single quote leg (`chain:"bnb"`, `protocol` one of `ondo`/`xstocks`/`bstocks`):

```jsonc
{
  "quote_index": 0,
  "chain": "bnb",
  "protocol": "bstocks",           // ALSO ondo or xstocks: 56 carries three protocols
  "base_asset": "usdc",            // 18-dp Binance-Peg USDC; "usdt" (18-dp USDT) on a request that resolves to USDT
  "amount_base": "100",            // the bnb stable spent on 56 (peg-USDC, or USDT on a request that resolves to USDT)
  "price_usdc_per_share": "325.98",
  "estimated_output_shares": "0.3067", "estimated_output_tokens": "0.3067",
  "cost_breakdown_bps": { "treasures_fee_bps": 10, "dex_swap_fee_bps": 30, "estimated_slippage_bps": 45 },
  "expires_at": 1730000014,        // ⚠ about 14 s on THIS leg; a sol/eth leg in the same quote has its own, longer
  "signable_payloads": [
    { "type": "evm_eip712_typed_data", "typed_data": { "domain": { "chainId": 56 }, "types": {}, "primaryType": "Order", "message": {} } }
  ]
}
```

<a id="backpack"></a>
## Backpack (`protocol:"backpack"`): a third stock protocol on Solana

**Backpack Securities tokenized stocks (Solana)** trade as a third protocol on `sol`, beside `ondo` and `xstocks`. A `backpack` leg is an ordinary `sol` leg: same USDC, same signing, same submit and status flow, same `/portfolio` and `/trades` behaviour as the other Solana cells. What differs:

1. **Solana only.** `backpack` pairs only with `chain:"sol"`. There is no Ethereum cell, so a `backpack` listing never carries an `eth_address`, and `chain:"eth"` with `protocol:"backpack"` has nothing to quote.
2. **Co-ranked, not opt-in.** An unpinned request (or a `protocol` array that includes it) ranks a listed `backpack` cell against `ondo` and `xstocks` on Solana, and an unpinned sell fills from a held `backpack` position like any other. Pin `protocol:"backpack"` to force it; to exclude it, send the other protocols as an array.
3. **The venue can be switched off as a whole.** While it is, the `backpack` key is **absent** from `/stocks` and `/stocks/tickers` (not present with nulls) and `/stocks/{ticker}` has no `backpack` entry in `listings[]`. While it is on, a ticker's cell is listed only once its token has real supply ([`data.md`](data.md#get-stockstickers)). An unlisted cell, for either reason, is not quotable for a buy: a buy pinned to it returns `422 no_routes`, an unpinned buy ranks the other protocols, and a ticker that only this venue carries is not served on the read routes at all. **Sells are never gated this way:** a held `backpack` position can always be quoted and sold.
4. **Bare `token_ticker`.** Backpack tokens carry no suffix, so `/portfolio` and `/trades` report e.g. `"token_ticker": "MU"` with `protocol: "backpack"` and `chain: "sol"` (and `/settlements` the same bare `token.symbol`). A bare `token_ticker` therefore does not mean a single-cell venue: branch on `protocol` and `chain`, never on the symbol's shape.
5. **No on-chain price cell.** `/stocks/prices` carries no `onchain.backpack`; compare a `backpack` leg against `tradfi` (or the quote's `tradfi_reference`).
6. **Cross-chain, like `sol/xstocks`.** Under `priority:"speed"`, a `backpack` cell you are not funded for on Solana can be reached from your USDC on another chain as one leg (it carries `origin_chain`, see [Servable cells](#speed)), and a held `backpack` position sells cross-chain with `payout_chain`.

<a id="speed"></a>
## `priority: "speed"` — one on-chain swap on Robinhood Chain or Base

Send `priority: "speed"` on `/quote/buy`, `/quote/sell` or `/quote/preview` and the `robinhood` (4663) and `base` (8453) legs come back as the **speed route**: a single on-chain swap that settles in one block, instead of the gasless order those venues return by default. `sol` legs are unchanged, since Solana already settles in seconds, except that on a buy a `sol` leg your `sol_wallet` cannot fund is dropped rather than quoted (see [cross-chain legs](#cross-chain-speed)). **`eth` legs are never returned under `priority: "speed"`**: eth has no fast route (its relayed order can take minutes to fill), so it is not a candidate.

It is a **filter, not a preference**. Under `"speed"` the same-chain legs you can receive are `sol` and speed-route `robinhood`/`base`; a buy can also return a [cross-chain leg](#cross-chain-speed), which is the only way `eth` appears under `"speed"`. A `robinhood`/`base` leg the speed route can't serve is **absent** from `quotes[]`, and a `speed_route_unavailable` entry in `warnings[]` says which chain and why. The one case handed back on its gasless route instead is a **sell** the speed route answers `no_routes` for, disclosed as `speed_route_fallback` (below). Every leg you do receive is signable as returned. On `/quote/buy` and `/quote/preview`, pinning `chain: "eth"` with `"speed"` returns a cross-chain leg or `422 no_routes`; on `/quote/sell` it is refused up front as `400 invalid_request` (`priority: "speed" is not available on eth`), and a `chain` set that also names other chains simply loses `eth`. A pin on any other chain with no speed route (e.g. `arbitrum`) is refused the same way on every endpoint. **`gasless` is present on every leg of every quote**, speed or not, so you can branch on it without inspecting the payload type.

**What you take on, in exchange for one-block settlement:**

1. **You fund the gas.** The leg is `gasless: false` and carries `estimated_gas_usd`. The wallet needs native ETH on that chain — 4663 or 8453 — or the leg fails at submit with `insufficient_native_gas`. Base runs sub-gwei; the estimate is over a live gas market, and the transaction you sign is what bounds the spend.
2. **No allowance to set up front — the quote bundles it.** The swap pulls your input token (USDC/USDG to buy, the stock token to sell) through the router named in the swap payload's `approval_spender`. If the wallet has not approved that router on that chain yet, the leg's `signable_payloads` has **two** entries: `role: "approve"` first (nonce n — an ERC-20 `approve(router, max-uint256)` of the spent token, `approval_spender: null`) and `role: "swap"` second (nonce n+1). An approved wallet gets the single `swap` payload. Branch on `role`, never on position or count alone — and **sign and return every payload the leg issued**; sending only the swap for a two-payload leg is `incomplete_submit` (400) before anything is sent. The approve is max-uint, so it happens once per wallet, token and chain; your next speed quote there is single-payload.
3. **You sign whole transactions — and you do not broadcast them.** Each payload is a complete unsigned transaction (`evm_eip1559_tx`, or `evm_legacy_tx` on 4663): nonce, gas limit and fees are already in the bytes. Sign each `tx_hex` **as-is** with `signTransaction` and send back one `{ "type": "evm_signed_tx", "signed_tx_hex": "0x..." }` per payload. Do **not** re-estimate gas, set your own nonce, or re-serialize — the server checks each signed transaction against the one it issued (matching by nonce) and refuses a modified one as `invalid_signature`. It then re-checks your balance and native gas (summed over both transactions on a pair), simulates, and broadcasts: on a pair it sends the approve, waits for its receipt (a block or two), then sends the swap. `tx_hash` is the swap's from the moment the leg is accepted, so on a pair it becomes visible on chain only after the approve mines.
4. **One in-flight speed trade per wallet per chain.** The nonce is read when the quote is built, so a second speed trade signed while the first is still in flight collides: the loser fails with `nonce_conflict`. Wait for the first trade's status to go terminal, then re-quote — a fresh nonce is only issued by a new quote.
5. **The signing window is shorter (~40 s)** and the price is pinned at that moment. A `swap_reverted` late in that window means the market moved past the quote's minimum return before the transaction was sent — nothing was spent, so re-quote. On a two-payload leg, `approve_failed` means the approve reverted or did not land within 10 minutes and the swap was never sent — re-quote (if the approve did mine, the new quote is single-payload). On `tx_dropped` re-quote and re-sign — that code is only written after the transaction was accepted, re-sent once, and then missing from both the chain and the mempool on **two consecutive** checks, so a transaction merely held in a private mempool is never called dropped.

**Status differs from the gasless venues.** A speed-route leg reports `tx_hash` from the moment it is accepted (there is no order hash and no `order_hash → tx_hash` flip); `/status` moves it to `completed` or `failed` once the receipt lands, and the server keeps polling stuck rows on its own. On a two-payload leg the swap is sent by the server once the approve has mined — your `/status` polls drive that (keep polling at `poll_after_ms`), and `tx_hash` shows on chain a block or two after submit.

**`speed_route_unavailable`** entries carry `reason` and, except when the whole route is switched off, the `chain` whose leg was dropped:

| `reason` | What to do |
|---|---|
| `insufficient_balance` | Fund the spent token on that chain, then re-quote |
| `no_routes` | No speed route for this pair/size right now — take another returned leg, or re-quote without `priority` for that chain's gasless route |
| `provider_error` | Transient upstream failure — retry, or take another returned leg |
| `disabled` | The speed route is off server-side (no `chain` — it is not per-leg); only `sol` legs can be returned. Re-quote without `priority` for the gasless routes |
| `no_speed_venue` | Only on a `422 no_routes` (never on a served quote): the named `chain`/`protocol` lists this ticker on a venue `"speed"` never quotes (an `eth` or `bnb` gasless order, or Reality on `arbitrum`), so it was not tried. Re-quote without `priority` to get it, if a gasless order that can take minutes to fill works for you. Carries `protocol` as well as `chain`, one entry per listing |

When the drop leaves nothing to return, the quote is `422 no_routes` instead, with `reason: "insufficient_balance"` when your own wallet is what refused it, otherwise bare. Its optional `warnings[]` carries the [cross-chain](#cross-chain-speed) `cross_chain_route_unavailable` disclosures and, for each listing the speed filter left out, a `speed_route_unavailable` entry with `reason: "no_speed_venue"`; no other `speed_route_unavailable` reason rides a 422. A `no_speed_venue` entry is the signal to retry the same request without `priority`: for example a ticker whose only `sol` listing has no market, but which `eth` and `arbitrum` list, refuses under `"speed"` and quotes without it. A sell whose holdings sit only on `eth` is `422 holdings_insufficient` under `"speed"`: nothing on the speed chains can cover it.

**`speed_route_unpriced_gas`** is the opposite disclosure and a separate code for that reason: the named `chain`'s leg **was** served on the speed route, but no USD gas price was available, so its `estimated_gas_usd` is `null` and the route ranking ignored gas for it. It carries `chain` and no `reason`. Price the gas yourself before choosing that leg over a gasless one — the leg is fully executable either way.

**`speed_route_fallback`** (`/quote/sell` only) means the named `chain`/`protocol` leg **is** in `quotes[]`, but on its gasless route and not the fast path you asked for: `gasless: true`, one `evm_eip712_typed_data` payload you sign and return as `evm_eip712_signature` (also when you sent `execution: "user_operation"`), settling in minutes rather than one block. It is sent when the speed route answers `no_routes` for a position, which today happens for some Base tokens until the wallet has approved the router. It carries `chain`, `protocol`, `reason: "no_routes"`, `approval_needed` and `approval_spender`. **`approval_needed: true` means the order cannot fill yet:** unlike the speed route, the gasless route never bundles an approval, so approve the stock token to `approval_spender` (`max-uint256`, once) before you submit: until you do, `/trade/submit` may refuse the order as `not_enough_balance_or_allowance`, or it stays pending and expires unfilled. If you quote with `execution: "user_operation"`, send that approve as your own sponsored UserOperation (one `approve(approval_spender, max-uint256)` call on the stock token, from the delegated wallet): this API neither builds nor relays it. `false` means the allowance already covers the sale; `null` means it could not be read, so check it yourself. The warning is sent only for a leg `quotes[]` carries, one per `chain`/`protocol`: a position the gasless route priced but another leg outranked reads `speed_route_unavailable` with `reason: "no_routes"`, as it did before this fallback existed. After the wallet has approved, later speed sells of that token are normally served on the speed route again. If you would rather not take the slower leg, do not submit it; nothing is in flight until you do.

If you pinned `chain` to a single venue and the *only* problem is your own wallet's balance, the request can refuse with `422 no_routes` and `reason: "insufficient_balance"` instead — same fix, one round trip earlier. A missing allowance never refuses on either shape: the quote carries the approve.

<a id="user-operation"></a>
### `execution: "user_operation"` — the speed route as a sponsored UserOperation

Add `execution: "user_operation"` beside `priority: "speed"` (it is meaningless without it — `400 invalid_request`) and a `robinhood` / `base` speed leg comes back as **one `evm_calls` payload** instead of raw transactions: the same one or two calls (`approve` then `swap`, or just `swap`), with `sender` (your wallet), `chain_id`, `entry_point` (ERC-4337 EntryPoint v0.7) and `approval_spender`. The leg is `gasless: true` with `estimated_gas_usd: "0"` — **your paymaster pays**, not the wallet, so no native ETH float is needed and there is no nonce to collide on. `execution: "transaction"` (or omitting it) is the raw-transaction shape above, unchanged. It works the same on `/quote/sell`: there the calls spend the **stock** — the `approve` (when present) is of the stock token for `approval_spender`, and the `swap` sells it for the chain's stable. The flag scopes the **speed-route legs only**: an unpinned fan-out still ranks `sol` alongside, so a `user_operation` response can contain a `sol` leg with its usual `solana_versioned_tx` payload beside the `evm_calls` one — sign each payload as its own `type` says.

**Requirements.** (1) The `eth_wallet` must be **EIP-7702-delegated to Alchemy Modular Account v2** (v1.0.0 `0x69007702764179f14F51cdce752f4f775d74E139` or v1.1.0 `0x77021100bD87b7008E5E1989d0eB38555d0d0000`) **on that chain**, or have **no code there yet** — checked at quote time via `eth_getCode`. A wallet with no code delegates in its first op: send `eip7702Auth` with it (below). A wallet delegated to any other code is refused: pinned, `400 wallet_not_delegated` naming the chain; unpinned, that chain's leg is dropped with `speed_route_unavailable` / `reason: "wallet_not_delegated"`. The quote never carries an `initCode`/`factory`. (2) The op must be **sponsored** — a `paymaster` is required; an unsponsored op is refused as `invalid_signature`. (3) **Served on `base` and `robinhood`**: a chain the lane cannot serve at the moment is `422 no_routes` pinned, and unpinned it drops with `reason: "disabled"` naming the chain.

**Build, sign, submit.** From `evm_calls`, build the UserOperation with your account SDK (e.g. `@account-kit`): `execute(to, 0, data)` for one call, `executeBatch([{target, value:0, data}, …])` **in the order given** for two; run your paymaster's sponsorship; sign under `chain_id` and the v0.7 EntryPoint; return `{ "type": "evm_user_operation", "user_operation": { sender, nonce, callData, callGasLimit, verificationGasLimit, preVerificationGas, maxFeePerGas, maxPriorityFeePerGas, paymaster, paymasterVerificationGasLimit, paymasterPostOpGasLimit, paymasterData, eip7702Auth?, signature } }` (unpacked v0.7 fields, numerics as decimal or hex strings, ≤ 80 KB, no `factory`/`factoryData`). Treasures decodes `callData` and binds each call **byte-for-byte** to the quote (plus `sender`, zero `value`, a non-empty `paymaster`); a mismatch is a per-leg `invalid_signature` and nothing is submitted. It then re-checks your balance (and the allowance, on a single-call leg), **simulates the op on the bundler** (`eth_estimateUserOperationGas`) and submits it. A simulation refusal never reached the mempool: `nonce_conflict` (the account nonce moved — re-quote and re-sign), **`sponsorship_rejected`** (your paymaster declined: deposit, stake, rate limit, policy signature or a paymaster revert — fix the sponsorship, re-sign), `swap_reverted` (re-quote), `provider_error` (retry).

**Leave headroom on `callGasLimit`.** The quote carries no gas figure: `callGasLimit` is yours, and the simulation and the on-chain run both execute under it. The gas a swap needs moves with pool state from block to block (≈ 20% between adjacent blocks has been seen on `base`), so a point estimate taken while you build the op can be short by the time it is simulated. An op that runs out of gas is refused as `swap_reverted`, exactly like a price move, and nothing is spent. Set `callGasLimit` to about 1.5× your SDK's or paymaster's estimate (many take a multiplier override); a `swap_reverted` that survives a fresh quote is the sign that the limit, not the price, is the cause.

**First op from a wallet with no code: `eip7702Auth`.** Send the wallet's signed EIP-7702 authorization beside the op, as your SDK's bundler call spells it: `{ address, chainId, nonce, r, s, yParity }` (numerics as decimal or hex strings, `r`/`s` 32 bytes). SDKs that support 7702 accounts (e.g. `@account-kit` in its 7702 mode) attach it on their own when the wallet has no code. Treasures relays it to the bundler, which applies the delegation in the same transaction as the op. It must name a Modular Account v2 delegate (v1.0.0 or v1.1.0 above), carry this leg's `chain_id` (never `0`, which would delegate the wallet on every chain), be a low-s signature, and be signed by `sender`; anything else is `invalid_signature` and nothing is submitted. It does not change the op hash. Omit it once the wallet is delegated. If the chain skips the authorization (its `nonce` is no longer the wallet's), the wallet stays without code and the simulation refuses the op as `swap_reverted`: re-quote and re-sign.

**Status.** The accepted leg is `status: "broadcast"` with **`user_op_hash`** set and `tx_hash: null`; `/status` polls the bundler for the op's receipt (keep polling at `poll_after_ms`) and flips the leg to `completed` — `tx_hash` then carries the **bundle transaction** the op was included in — or `failed` + `swap_reverted` if the op reverted on chain. An op the bundler drops from its pool without mining is `failed` + `tx_dropped` after 10 minutes; Treasures never re-sends or replaces a UserOperation — that is yours. `user_op_hash` is `null` on every other kind of leg. It is a `/status` key: the reporting reads (`GET /trades`, `GET /settlements`) key on `tx_hash`, and because a bundle can carry more than one of your ops, two rows there may legitimately share one `tx_hash` with different outcomes — `/status` is where the two are told apart.

<a id="cross-chain-speed"></a>
## `priority: "speed"` — cross-chain legs when you aren't funded on the destination

The speed route's chain-local scope ([above](#speed)) has one extension: when you are **not** funded on a candidate cell's own chain, `/quote/buy` and `/quote/preview` under `priority:"speed"` may quote it as a **cross-chain** leg instead of dropping it — one signature set moves your stable off its origin chain and into the destination stock, without a separate bridge-then-buy round trip. This is [pre-flight trap 10](../SKILL.md#trap-10); read that first for the short version.

**Only when you're not funded on the destination.** A cell you ARE funded on always routes the normal way: same-chain sol / gasless / speed as documented above. Only a cell that fails that first check becomes a cross-chain candidate, sized from the first chain in your funding preference order (`sol` → `eth` → `robinhood` → `base`) among the wallets you supplied that actually covers the amount. No pooling across origins. With no origin at all, a `sol` leg your `sol_wallet` cannot fund is dropped (never served on its own chain unfunded), an `eth` leg is dropped undisclosed, and a `robinhood` / `base` leg keeps its [speed-route](#speed) outcome. A `sol` leg is dropped the same way when its cross-chain attempt fails.

**Servable cells.** Not every destination is reachable this way: check for `origin_chain` on the leg you got back rather than assuming. `eth` (including a `chain:["eth"]` pin), `sol/xstocks`, `sol/backpack`, and `base` on an unpinned or multi-chain request are reachable cross-chain; a single-chain `base`/`robinhood` pin always routes same-chain; `robinhood`, `sol/ondo` and `eth/xstocks` are never cross-chain destinations (a `sol/ondo` leg your `sol_wallet` cannot fund is dropped, and named by a `cross_chain_route_unavailable` warning with `reason: "no_routes"` when another of your wallets could have funded it). `eth` enters the `"speed"` candidate set **only** as a cross-chain destination: it never returns on its own gasless route under `"speed"`, and a cross-chain failure drops it rather than falling back to gasless.

**New leg fields.**

```jsonc
{
  "quote_index": 0,
  "chain": "eth", "protocol": "ondo",             // destination cell — unchanged meaning
  "origin_chain": "robinhood",                     // new — only on a cross-chain leg: where your stable leaves from
  "base_asset": "usdg", "amount_base": "100",      // the ORIGIN's currency — read this, not chain
  "price_usdc_per_share": "325.98",
  "estimated_output_shares": "0.3067", "estimated_output_tokens": "0.3067",
  "cost_breakdown_bps": {
    "treasures_fee_bps": 10,
    "dex_swap_fee_bps": null,                      // new — null on every cross-chain leg
    "estimated_slippage_bps": 45, "price_impact_bps": 45
  },
  "cross_chain_cost_bps": {                         // new — the hop's own cost, separate from the above
    "swap_slippage_bps": 45, "gas_fee_bps": 12, "bridge_fee_bps": 10, "total_bps": 67
  },
  "cross_chain_cost_usdc": { "swap_slippage_usdc": "0.45", "gas_fee_usdc": "0.12", "bridge_fee_usdc": "0.10", "total_usdc": "0.67" },
  "expires_at": 1730000060,
  "signable_payloads": [ /* see below — shape depends on origin_chain and execution */ ]
}
```

- **`origin_chain`** — present **only** on a cross-chain leg, so its presence is the marker: check for it before you assume `chain` tells you where your funds leave from — it does not, on this leg. `chain` is **always the destination**, consistent with every other leg on the API; `origin_chain` is the one new field naming where the spend actually starts.
- **`base_asset`/`amount_base` name the origin's currency, not the destination's.** The `_usdc`-named fields follow the same rule they already do on [robinhood legs](#robinhood) — read `base_asset`, don't assume from `chain`.
- **`cost_breakdown_bps.dex_swap_fee_bps` is `null`** on every cross-chain leg — the hop's swap/slippage cost lives in `cross_chain_cost_bps`/`cross_chain_cost_usdc` instead, and `cost_breakdown_bps.price_impact_bps` equals `cross_chain_cost_bps.swap_slippage_bps`.
- **A cross-chain cost can be `null`: that means unknown, not zero.** When the hop cannot be valued in USD at quote time, `cross_chain_cost_bps.swap_slippage_bps` and `.total_bps`, `cross_chain_cost_usdc.swap_slippage_usdc` and `.total_usdc`, and `cost_breakdown_bps.price_impact_bps` all come back `null` together. `gas_fee_*` and `bridge_fee_*` are still numbers. Parse these five as nullable, show the cost as unavailable, and never add the remaining parts into a total of your own. The leg is still executable: `estimated_tokens` / `estimated_output_usdc` are unaffected and are what to act on.
- **No minimum ticket size.** A cross-chain leg has no floor — the fee is disclosed and the same 500-bps deviation check runs, but a small order pays proportionally more; there is no size below which the route refuses.

**Sell side: `priority:"speed"` alone never routes cross-chain.** A position you bought this way sells through the normal `eth` gasless route with no `priority`, and a holding that sits only on a chain the speed sell can't reach is `422 holdings_insufficient` under `"speed"`, same as any other speed-chain-only holding. The one cross-chain sell is [`payout_chain`](#payout-chain): it is opt-in, works with or without `priority`, and marks its leg with `payout_chain`, never `origin_chain`.

**Signing — two new wrinkles, on top of the existing shapes above.**

- **sol origin:** a `solana_versioned_tx` whose fee payer is **your own sol wallet** (it is also the deposit's signer): sign it as issued, once — exactly like a same-chain sol leg — and the wallet pays the SOL network fee. Every account key in the message is static (no lookup tables). To have a **sponsor** pay instead, recompile the message with the sponsor's key as payer (e.g. `TransactionMessage.decompile(tx.message)`, set `payerKey`, `compileToV0Message()`) and sign with both keys; the submit-time check binds your signature and the deposit, not the payer. Beyond the deposit it accepts only compute-budget, token-account-creation and sponsor-paid rent-transfer instructions.
- **EVM origin, `execution:"transaction"` (default):** the same `evm_signed_tx` shape as the same-chain speed route, but `role` may be `"deposit"` instead of `"swap"` — this transaction only moves your stable off the origin chain; the exchange into the destination token happens off-chain via the fill. Its paired `approve` (when present) is **exact-amount**, not the unlimited `max-uint256` the same-chain speed route signs — a smaller, narrower allowance because the spender is a bridge depository, not a swap router.
- **EVM origin, `execution:"user_operation"`:** the same `evm_calls` shape as [above](#user-operation), but `sender` is your **origin**-chain wallet (not the destination leg's wallet) and `chain_id` may be `1` (Ethereum mainnet) for an eth origin — a value the same-chain speed route never returns on this endpoint.

**Status and errors.** `/status` and `/trade/submit` work exactly as documented above — same aggregate/per-leg shape, same `poll_after_ms` cadence. Two new disclosures and five new per-leg codes:

- **`cross_chain_route_unavailable {chain, protocol, reason}`** in `warnings[]`: a cell that can go cross-chain (`eth/ondo`, `sol/xstocks`, `sol/backpack`, `base/coinbase`) could not be served cross-chain and fell back to today's plan for it (dropped, or its existing same-chain outcome; a `sol` leg your `sol_wallet` cannot fund is always dropped). It also names a `sol` cell with no cross-chain route (such as `sol/ondo`) that your `sol_wallet` cannot fund while another of your wallets could (`reason: "no_routes"`, no leg). When nothing is left to serve, the same entries ride the `422 no_routes` body's `warnings[]`, usually with `reason: "cross_chain_route_unavailable"`. `reason` ∈ `no_routes | over_max | fee_unavailable | disabled | provider_error | wallet_not_delegated` (`wallet_missing` is declared but not observed in practice; treat it as reserved). Distinct from `speed_route_unavailable`, which means your SAME-chain speed leg fell back.
- **`cross_chain_price_deviation {chain, protocol, deviation_bps, threshold_bps}`** in `warnings[]` — advisory, never a refusal; the leg is fully executable regardless.
- **`400 incomplete_submit`** at `/trade/submit` on ANY validation failure on a cross-chain leg's signed payload (a mismatched instruction, a wrong spender, a bad signature) — **nothing is broadcast, no row is created**, unlike a same-chain speed leg's failure mode (which can leave a per-leg `broadcast_failed` row). Re-sign and resubmit the same `quote_id`.
- **`409 leg_already_submitted`** on a duplicate signature/hash — same idempotency contract as every other leg.
- Per-leg `error_code` values only this arm can carry:

| Code | Meaning | Action |
| --- | --- | --- |
| `quote_stale` | (sol origin) the deposit's blockhash expired before it was broadcast — nothing left the wallet. A per-leg code, distinct from the top-level `410 quote_stale` at submit (that one fires before any leg's bytes leave at all) | re-quote |
| `deposit_reverted` | (EVM origin) the deposit reverted past the retry window | re-quote |
| `refunded` | the cross-chain intent could not fill; your deposit was returned to the origin wallet — no token was bought | re-quote |
| `delivered_other_currency` | you were delivered a stablecoin instead of the destination token — the fill genuinely could not complete | terminal — nothing to retry; you hold a different asset than requested |
| `cross_chain_unsettled` | 6 hours passed with no terminal outcome after the deposit left your wallet | **do NOT re-quote** — it may still fill or refund on its own; a late fill is healed automatically |

**Idempotency** is unchanged (a hash over the submitted array), and the op's own hash is deduped across quotes — the same signed op under a second `quote_id` is `409 leg_already_submitted` carrying `user_op_hash` — as is a re-submit of the same leg under a **different signature** (the op hash does not cover the signature, so it is the same op you already own).

<a id="payout-chain"></a>
## `payout_chain`: sell and receive USDC on another chain

Send `payout_chain` (`"sol"`, `"eth"` or `"base"`) on `POST /quote/sell` and the sale's USDC lands on that chain, in your own wallet there (`sol_wallet` on `sol`, `eth_wallet` on `eth` and `base`). Absent or `null` is the default: every position sells on its own chain, exactly as a request without the field. It is independent of `priority`, and sell-only: sending it to `/quote/buy` or `/quote/preview` is `400 invalid_request`. `robinhood` and `arbitrum` are not payout chains.

**How each position you hold is planned:**

- a position already on `payout_chain` sells there as usual (under `priority:"speed"` it keeps the speed filter, so an `eth` position is left out when paying out on `eth`);
- a `sol/xstocks`, `sol/backpack`, `base/coinbase` or `eth/ondo` position on another chain sells **cross-chain as one leg**, marked by `payout_chain` on that leg, whatever the `priority`. The sale and the payout are one leg, with no separate payout step to submit;
- any other position (`sol/ondo`, `eth/xstocks`, `robinhood`, `arbitrum`) is **left out** and named by a `cross_chain_route_unavailable` warning. It is never sold on its own chain instead, because that would pay out somewhere you did not ask for.

With a payout on another chain, `chain: ["eth"]` together with `priority:"speed"` is accepted: the `eth/ondo` position sells cross-chain.

**The cross-chain sell leg.** `payout_chain` is present only on this kind of leg, so its presence is the marker (`origin_chain` is never populated on a sell). `chain` / `protocol` stay the position being sold. `estimated_output_usdc` and `price_usdc_per_share` are what lands on `payout_chain`, net of the route's fees, and `base_asset` is always `usdc`. `cross_chain_cost_bps` / `cross_chain_cost_usdc` disclose the hop's own cost and `cost_breakdown_bps.dex_swap_fee_bps` is `null`, as on a [cross-chain buy leg](#cross-chain-speed). The leg is **`gasless: false` whatever the `priority`**: you pay the network gas on the leg's own `chain`, where the sale is sent. The exception is `execution:"user_operation"`, where your paymaster pays and the leg is `gasless: true`. `estimated_gas_usd` prices the `approve` and the sale on `eth` / `base`; it is `null` on `sol` and under `execution:"user_operation"`.

**Signing, by the chain the position sits on:**

- **`eth` / `base`, `execution:"transaction"` (the default):** always two payloads on the leg's own `chain`: an **exact-amount** `approve` of the tokens sold (served every time, whatever allowance the wallet already has), then a `role:"deposit"` that sells them and sends the USDC to `payout_chain`. Sign both whole as `evm_signed_tx`, in the order issued; branch on `role`, never on array position.
- **`eth` / `base`, `execution:"user_operation"`:** one `evm_calls` payload holding the same two calls (`approve` of the stock for exactly the amount sold, then `deposit`). `sender` is your `eth_wallet`, `chain_id` is the leg's own chain (`8453` or `1`), and your paymaster pays the gas.
- **`sol`:** a `solana_versioned_tx` with your sol wallet as fee payer, signed as issued. Unlike a cross-chain buy's deposit, its message uses address-lookup tables: a sponsor that recompiles it as payer may reference only the quoted tables, and the signed transaction must fit Solana's 1232-byte limit.

**Status.** On [`/quote/{quote_id}/status`](#get-quotequote_idstatus) the leg carries `payout_chain` and `payout_tx_hash`. `tx_hash` stays the sale on `chain` (under `execution:"user_operation"` it is `null` until the leg completes, then the bundle that sold it). `payout_tx_hash` is the transaction on `payout_chain` that paid the USDC out, `null` until `completed`. On `completed`, `payout_chain` names where the USDC **actually** landed: if the cross-chain payout could not be made, the USDC may be returned on the sale's own `chain` instead, and `payout_chain` then equals `chain`. `filled_usdc` is the USDC that landed.

**Refusals.**

| Response | When | Action |
| --- | --- | --- |
| `400 invalid_request`, `message` prefixed `payout_chain: ` | the wallet for `payout_chain` is missing, or nothing in your `chain` / `protocol` scope can pay out there (a `robinhood` pin, or `chain: ["eth"]` with `protocol: "xstocks"`) | send the wallet, or widen the scope |
| `422 holdings_insufficient` | your holdings in scope fall short, wherever they sit | reduce `amount_shares` |
| `422 no_routes` with `reason: "payout_route_unavailable"` | you hold enough, but not enough of it can pay out on `payout_chain`, or a cross-chain leg was refused or could not land | pay out on another chain, send no `payout_chain` to sell each position on its own chain, or re-quote later |
