---
title: "Objectified"
date: 2026-11-26T16:11:20+05:30
draft: false
summary: "A CPU-only computer vision web platform combining real-time 80-class object detection with a three-model PCB defect inspection ensemble and ArUco optical metrology."
demo_url: "https://objectified.streamlit.app"
project_type: "Student Innovation"
booth_number: "TP-17"
institution: "Rajalakshmi Engineering College"
participant_type: "Students"

business_domains:
  - "Developer Tools"

tech_domains:
  - "AI"
  - "Computer Vision"

tags:
  - "Python"
  - "Streamlit"
  - "Ultralytics YOLO"
  - "PyTorch"
  - "OpenCV"
  - "ArUco Metrology"
  - "WebRTC"
  - "Industrial AI"
  - "PCB Inspection"
  - "Edge AI"

participants:
  - name: "Sheshashree Arunkumar"
    role: "Student Innovator"
    email: "sheshashree.ak@gmail.com"
    linkedin: "https://www.linkedin.com/in/sh-ak/"
    github: "https://github.com/sh-ak"
  - name: "G P Niranjan"
    role: "Student Innovator"
    email: "niranjangp2025@gmail.com"
    linkedin: "https://www.linkedin.com/in/niranjan-g-p-9527b5398/"
    github: "https://github.com/niranjangp2007"
---

## Overview

Industrial quality assurance and real-time computer vision often require expensive GPU clusters or cloud-tethered APIs, putting automated optical inspection out of reach for smaller electronics labs, educational institutions, and offline manufacturing floors.

**Objectified** is a unified, CPU-only computer vision web platform built with Python, Streamlit, Ultralytics YOLO, and OpenCV. It pairs everyday real-time object recognition with a specialized industrial Printed Circuit Board (PCB) inspection module, running efficiently on standard CPUs both 100% offline and in the cloud. Aligned with **UN SDG 9 (Industry, Innovation, and Infrastructure)**, Objectified makes automated defect detection and millimeter-accurate optical measurement accessible on commodity hardware.

### Core Capabilities & User Workflow

- **General Object Detection Mode:** Uses `yolo26n.pt` across 80 COCO classes to identify and tally real-world objects from high-resolution photo uploads or live WebRTC webcam streams.
- **Specialized PCB Inspection Ensemble:** Executes a three-model YOLO ensemble (`fine_best.pt`, `bare defects.pt`, and `best solder defect.pt`) to classify 13 electronic component categories, detect bare-board copper and solder defects, map parts to their circuit roles, and output automated **PASS/FAIL** verdicts.
- **ArUco Optical Metrology:** Integrates OpenCV ArUco (`DICT_4X4_50`, 20×20 mm) marker calibration to deliver millimeter-accurate board and component measurements directly from camera frames.
- **Offline & Cloud Flexibility:** Operates fully offline on local CPU workstations or as a hosted web application.

### Architecture & Technology Stack

- **Frontend & Streaming:** **Streamlit** with **WebRTC** for live camera feeds and interactive inspection dashboards.
- **Computer Vision & Inference:** **Python**, **PyTorch (CPU-Only)**, **Ultralytics YOLO**, and **OpenCV** with **ArUco** optical calibration.
- **Deployment:** Zero-GPU runtime supporting both air-gapped local execution and cloud hosting.
