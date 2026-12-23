---
title: "LiveConv by Deemwar Monads and Abstractions"
date: 2026-12-11T15:40:54+05:30
draft: false
summary: "A Go-based realtime voice AI telephony assistant that handles inbound calls in Indian languages, executes outbound supplier-discovery missions, and connects to live MCP tools."
demo_url: "https://youtube.com/shorts/RCd3pt8oYV0"
project_type: "Enterprise SaaS"
booth_number: "TP-21"
institution: "Deemwar Monads and Abstractions"
participant_type: "Corporate"

business_domains:
  - "Enterprise Software"

tech_domains:
  - "AI"
  - "Telephony"

tags:
  - "Voice AI"
  - "AI Agents"
  - "Telephony"
  - "MCP"
  - "Go"
  - "Indian Languages"
  - "SaaS"

participants:
  - name: "Suguna Paulraj"
    role: "Presenter"
    email: "admin@deemwar.com"
    linkedin: "https://www.linkedin.com/in/sugunapaulraj/"
    github: "https://github.com/sugunapaulraj"
  - name: "Vindya Vasini.D"
    role: "Presenter"
    email: "vindya@reqsume.com"
    linkedin: "https://www.linkedin.com/in/vindya-vasini-d-7610352aa/"
    github: "https://github.com/Vindya3110"
---

## Overview

For businesses, solo founders, and local merchants alike, every missed phone call is a lost lead—yet hiring round-the-clock multilingual receptionists or manually calling dozens of vendors is impractical.

**LiveConv** puts an AI assistant directly on a real phone number. It answers missed inbound calls in the caller's preferred Indian language, qualifies what the caller needs, and logs the structured lead in a console. Going beyond inbound reception, LiveConv also runs autonomous outbound missions—such as finding and calling suppliers with specific inventory questions and calling you back with the compiled answers. Aligned with **UN SDG 8 (Decent Work and Economic Growth)** and **SDG 9 (Industry, Innovation, and Infrastructure)**, LiveConv makes voice-native AI agents accessible from farmers to CEOs.

### Core Capabilities & User Workflow

- **Multilingual Inbound Reception:** Answers missed calls in real time across Indian languages, captures caller intent, and records qualified leads.
- **Autonomous Outbound Missions:** Given a goal (e.g., *"find three suppliers who can ship 10,000 units by Monday"*), searches for businesses, places calls to ask your questions, and calls back with a summary.
- **Live Context & MCP Tool Execution:** Connects to documents, email, calendars, and any **Model Context Protocol (MCP)** server so the agent can invoke APIs live during a phone call.
- **Embeddable SaaS Platform:** Exposes APIs, webhook events, and an embeddable voice and chat widget so SaaS companies can provision custom agent assistants for every user.

### Architecture & Technology Stack

- **Backend & Telephony:** Built in **Go** on real telephony infrastructure for low-latency audio streaming and call orchestration.
- **Realtime Voice AI:** Integrates realtime speech and reasoning models (**Gemini**, **OpenAI**, and **Sarvam**) tailored for Indian languages.
- **Extensibility:** Native **MCP** server integration, REST APIs, event streams, and embeddable web widgets.
