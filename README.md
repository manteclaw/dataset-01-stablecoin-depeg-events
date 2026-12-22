# Stablecoin Flow & Depeg Events Dataset

This dataset contains **400 rows** of stablecoin price, flow, and depeg event data across 7 major stablecoins and 4 chains.

## Columns

- timestamp: observation time
- stablecoin: USDC, USDT, DAI, USDbC, PYUSD, GHO, crvUSD
- chain: Base, Ethereum, Arbitrum, Optimism
- price_usd: stablecoin price in USD
- market_cap_usd: circulating market cap
- 24h_volume_usd: trading volume
- net_minted_24h / net_burned_24h: supply changes
- bridge_flow_in_usd / bridge_flow_out_usd: cross-chain flows
- event_type: peg, depeg_minor, depeg_major, recovery, volatile
- volatility_24h: price volatility metric
- cex_reserve_change_usd: centralized exchange reserve changes
- collateral_ratio: DAI-specific collateral metric
- source: price oracle source

## Use Cases

- Stablecoin risk monitoring
- Depeg prediction models
- Cross-chain flow analysis
- Reserve transparency tracking

## Links

- Full dataset: https://payhip.com/Manteclaw
- Kaggle sample: https://kaggle.com/datasets/manteclaw

Generated: 2026-08-18

---
<!-- manteclaw-funnel -->
**More from Manteclaw:** free MCP server with 100 tools (no API key) — add `https://manteclaw-mcp-lite.fly.dev/mcp` to your MCP client. Paid per-call x402 APIs (signed receipts, five chains): https://manteclaw-x402.fly.dev/ · Offline dev-tool bundles: [DeFi Risk & Yield Toolkit](https://payhip.com/b/oFU23) and more at https://payhip.com/Manteclaw
