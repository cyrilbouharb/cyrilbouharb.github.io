---
title: "Foundry Local and ONNX Runtime repository update"
date: 2026-12-15
tags: ["Foundry", "GitHub"]
categories: ["analysis"]
source_url: "https://devblogs.microsoft.com/foundry/foundry-local-repository-update/"
description: "Foundry Local and ONNX Runtime repositories are restored.
The post Foundry Local and ONNX Runtime repository update appeared first on Microsoft Foundry Blog."
---

There's been an important development in the **Microsoft Foundry** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

### Foundry Local and ONNX Runtime repository update

On November 17, 2026, we made theFoundry Local,ONNX Runtime,ONNX Runtime GenAI, andONNX Runtime Extensionsrepositories private as a precaution while we investigated potential malicious content. After security assessment, we found no evidence of unauthorized changes to the main branches or to official releases. The Foundry Local, ONNX Runtime, ONNX Runtime GenAI, and ONNX Runtime Extensions repositories are public again as of December 10, 2026.

### Summary

- The four repositories are public again.

- We found no evidence of unauthorized changes to the main branches or to official releases.

- No action is needed if you use official releases or build from the main branches.

- Action needed: If you downloaded or installed one of the four ONNX Runtime nightly builds listed below, replace it with the latest official ONNX Runtime release.

### What we found

Across Foundry Local, ONNX Runtime, ONNX Runtime GenAI, and ONNX Runtime Extensions, we found no evidence of unauthorized changes to the main or release branches, tags, or official releases.

Four nightly wheels were published to the ONNX Runtime nightly feed on November 16 and 17, 2026:

We found no malicious content in these four builds. They were built from the same source as our regular nightly builds. These builds were published without authorization, so we’ve blocked them on the feed as a precaution.

Thank you for your patience while we completed our review. Development of all four projects continues on GitHub.


## Key Takeaways

1. On November 17, 2026, we made theFoundry Local,ONNX Runtime,ONNX Runtime GenAI, andONNX Runtime Extensionsrepositories private as a precaution while we investigated potential malicious content.
2. Across Foundry Local, ONNX Runtime, ONNX Runtime GenAI, and ONNX Runtime Extensions, we found no evidence of unauthorized changes to the main or release branches, tags, or official releases.
3. Four nightly wheels were published to the ONNX Runtime nightly feed on November 16 and 17, 2026:.
4. We found no malicious content in these four builds.
5. Thank you for your patience while we completed our review.


## Why This Matters

For organizations building AI agents, Foundry simplifies the journey from prototype to production. It removes the friction of stitching together multiple tools and provides enterprise-grade governance through AI Citadel — policy-based controls, content filtering, and audit trails — which is critical when you're operating at public sector scale.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

From a technical standpoint, Foundry's architecture addresses what I consider the four hardest problems in enterprise AI: **model lifecycle management** (versioning, A/B testing, rollback across GPT-5.5, Claude, Gemma, and open-source models), **agent orchestration** (Foundry Agent Service with Microsoft Agent Framework for multi-agent systems), **evaluation at scale** (batch evaluations, continuous monitoring, custom evaluators, and the trace-to-dataset flywheel), and **governance without friction** via AI Citadel (policy-based guardrails, RBAC, content filtering, and audit trails baked into the agent lifecycle rather than bolted on after). The addition of Foundry IQ as the intelligence layer — providing context engineering capabilities so agents can access enterprise knowledge through agentic RAG — is what transforms Foundry from a development platform into an enterprise AI operating system.


## Business Translation

**For the C-Suite:** Foundry directly impacts three board-level concerns: **time-to-value** (reduces AI project timelines from 6-12 months to weeks by eliminating infrastructure setup), **risk management** (built-in responsible AI guardrails and compliance controls reduce regulatory exposure), and **cost predictability** (unified platform means consolidated billing, no sprawl of point solutions each with their own licensing). The competitive moat here is speed: organizations that can iterate on AI use cases 10x faster will capture market share while competitors are still in proof-of-concept.


---

📖 **[Read the original article](https://devblogs.microsoft.com/foundry/foundry-local-repository-update/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
