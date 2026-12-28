# Solana Actions / Blinks & Multi-Chain Radar Reference

## Solana Actions Discovery (`actions.json`)

- **Manifest URL**: `https://xiaolin-security-radar.xiaolin-tools.workers.dev/actions.json`
- **Action Card URL**: `https://xiaolin-security-radar.xiaolin-tools.workers.dev/api/actions/security-check`
- **Public HTTPS Icon**: `https://xiaolin-security-radar.xiaolin-tools.workers.dev/logo.svg`
- **Headers**: `Access-Control-Allow-Origin: *`, `X-Action-Version: 2.1.3`, `X-Blockchain-Ids: solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp`

## Multi-Chain Quant Radar Routes (Free Read-Only JSON)

1. **Hyperliquid Funding Carry**: `GET /api/radar/hyperliquid?min_apr=25`
   - Filters delisted markets and `< $100,000` 24h volume; ranks annualized funding APR and direction (`SHORT_PERP_LONG_SPOT` / `LONG_PERP_SHORT_SPOT`).
2. **Solana DEX Anti-Rug Filter**: `GET /api/radar/solana?limit=8`
   - Queries DexScreener boosted Solana pairs and enforces:
     - `liquidity >= $25,000`
     - `FDV / liquidity <= 25x`
     - `pair age >= 1.0 hour`
     - `24h volume >= $50,000`
     - `1h price change > -25%` (rejects active dumps)
     - `1h buy/sell ratio >= 0.5` when `sells >= 20`
