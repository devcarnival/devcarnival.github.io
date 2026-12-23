---
title: "SAHAY: A Confirm-Before-Act Spatial Assistant for Independent Living"
date: 2026-10-20T22:02:30+05:30
draft: false
summary: "A privacy-first, on-device spatial sensing head that detects household hazards using LiDAR zone maps and prompts residents with confirm-before-act voice and light cues."
project_type: "Student Innovation"
booth_number: "TP-15"
institution: "Easwari Engineering College"
participant_type: "Students"

business_domains:
  - "Developer Tools"
  - "HealthTech"

tech_domains:
  - "Developer Tools"
  - "IoT"
  - "Edge AI"

tags:
  - "LiDAR"
  - "Edge AI"
  - "Spatial Computing"
  - "Assistive Tech"
  - "Privacy-First"
  - "On-Device Inference"

participants:
  - name: "Harisha S"
    role: "Student Innovator"
    email: "harishasaravanan17@gmail.com"
    linkedin: "https://www.linkedin.com/in/harisha-saravanan-610785381"
    github: "https://github.com/harishasaravanan"
  - name: "Rohit Pranauv A"
    role: "Student Innovator"
    email: "rohitpranauv@gmail.com"
    linkedin: "https://www.linkedin.com/in/rohitpranauv"
    github: "https://github.com/Rohitt-10"
---

## Overview

Older adults and individuals with low vision living independently often struggle with screen-and-app-heavy smart home ecosystems, while fully autonomous home automation systems risk acting unexpectedly without user consent.

**SAHAY** is a fixed, retrofit spatial sensing head that monitors a living zone entirely on-device—with no mobile app, no screen, no cloud account, and no internet dependence. Using a one-time LiDAR zone map, SAHAY detects household hazards such as wet floors, names their location in everyday language (for example, *"near the kitchen door"*), and issues a spoken prompt alongside a visual light cue. Aligned with **UN SDG 3 (Good Health and Well-being)** and **SDG 10 (Reduced Inequalities)**, SAHAY reduces hazard response from five steps to two while keeping residents firmly in control.

### Core Capabilities & User Workflow

- **One-Time LiDAR Zone Mapping:** Establishes spatial landmarks in plain, human-friendly terms so alerts reference meaningful household locations rather than abstract coordinates.
- **Confirm-Before-Act Interaction:** Residents confirm actions using a short spoken word or a simple hand gesture; silence is always treated as *no action*.
- **Severity-Tiered Policy Engine:** Classifies every response by risk and reversibility into three tiers—**ask first** (routine), **act silently** (ambient), or **act and escalate** (safety-adjacent).
- **Zero-Cloud Privacy Guarantee:** All sensing and inference execute locally on the retrofit hardware unit; no video is recorded or transmitted off the device.

### Architecture & Technology Stack

- **Spatial Sensing:** **LiDAR** zone mapping combined with local hazard detection sensors in a compact retrofit head.
- **On-Device Intelligence:** Edge inference and severity-tiered policy engine running locally without cloud connectivity.
- **Multimodal Interface:** Voice prompt synthesis, light cues, short-word confirmation, and hand-gesture recognition designed for screen-free accessibility.
