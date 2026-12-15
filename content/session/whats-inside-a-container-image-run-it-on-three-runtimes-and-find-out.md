---
title: "What's Inside a Container Image? Run It on Three Runtimes and Find Out."
slug: "whats-inside-a-container-image-run-it-on-three-runtimes-and-find-out"
speakers:
  - "nishant-kumar-thakur"
  - "aishwarya-mathuria"
communities:
  - "cloud-native"
years: ["2027"]
track: "AI Security, Infrastructure & DevOps"
session_type: "Talk"
duration: "45 mins"
---

Most developers have run `docker run` a hundred times. Fewer can say what a container image actually is, or why the same image runs unchanged on Docker, on a Kubernetes node, and on a Mac with Apple's open-source container tool.

In this live-demo talk we build one image and run it, unchanged, on three open-source runtimes: Docker Engine (via Lima), `containerd` (via `nerdctl`), and `apple/container`. Then we open the image with `tar` and `jq` and inspect what is inside: a manifest, a config, and filesystem layers. It is JSON, tarballs, and SHA256 hashes—and that is the whole format. This is the Open Container Initiative (OCI) image spec, and it is the reason the three runtimes agree.

Along the way we cover what image, container, and runtime each mean, why Linux containers need a VM on macOS (and why Apple runs one VM per container instead of one shared VM), and what `containerd` and `runc` each do in the Kubernetes stack—explaining why Kubernetes does not need Docker.

### Key Takeaways

- **OCI Image Internals:** Understand that "OCI-compatible" means a runtime reads the JSON manifest/config, unpacks the layer tarballs, and verifies SHA256 hashes.
- **Image vs. Runtime Separation:** Recognize that an image is a portable artifact while a runtime is what executes it, and the two can be swapped independently.
- **macOS & Kubernetes Container Mechanics:** Clarify why macOS needs Linux VMs for containers and how `containerd` and `runc` operate inside Kubernetes.
- **Hands-On Image Inspection:** Learn how to unpack and inspect any container image yourself using standard CLI tools (`tar` and `jq`).

### Target Audience

- Backend developers, DevOps engineers, and cloud-native learners who use containers daily and want to understand how they work under the hood.

### Prerequisites

- None beyond having run a container once; no Kubernetes knowledge needed.
