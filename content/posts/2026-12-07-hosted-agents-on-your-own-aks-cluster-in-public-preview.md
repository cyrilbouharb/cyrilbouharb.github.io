---
title: "Hosted agents on your own AKS cluster, in public preview"
date: 2026-12-07
tags: ["Foundry", "GitHub", "Agentic RAG", "AI Agents"]
categories: ["analysis"]
source_url: "https://devblogs.microsoft.com/foundry/hosted-agents-on-your-own-aks-public-preview/"
description: "Hosted agents in Foundry Agent Service can now be deployed to your own Azure Kubernetes Service (AKS) cluster, in public preview. Foundry manages and invokes the agents with the same APIs, azd flow an"
---

There's been an important development in the **Microsoft Foundry** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

Hosted agents in Foundry Agent Service can now be deployed to your own AKS cluster, in public preview: Foundry manages and invokes your agents, and the compute runs on a cluster you operate.

Some teams can’t run agents on infrastructure they don’t operate. Until now, they had to choose between managed hosting and building their own agent platform.

It’s one more way to deploy hosted agents (bring your own AKS), not a separate product: the same APIs,azdflow and endpoint. If your agents don’t have to stay in your own AKS environment, fully managed hosting means no cluster to run.

### How it works

When you create a Foundry resource, you pick where hosted-agent compute runs: fully managed hosting or a connected AKS cluster. Foundry installs its components on your cluster and routes each call to your agent. Each session runs as its own pod in a lightweight VM (AKS pod sandboxing) on a dedicated agent node pool.

In this preview, you deploy container images, not source code; memory snapshots aren’t supported; and concurrency comes from your node pool capacity, not a fixed session limit. SeeFeature availability and limitations.

### Get started

- Check your cluster.You need AKS Standard on Kubernetes 1.31 or later, Azure CNI Overlay or Pod Subnet, network policy, OIDC issuer and Workload Identity, and a dedicated Azure Linux node pool with Kata VM isolation. The sample’sprovision_aksscript can create one. SeePrerequisites and AKS requirements.

- Clone the sample.git clone https://github.com/Azure-Samples/foundry-hosted-agents-on-your-aks. The sample README and quickstart may still mention an approved subscription from the limited preview. If provisioning says BYO-AKS agent hosting isn’t enabled for your subscription,open an issue on the sample repo.

```
git clone https://github.com/Azure-Samples/foundry-hosted-agents-on-your-aks
```

- Connect Foundry to your cluster.In the Azure portal, selectConnected AKS cluster (preview)underAgent hostingwhen you create the Foundry resource, or setAZD_ALPHA_ENABLE_AGENTS_BYO_AKS=trueand runazd provision.


## Key Takeaways

1. Hosted agents in Foundry Agent Service can now be deployed to your own AKS cluster, in public preview: Foundry manages and invokes your agents, and the compute runs on a cluster you operate.
2. Some teams can’t run agents on infrastructure they don’t operate.
3. It’s one more way to deploy hosted agents (bring your own AKS), not a separate product: the same APIs,azdflow and endpoint.
4. When you create a Foundry resource, you pick where hosted-agent compute runs: fully managed hosting or a connected AKS cluster.
5. In this preview, you deploy container images, not source code; memory snapshots aren’t supported; and concurrency comes from your node pool capacity, not a fixed session limit.


## Why This Matters

For organizations building AI agents, Foundry simplifies the journey from prototype to production. It removes the friction of stitching together multiple tools and provides enterprise-grade governance through AI Citadel — policy-based controls, content filtering, and audit trails — which is critical when you're operating at public sector scale.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

From a technical standpoint, Foundry's architecture addresses what I consider the four hardest problems in enterprise AI: **model lifecycle management** (versioning, A/B testing, rollback across GPT-5.5, Claude, Gemma, and open-source models), **agent orchestration** (Foundry Agent Service with Microsoft Agent Framework for multi-agent systems), **evaluation at scale** (batch evaluations, continuous monitoring, custom evaluators, and the trace-to-dataset flywheel), and **governance without friction** via AI Citadel (policy-based guardrails, RBAC, content filtering, and audit trails baked into the agent lifecycle rather than bolted on after). The addition of Foundry IQ as the intelligence layer — providing context engineering capabilities so agents can access enterprise knowledge through agentic RAG — is what transforms Foundry from a development platform into an enterprise AI operating system.


## Business Translation

**For the C-Suite:** Foundry directly impacts three board-level concerns: **time-to-value** (reduces AI project timelines from 6-12 months to weeks by eliminating infrastructure setup), **risk management** (built-in responsible AI guardrails and compliance controls reduce regulatory exposure), and **cost predictability** (unified platform means consolidated billing, no sprawl of point solutions each with their own licensing). The competitive moat here is speed: organizations that can iterate on AI use cases 10x faster will capture market share while competitors are still in proof-of-concept.


---

📖 **[Read the original article](https://devblogs.microsoft.com/foundry/hosted-agents-on-your-own-aks-public-preview/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
