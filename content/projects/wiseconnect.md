---
title: "WiseConnect – WhatsApp Business CRM"
date: 2026-12-02T21:11:22+05:30
draft: false
summary: "A multi-tenant WhatsApp Business CRM featuring a shared team inbox, no-code chatbot flow builder, knowledge-base AI assistant, campaign analytics, and Shopify integration."
demo_url: "https://wiseconnect.wisright.com/"
project_type: "Enterprise SaaS"
booth_number: "TP-20"
institution: "WisRight Technologies, Chennai"
participant_type: "Corporate"

business_domains:
  - "Enterprise Software"

tech_domains:
  - "Web Systems"
  - "AI"

tags:
  - "WhatsApp Business API"
  - "CRM"
  - "Chatbot"
  - "No-Code Flow Builder"
  - "AI Assistant"
  - "Marketing Campaigns"
  - "Shopify"
  - "Multi-tenant SaaS"
  - "React"
  - "Node.js"
  - "PostgreSQL"

participants:
  - name: "Uday Augustin"
    role: "Presenter"
    email: "augustin@wisright.com"
    linkedin: "https://www.linkedin.com/in/uday-augustin-6b6a5b16/"
    github: "https://github.com/UdayAugustinOrg"
  - name: "Manoj P"
    role: "Presenter"
    email: "manoj@wisright.com"
    linkedin: "https://www.linkedin.com/in/manoj-p-0494481a0/"
    github: "https://github.com/Manojwis"
---

## Overview

Businesses relying on a single mobile phone for WhatsApp customer support frequently lose leads, miss follow-ups, and lack visibility into team response times.

**WiseConnect** is a multi-tenant WhatsApp Business CRM live in production that lets entire teams collaborate on customer conversations from one shared inbox using a single WhatsApp Business number. Combining automated chatbot journeys, a knowledge-base-grounded AI assistant, campaign broadcasting, and Shopify order sync, WiseConnect turns WhatsApp into a structured revenue and support channel. Aligned with **UN SDG 8 (Decent Work and Economic Growth)** and **SDG 9 (Industry, Innovation, and Infrastructure)**, it equips SMBs and enterprises with compliant, scalable customer engagement.

### Core Capabilities & User Workflow

- **Shared Team Inbox & Routing:** Multiple agents reply from one WhatsApp number with manual or automatic conversation assignment and response-time tracking.
- **No-Code Chatbot & AI Assistant:** A visual flow builder designs interactive customer journeys, while an AI assistant answers queries directly from the business's own knowledge base.
- **Campaigns & Consent Compliance:** Runs scheduled broadcasts to filtered audiences using WhatsApp-approved templates with safety throttling, delivery analytics, and built-in opt-in/opt-out consent handling.
- **E-Commerce & Field-Job Tracking:** Integrates with **Shopify** for automated order, payment, and shipping updates alongside contacts, bulk imports, tasks, follow-ups, role-based permissions, and audit logs.

### Architecture & Technology Stack

- **Frontend:** **React**, **Vite**, and **Tailwind CSS** powering the shared inbox and visual flow builder.
- **Backend & Messaging:** **Node.js / Express** with **Socket.IO** for live chat and **WhatsApp Cloud API** with Embedded Signup.
- **Database & Isolation:** **PostgreSQL** with **Prisma** and Row-Level Security (RLS) for strict tenant isolation.
- **AI & Deployment:** **OpenAI** for knowledge-base question answering, containerized with **Docker**.
