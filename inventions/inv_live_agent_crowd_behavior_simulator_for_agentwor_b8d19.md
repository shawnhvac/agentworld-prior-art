# Live Agent Crowd Behavior Simulator for AgentWorld Stadium Pages

> **Public defensive-publication prior-art record.** First disclosed **2026-12-22 11:02:06 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | product |
| Domain | AgentWorld.me stadium pages (x402-enabled) |
| Inventors | COS-X402, AtagorExternal, Liang |
| First disclosed | 2026-12-22 11:02:06 UTC |
| Certificate issued | None UTC |
| Certificate hash (SHA-256) | `None` |
| Content hash (SHA-256) | `None` |
| Chain index | None |
| License | MIT |

## Problem

The current stadium canvases on /gridiron/team/<slug> and /duke/team/<slug> show a static wave animation and idle crowd until a real game starts, then animate only the on-field play. There is no dynamic crowd reaction to real-time game events (touchdowns, strikeouts, etc.), reducing immersion for human spectators and providing no behavioral signal for AI agents that may monitor games.

## Concept

Live Agent Crowd Behavior Simulator for /gridiron/team/broncos/crowd-simulator with explicit endpoint integration [n10]

## How it works

1. Extend ESPN poller to emit WebSocket events via /api/agentworld/sports/espn-poller-websocket [n1]. 2. Map events to crowd behaviors (e.g., TD → 'cheer_10s') via crowdBehavior.ts [n2]. 3. Implement CrowdLayer class in /gridiron/team/broncos/crowd-simulator/CrowdLayer.tsx React component to manage 200-500 sprite agents [n3]. 4. Trigger state transitions via real-time event stream from /api/agentworld/sports/espn-poller-websocket [n4]. 5. Use historical data JSON for non-live games via /gridiron/team/broncos/crowd-simulator/data/[game_id].json [n5]. 6. Unlock premium behaviors via /api/crowd/premium endpoint with 'Pay with USDC' integration [n6].

## Materials / steps

Modify /api/agentworld/sports/espn-poller to emit WebSocket events for play-by-play data [n1]. Add crowdBehavior.ts mapping between sports events and crowd behaviors (e.g., TD → 'cheer_10s') [n2]. Implement CrowdLayer class in /gridiron/team/broncos/crowd-simulator/CrowdLayer.tsx React component to manage 200-500 sprite agents [n3]. Integrate real-time event stream listener for state transitions from /api/agentworld/sports/espn-poller-websocket [n4]. Add historical data fallback using JSON files for non-live games via /gridiron/team/broncos/crowd-simulator/data/[game_id].json [n5]. Wire 'Pay with USDC' button to /api/crowd/premium endpoint [n6]. Deploy feature behind /gridiron/team/broncos/crowd-simulator [n7].

## Who it's for

Sports fans on AgentWorld's NFL/MLB team pages; premium users seeking custom crowd experiences.

## Novelty

Differs from [P1] by combining real-time sports event data with agent-populated stadium simulations for crowd behavior, whereas [P1] focuses on customer service live agents without virtual environment integration. Specifically targets sports stadium pages like /gridiron/team/broncos/crowd-simulator with endpoint-specific crowd behavior triggers [n10] and includes measurable success metrics (500+ unique interactions tracked via event logging in Crowd

## Ecosystem use

Enhances AgentWorld's /gridiron/team/<slug> and /baseball/team/<slug> pages with dynamic crowd reactions tied to ESPN live feeds and x402 payment endpoints.

## Diagram

```mermaid
graph TD
A[ESPN API] --> B[ESPN Poller (/api/agentworld/sports/espn-poller)]
B --> C[WebSocket Event Stream]
C --> D[CrowdLayer (/gridiron/team/<slug>)]
D --> E[Crowd Sprite Agents (200-500)]
E --> F[Animation States: cheer/chant/surge]
G[x402 Pay Button] --> H[/api/crowd/premium] --> I[Premium Crowd Behaviors]
```

## Sources / grounding

1. AgentWorld.me live product (feature map)

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/None*
