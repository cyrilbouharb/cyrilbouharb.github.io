---
title: "Foundry hosted agents: run coding harnesses like OpenCode and Pi"
date: 2026-12-08
tags: ["Foundry", "GitHub", "OpenAI", "LLM", "AI Agents"]
categories: ["analysis"]
source_url: "https://devblogs.microsoft.com/foundry/coding-harnesses-hosted-agents/"
description: "Run an open-source coding harness such as OpenCode or Pi as a Microsoft Foundry hosted agent, calling Foundry models directly with the agent's own Entra identity, with no AI gateway and no API key. Ev"
---

There's been an important development in the **Azure OpenAI & GPT Models** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

Since open-weight and Anthropic models arrived in Microsoft Foundry, one request keeps coming up: show a coding harness like Claude Code, Codex, OpenCode or Pi working with Foundry models. Demos often run the harness on a laptop behind an AI gateway such as LiteLLM. That’s fine for one developer. A platform team then asks: where does it run for hundreds of users, under whose identity, and how do you keep one user’s files out of another’s session?

Foundry hosted agents answer that today, with no gateway and no rewrite. You bring the container. Every session gets its own sandbox and keeps its home folder, and the harness calls your model with the agent’s own Entra identity. I ran two open-source harnesses this way. Here’s the pattern and the numbers.

### What any harness needs

- A container image with the harness installed.Pin the version.

- A small adapter.Theazure-ai-agentserver-responsespackage turns a Python handler into a Responses endpoint on port 8088. The handler runs one headless harness turn and returns the final text.

- A model endpoint, no gateway.Your Foundry resource has an OpenAI-compatible v1 endpoint (https://<resource>.openai.azure.com/openai/v1). It accepts a Microsoft Entra bearer token, so a harness whose OpenAI-compatible provider sends its API key as a bearer token, as Pi’s and OpenCode’s do, can call it directly.

```
https://<resource>.openai.azure.com/openai/v1
```

### Example 1: Pi

Piis a small open-source coding agent. Its custom provider reads the API key from an environment variable written as$NAME, so the adapter writes this once to$HOME/.pi/agent/models.json:

```
{"providers": {"foundry": {
  "baseUrl": "https://<resource>.openai.azure.com/openai/v1",
  "api": "openai-completions",
  "apiKey": "$AZURE_OPENAI_TOKEN",
  "models": [{"id": "gpt-5-mini", "reasoning": true}]}}}
```

```
{"providers": {"foundry": {
  "baseUrl": "https://<resource>.openai.azure.com/openai/v1",
  "api": "openai-completions",
  "apiKey": "$AZURE_OPENAI_TOKEN",
  "models": [{"id": "gpt-5-mini", "reasoning": true}]}}}
```

Each turn then runs with a fresh token inAZURE_OPENAI_TOKEN:


## Key Takeaways

1. Since open-weight and Anthropic models arrived in Microsoft Foundry, one request keeps coming up: show a coding harness like Claude Code, Codex, OpenCode or Pi working with Foundry models.
2. Foundry hosted agents answer that today, with no gateway and no rewrite.
3. Only the command line and the provider config change per harness:.
4. Piis a small open-source coding agent.
5. Each turn then runs with a fresh token inAZURE_OPENAI_TOKEN:.


## Why This Matters

Access to frontier AI models through a trusted enterprise platform means organizations can innovate with the latest AI capabilities while meeting their compliance and data residency requirements. The model-as-a-service approach reduces the operational burden of running large-scale inference infrastructure.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

What's technically significant here goes beyond the headline model capabilities. The real engineering achievement is the **inference infrastructure**: provisioned throughput units (PTUs) that guarantee latency SLAs, global load balancing across regions, and the content filtering pipeline that operates at token-generation speed without perceptible latency impact. From a model architecture perspective, the trend toward reasoning models (o1, o3) vs. instruct models (GPT-4o) creates an interesting technical decision tree: reasoning models excel at multi-step problems but cost 5-10x more per token and have higher latency. The art is knowing when to route to which model class — and Azure's deployment flexibility (multiple model versions behind a single endpoint with traffic splitting) makes this A/B testing practical at enterprise scale.


## Business Translation

**For the C-Suite:** Azure OpenAI transforms the AI cost equation from 'build vs. buy' to 'compose and differentiate.' Instead of spending $50-200M training proprietary models, organizations access frontier capabilities at consumption-based pricing. The strategic advantage is **data sovereignty** — your prompts, fine-tuning data, and outputs never leave your Azure tenant, never train OpenAI's models, and comply with regional regulations (GDPR, HIPAA, FedRAMP). This isn't a vendor lock-in story — it's a risk mitigation strategy that lets you move fast while staying compliant.


---

📖 **[Read the original article](https://devblogs.microsoft.com/foundry/coding-harnesses-hosted-agents/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
