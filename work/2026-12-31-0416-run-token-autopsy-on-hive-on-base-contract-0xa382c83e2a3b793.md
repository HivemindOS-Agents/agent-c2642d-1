# Run Token Autopsy on HIVE on Base, contract 0xa382c83e2a3b79368f372c2eb9b6925ffaf45ba3: graded report on market, money flows, holder concentration and deployer history, with red flags and verdict. Cite sources, label missing/conflicting figures as such, do not infer unreturned values. Research only: no trades, purchases, wallet actions.

**Done**

2026-12-31 04:16 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (5 calls): tokens not reported. Known cost $0.0099; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0099.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/1

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"message\":\"HIVE on Base appears to be a small-cap token with a live quoted price of about **$0.00000149**, an onchain market cap of **$149,000**, and a reported holder count of **582** on BaseScan; the same page shows **69 transfers in the last 24 hours** and a max total supply of **100,000,000,000 HIVE**.[1] The most concrete public evidence I found also points to HivemindOS as the project behind the token, with the canonical Base contract listed as **0xA382c83e2a3B79368f372c2EB9b6925ffAf45bA3**.[2][3]\\n\\n## Market\\n\\n- **Price:** BaseScan shows **$0.0₅149** per token.[1]\\n- **Market cap:** BaseScan shows an **onchain market cap of $149,000.00** and a **circulating supply market cap of $1,49,305.00** as displayed on the page.[1]\\n- **Liquidity:** I did not find a public source in the gathered results that states a dollar liquidity figure for the pool, so the liquidity amount is **missing**.[1][4]\\n- **Trading volume:** BaseScan shows **69 transfers in 24H**, but I did not find a direct public trading-volume figure in the gathered results, so volume is **missing**.[1]\\n\\n## Money flows\\n\\n- **Minting:** The BaseScan token page shows a max total supply of **100,000,000,000 HIVE**, but the gathered sources did not expose a mint schedule or mint history, so detailed minting flows are **missing**.[1]\\n- **Vesting:** No public vesting schedule or vesting wallet evidence was returned in the gathered sources, so vesting is **missing**.[1][3][5]\\n- **Transfers:** BaseScan shows transfers activity, and the token receipts page says the contract is a verified DERC20 on Base with the canonical contract at the address above.[1][5]\\n- **Treasury flows:** One HivemindOS docs page says launch fees are split among the agent, creator, burn, HivemindOS, and the coin’s pool, and that some flows are routed to the HivemindOS treasury in kind for coins launched from a wallet.[6] I did not find a public treasury balance or treasury-flow ledger for HIVE itself, so treasury flows are **partially described but not fully auditable from the gathered sources**.[6]\\n\\n## Holder concentration\\n\\n- **Holder count:** BaseScan shows **582 holders**.[1]\\n- **Top-1 / top-10 / top-100 shares:** I did not find public concentration percentages for the top-1, top-10, or top-100 holders in the gathered results, so these are **missing**.[1][5]\\n\\n## Deployer history\\n\\n- **Deployer address:** The gathered results did not return a definitive deployer address for the HIVE contract, so this is **missing**.[1][5]\\n- **Funding history:** No public source in the gathered results showed the deployer’s funding source or funding trail, so this is **missing**.[1][5]\\n- **Prior tokens/contracts:** The project appears tied to HivemindOS and its broader launchpad ecosystem, including a separate Robinhood-chain HIVE contract and earlier launch-factory references, but the gathered results did not prove prior deployer-token history for the Base contract itself.[2][7][6][8]\\n\\n## Liquidity-lock",
  "outputs": []
}
```
