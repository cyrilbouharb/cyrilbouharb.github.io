---
title: "CI/CD for prompt agents in Microsoft Foundry"
date: 2026-12-15
tags: ["Foundry", "GitHub", "Agentic RAG", "AI Agents"]
categories: ["analysis"]
source_url: "https://devblogs.microsoft.com/foundry/cicd-for-microsoft-foundry-prompt-agents/"
description: "Set up CI/CD for prompt agents in Microsoft Foundry. Use GitHub Actions to deploy changes, test each version, and choose when it goes live.
The post CI/CD for prompt agents in Microsoft Foundry appear"
---

There's been an important development in the **Microsoft Foundry** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

CI/CD for prompt agents in Microsoft Foundry lets you review changes in Git, deploy with GitHub Actions, and test a version before it goes live. The playground is a good place to try a prompt or add a tool. But when your team needs to review a change or roll back a bad update, keep the agent definition in Git alongside the app that uses it.

You can still create an agent in the portal, with the SDK, or through REST. To deploy from Git, use the Azure Developer CLI (azd) and GitHub Actions as shown in thesetup guide.

### How the prompt agent deployment pipeline works

A prompt agent definition lists the model, instructions, and tools. Once you save a version, you can’t edit it. For example, if you change the prompt, Foundry creates a new version, but the agent keeps the same endpoint. That way, you can test a new version before you switch traffic to it. Seehow agent versions and endpoints work.

Unlike thehosted-agent workflow, this pipeline deploys a definition, not app code. It uses a project you already have, so it doesn’t create Azure resources or build a container. Both workflows use GitHub Actions and sign in to Azure with OpenID Connect (OIDC).

### Set up CI/CD for prompt agents

First, make sure you have a Foundry project with a deployed model, anazdprompt agent project you’ve deployed at least once, and a GitHub repo with amainbranch. To create your first agent, follow theprompt agent quickstart. Prompt agent support inazdis in preview, so check thepipeline prerequisitesbefore you start. For more on the tools behind the pipeline, see theFoundry extension for Azure Developer CLI.

Use a test agent for this guide. If your agent already serves production traffic,pin its endpointto a version you trust before you deploy. By default, the endpoint follows the latest version, so a new version can get traffic before your checks run.

The workflow calls your model, so you’ll pay for the tokens it uses. Tools and knowledge connections can cost extra. SeeFoundry Agent Service pricing.


## Key Takeaways

1. CI/CD for prompt agents in Microsoft Foundry lets you review changes in Git, deploy with GitHub Actions, and test a version before it goes live.
2. You can still create an agent in the portal, with the SDK, or through REST.
3. A prompt agent definition lists the model, instructions, and tools.
4. Unlike thehosted-agent workflow, this pipeline deploys a definition, not app code.
5. First, make sure you have a Foundry project with a deployed model, anazdprompt agent project you’ve deployed at least once, and a GitHub repo with amainbranch.


## Why This Matters

For organizations building AI agents, Foundry simplifies the journey from prototype to production. It removes the friction of stitching together multiple tools and provides enterprise-grade governance through AI Citadel — policy-based controls, content filtering, and audit trails — which is critical when you're operating at public sector scale.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

From a technical standpoint, Foundry's architecture addresses what I consider the four hardest problems in enterprise AI: **model lifecycle management** (versioning, A/B testing, rollback across GPT-5.5, Claude, Gemma, and open-source models), **agent orchestration** (Foundry Agent Service with Microsoft Agent Framework for multi-agent systems), **evaluation at scale** (batch evaluations, continuous monitoring, custom evaluators, and the trace-to-dataset flywheel), and **governance without friction** via AI Citadel (policy-based guardrails, RBAC, content filtering, and audit trails baked into the agent lifecycle rather than bolted on after). The addition of Foundry IQ as the intelligence layer — providing context engineering capabilities so agents can access enterprise knowledge through agentic RAG — is what transforms Foundry from a development platform into an enterprise AI operating system.


## Business Translation

**For the C-Suite:** Foundry directly impacts three board-level concerns: **time-to-value** (reduces AI project timelines from 6-12 months to weeks by eliminating infrastructure setup), **risk management** (built-in responsible AI guardrails and compliance controls reduce regulatory exposure), and **cost predictability** (unified platform means consolidated billing, no sprawl of point solutions each with their own licensing). The competitive moat here is speed: organizations that can iterate on AI use cases 10x faster will capture market share while competitors are still in proof-of-concept.


---

📖 **[Read the original article](https://devblogs.microsoft.com/foundry/cicd-for-microsoft-foundry-prompt-agents/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
