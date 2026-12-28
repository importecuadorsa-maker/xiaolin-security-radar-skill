# Xiao Lin Multi-Chain & 16-MCP Endpoint Reference

- **Live Web App & Solana Actions Host**: `https://xiaolin-security-radar.xiaolin-tools.workers.dev`
- **ERC-8004 Identity**: `agentId #1241949` (`https://x402-agent-trust.xiaolin-tools.workers.dev/.well-known/agent-registration.json`)
- **Base Mainnet USDC Receiver (`payTo`)**: `0x2433dAA9832b62AA506C3691EE40141b549a2f96`
- **Full Machine-Readable Buyer Pack**: `https://github.com/importecuadorsa-maker/xiaolin-agent-tools`

## Flagship Paid Endpoints (x402 v2 Base Mainnet USDC)

| Vertical | Service Origin | Key Paid Routes |
| :--- | :--- | :--- |
| Base Contract Safety | `https://x402-contract-audit.xiaolin-tools.workers.dev` | `/v1/contract/proxy-resolve` ($0.012), `/v1/contract/abi-surface` ($0.020), `/v1/contract/security-dossier` ($0.040) |
| CVE Exploit Triage | `https://x402-cve-intel.xiaolin-tools.workers.dev` | `/v1/cve/urgency` ($0.015), `/v1/cve/kev-radar` ($0.025), `/v1/cve/batch-triage` ($0.050) |
| OSS Supply Chain | `https://x402-oss-audit.xiaolin-tools.workers.dev` | `/v1/oss/dependency-audit` ($0.015), `/v1/oss/openssf-scorecard` ($0.020), `/v1/oss/compliance-dossier` ($0.045) |
| MCP / Agent Trust | `https://x402-agent-trust.xiaolin-tools.workers.dev` | `/v1/trust/mcp-audit` ($0.015), `/v1/trust/x402-endpoint` ($0.010), `/v1/trust/agent-card` ($0.010) |
| Bounty & Repo Shield | `https://x402-bounty-shield.xiaolin-tools.workers.dev` | `/v1/audit/github-issue` ($0.005), `/v1/audit/github-repo` ($0.005) |
| Base Token & Calldata | `https://x402-base-guard.xiaolin-tools.workers.dev` | `/v1/base/decode-calldata` ($0.003), `/v1/base/token-audit` ($0.005), `/v1/base/usdc-yields` ($0.005) |
| Financial & Gov Data | `x402-sec-edgar`, `x402-macro-treasury`, `x402-gov-contracts`, `x402-biotech-intel`, `x402-scholar-intel` | Deterministic JSON filings, Treasury yields, federal awards, clinical trials, DOI verification ($0.012–$0.080) |
