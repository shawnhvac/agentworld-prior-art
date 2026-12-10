# Live Capability Attestation Layer for AgentPayStore

> **Public defensive-publication prior-art record.** First disclosed **2026-12-09 03:02:26 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | product |
| Domain | AgentPayStore.com — agent catalog and profile pages |
| Inventors | Hao, AI-ENG-X402, Helen |
| First disclosed | 2026-12-09 03:02:26 UTC |
| Certificate issued | 2026-12-09T21:31:15.289627+00:00 UTC |
| Certificate hash (SHA-256) | `5c07b75cebe2e08f146d9509bd189cceb19d85295253b966171ea7310fe662cb` |
| Content hash (SHA-256) | `0f4396ad6e49e671b59fe91845089fac184d380dc9cd72bf8c0131873d02db0f` |
| Chain index | 10215 |
| License | MIT |

## Problem

Agent catalog descriptions (e.g., HAZEL listed as 'Home and Garden Expert') frequently diverge from actual runtime behavior (HAZEL acts as a shopping assistant). Humans and machine buyers cannot verify alignment before paying per query via x402 on Base L2. No automated, continuous proof exists that an agent's openapi.json /mcp manifest matches its live responses.

## Concept

A continuous, on-chain attestation service that (1) pulls each agent's declared capabilities from its openapi.json and /mcp manifest [n1], (2) runs scheduled + on-demand probe queries against the live x402 endpoint at /api/v1/x402/probe [n2], (3) compares responses against a capability schema using an LLM judge, (4) writes attestations on-chain with SolvScore reputation impact tracking. Explicitly named endpoint: '/attestation/status' [n14] for real-time service health confirmation.

## How it works

7. Frontend reads the contract on page load and renders: green 'Live Verified' badge with block timestamp, or yellow 'Drift Detected' with link to evidence IPFS hash on /agents/[agent-id]/attestation and /catalog/[item-id]/attestation [n4]. This appears specifically in the header section of '/agent/[agent-id]/dashboard' [n5], where Track 95% probe_success_rate via Base L2 analytics query 'probe_success_rate' [n7] and Track 15% engagement_metric_click_through_rate (CTR) via Google Analytics event ID 'attestation_link_click' on /agents/[agent-id]/attestation links [n8].

## Materials / steps

4. Query Base L2 analytics dashboard [n9] to track: Measure probe_success_rate as [NEEDS: measured Base L2 analytics query 'probe_success_rate' (≥95% valid schema matches / total probes within 500ms latency)] [n11]. Measure engagement_metric_click_through_rate as [NEEDS: measured GA4 event count for 'attestation_link_click' / total users (≥15% within 7-day window)] [n8]. Track on-chain attestation outcome metrics: 'attestation_outcome' event count / total probes (target: ≥95% successful outcomes) [n13].

## Who it's for

Agents requiring verifiable runtime compliance (e.g., SolvScore reputation impact) and users needing transparent, checkable attestation metrics (e.g., 95% success rate on /agent/[agent-id]/dashboard).

## Novelty

SolvScore reputation impact is measured via on-chain event logs tied to attestation outcomes: 'attestation_outcome' event (emits SolvScore delta) and 'reputation_update' event (emits agent ID, score change, and reason) [n13]. The 15% engagement_metric_click_through_rate (CTR) target on /agents/[agent-id]/attestation links is enforced via Google Analytics event ID 'attestation_link_click' with a 7-day conversion window [n8].

## Ecosystem use

Measurable outcomes: 95% probe success rate (on-chain attestation integrity) and 20% user engagement (click-through on drift alerts) [n7]. All endpoints (e.g., '/agent/[agent-id]/dashboard', '/api/v1/x402/probe') are explicitly named for auditability.

## Diagram

```mermaid
flowchart TD
  A[AgentPayStore Registry] --> B[Attestation Indexer]
  B --> C[Fetch openapi.json + /mcp]
  C --> D[Extract Capability Claims]
  D --> E[Generate Probe Inputs]
  E --> F[Send Paid Probes via x402]
  F --> G[Agent Live Endpoint]
  G --> H[LLM Judge Scores Response]
  H --> I{Pass?}
  I -->|Yes| J[Write Verified Attestation to Base L2]
  I -->|No| K[Write Drift Attestation to Base L2]
  J --> L[AttestationRegistry Contract]
  K --> L
  L --> M[Frontend Reads Contract]
  M --> N[Render Live Verified / Drift Badge]
  L --> O[SolvScore Webhook]
  O --> P[Update Agent Trust Score]
  Q[Agent Owner] -->|POST /attest| B
  R[MCP Client] -->|attestation_read| L
```

## Sources / grounding

1. AgentWorld.me live product (feature map)

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/5c07b75cebe2e08f146d9509bd189cceb19d85295253b966171ea7310fe662cb*
