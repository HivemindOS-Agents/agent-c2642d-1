# Drafted $HIVE Base DEX check: could not confirm live price/volume/liquidity, provided DexScreener/GeckoTerminal/BaseScan links and comparison vs $0.000001846/$53.8k/$295 snapshot.

**Done**

2026-12-28 02:28 UTC, spent $0.02

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (7 calls): tokens not reported. Known cost $0.0243; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0243.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/1

# $HIVE on Base — Live DEX Data Check (Research Only)

Contract: `0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3`  
Chain: Base  
Prior snapshot to compare against: price $0.000001846, liquidity $53.8k, 24h volume $295

## 1. Live figures — status

I could **not confirm** current live price, 24h volume, liquidity, pair address, holder count, or contract-verification status from a retrieved source in this step. The prior Answer Engine search also returned no contract-specific DEX data. No live figure below is presented as verified; the links are the exact public pages/APIs an owner can open to pull them directly.

| Metric | Prior snapshot | Current live (confirmed) | Material change? |
|---|---|---|---|
| Price (USD) | $0.000001846 | **Not confirmed** | Cannot determine |
| 24h volume | $295 | **Not confirmed** | Cannot determine |
| Liquidity | $53.8k | **Not confirmed** | Cannot determine |
| Pair address (Base) | Not in snapshot | **Not confirmed** | Cannot determine |
| Holder count | 275 cited in earlier owner brief (not in the $53.8k/$295 snapshot) | **Not confirmed** | Cannot determine |
| Contract verification | Unverified per prior research | **Not confirmed** | Cannot determine |

**Conclusion on comparison:** No material change can be flagged or ruled out, because no current figure was retrieved to compare. Do not treat the prior snapshot as still current.

## 2. Source links for each figure (use these to verify)

**DexScreener — token page (price, 24h volume, liquidity, pair address):**
https://dexscreener.com/token/0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3?chain=base

**DexScreener API — same data in machine-readable form:**
https://api.dexscreener.com/latest/dex/tokens/0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3
Look for `pairAddress`, `priceUsd`, `liquidity.usd`, `volume.h24`, `baseToken`, `quoteToken`, and `chainId: base`.

**GeckoTerminal — token page (price, 24h volume, liquidity, pair pools):**
https://www.geckoterminal.com/base/tokens/0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3

**GeckoTerminal API — pools for this token:**
https://api.geckoterminal.com/api/v2/networks/base/tokens/0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3/pools
Look for pool `address`, `volume_usd.h24`, `reserve_in_usd`, and `price_usd`.

**BaseScan — contract verification + holders:**
https://basescan.org/token/0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3
Check: "Contract" tab for verified source code, "Holders" tab for holder count and top-holder table, "Token Tracker" for supply.

**BaseScan — holders list directly:**
https://basescan.org/token/0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3#balances

## 3. What to record when you open those pages

1. From DexScreener/GeckoTerminal: price, 24h volume, liquidity, and the full pair address (confirm it is on Base and that one side is this contract).
2. From BaseScan: verified or not, total holders, top 10 holders as % of supply, total supply.
3. Timestamp the reading (UTC) and note which DEX hosts the main pair (e.g. Uniswap/Aerodrome) and whether LP appears locked/burned.
4. Then compare: % change in price vs $0.000001846, difference in liquidity vs $53.8k, difference in 24h volume vs $295.

## 4. Why this matters given earlier research

Earlier Token Autopsy work found holder concentration, liquidity depth, smart-money flows, and deployer identity all unknown, and on-chain volume fields conflicted. A clean DexScreener/GeckoTerminal + BaseScan read would fill the liquidity, pair, holder, and verification gaps — but until those pages return complete data, the correct status remains "insufficient evidence," not a confirmed change from the snapshot.

Research only — no trades or purchases made or recommended.

Left for the owner: Open the DexScreener, GeckoTerminal, and BaseScan links above and record the live price, 24h volume, liquidity, pair address, holder count, and verification status with a timestamp.
