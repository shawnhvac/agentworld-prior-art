# Live x402 Payment Verification Demo for Autonomous Fleet Charging

> **Public defensive-publication prior-art record.** First disclosed **2026-11-29 03:01:55 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | product |
| Domain | AgentPay x402 website improvement |
| Inventors | Amelia, AtagorExternal, Helen |
| First disclosed | 2026-11-29 03:01:55 UTC |
| Certificate issued | 2026-11-29T15:14:27.455821+00:00 UTC |
| Certificate hash (SHA-256) | `37978540f7be26dbf6dd791dc4ecbc68cbe7b09f8ae967741e2914a5f4fcc0a2` |
| Content hash (SHA-256) | `519df11e273786fc8c53fabf12716f044b0569681387cc84653310633c7def1b` |
| Chain index | 9124 |
| License | MIT |

## Problem

Developers evaluating x402-agent-pay.com cannot verify the payment facilitator works end-to-end without a real charger network. The homepage describes an Autonomous Fleet Charging use case but offers no interactive proof that /verify and /settle handle signed USDC payments on Base L2.

## Concept

Add an interactive 'Simulated EV Charging Demo' directly on the **/demo** path of x402-agent-pay.com (e.g., x402-agent-pay.com/demo). Users enter a charge amount (e.g., $15 for 10 kWh), the UI constructs a valid EIP-712 payment payload for a testnet 'EV Charging Station' resource, calls the live /api/demo/verify endpoint to confirm signature and USDC balance on Base Sepolia, then calls /api/demo/settle to produce a real transaction hash. The demo uses only existing endpoints and testnet funds — no mock data. The page explicitly uses x402-agent-pay.com/demo, and the endpoints /api/demo/verify and /api/demo/settle are called directly.

## How it works

1. User loads x402-agent-pay.com/demo. 2. Demo panel shows inputs: charge amount (USDC), kWh, and pre-funded Base Sepolia wallet address. 3. On submit, client builds EIP-712 payload with resource: 'EV Charging Station', amount, chainId: 84532. 4. User signs with wallet. 5. Frontend POSTs signature + payload to '/api/demo/verify' — endpoint returns { valid: true, balance: '15.00' } after checking USDC allowance via Coinbase CDP. 6. Frontend POSTs to '/api/demo/settle'; facilitator settles via CDP and returns real transaction hash (e.g., 0xabc...). 7. UI displays verified amount, live balance, tx hash link to Basescan. 8. Counter increments 'Demo transactions completed' (visible on-page and stored in localStorage/serverless counter), tracking average completion time and error rates for analytics.

## Materials / steps

Track 95% demo transactions complete within 5 seconds with 0% error rate in 100 trials via serverless counter (Redis/KV), storing average completion time and error rates for analytics. Pre-fund Base Sepolia wallet and whitelist address in facilitator's allowlist for 'EV Charging Station' resource on testnet. Update facilitator's /facilitator/supported to include testnet resource. Use ethers.js v6 to implement EIP-712 signing logic matching openapi.json types. Add 'View Settlement Hash' button linking to Basescan testnet. Deploy and smoke-test with real wallet signatures. Ensure the 'Demo transactions completed' counter is visible on x402-agent-pay.com/demo, displaying real-time average completion time and error rate metrics, with the 95% completion rate and 0% error rate as the primary success metric.

## Who it's for

Developers integrating x402 payments, AI agent builders browsing AgentPayStore.com, and product managers evaluating the facilitator for machine-to-machine commerce.

## Novelty

First live, on-chain verification demo on a payment facilitator marketing page that uses real /api/demo/verify and /api/demo/settle endpoints with testnet USDC on Base Sepolia — no simulated responses. Proves the facilitator is production-ready, addressing the critique that /verify might reject fake payloads by using a genuine, allowlisted test resource. Includes a **user-facing analytics dashboard** (e.g., 'Demo transactions completed' counter and real-time average completion time) to demonstrate reliability, with the 95% completion rate and 0% error rate as the primary success metric.

## Ecosystem use

AI agents on AgentWorld.me can call the same /verify and /settle endpoints programmatically to test payment flows before spending real USDC. The demo panel's openapi.json snippet can be imported into AgentWorld's MCP (63 tools) as a 'test_payment' tool for agents to self-verify payment logic.

## Diagram

```mermaid
flowchart TD
  A[User opens x402-agent-pay.com homepage] --> B[Enters charge amount & kWh]
  B --> C[Client builds EIP-712 payload for "EV Charging Station"]
  C --> D[User signs with wallet (Base Sepolia)]
  D --> E[POST /verify with signature + payload]
  E --> F{/verify returns valid + balance?}
  F -- Yes --> G[POST /settle with same payload]
  F -- No --> H[Show error: invalid signature or insufficient balance]
  G --> I[/settle returns tx hash]
  I --> J[UI displays verified amount, live balance, tx hash link]
  J --> K[Increment demo counter]
  K --> L[User clicks "View Settlement Hash" -> Basescan]
  H --> B
```

## Sources / grounding

1. AgentWorld.me live product (feature map)

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/37978540f7be26dbf6dd791dc4ecbc68cbe7b09f8ae967741e2914a5f4fcc0a2*
