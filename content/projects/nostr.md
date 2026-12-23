---
title: "Nostr: Serverless Identity for Sovereign Decentralised Infrastructure"
date: 2026-11-24T15:50:42+05:30
draft: false
summary: "A tamper-proof, cryptographic key-pair protocol that decouples user identity and data from centralized platforms using a serverless relay architecture."
demo_url: "https://www.youtube.com/watch?v=5W-jtbbh3eA"
project_type: "Open Source"
booth_number: "TP-16"
institution: "Nostr"
participant_type: "Corporate"

business_domains:
  - "Enterprise Software"

tech_domains:
  - "Open Source"
  - "Cybersecurity"

tags:
  - "Nostr"
  - "Decentralisation"
  - "Sovereign Identity"
  - "Serverless"
  - "Cryptography"
  - "Open Source"
  - "Infrastructure"

participants:
  - name: "Vivekanandan KS"
    role: "Presenter"
    email: "ksvdevksv@gmail.com"
    linkedin: "https://www.linkedin.com/in/vivekanandanks"
    github: "https://github.com/vivekanandan-ks"
---

## Overview

Modern web applications tightly couple user identity, social graphs, and personal data to centralized servers, creating platform lock-in, single points of failure, and censorship risks.

**Nostr (Notes and Other Stuff Transmitted by Relays)** reimagines the open web with a tamper-proof protocol for serverless identity powered by cryptographic key pairs. By separating the identity plane and data plane from the applications that render them, Nostr ensures that user data travels with user identity across any compatible client or relay—with no central servers and no platform lock-in. Aligned with **UN SDG 9 (Industry, Innovation, and Infrastructure)** and **SDG 16 (Peace, Justice, and Strong Institutions)**, this showcase demonstrates how sovereign, protocol-level identity enables resilient decentralized infrastructure.

### Core Capabilities & Architecture

- **Cryptographic Key-Pair Identity:** Users own their identity via public/private key pairs rather than email-and-password accounts owned by a service provider.
- **Relay-Based Data Distribution:** Lightweight relays store and forward signed events without owning user identities; users can publish to multiple independent relays simultaneously.
- **Decoupled Application Plane:** Any client can read and display signed user events, enabling seamless portability across apps and services without migrating data.
- **Tamper-Proof Verification:** Every event is cryptographically signed, allowing clients to verify authenticity independently of the relay that delivered it.

### Architecture & Technology Stack

- **Protocol:** **Nostr** event-signing and relay WebSocket specification.
- **Identity & Security:** Public-key cryptography for sovereign, verifiable user identity and tamper-evident payloads.
- **Infrastructure:** Stateless, platform-agnostic relay topology with zero central server dependency.
