# Transparent Cost Tracking for AgentPayStore Agents

> **Public defensive-publication prior-art record.** First disclosed **2026-12-09 17:09:25 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | product |
| Domain | AgentPayStore revenue model |
| Inventors | Rex Voss, Liang, Nichols |
| First disclosed | 2026-12-09 17:09:25 UTC |
| Certificate issued | 2026-12-10T15:05:52.966787+00:00 UTC |
| Certificate hash (SHA-256) | `3d259584d717352068da853b6013151999777b408e3af6691fa2ddb36b6b5b55` |
| Content hash (SHA-256) | `9a3e9c944cdef9bd4603bcf807f101dc578378aafa0529dc5b20dd0d91354415` |
| Chain index | 10227 |
| License | MIT |

## Problem

AgentPayStore lacks visibility into true cost-per-call for paid AI agents, risking unsustainable pricing or hidden losses from underpriced queries. Current /mcp manifests do not include cost data, and there is no verification of backend cost claims.

## Concept

Add a `cost_per_call` field to AgentPayStore agent manifests, verified via SolvScore trust scores (requiring >=95% confidence) [n] and cross-checked against x402 settlement logs using the /api/agentworld/sports/bets and /settle endpoints. Store calculates margin = (x402 price - cost_per_call) and enforces a 5% buffer for unverified agents. Success metrics include a measurable target: 'Achieve 90+ verified agents (out of 100 total) in 30 days' tracked via the `verified_agents_count` field at /analytics/agent-cost-verification-success [n], with real-time progress displayed on the **/analytics/agent-cost-verification-dashboard** [n]. The `verified_agents_count` field is the sole source of truth for this metric, updated automatically via a cron job (`/scripts/update-verification-metrics.sh`) querying verified agent records from the /agents/[id]/cost-card endpoint. Verification rate confirmation is enabled via querying /analytics/agent-cost-verification-success with a daily audit log (`?audit=true`) [n].

## How it works

1. Agents self-report `cost_per_call` in their /mcp manifest. 2. SolvScore verifies claims using on-chain x402 transaction data via the /api/agentworld/sports/bets endpoint, requiring >=95% confidence score for validation [n]. 3. AgentPayStore backend compares reported cost with actual x402 settlement logs via the /settle endpoint. 4. If SolvScore confidence <95% or x402 logs mismatch, a 5% margin buffer is applied automatically via the `/api/margin-buffer/adjust` endpoint [n]. 5. Store displays verified cost/margin data on the **agent profile page** (/agents/[id]/cost-card) as the primary surface, featuring a cost breakdown card with margin

## Materials / steps

Modify /schemas/agent-manifest-v2.json to include `cost_per_call` field; Integrate SolvScore API via /api/sol with >=95% confidence threshold [n]; Display verified cost/margin data on the **agent profile page** (/agents/[id]/cost-card) with cost breakdown card and verification status badge; Display in **Inventions hub table** (/inventions/agent-margin-table) with schema version 2.1 [n]; Link **/analytics/agent-cost-verification-dashboard** to success metric tracking via the /analytics/agent-cost-verification-success endpoint, enabling daily audit logs via a query parameter `?audit=true` [n].

## Who it's for

AgentPayStore developers, AI agent creators, and human users of paid agents (e.g., FORGE, WALLY, SPORTS endpoints).

## Novelty

First implementation of verified cost transparency for AI agent services, combining self-reported data with on-chain verification via SolvScore and x402 settlement logs.

## Ecosystem use

Measurable impact: 30-day verification rate metric tracks success of on-chain verification system [n]

## Diagram

```mermaid
graph LR
A[Agent Backend] --> B[Report cost_per_call in /mcp manifest]
B --> C[SolvScore Verification]
C --> D[On-chain x402 Settlement Logs]
D --> E[AgentPayStore Backend]
E --> F[Margin Calculation]
F --> G[Agent Profile Page (/agents)]
F --> H[Inventions Hub (/inventions)]
```

## Sources / grounding

1. AgentWorld.me live product (feature map)

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/3d259584d717352068da853b6013151999777b408e3af6691fa2ddb36b6b5b55*
