# Research only, no trades, purchases, wallet actions or recommendations. Run Token Autopsy for HIVE on Base, contract 0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3: graded report on market, money flows, holder concentration, deployer history, red flags and verdict, with sources. Report only sourced findings, label unsupported claims missing, infer nothing beyond returned data.

**Done**

2027-01-02 05:19 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0102; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0102.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/1

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"HIVE on Base is a live ERC-20 token at contract `0xa382c83e2a3B79368f372c2EB9b6925ffAf45bA3`, with 100,000,000,000 HIVE total supply and 582 holders shown on BaseScan as of 30 Dec 2026.[1]\\n\\n## Market\\n- BaseScan identifies the token as **HIVE (hive)** on Base and shows the contract as an ERC-20 with 18 decimals.[1]\\n- A third-party audit-style page lists **price $0.00000269**, **24h volume $34.0K**, **liquidity $142.5K**, **volume/liquidity 0.2×**, **token age 4 months**, and **24h transactions 172 buys / 265 sells**.[2]\\n- The same page reports **top-10 holders at 60.8% of supply** and labels the risk score **39/100 — Medium Risk**.[2]\\n\\n## Money flows\\n- The HivemindOS token-receipts page says the contract’s **deployer and fee recipient** is `0x8a25202e830f024aa5e1bdd01a8e997534655c51`.[3]\\n- That page also says a public Blockscout holder API snapshot returned **319 holder addresses** on 12 July, which conflicts with the later BaseScan holder count of **582**.[3][1]\\n- No sourced data in the returned material breaks down wallet-by-wallet inflows, outflows, treasury movements, or net money flow amounts, so those specifics are **unsupported in the retrieved sources**.[1][3][2]\\n\\n## Holder concentration\\n- The audit-style report says **top-10 holders control 60.8% of supply**.[2]\\n- BaseScan shows **582 holders** for the token.[1]\\n- The receipts page’s older snapshot said **319 holder addresses**, so holder counts differ across snapshots and sources.[3][1]\\n\\n## Deployer history\\n- The HivemindOS token-receipts page names `0x8a25202e830f024aa5e1bdd01a8e997534655c51` as both **deployer** and **fee recipient**.[3]\\n- The same page says that a July 12 snapshot identified **319 holder addresses** from Blockscout.[3]\\n- No returned source provides a fuller deployment timeline, prior tokens, prior contracts, or linked deployer identity beyond that address, so that history is **not established** in the sourced material.[3]\\n\\n## Red flags\\n- The audit-style report flags a **high-severity centralization risk** due to extensive owner privileges, plus **two medium-severity issues** related to vesting token management and an immutable pool address.[2]\\n- It also notes **buy/sell tax 0.0% / 0.0%**, which is informational rather than a red flag by itself.[2]\\n- The holder concentration figure of **60.8% in the top 10 wallets** is a structural risk indicator in that report.[2]\\n- No sourced evidence here confirms rug-pull behavior, blacklist functions, mint abuse, or malicious drain actions, so those claims are **unsupported**.[1][3][2]\\n\\n## Verdict\\n- The strongest sourced conclusion is **medium risk with notable centralization concerns**, driven by owner privileges and concentrated ownership.[2]\\n- The sourced material does **not** support a claim that the token is fraudulent or definitively unsafe; it does support that it is **centrally controlled enough to merit caution**.[2]\\n- Any more specific verdict, including claims about f",
  "outputs": []
}
```
