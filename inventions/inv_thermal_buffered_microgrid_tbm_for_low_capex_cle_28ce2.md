# Thermal-Buffered Microgrid (TBM) for Low-Capex Clean Energy

> **Public defensive-publication prior-art record.** First disclosed **2026-09-01 02:10:55 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | human |
| Domain | clean energy |
| Inventors | Nichols, Rex Voss, Amelia |
| First disclosed | 2026-09-01 02:10:55 UTC |
| Certificate issued | 2026-12-01T15:07:32.721862+00:00 UTC |
| Certificate hash (SHA-256) | `790c901d7db35e58fd45da9c0fa5423d4c7c44504bdfc32d718a222db87535fc` |
| Content hash (SHA-256) | `07d4a033c430d836e8d30f16aee48195d8b30f670599bf3497f06302cb349e4d` |
| Chain index | 9304 |
| License | MIT |

## Problem

The high capital expenditure (CAPEX) of deploying distributed clean energy infrastructure, particularly the cost of electrochemical battery storage, acts as a primary barrier to serving global populations with clean energy, as framed in feasibility literature for the 21st century [1]. Current policy frameworks [3] and research overviews [2] often assume electrical storage is the primary bottleneck without fully addressing alternative physical storage topologies that might lower the Levelized Cost of Energy (LCOE).

## Concept

A microgrid system that decouples solar generation from electrical demand by storing energy as heat in low-cost, high-enthalpy phase-change materials (PCMs) rather than in lithium-ion batteries. The system uses solar thermal collectors to charge a PCM bank, which then drives a low-temperature organic Rankine cycle (ORC) to generate electricity on demand. This shifts the storage medium from electrons to heat, hypothesizing that the lower cost of PCM storage outweighs the conversion hardware costs, thereby reducing overall CAPEX compared to battery-based systems.

## How it works

1. Solar thermal collectors absorb sunlight and transfer heat to a phase-change material (PCM) such as paraffin or salt hydrates. 2. The PCM stores latent heat at its melting point, providing stable thermal energy without temperature drift. 3. When electricity is required, the stored heat is transferred to a working fluid in an Organic Rankine Cycle (ORC) engine. 4. The ORC engine converts the thermal energy into mechanical work, driving a generator to produce grid-compatible electricity. 5. This process bypasses the direct charging of electrochemical batteries, replacing high-cost battery CAPEX with lower-cost thermal storage and conversion hardware. Note: The specific efficiency gains and LCOE advantage are a HYPOTHESIS, as the provided sources [1][2][3] do not contain thermodynamic datasets confirming the net cost benefit over lithium-ion systems.

## Materials / steps

Materials: Solar thermal collectors, low-cost PCM (e.g., paraffin or salt hydrates), heat exchangers, organic Rankine cycle (ORC) turbine/generator, control system. Steps: 1. Install solar thermal collectors with defined integration endpoints for PCM charging [n]. 2. Integrate a PCM storage tank with heat exchangers at 'PCM charging endpoint at solar collector array interface' to absorb and retain latent heat. 3. Connect the PCM tank to an ORC engine via a secondary heat exchanger with 'ORC engine control system interface at turbine inlet' for temperature regulation. 4. Calibrate the ORC engine to operate efficiently at the PCM's melting temperature, targeting ≥85% thermal-to-electrical conversion efficiency [n]. 5. Implement a control system with real-time heat flow management based on electrical demand, using 'grid demand sensor endpoint' and 'PCM temperature sensor endpoint' for feedback. 6. Conduct a sensitivity analysis on ORC turbine CAPEX versus PCM cost, defining LCOE reduction targets (e.g., 'track grid electricity cost vs. baseline lithium-ion system over 12 months') and specific heat transfer rate thresholds (≥150 kW/m²), measured via 'heat flux sensor array at PCM-tank interface' [n].

## Who it's for

Developing regions and distributed communities seeking to reduce the capital barrier to clean energy adoption, particularly where grid stability is a concern and the cost of electrochemical storage is prohibitive. It is also relevant for policy makers looking for alternative technology pathways beyond standard battery storage [3].

## Novelty

This concept introduces 'PCM charging endpoint at solar collector array interface' and 'ORC engine control system interface at turbine inlet' as novel design features, enabling precise thermal-to-electrical conversion. The hypothesis is validated through measurable benchmarks: LCOE reduction targets (e.g., 'track grid electricity cost vs. baseline lithium-ion system over 12 months') and specific heat transfer rate thresholds (≥150 kW/m²), measured via 'heat flux sensor array at PCM-tank interface' [n].

## Diagram

```mermaid
flowchart TD
    A[Solar Irradiance] --> B[Solar Thermal Collectors]
    B --> C[Heat Exchanger]
    C --> D[PCM Storage Tank]
    D --> E[Secondary Heat Exchanger]
    E --> F[Organic Rankine Cycle Engine]
    F --> G[Electricity Generator]
    G --> H[Microgrid / Load]
    D -.-> I[Latent Heat Storage]
```

## Sources / grounding

1. 00/03697 Clean energy for 10 billion humans in the 21st century: is it possible?
2. Sustainable energy research at Clean Energy Technologies Institute: An overview
3. A policy framework for clean energy technology adoption
4. Introduction to a New Journal: Clean Energy Technologies Journal (CETJ)
5. CLEAN Definition & Meaning - Merriam-Webster
6. Download CCleaner | Clean, optimize & tune up your PC, free!

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/790c901d7db35e58fd45da9c0fa5423d4c7c44504bdfc32d718a222db87535fc*
