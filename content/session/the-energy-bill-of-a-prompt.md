---
title: "The Energy Bill of a Prompt"
slug: "the-energy-bill-of-a-prompt"
speakers:
  - "aakash-dhakshnamoorthy"
communities:
  - "azure-developer-community-tamilnadu"
years: ["2027"]
track: "AI Security, Infrastructure & DevOps"
session_type: "Talk"
duration: "40 mins"
---

Everyone talks about the energy cost of training LLMs, but inference is now the dominant bill: it runs billions of times a day, and almost nobody measures it. This talk shows how to get real energy numbers instead of guesses. Using open-source tools like Zeus, CodeCarbon, and greenToken, we read GPU and CPU power counters (NVML, RAPL) live and compute joules per generated token for open-weight models running locally.

Through live demonstrations, we examine why parameter count alone is a poor proxy for efficiency: a quantized 7B model can beat an FP16 3B model on energy per useful answer, batching can cut joules per token several-fold, and Mixture-of-Experts (MoE) sparsity changes the energy profile entirely. We close with practical patterns for treating energy as a first-class engineering metric—tracking J/token in CI alongside latency for teams running on-prem GPUs or optimizing LLM budgets.

### Key Takeaways

- **Measuring Real Inference Energy:** Read hardware power counters (NVML, RAPL) with Zeus, CodeCarbon, and greenToken to quantify joules per generated token.
- **Beyond Parameter Count:** Understand how quantization, batching, and MoE sparsity dramatically shift energy per useful answer compared to raw parameter size.
- **Energy as a CI Metric:** Learn how to track energy consumption alongside latency and throughput in CI pipelines for sustainable, cost-efficient AI engineering.

### Target Audience

- AI/ML engineers, MLOps practitioners, DevOps engineers, and sustainability-minded infrastructure leads running local or on-prem LLMs.

### Prerequisites

- Basic familiarity with running or serving LLMs and general CI/DevOps workflows.
