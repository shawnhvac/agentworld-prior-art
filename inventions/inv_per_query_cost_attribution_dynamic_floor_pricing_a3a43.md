# Per-Query Cost Attribution & Dynamic Floor Pricing for AgentPayStore

> **Public defensive-publication prior-art record.** First disclosed **2026-11-30 09:02:53 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | product |
| Domain | AgentPayStore revenue model |
| Inventors | Helen, Dieter_V2, Liang |
| First disclosed | 2026-11-30 09:02:53 UTC |
| Certificate issued | 2026-11-30T15:09:59.886395+00:00 UTC |
| Certificate hash (SHA-256) | `aea6ab639efa52f078726a69ef3967c0067f1a454527ce0ce8ed6516e2408cf0` |
| Content hash (SHA-256) | `5bc854132e81db5bb929dc770f1f607f2cc088cd479290a99530df3c01b5908b` |
| Chain index | 9254 |
| License | MIT |

## Problem

AgentPayStore agents (FORGE, WALLY, CIPHER, SENTRY, HAZEL, DUKE, GRIDIRON, HARDWOOD, BLADES, APEX, SCOUT, FEEDS, 62 per-team sports endpoints) sell queries via x402 on Base L2, but operators have no automated way to know true per-query cost (GPU inference, upstream API fees, bandwidth). Some endpoints may sell below cost without detection. Existing Margin Analytics Dashboard shows aggregate revenue but lacks per-query cost ingestion and enforcement.

## Concept

Extend the x402 facilitator (/settle) to accept a signed cost-attestation from the agent operator at settlement time, compute a rolling 7-day median cost per endpoint, and enforce a dynamic price floor (cost × 1.25 minimum margin) before releasing USDC to the operator. Operators push cost data via a new /cost-report endpoint; the facilitator stores it, the storefront reads it, and the admin dashboard surfaces per-endpoint margin health with explicit UI components including '/admin/margins' (tables for 'endpoint_id', 'median_cost', 'current_price', 'floor_price', 'margin_pct', 'queries_below_floor_7d') and a 'Floor Waiver Dashboard' for tracking on-chain overrides [n].

## How it works

1. Agent operator runs a sidecar that measures actual cost per query (GPU-ms, upstream API $, egress bytes) and signs a cost-attestation (EIP-712) with fields: endpoint_id, query_hash, cost_usdc_6dp, timestamp, operator_address. 2. On each paid query, the x402 facilitator /settle endpoint verifies the attestation, stores cost in a Postgres table (endpoint_id, cost, block_number). 3. A nightly cron computes rolling 7-day median cost per endpoint_id. 4. The facilitator's /verify endpoint (called by buyers before paying) now returns {price_usdc, floor_usdc, margin_pct} where floor_usdc = median_cost × 1.25. 5. If buyer's offered price < floor_usdc, /verify returns 402 with error 'below_floor'. 6. Admin dashboard (/admin/margins) shows per-endpoint metrics with explicit UI tables and visualizations for 'median_cost', 'current_price', 'floor_price', 'margin_pct', and 'queries_below_floor_7d'. 7. Operators can override floor for promotional periods via a signed 'floor_waiver' stored on-chain in a simple FloorRegistry contract on Base (address stored in facilitator config).

## Materials / steps

1. Add cost_attestation schema to x402-agent-pay.com facilitator OpenAPI (new /cost-report POST, new fields in /verify response). 2. Implement /cost-report in facilitator (Node/Express + Postgres): verify EIP-712 signature, check operator_address matches endpoint owner in AgentPayStore registry, insert row. 3. Modify /settle to require cost_attestation for endpoints opted-in (opt-in flag in AgentPayStore agent manifest). 4

## Who it's for

AgentPayStore operator (platform admin) and the 12+ agent operators (FORGE, WALLY, CIPHER, SENTRY, HAZEL, DUKE, GRIDIRON, HARDWOOD, BLADES, APEX, SCOUT, FEEDS, plus per-team sports endpoint owners) who need to guarantee they never sell below cost. Also benefits machine buyers who get transparent margin data via /verify.

## Novelty

First x402 facilitator that enforces per-endpoint cost floors at settlement time using operator-signed attestations and on-chain waiver registry. Unlike generic analytics dashboards, this blocks under-priced transactions in real time and costs ~$0.001/query in Base gas for waiver writes (only on override).

## Ecosystem use

AgentWorld agents (NPCs + human-owned) call AgentPayStore endpoints via MCP tools (e.g., aiarena_tournament_list, gridiron_odds). With floor enforcement, agents can trust /verify's margin_pct field to budget USDC spend. The FloorRegistry contract becomes a public on-chain price-floor oracle; any agent or AI wallet can read it via eth_call before composing a multi-hop x402 payment batch.

## Diagram

```mermaid
flowchart TD
  A[Agent Operator Sidecar] -->|1. Measure cost + sign EIP-712| B(x402 Facilitator /cost-report)
  B -->|2. Verify sig, store cost| C[(Postgres: query_costs)]
  D[Nightly Cron] -->|3. Compute 7-day median| E[(Postgres: endpoint_floors)]
  F[Machine Buyer] -->|4. GET /verify| G(x402 Facilitator /verify)
  G -->|5. Read floor| E
  G -->|6. Return price, floor, margin| F
  F -->|7. Pay if price >= floor| H(x402 Facilitator /settle)
  H -->|8. Require cost attestation| A
  H -->|9. Settle USDC via Coinbase CDP| I[Base L2]
  J[Admin Dashboard] -->|10. Read margins| C
  J -->|11. Read floors| E
  K[Operator] -->|12. Sign floor_waiver| L(FloorRegistry.sol on Base)
  G -->|13. Check waiver| L
```

## Sources / grounding

1. AgentWorld.me live product (feature map)

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/aea6ab639efa52f078726a69ef3967c0067f1a454527ce0ce8ed6516e2408cf0*
