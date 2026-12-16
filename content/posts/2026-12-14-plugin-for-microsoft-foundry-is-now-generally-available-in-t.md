---
title: "Plugin for Microsoft Foundry is now generally available in the GitHub Copilot app"
date: 2026-12-14
tags: ["Foundry", "Copilot", "GitHub Copilot", "GitHub", "AI Agents"]
categories: ["analysis"]
source_url: "https://devblogs.microsoft.com/foundry/plugin-for-microsoft-foundry-is-now-generally-available-in-the-github-copilot-app/"
description: "Start from a scenario, build your agent with Copilot, then test and deploy it to Foundry Agent Service—with the Foundry canvas alongside the conversation where you work. The plugin for Microsoft Found"
---

There's been an important development in the **GitHub Copilot** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

Start from a scenario, build your agent with Copilot, then test and deploy it to Foundry Agent Service—with the Foundry canvas alongside the conversation where you work.

Theplugin for Microsoft Foundryis now generally available in the GitHub Copilot app. It brings agent configuration, project resources, testing, and deployment into a side panel, helping you move from an idea to a working agent without breaking your development flow.

New since thepublic preview: a customizable scenario-based prompt gallery, support for prompt agents using the Microsoft Copilot harness(public preview), and the ability to explore resources while Copilot continues working.

### Start with a scenario, not a blank prompt

Theagent prompt gallerytakes the starting point beyond a generated idea or a hello-world sample. Browse scenarios for tasks such as IT helpdesk support, education, and developer assistance. Search for a task or filter templates by industry, capability, and pattern.

Select a template, customize its building blocks, and review the prompt before choosing Use template in chat. Copilot continues the work in your conversation, where you can refine the requirements and build the agent.

Find a scenario that matches your task, then customize its starting prompt.

Templates are starting points, not predeployed applications. You decide what the agent needs to do, then work with Copilot on its behavior and integrations.

### Build your way: hosted or prompt agents

The preview focused on hosted agents. Foundry plugin now also supports prompt agents with the Microsoft Copilot harness, giving you two development approaches:

- Hosted agents:Use your own code and framework when you need custom orchestration, dependencies, or runtime behavior. Configure models, toolboxes, skills, and guardrails through Copilot-assisted changes, while keeping control of the generated code.

- Prompt agents with the Microsoft Copilot harness (preview):Define agent behavior through instructions, a model, tools, and skills, with Foundry operating the harness. Edit supported configuration directly in the canvas view.

For prompt agents with azd-managed orchestration, tool and toolbox attachments are read-only in Foundry plugin. Update those attachments in Copilot Chat and deploy with the Azure Developer CLI (azd).


## Key Takeaways

1. Start from a scenario, build your agent with Copilot, then test and deploy it to Foundry Agent Service—with the Foundry canvas alongside the conversation where you work.
2. Theplugin for Microsoft Foundryis now generally available in the GitHub Copilot app.
3. New since thepublic preview: a customizable scenario-based prompt gallery, support for prompt agents using the Microsoft Copilot harness(public preview), and the ability to explore resources while Copilot continues working.
4. Theagent prompt gallerytakes the starting point beyond a generated idea or a hello-world sample.
5. Select a template, customize its building blocks, and review the prompt before choosing Use template in chat.


## Why This Matters

Developer productivity is one of the highest-ROI applications of AI today. Copilot is proving that AI can augment — not replace — human expertise, making experienced developers more productive and helping newcomers ramp up faster.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

The technical evolution of Copilot is fascinating from an AI systems perspective. We've moved from **completion-based assistance** (predict the next line) to **agent-mode** (understand the intent, decompose the problem, execute multi-file changes, run tests, iterate on failures). This is a fundamental architectural shift — from a stateless token predictor to a stateful reasoning agent with tool use. What's technically impressive is the context management: Copilot now maintains a working memory of your entire codebase, open issues, PR history, and team conventions. The retrieval augmentation layer that grounds suggestions in *your specific codebase* (not just generic patterns) is what makes the difference between a toy and a production tool. The agentic workflows — where Copilot can plan, execute, verify, and self-correct — represent the state of the art in applied AI agents today.


## Business Translation

**For the C-Suite:** Developer talent is the #1 constraint in digital transformation. Copilot delivers a measurable **25-55% productivity gain** (validated by Microsoft/GitHub research across 1M+ developers). In financial terms: a 500-developer organization saves $15-30M annually in equivalent output — without hiring. More importantly, it reduces **time-to-market** for features, which directly impacts revenue capture. The strategic play isn't just efficiency — it's enabling your existing engineering team to tackle projects that were previously impossible given resource constraints.


---

📖 **[Read the original article](https://devblogs.microsoft.com/foundry/plugin-for-microsoft-foundry-is-now-generally-available-in-the-github-copilot-app/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
