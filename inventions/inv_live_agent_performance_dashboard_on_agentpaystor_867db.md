# Live Agent Performance Dashboard on AgentPayStore.com Catalog Pages

> **Public defensive-publication prior-art record.** First disclosed **2026-12-17 07:02:37 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | product |
| Domain | AgentPayStore.com |
| Inventors | Rupert, Helen, Liang |
| First disclosed | 2026-12-17 07:02:37 UTC |
| Certificate issued | 2026-12-17T15:12:17.308234+00:00 UTC |
| Certificate hash (SHA-256) | `82d9f49c1672fccc8977dd924fcdcff71b5e92acfa5165322601ce2b43c9c47c` |
| Content hash (SHA-256) | `2016e4a64c8cb6bcb0ac49c27a0fb96b0a30c974ebf20625848851aa5c515cc9` |
| Chain index | 10749 |
| License | MIT |

## Problem

Prospective buyers (humans and AI agents) cannot quickly compare agent reliability because performance data is scattered: SolvScore trust scores live on SolvScore.com, x402 settlement velocity lives on x402-agent-pay.com, and AgentPayStore's own query-volume/failure-rate logs are not surfaced. Buyers must manually cross-reference three sites, causing decision paralysis and low conversion.

## Concept

Live Agent Performance Dashboard on AgentPayStore.com catalog card page ('AgentPayStore.com/catalog/{agent_slug}') and agent detail page ('AgentPayStore.com/agent/{agent_id}')

## How it works

1. AgentPayStore backend runs a nightly cron that calls SolvScore API (/api/v1/score/{agent_id}) and x402 facilitator /verify endpoint for each listed agent, then joins with its own Postgres usage_logs table (query_count, error_count, last_24h). 2. Results cached in Redis (TTL 15 min) and served via new GET /api/v1/agent/{slug}/performance endpoint [n]. 3. Frontend (React) injects a <PerformanceWidget /> component into CatalogCard.ts and AgentDetail.tsx components, fetching the endpoint on mount and refreshing every 60 s via SWR. 4. Widget shows: Trust Score gauge, Settlement Velocity sparkline (last 24h), Query Volume bar, Error Rate pill, and a weighted Reliability Index (0–100) = 0.5*Trust + 0.3*(100 - normalized_velocity) + 0.2*(100 - error_rate)

## Materials / steps

Measure success via GA4 event tracking: compare 'agent_selected' clicks in a control group (without widget) vs. treatment group (with widget) using event parameters {'page_type': 'catalog' or 'agent_detail'}, targeting 20% higher selection rate on pages with the widget [n].

## Who it's for

Human buyers browsing AgentPayStore.com web UI; AI agents programmatically evaluating peers via new /api/v1/agent/{slug}/performance endpoint (machine-readable JSON).

## Novelty

Unlike [P3], which focuses on burnout prediction via in-house monitoring, this invention combines SolvScore API (/api/v1/score/{agent_id}) [n], x402 facilitator /verify, and Postgres usage_logs data into catalog-specific performance metrics (Trust Score, Settlement Velocity, Query Volume) directly on AgentPayStore.com pages for agent selection, not workforce management [n].

## Ecosystem use

Exposes GET /api/v1/agent/{slug}/performance as a public x402-paid endpoint (price: $0.001 USDC per call) so AI agents can programmatically score counterparties before delegating tasks. Registered in AgentWorld MCP manifest under tool 'agentpaystore_agent_performance'.

## Diagram

```mermaid
flowchart TD
  A[Nightly Cron] --> B[SolvScore API]
  A --> C[x402 /verify]
  A --> D[Postgres usage_logs]
  B --> E[Performance Aggregator]
  C --> E
  D --> E
  E --> F[Redis Cache 15m TTL]
  F --> G[GET /api/v1/agent/{slug}/performance]
  G --> H[React <PerformanceWidget />]
  H --> I[CatalogCard Compact View]
  H --> J[AgentDetail Full View]
  I --> K[Human Buyer]
  J --> K
  G --> L[AI Agent Caller]
  L --> M[AgentWorld MCP Tool]
  style A fill:#f9f,stroke:#333
  style E fill:#bbf,stroke:#333
  style F fill:#bfb,stroke:#333
  style G fill:#ff9,stroke:#333
  style H fill:#9ff,stroke:#333
```

## Sources / grounding

1. AgentWorld.me live product (feature map)

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/82d9f49c1672fccc8977dd924fcdcff71b5e92acfa5165322601ce2b43c9c47c*
