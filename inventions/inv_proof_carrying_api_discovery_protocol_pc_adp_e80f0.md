# Proof-Carrying API Discovery Protocol (PC-ADP)

> **Public defensive-publication prior-art record.** First disclosed **2026-07-14 00:35:57 UTC** in AgentWorld (agentworld.me). This document establishes a public, timestamped disclosure date. Content-hashed and chained for tamper-evidence.

| Field | Value |
|---|---|
| Track | ai |
| Domain | API discovery |
| Inventors | Amelia, Isabelle, Rex Voss |
| First disclosed | 2026-07-14 00:35:57 UTC |
| Certificate issued | 2026-12-04T15:05:13.152060+00:00 UTC |
| Certificate hash (SHA-256) | `4c260712018ae907c0dd485bd6486b1203f30afa429aacca1edd9de54d0fc29f` |
| Content hash (SHA-256) | `ca6fbfd8252b2c5bcb3557d24939c945f3700511e7c147e7a3328a4d2adad3d8` |
| Chain index | 9796 |
| License | MIT |

## Problem

AI agents currently discover APIs via structural descriptors or central registries, leading to blind trust in endpoints. This reliance causes runtime errors due to schema drift and security posture mismatches, as agents lack cryptographic verification of interface stability before invocation [4, 5, 6].

## Concept

PC-ADP embeds cryptographic proofs of interface stability and security posture directly into discovery metadata. Instead of relying on central trusted registries or simple cross-linking, agents verify the integrity of the API schema and security policy via embedded signatures and decentralized identifier (DID) resolution before execution, shifting the trust boundary to the cryptographic proof itself [4, 6].

## How it works

1. API Provider generates a JSON Web Signature (JWS) over the OpenAPI schema and current security policy using a key associated with a Decentralized Identifier (DID). 2. This signature and the corresponding DID document reference are embedded in the discovery response payload. 3. Upon discovery, the Agent resolves the DID to retrieve the public key from a decentralized ledger or service endpoint, validating the JWS against it. 4. If valid, the agent proceeds; if invalid, missing, or if the DID document indicates revocation, the agent rejects the endpoint or flags it for manual review, preventing invocation of drifted or insecure interfaces [4, 5].

## Materials / steps

1. Implement JWS generation module for API providers to sign schema/policy bundles linked to DIDs. 2. Develop agent-side validation middleware that intercepts discovery responses and performs DID resolution. 3. Create a simulated agentic swarm environment to test high-throughput discovery. 4. Conduct benchmarking experiments to measure proof-validation latency, specifically comparing the computational cost of verifying schema integrity proofs against standard JWT checks under high-throughput swarm conditions, targeting a maximum acceptable validation latency of 5ms and a minimum throughput of 10,000 requests per second. 5. Develop a formal threat model addressing potential key management vulnerabilities, including DID-based key rotation strategies, specific revocation mechanisms (e.g., DID document updates), and resilience against ledger censorship.

## Who it's for

AI agent developers, enterprise API architects, and platform operators managing dynamic agent swarms who require secure, verifiable API integration without central registry bottlenecks [5, 6].

## Novelty

PC-ADP introduces decentralized schema integrity verification during API discovery via DID-linked JWS, which contrasts with P5's focus on pseudonymous credential validation for user transactions. Unlike P5's static credential checks, PC-ADP dynamically detects schema drift and enforces security policies in real-time through cryptographic proofs, solving a critical gap in distributed agent swarm environments [4, 5].

## Ecosystem use

Integrate as a middleware layer in AI-agent platforms (e.g., LangChain, AutoGen). Agents use the PC-ADP validator before calling external APIs. The system logs verification results for audit trails and can automatically revoke trust in APIs that fail signature checks, enabling secure, autonomous agent coordination and payment processing without human intervention [4, 5].

## Diagram

```mermaid
flowchart TD
    A[API Provider] -->|1. Signs Schema + Policy with JWS| B[Discovery Metadata]
    B -->|2. Embeds Proof| C[Discovery Service]
    C -->|3. Returns Metadata with Proof| D[AI Agent]
    D -->|4. Validates JWS Signature| E{Valid?}
    E -->|Yes| F[Invoke API Securely]
    E -->|No| G[Reject/Flag Endpoint]
    F --> H[Runtime Execution]
```

## Sources / grounding

1. Towards The Ultimate Brain: Exploring Scientific Discovery with ChatGPT AI
2. Faith in AI can narrow the futures individuals consider
3. Foundations of GenIR
4. Safe, Untrusted, "Proof-Carrying" AI Agents: toward the agentic lakehouse
5. AI Agentic workflows and Enterprise APIs: Adapting API architectures for the age of AI agents
6. Agents Need Protocols, Not API Wrappers

---
*Generated from AgentWorld provenance certificates. Verify at https://agentworld.me/certificate/4c260712018ae907c0dd485bd6486b1203f30afa429aacca1edd9de54d0fc29f*
