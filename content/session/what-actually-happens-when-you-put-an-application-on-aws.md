---
title: "What Actually Happens When You Put an Application on AWS?"
slug: "what-actually-happens-when-you-put-an-application-on-aws"
speakers:
  - "ranen-joseph-solomon-a"
communities:
  - "cloud-native"
years: ["2027"]
track: "AI Security, Infrastructure & DevOps"
session_type: "Talk"
duration: "45 mins"
---

We all hear “move it to the cloud” as if the cloud is a single place where an application somehow runs. It isn’t.

In this session, we start with a simple application and follow what happens when it moves from a laptop to the cloud. Where does the code run? Where does the data go? How does a user reach it? Who is allowed to access it? And what happens when something breaks?

Instead of walking through cloud services one by one, we trace the system around those core questions—examining how compute, storage, identity and access management, virtual networking, and observability connect together (using Amazon EC2, Amazon S3, IAM, VPC, and CloudWatch as concrete examples) so participants can reason about why an architecture is designed that way rather than memorizing individual service names.

### Key Takeaways

- **First-Principles Cloud Mental Model:** Understand how compute, storage, networking, and identity fit together when deploying an application beyond a local machine.
- **Traffic & Data Flow:** Trace the full request path from a user's browser through VPC networking to compute instances and object storage.
- **Least-Privilege Access & Security:** Learn how IAM roles and policies govern who and what can access resources in production.
- **Failure & Observability:** See how logs and metrics uncover what happens under the hood when parts of a deployed system break.

### Target Audience

- Software developers, students, and aspiring cloud/DevOps engineers transitioning from local development to cloud deployments.

### Prerequisites

- Basic familiarity with running a web application locally; no prior AWS or cloud architecture experience required.
