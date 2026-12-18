---
title: "How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day"
date: 2026-12-17
tags: ["Copilot", "GitHub Copilot", "GitHub", "OpenAI", "AI Agents"]
categories: ["analysis"]
source_url: "https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/"
description: "Get answers to your top questions from GitHub Copilot Day, from how Copilot Fusion picks models to fine-tuning code reviews, building automations, and keeping AI costs predictable.
The post How GitHub"
---

There's been an important development in the **GitHub Copilot** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

GitHub Copilot Day streamed live on December 15, 2026to discuss the latest and greatest from the people building it and the developers putting it to work.

If you missed the event, here’s what we covered:

- GitHub Copilot Fusionpicks the model, or combination of models, for each task at the effort level you choose. We also partnered with Microsoft AI for Good Lab andannounced new energy savings from Copilot Fusion: 58% lower cost than Opus 5.5 Max with Claude Code and 41% lower energy.

- Software factoriesin GitHub Copilot build a team’s standards, checks, and reviews into workflows that agents can run around the clock. You set the direction, review the results, and decide what merges. You can build these factories with the Copilot SDK alongsidedecision models and programmatic tool calling, both now in public preview.

### How does GitHub Copilot Fusion pick a model?

For each request, GitHub Copilot Fusion looks at what the task needs, such as reasoning, code generation, debugging, or tool use. It then chooses the most efficient approach that meets the quality bar for your effort level, and it checks each model's real-time health and availability before routing. It uses one of three execution patterns:

- Single:one model does the work. Most requests run this way.

- Cascade:an efficient model writes a draft, and a judge accepts it or escalates to a stronger model.

- Critique:one model drafts, other models review it in parallel, and the first model revises. The reviewers point out problems and never edit the draft.

### Is GitHub Copilot Fusion a separate product, and what does it cost?

GitHub Copilot Fusion is part of GitHub Copilot on every plan. You choose it in the model picker the same way you'd choose a specific model in the GitHub Copilot app, GitHub Copilot CLI, VS Code, Visual Studio, JetBrains IDEs, github.com, and GitHub Mobile.

There's no extra charge for GitHub Copilot Fusion itself. You pay for each model it calls, at that model'sstandard rate. The High and Max effort levels can call more than one model per task, so they can use more AI credits than Standard.

When you want a particular model for a task, pick it in the model picker. Enterprise administrators can alsomake GitHub Copilot Fusion the default modelfor their users, at any effort level.From now until December 31, 2026, you can take advantage of 30% off Copilot Fusion usage.


## Key Takeaways

1. GitHub Copilot Day streamed live on December 15, 2026to discuss the latest and greatest from the people building it and the developers putting it to work.
2. Our live audience sent in questions through the event page, YouTube chat, and X.
3. For each request, GitHub Copilot Fusion looks at what the task needs, such as reasoning, code generation, debugging, or tool use.
4. GitHub Copilot Fusion picks from models across providers, limited to the ones your plan includes and your organization allows.
5. GitHub Copilot Fusion is part of GitHub Copilot on every plan.


## Why This Matters

Developer productivity is one of the highest-ROI applications of AI today. Copilot is proving that AI can augment — not replace — human expertise, making experienced developers more productive and helping newcomers ramp up faster.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

The technical evolution of Copilot is fascinating from an AI systems perspective. We've moved from **completion-based assistance** (predict the next line) to **agent-mode** (understand the intent, decompose the problem, execute multi-file changes, run tests, iterate on failures). This is a fundamental architectural shift — from a stateless token predictor to a stateful reasoning agent with tool use. What's technically impressive is the context management: Copilot now maintains a working memory of your entire codebase, open issues, PR history, and team conventions. The retrieval augmentation layer that grounds suggestions in *your specific codebase* (not just generic patterns) is what makes the difference between a toy and a production tool. The agentic workflows — where Copilot can plan, execute, verify, and self-correct — represent the state of the art in applied AI agents today.


## Business Translation

**For the C-Suite:** Developer talent is the #1 constraint in digital transformation. Copilot delivers a measurable **25-55% productivity gain** (validated by Microsoft/GitHub research across 1M+ developers). In financial terms: a 500-developer organization saves $15-30M annually in equivalent output — without hiring. More importantly, it reduces **time-to-market** for features, which directly impacts revenue capture. The strategic play isn't just efficiency — it's enabling your existing engineering team to tackle projects that were previously impossible given resource constraints.


---

📖 **[Read the original article](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
