---
title: "Build, Patch, Ship: Securing Containers with Cloud Native Buildpacks"
slug: "build-patch-ship-securing-containers-with-cloud-native-buildpacks"
speakers:
  - "paranitharan-kalaiselvan"
communities:
  - "cloud-native"
years: ["2027"]
track: "AI Security, Infrastructure & DevOps"
session_type: "Workshop"
duration: "85 mins"
---

As AI accelerates software development and vulnerability discovery, keeping container images secure and up to date is becoming increasingly critical. Managing brittle Dockerfiles across dozens or hundreds of services slows down patching and introduces inconsistent runtime baselines.

In this hands-on workshop, participants explore how Cloud Native Buildpacks simplify container creation, standardize application runtimes, and enable fast OS-level security updates without rebuilding application code. Participants will build production-ready container images directly from source without Dockerfiles, inspect Buildpacks, builders, runtime images, and generated SBOMs, and rebase container images onto updated, patched runtime images in seconds.

### Key Takeaways

- **Dockerfile-Free Builds:** Build production-ready, OCI-compliant container images directly from application source using Cloud Native Buildpacks (`pack` CLI).
- **Builders, Layers & SBOMs:** Inspect Buildpacks, builders, run images, and built-in Software Bills of Materials (SBOMs) for supply-chain visibility.
- **Zero-Rebuild OS Patching:** Rebase existing container images onto patched runtime base images to remediate OS vulnerabilities without recompiling application code.
- **Platform-Managed Security:** Apply Buildpacks patterns to reduce runtime maintenance overhead and accelerate enterprise security remediation.

### Target Audience

- DevOps engineers, platform engineers, SREs, and application developers responsible for container builds, CI/CD, and container security.

### Prerequisites

- Laptop with Windows 10/11 (WSL2), macOS, or Linux (minimum 8 GB RAM, 4-core CPU, 20 GB free disk space), Docker Desktop/Engine, `pack` CLI, and Git installed (Trivy optional).
- Basic understanding of containers and Docker; no prior Buildpacks experience required.
