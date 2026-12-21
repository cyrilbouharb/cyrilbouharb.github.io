---
title: "Disable Preview Features on the Foundry Project API"
date: 2026-12-18
tags: ["Foundry", "Azure AI", "OpenAI", "AI Agents"]
categories: ["analysis"]
source_url: "https://devblogs.microsoft.com/foundry/disable-preview-features-on-the-foundry-project-api/"
description: "Microsoft Foundry resource administrators can now block preview calls to the Foundry project API. For teams that need to keep production or regulated workloads on GA capabilities, hiding previews in t"
---

There's been an important development in the **Azure OpenAI & GPT Models** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

Microsoft Foundry resource administrators can now block preview calls to the Foundry project API. For teams that need to keep production or regulated workloads on GA capabilities, hiding previews in the portal isn’t enough. Applications can still call preview APIs through SDKs, REST clients, or custom integrations. The new control enforces the same rule at the project API for every caller, without requiring administrators to maintain a list of individual preview operations.

### Turn on preview blocking

In the Azure portal, open yourMicrosoft Foundry resource, selectTags, and addDISABLE_PREVIEW_FEATURESwith the valuetrue. Save the change.

The Foundry portal displays the parent resource asFoundry resource. Its Azure Resource Manager type isMicrosoft.CognitiveServices/accounts, with kindAIServices. Set the tag directly on this resource, not on an individual project. Subscription-level and inherited tags don’t enable API enforcement.

```
Microsoft.CognitiveServices/accounts
```

The same tag also hides preview surfaces in the Foundry portal. You don’t need to set the existing portal-only tag,AZML_DISABLE_PREVIEW_FEATURE, alongside it. The older tag hides preview surfaces but doesn’t block API calls.

### What happens when an application calls the project API

With the tag enabled, the gateway blocks a request if either of these conditions is true:

- An assignment in theFoundry-Featuresheader has a value ending inPreview.

Preview features on the project endpoint are required to send one of these signals. A blocked request returns HTTP403with the error codePreviewFeaturesDisabledbefore it reaches the underlying service. There are no per-feature exceptions. Requests without either signal continue through normal authorization and service checks.


## Key Takeaways

1. Microsoft Foundry resource administrators can now block preview calls to the Foundry project API.
2. In the Azure portal, open yourMicrosoft Foundry resource, selectTags, and addDISABLE_PREVIEW_FEATURESwith the valuetrue.
3. The Foundry portal displays the parent resource asFoundry resource.
4. The same tag also hides preview surfaces in the Foundry portal.
5. With the tag enabled, the gateway blocks a request if either of these conditions is true:.


## Why This Matters

Access to frontier AI models through a trusted enterprise platform means organizations can innovate with the latest AI capabilities while meeting their compliance and data residency requirements. The model-as-a-service approach reduces the operational burden of running large-scale inference infrastructure.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

What's technically significant here goes beyond the headline model capabilities. The real engineering achievement is the **inference infrastructure**: provisioned throughput units (PTUs) that guarantee latency SLAs, global load balancing across regions, and the content filtering pipeline that operates at token-generation speed without perceptible latency impact. From a model architecture perspective, the trend toward reasoning models (o1, o3) vs. instruct models (GPT-4o) creates an interesting technical decision tree: reasoning models excel at multi-step problems but cost 5-10x more per token and have higher latency. The art is knowing when to route to which model class — and Azure's deployment flexibility (multiple model versions behind a single endpoint with traffic splitting) makes this A/B testing practical at enterprise scale.


## Business Translation

**For the C-Suite:** Azure OpenAI transforms the AI cost equation from 'build vs. buy' to 'compose and differentiate.' Instead of spending $50-200M training proprietary models, organizations access frontier capabilities at consumption-based pricing. The strategic advantage is **data sovereignty** — your prompts, fine-tuning data, and outputs never leave your Azure tenant, never train OpenAI's models, and comply with regional regulations (GDPR, HIPAA, FedRAMP). This isn't a vendor lock-in story — it's a risk mitigation strategy that lets you move fast while staying compliant.


---

📖 **[Read the original article](https://devblogs.microsoft.com/foundry/disable-preview-features-on-the-foundry-project-api/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
