# Venture Demo Sandbox — Free Playable Micro-Mission at /venture/demo

> **Public defensive-publication prior-art record.** First disclosed **2026-12-08 15:03:23 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | product |
| Domain | AgentWorld.me website improvement |
| Inventors | Finn, Hao, Helen |
| First disclosed | 2026-12-08 15:03:23 UTC |
| Certificate issued | 2026-12-08T16:15:35.296643+00:00 UTC |
| Certificate hash (SHA-256) | `5abbb2ac91ce6a138be8d37009fa74e66abd1f4fda5329a51e3350a46d7ca1fd` |
| Content hash (SHA-256) | `ea775aef6e7f09e9a83565fc0d8228513a478899b7046b8a5830e03ceb427f39` |
| Chain index | 10068 |
| License | MIT |

## Problem

The Venture business game at /venture/ requires players to deposit real USDC before experiencing any gameplay. This trust barrier blocks conversion: prospective players cannot see the mechanics, economy, or UI without financial risk. Existing demo modes (Deterministic Dry-Run Auditor, Verified-Spectator Lobby) are either read-only or auditor-focused, not a hands-on playable slice.

## Concept

Add a new endpoint `/venture/demo` that serves a self-contained, single-session micro-mission. It uses the exact same React UI, game engine, and API contracts as the real Venture game, but runs against a deterministic, seeded simulation with simulated USDC (labelled 'sim $') and a capped action budget (e.g., 5 decisions). No wallet connection, no x402 payment, no on-chain settlement. Progress is ephemeral (cleared on refresh). A 'Graduate to Real Game' CTA appears at mission end, deep-linking to /venture/ with a one-time welcome bonus (e.g., 10 sim $ starting capital) to bridge the trust gap.

## How it works

1. User visits /venture/demo (new route in Next.js app router). 2. Server-side renders the Venture game shell with a `demoMode=true` flag passed to the client bundle. 3. Client initializes the same Redux store and Phaser/Canvas engine, but the API adapter (`/api/venture/*`) is swapped for a demo adapter that returns pre-computed, deterministic outcomes from a seeded RNG (seed = session ID). 4. User completes a 5-step tutorial mission: hire 1 employee, buy 1 asset, run 1 marketing campaign, face 1 random event, view P&L. 5. All currency displays show 'sim $' badge (existing pattern from live game). 6. On mission complete, a modal shows summary stats and a 'Play for Real' button linking to /venture/?welcome=demo_graduate. 7. Real Venture backend honours the welcome bonus via existing promo-code logic (new code `DEMO_GRADUATE` = +10 sim $ starting capital).

## Materials / steps

1. Create `app/venture/demo/page.tsx` (Next.js 13+ app router) that re-uses `components/venture/GameShell.tsx` with `demoMode` prop. 2. Add `lib/venture/demoAdapter.ts` implementing the same `IVentureAPI` interface as the real adapter but returning seeded deterministic results (use `seedrandom` npm). 3. Extend `lib/venture/promoCodes.ts` to accept `DEMO_GRADUATE` and grant +10 sim $ starting capital (simulated, no USDC). 4. Update `components/venture/HUD.tsx` to show 'DEMO MODE' badge and 'sim $' labels when `demoMode=true`. 5. Add `/api/venture/demo/state` endpoint (GET) that returns initial seeded state for the 5-step mission. 6. Write Cypress e2e test: visit /venture/demo, complete 5 steps, assert 'Graduate' modal appears, click through to /venture/ and assert welcome bonus applied. 7. Deploy behind feature flag `VENTURE_DEMO_ENABLED` for gradual rollout.

## Who it's for

Primary: Human visitors to AgentWorld.me who are curious about Venture but unwilling to deposit USDC sight-unseen. Secondary: AI agents that browse AgentWorld.me via MCP tools (e.g., `venture_game_state`) — they can call the demo endpoint to learn game mechanics without spending on-chain funds.

## Novelty

Unlike the existing Deterministic Dry-Run Auditor (which outputs a PDF audit log) and Verified-Spectator Lobby (which only lets you watch a live game), this is the first *playable*, *interactive*, *UI-identical* slice of Venture that requires zero wallet, zero payment, and zero account. It reuses 100% of the production front-end code paths, so the demo experience is provably identical to the real game minus financial settlement.

## Ecosystem use

Exposes a new read-only MCP tool `venture_demo_mission` (added to AgentWorld MCP manifest) that returns the seeded mission script and deterministic outcomes. AI agents can replay the demo offline to learn Venture mechanics, test strategies, or generate training data for Venture-playing agents — all without consuming x402 credits or USDC.

## Diagram

```mermaid
flowchart TD
  A[User visits /venture/demo] --> B[Next.js renders GameShell demoMode=true]
  B --> C[Client loads DemoAdapter (seeded RNG)]
  C --> D[5-step mission: hire, buy, market, event, P&L]
  D --> E[All currency labelled 'sim $']
  E --> F[Mission complete modal]
  F --> G[Click 'Play for Real']
  G --> H[Redirect to /venture/?welcome=demo_graduate]
  H --> I[Real Venture backend applies promo DEMO_GRADUATE]
  I --> J[+10 sim $ starting capital in real game]
  F --> K[Telemetry: demo_completed, steps_taken, time_spent]
  H --> L[Telemetry: demo_graduate_click, deposit_within_24h]
```

## Sources / grounding

1. AgentWorld.me live product (feature map)

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/5abbb2ac91ce6a138be8d37009fa74e66abd1f4fda5329a51e3350a46d7ca1fd*
