---
title: "Universal Log Pre-processing Framework (ULPF)"
date: 2026-10-09T09:09:59+05:30
draft: false
summary: "An AI-driven cybersecurity framework that automatically parses, normalizes, and maps heterogeneous network device logs into the OCSF standard with SHA-256 forensic traceability."
demo_url: "https://drive.google.com/drive/folders/1QbQlkPTvleGK69x8YMqNmBRaFet-qd15"
project_type: "Student Innovation"
booth_number: "TP-14"
institution: "Kongu Engineering College"
participant_type: "Students"

business_domains:
  - "Enterprise Software"

tech_domains:
  - "AI"
  - "Cybersecurity"
  - "Remote Sensing"

tags:
  - "Python"
  - "Streamlit"
  - "OCSF"
  - "SIEM"
  - "Cybersecurity"
  - "Log Parsing"
  - "Log Normalization"
  - "AI"

participants:
  - name: "Rithniha R"
    role: "Student Innovator"
    email: "rithniha23@gmail.com"
    linkedin: "https://www.linkedin.com/in/rithniha-ramesh-35912b364/"
    github: "https://github.com/Rithniha"
  - name: "Ritheka S"
    role: "Student Innovator"
    email: "rithekasudhakar4@gmail.com"
    linkedin: "https://www.linkedin.com/in/ritheka-sudhakar-34065033a/"
    github: "https://github.com/rithekasudhakar4-sketch"
---

## Overview

Enterprises generate massive volumes of telemetry from firewalls, VPNs, IDS/IPS appliances, proxies, and routers—each emitting logs in disparate formats such as Syslog, CEF, LEEF, JSON, XML, and CSV. Security engineers routinely spend weeks hand-writing and maintaining brittle regex parsers for every new log source before SIEMs or analytics pipelines can consume the data.

**ULPF (Universal Log Pre-processing Framework)** replaces manual parser engineering with an AI-driven pipeline that automatically identifies the source and format of any incoming log, extracts key fields, and maps them into the **Open Cybersecurity Schema Framework (OCSF)** standard. Aligned with **UN SDG 9 (Industry, Innovation, and Infrastructure)**, ULPF enables security operations centers (SOCs) to onboard unseen log sources with minimal or zero custom parser code while preserving full forensic integrity.

### Core Capabilities & User Workflow

- **Format-Agnostic AI Log Parsing:** Learns structural patterns rather than relying on hardcoded rules, allowing automatic classification and field extraction across Syslog, CEF, LEEF, JSON, XML, CSV, and unseen formats.
- **OCSF Standardization:** Normalizes heterogeneous security events into a unified OCSF schema ready for SIEM ingestion, data lakes, and downstream ML anomaly detection.
- **Lossless Forensic Traceability:** Preserves every original raw log with a **SHA-256** cryptographic hash linked directly to its normalized OCSF event.
- **Analyst Streamlit Console:** Provides an interactive web console where analysts can upload logs, inspect AI classification confidence scores, and compare raw and normalized events side by side.
- **Air-Gapped & Containerized Deployment:** Built to run vendor-agnostically inside containers, supporting strict on-premise and air-gapped enterprise environments.

### Architecture & Technology Stack

- **Core Engine & AI Pipeline:** **Python** models for structural log classification, entity extraction, and OCSF schema mapping.
- **Analyst Interface:** **Streamlit** console for interactive log upload, confidence inspection, and side-by-side raw-to-OCSF verification.
- **Forensic Integrity:** **SHA-256** hashing linking immutable raw log records to normalized SIEM-ready outputs.
- **Deployment:** Containerized, vendor-agnostic architecture suitable for air-gapped networks.
