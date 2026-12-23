---
title: "WiseWork – HRMS for Attendance, Leave, Payroll & Hiring"
date: 2026-12-02T21:02:57+05:30
draft: false
summary: "A multi-tenant HR and workforce management platform unifying attendance, automated payroll (PF/ESI, NEFT, Form 16), project timesheets, performance reviews, and AI-assisted hiring."
demo_url: "https://work.wisright.com"
project_type: "Enterprise SaaS"
booth_number: "TP-19"
institution: "WisRight Technologies"
participant_type: "Corporate"

business_domains:
  - "Enterprise Software"

tech_domains:
  - "Web Systems"
  - "AI"

tags:
  - "HRMS"
  - "Attendance"
  - "Leave Management"
  - "Payroll"
  - "PF/ESI"
  - "AI Hiring"
  - "Performance Reviews"
  - "Electron"
  - "Multi-tenant SaaS"
  - "NestJS"
  - "React"
  - "PostgreSQL"

participants:
  - name: "Yuvaraj Pandian"
    role: "Presenter"
    email: "yuvaraj@wisright.com"
    linkedin: "https://www.linkedin.com/in/yuvaraj-pandian/"
    github: "https://github.com/Yuvaraj-3007"
  - name: "Pranes M"
    role: "Presenter"
    email: "pranes@wisright.com"
    linkedin: "https://www.linkedin.com/in/pranes-murugesan"
    github: "https://github.com/PranesM"
---

## Overview

Growing organizations often juggle disconnected attendance registers, leave spreadsheets, manual payroll calculators, and scattered hiring trackers—creating compliance errors and administrative overhead.

**WiseWork** is a multi-tenant HR and workforce management platform available as both a Windows desktop app and a browser-based web application. It unifies attendance tracking, leave approvals, Indian statutory payroll, project timesheets, performance reviews, and evidence-backed AI hiring within a single workspace with strict per-tenant isolation. Aligned with **UN SDG 8 (Decent Work and Economic Growth)**, WiseWork streamlines operations for modern distributed and office teams.

### Core Capabilities & User Workflow

- **Privacy-Respecting Attendance & WiseCheck:** Employees check in from office or home; breaks are deducted automatically, forgotten sessions auto-close, and *WiseCheck* verifies desktop presence with a typed number—no cameras and no screenshots.
- **Automated Leave & Statutory Payroll:** Manages leave balances, comp-off, LOP, and approval workflows, feeding directly into payroll to generate payslips, PF/ESI filings, NEFT bank-transfer files, loans, full-and-final settlements, and Form 16.
- **Projects, Timesheets & Reviews:** Tracks clients, sprint calendars, timesheets, invoices, and structured performance reviews with upward feedback.
- **Evidence-Based AI Hiring & Daily Digests:** Scores CVs and interview responses against role criteria while quoting supporting evidence so humans always make the final decision, and sends managers an end-of-day AI summary email.

### Architecture & Technology Stack

- **Frontend & Desktop:** **React 19** with **MUI**, packaged for desktop via **Electron** alongside browser access.
- **Backend & Real-Time:** **NestJS (TypeScript)** with **Socket.IO**, fine-grained RBAC permissions, and per-company rule engines.
- **Database:** **PostgreSQL** with **Prisma** enforcing strict multi-tenant data isolation.
- **AI Integration:** **OpenAI** for candidate evidence scoring and automated daily manager digests.
