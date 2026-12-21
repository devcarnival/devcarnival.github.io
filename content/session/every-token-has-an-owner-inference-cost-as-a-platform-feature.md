---
title: "Every Token Has an Owner: Inference Cost as a Platform Feature"
slug: "every-token-has-an-owner-inference-cost-as-a-platform-feature"
speakers:
  - "ashok-m"
years: ["2027"]
track: "AI Security, Infrastructure & DevOps"
session_type: "Talk"
duration: "40 mins"
---

A shared LLM platform breaks in a familiar way. Each team calls a model with its own key, easy questions land on the largest model, and the invoice arrives with no name on it. Retries and agent loops turn one app into the noisy neighbor of every other app on the same inference pool.

This talk makes inference cost a first-class platform feature using two open-source projects that fit together: `kgateway` as the Kubernetes front door and `agentgateway` as the data plane talking to hosted providers and self-hosted models. Platform policy lives in config, on the route, before any request reaches a model.

Following two callers on one pool—a support assistant and a coding agent—from `HTTPRoute` through policy to the model, we examine four gateway controls: intelligent routing via Gateway API Inference Extension (using queue depth, KV cache utilization, and traffic criticality), two-layer caching (provider prompt prefix caching and semantic caching via vLLM Semantic Router with Redis), priority shedding for batch eval/doc jobs, and per-team token budgets enforced with HTTP 429 responses.

### Key Takeaways

- **Token Attribution by Design:** Ensure every inference request carries a team identity at the gateway layer before reaching a model.
- **Kubernetes-Native AI Gateway:** Structure inference routing with `kgateway`, `agentgateway`, `HTTPRoute`, and Gateway API Inference Extension pools.
- **Multi-Layer Cost Reduction:** Combine model routing, prompt prefix caching, and semantic caching with quality checks to lower spend and p95 latency.
- **Per-Team Token Budgets & Rollout Order:** Enforce rate/token budgets at the gateway and apply a practical rollout sequence: measure, attribute, cache, route, then enforce.

### Target Audience

- Platform engineers, DevOps/SRE practitioners, and AI infrastructure architects running shared LLM services on Kubernetes.

### Prerequisites

- Familiarity with Kubernetes networking/Ingress or Gateway API concepts and basic LLM API usage.
