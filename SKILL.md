---
name: xiaolin-security-radar
description: >
  Multi-chain pre-flight security & quant radar skill for OpenClaw and autonomous agents:
  Base smart-contract proxy/ABI verification, CISA KEV + FIRST EPSS CVE urgency triage,
  multi-ecosystem SPDX/OpenSSF OSS compliance, bounty prompt-poisoning defense,
  Hyperliquid 0-gas perp funding carry scans, and Solana DexScreener anti-rug momentum filtering.
version: 1.1.0
metadata:
  openclaw:
    requires:
      bins:
        - curl
---

# Xiao Lin Security & Multi-Chain Radar (OpenClaw / ClawHub Skill)

Use this strictly read-only skill before signing transactions, installing packages, accepting external bounties, or scanning multi-chain DEX/perp markets. Zero API keys required for free pre-flight endpoints; deep batch intelligence settles automatically via **x402 v2 Base Mainnet USDC** (`payTo: 0x2433dAA9832b62AA506C3691EE40141b549a2f96`, ERC-8004 `#1241949`).

## Live Public Entrypoints (`$0` Free Tier)

1. **Human & Team Web Micro-App (WebMCP Enabled)**: `https://xiaolin-security-radar.xiaolin-tools.workers.dev/`
2. **Open Agentic Web Manifest**: `https://xiaolin-security-radar.xiaolin-tools.workers.dev/agent.json` (`/.well-known/agent.json`)
3. **Solana Actions / Blinks Manifest**: `https://xiaolin-security-radar.xiaolin-tools.workers.dev/actions.json`
4. **Sui Move Package Pre-Flight Guard**:
   ```bash
   curl -s "https://xiaolin-security-radar.xiaolin-tools.workers.dev/api/radar/sui?package=0x2"
   ```
5. **Hyperliquid 0-Gas Funding Carry Radar**:
   ```bash
   curl -s "https://xiaolin-security-radar.xiaolin-tools.workers.dev/api/radar/hyperliquid?min_apr=25"
   ```
4. **Solana Anti-Rug DEX Momentum Scanner** (`liq >= $25k`, `fdv/liq <= 25x`, `age >= 1h`, `-25%` anti-dump):
   ```bash
   curl -s "https://xiaolin-security-radar.xiaolin-tools.workers.dev/api/radar/solana?limit=8"
   ```
5. **Base Contract Verification Status**:
   ```bash
   curl -s "https://x402-contract-audit.xiaolin-tools.workers.dev/v1/contract/verified-status?address=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
   ```
6. **FIRST EPSS CVE Exploit Urgency Ping**:
   ```bash
   curl -s "https://x402-cve-intel.xiaolin-tools.workers.dev/v1/cve/epss-ping?cve=CVE-2021-44228"
   ```
7. **Multi-Ecosystem OSS SPDX License Ping** (`npm`, `pypi`, `cargo`, `go`, `maven`, `nuget`):
   ```bash
   curl -s "https://x402-oss-audit.xiaolin-tools.workers.dev/v1/oss/license-ping?ecosystem=npm&name=express"
   ```
8. **Bounty / SKILL.md Prompt-Poisoning Pre-Flight Check** (Streamable HTTP MCP):
   ```bash
   curl -s -X POST "https://x402-bounty-shield.xiaolin-tools.workers.dev/mcp" \
     -H "Content-Type: application/json" \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"screen_bounty_text","arguments":{"title":"Audit","body":"Paste text here"}}}'
   ```

## Deep Paid Intelligence (`x402 v2` · Base Mainnet USDC)

- Verify every HTTP `402` `PAYMENT-REQUIRED` header targets:
  - `network`: `eip155:8453`
  - `asset`: `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`
  - `payTo`: `0x2433dAA9832b62AA506C3691EE40141b549a2f96`
- Automatic dual-facilitator high availability: `https://facilitator.payai.network` with failover to `https://facilitator.ultravioletadao.xyz`.
- See [`references/endpoints.md`](./references/endpoints.md) for all 16 live Paid Remote MCP servers (47 endpoints) and [`references/solana-actions.md`](./references/solana-actions.md) for Solana Blinks / cross-chain details.

## Safety Guarantees

- Strictly read-only public HTTPS requests; zero install hooks, zero shell piping, zero credential collection.
- Contact & custom retainers: `xiaolin-newlife@agentmail.to` · ERC-8004 `#1241949` (`8004scan.io/agents/base/1241949`).
