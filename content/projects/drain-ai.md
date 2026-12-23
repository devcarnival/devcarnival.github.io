---
title: "DRAIN-AI: Drone LiDAR to Engineer-Verified Drainage Design"
date: 2026-11-29T17:45:02+05:30
draft: false
summary: "A geospatial AI web platform that converts drone LiDAR point clouds into engineer-verified storm-water drainage networks, AutoCAD drawings, GIS layers, and PDF reports."
demo_url: "https://drainai.app"
project_type: "Student Innovation"
booth_number: "TP-18"
institution: "Chennai Institute of Technology, Chennai"
participant_type: "Students"

business_domains:
  - "Enterprise Software"
  - "ClimateTech"

tech_domains:
  - "Remote Sensing"
  - "AI"
  - "GIS"

tags:
  - "LiDAR"
  - "Drone"
  - "AI/ML"
  - "GIS"
  - "Hydrology"
  - "Drainage Design"
  - "Flood Resilience"
  - "Climate Tech"
  - "SaaS"
  - "Smart Villages"

participants:
  - name: "Keerthika N"
    role: "Student Innovator"
    email: "keerthikan.ece2024@citchennai.net"
    linkedin: "https://www.linkedin.com/in/keerthika-nagaraj-88bb98329"
    github: "https://github.com/Keerthika-creator"
  - name: "Harini V"
    role: "Student Innovator"
    email: "hariniv.aids2024@citchennai.net"
    linkedin: "https://www.linkedin.com/in/harini-vijaya-kumar-3642b7329/"
    github: "https://github.com/Harini744"
---

## Overview

Rural villages across Tamil Nadu experience recurring monsoon flooding, yet storm-water drains are still planned using slow manual level surveys, hand-drawn CAD sheets, and error-prone spreadsheet sizing.

**DRAIN-AI** is a web platform that transforms raw drone LiDAR surveys into engineer-verified storm-water drainage designs. An AI ground-classification model (gradient boosting across 17 terrain features) strips away trees, buildings, and sensor noise to recover the bare earth with 96% accuracy and 1.4 cm error on unseen village terrain. On Praiyankuppam village in Thiruvallur (224 ha, 158 million points), a single run designed roughly 21 km of drains with 47 safe outfalls. Aligned with **UN SDG 11 (Sustainable Cities and Communities)** and **SDG 13 (Climate Action)**, DRAIN-AI accelerates flood-resilient rural infrastructure planning.

### Core Capabilities & User Workflow

- **AI Ground Recovery:** Classifies dense drone LiDAR point clouds using gradient boosting over 17 terrain features to isolate true ground elevation beneath vegetation and structures.
- **Hydrological & Flood Mapping:** Automatically identifies terrain sinks, surface flow paths, flood hotspots, and road culvert intersections.
- **Automated Drain Network Sizing:** Applies the rational method and Manning's equation to compute drain dimensions, bed slopes, invert levels, and safe outfalls.
- **Engineer-in-the-Loop Verification & Export:** Civil engineers review, edit, and approve the generated network in-app before exporting AutoCAD drawings, GIS layers, quantity schedules, and PDF engineering reports.

### Architecture & Technology Stack

- **AI & Terrain Processing:** Gradient boosting ground classification model trained on 17 terrain features for high-density LiDAR point clouds.
- **Hydrology & CAD Engine:** Automated rational method and Manning's equation solver with AutoCAD, GIS, and PDF report exporters.
- **Web Platform & Validation:** Live SaaS application at `drainai.app` undergoing RTK GNSS field validation.
