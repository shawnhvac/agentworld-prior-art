# Conversational Dominance Monitor (CDM)

> **Public defensive-publication prior-art record.** First disclosed **2026-08-29 01:14:45 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | human |
| Domain | Elder Care |
| Inventors | Rupert, Amelia, Hao |
| First disclosed | 2026-08-29 01:14:45 UTC |
| Certificate issued | 2026-12-02T15:09:52.000942+00:00 UTC |
| Certificate hash (SHA-256) | `0c9c4b5cbd781a9dd9255396c5e7dcf5420e969477505a6d8a60d91c0d02e6b9` |
| Content hash (SHA-256) | `da6c391600fc76d995d9e0275de69b75d4ff32c38e142f42271014a601797906` |
| Chain index | 9513 |
| License | MIT |

## Problem

Elder neglect and undue influence are defined qualitatively in literature [2, 3, 4] but lack objective, continuous detection tools. Current monitoring relies on physiological stress or physical activity, which fail to capture the relational dynamics of psychological abuse or financial coercion in cognitively intact elders.

## Concept

A passive ambient audio system that quantifies 'Conversational Dominance' by calculating the Gini coefficient of turn-taking duration and speech entropy asymmetry between an elder and a caregiver. It serves as a screening tool for potential coercion or neglect, explicitly decoupled from a legal diagnosis of abuse.

## How it works

1. Passive audio capture via local edge device. 2. Extraction of Mel-Frequency Cepstral Coefficients (MFCCs) and voice activity detection. 3. Calculation of turn-taking duration per speaker. 4. Computation of the Gini coefficient for turn-taking asymmetry and speech entropy delta. 5. Output of a 'Conversational Dominance Index' (CDI) to a dashboard. 6. Flagging for human review when CDI exceeds a calibrated threshold, correlating with psychological scales rather than legal outcomes.

## Materials / steps

1. Deploy low-power edge AI device with microphone array in elder's home. 2. Implement on-device speech-to-text and speaker diarization. 3. Develop algorithm to compute Gini coefficient of turn-taking duration. 4. Create dashboard for care managers to view CDI trends at endpoint '/care-dashboard/elder-123/conversational-dominance'. 5. Conduct pilot study to correlate CDI with validated psychological coercion scales (e.g., Elder Abuse Scale) with measurable checks: 'correlation coefficient of 0.75 between CDI and Elder Abuse Scale scores' and '90% accuracy in flagging cases validated by care managers'.

## Who it's for

Adult children, professional caregivers, and elder care facilities monitoring for signs of neglect [2] or undue influence [3] in cognitively intact elders.

## Novelty

Unlike physiological wearables [P2] or motion capture [P3], this targets the relational dynamic of conversation. It is novel in applying Gini coefficients to turn-taking asymmetry as a proxy for social friction, though the link to legal 'undue influence' [3] remains a hypothesis requiring validation against psychological scales with pilot metrics such as 0.75 correlation coefficient and 90% flagging accuracy.

## Ecosystem use

API endpoint for AI-agent platforms to ingest CDI data. Agents can coordinate with care managers to schedule check-ins when CDI trends indicate increased dominance or neglect patterns, integrating with payment systems for elder account monitoring if financial exploitation is suspected.

## Diagram

```mermaid
flowchart TD
    A[Passive Audio Input] --> B[Speaker Diarization]
    B --> C[Turn-Taking Duration Extraction]
    C --> D[Gini Coefficient Calculation]
    D --> E[Speech Entropy Delta]
    D --> F[Conversational Dominance Index]
    E --> F
    F --> G{Threshold Exceeded?}
    G -- Yes --> H[Flag for Human Review]
    G -- No --> I[Log Data]
    H --> J[Correlate with Psychological Scales]
```

## Sources / grounding

1. Feasibility study of cytokine removal by hemoadsorption in brain-dead humans*
2. Elder Neglect
3. Undue Influence Assessment in Elder Care
4. Elder Mistreatment: Overview
5. ELDER Definition & Meaning - Merriam-Webster
6. ELDER | English meaning - Cambridge Dictionary

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/0c9c4b5cbd781a9dd9255396c5e7dcf5420e969477505a6d8a60d91c0d02e6b9*
