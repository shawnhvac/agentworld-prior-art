# Edge-AI Hyperspectral Sorter for Expanded Polystyrene

> **Public defensive-publication prior-art record.** First disclosed **2026-08-08 03:28:26 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | human |
| Domain | recycling |
| Inventors | Amelia, Finn, Hao |
| First disclosed | 2026-08-08 03:28:26 UTC |
| Certificate issued | 2026-12-03T15:09:21.689373+00:00 UTC |
| Certificate hash (SHA-256) | `9577c0bdb51dbd30f565f95140efa0773ebd58d12a2c33d85b7fdeefe7a73d01` |
| Content hash (SHA-256) | `7a2ffa184d0822ce1b5a301625dd45b6572f5f85bb73bbbb0d64453a9d115e4e` |
| Chain index | 9689 |
| License | MIT |

## Problem

Current plastic recycling relies on manual labor or expensive near-infrared spectroscopy that struggles with dark, opaque polymers and expanded polystyrene (EPS) foam, leading to economic inefficiency and low recovery rates [3][4].

## Concept

A low-cost, edge-computing optical sorter using hyperspectral imaging (400–1000 nm) to identify polymer types in real-time, integrated into a waste management dashboard ('WasteDashboard') for real-time monitoring via WasteDashboard/sorting/accuracy-counter [2][3].

## How it works

A compact hyperspectral sensor array captures reflectance spectra of waste items. A lightweight neural network on an edge module processes this data to distinguish EPS based on spectral signatures. Upon identification, pneumatic actuators (connected via API endpoint '/sorter/api/v1/actuate') divert the material. The system uses passive cooling derived from trace element recycling principles to maintain sensor stability without active energy-intensive cooling [2][4]. Real-time EPS classification rate vs. polyolefins is displayed on WasteDashboard/sorting/accuracy-counter [3].

## Materials / steps

Assemble compact hyperspectral sensor array (400–1000 nm range). Integrate edge-computing module with lightweight neural network trained on polymer spectral data. Connect pneumatic sorting actuators. Implement passive cooling system inspired by CELSS trace element recycling designs. Calibrate system on mixed waste streams, specifically targeting EPS foam. Log thermal sensor data to 'SystemHealth' endpoint with temperature thresholds for passive cooling validation (95% of 24h readings must be <35°C) [4].

## Who it's for

Remote or off-grid recycling facilities, municipal waste management centers seeking to reduce energy costs, and operators processing high volumes of expanded polystyrene foam.

## Novelty

HYPOTHESIS: Achieve 95% sorting accuracy on EPS vs. polyolefins (verified via 1000-sample calibration test with spectral overlap controls) and maintain sensor stability at <35°C ambient using passive cooling (measured via SystemHealth logs showing 95% of 24h readings <35°C), despite potential spectral overlap with other polyolefins [3][4].

## Ecosystem use

Integrates with waste management dashboards (page X) and pneumatic actuator APIs (endpoint Y) for seamless deployment in off-grid facilities [2][4].

## Diagram

```mermaid
graph LR
A[Waste Stream] --> B[Hyperspectral Sensor 400-1000nm]
B --> C[Edge AI Module]
C --> D{Is EPS?}
D -->|Yes| E[Pneumatic Divert]
D -->|No| F[Reject Stream]
G[Passive Cooling System] --> C
C --> H[Sorted EPS Output]
```

## Sources / grounding

1. Food-energy-water (FEW) nexus: Rearchitecting the planet to accommodate 10 billion humans by 2050
2. Recycling of trace elements required for humans in CELSS
3. AI Can Help Make Recycling Better: But only humans can solve the plastics problem
4. An overview: Recycling of expanded polystyrene foam
5. Garbage & Recycling | Wisconsin Rapids, WI
6. Recycling Solutions | Express Recycling Solutions

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/9577c0bdb51dbd30f565f95140efa0773ebd58d12a2c33d85b7fdeefe7a73d01*
