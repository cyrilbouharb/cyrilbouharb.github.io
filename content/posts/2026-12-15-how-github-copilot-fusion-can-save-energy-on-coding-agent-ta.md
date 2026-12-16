---
title: "How GitHub Copilot Fusion can save energy on coding agent tasks"
date: 2026-12-15
tags: ["Copilot", "GitHub Copilot", "GitHub", "LLM", "Agentic RAG", "AI Agents"]
categories: ["analysis"]
source_url: "https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/"
description: "In a new analysis with Microsoft's AI for Good Lab, Copilot Fusion used an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1.
The post How GitHub Copilot Fusion can save e"
---

There's been an important development in the **GitHub Copilot** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

In a new analysis with Microsoft's AI for Good Lab, Copilot Fusion used an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1. Here's what we found and how we measured it.

GitHub Copilot Fusion delivers frontier-level coding performance at a lower cost, as demonstrated by recently published benchmarksonArtificial Analysis and Terminal-Bench 4.1.[1][5]New analysis suggests that the same efficiency can also reduce the energy needed to get work done while maintaining excellent coding performance.

This analysis estimated the energy used to complete the tasks in the Terminal 4.1 benchmark and builds on Microsoft’s AI for Good Lab’s earlier peer-reviewed work on the energy demand of large language models.[3]We found that Copilot Fusion Maxcost 58% lessand used an estimated41% less energyper attempt than the runner-up at the time of the study, Opus 5.5 Max with Claude Code.

### What Copilot Fusion does

Instead of picking the same model for every task in a long coding session,Copilot Fusiondecides and orchestrates which models to call and when. Sometimes one model can handle the whole task. Other times, it helps to have a second model check the work.

For example, in a pattern called a cascade, an efficient model drafts a solution. A second model checks the draft and decides whether to accept it or ask a stronger model to try again.[4]That review takes energy, too. To see how the choices added up, we counted the work of all models Copilot Fusion Max used on Terminal-Bench 4.1.

### The results: Lower estimated energy and the best performance

Terminal-Bench 4.1 uses automated, task-specific tests to determine whether an agent successfully completes a coding or other computational task. Each coding agent configuration was evaluated five times on each of the same 66 tasks, for a total of 330 attempts. The reported cost and estimated energy consumption are averaged across all attempts, including unsuccessful ones.[1]

As Figure 1 shows, Copilot Fusion Max succeeded on235 attempts (71.2%), averaging $6.02 and an estimated 471 watt-hours (Wh) per attempt. The runner-up at the time of analysis, Claude Code with Opus 5.5 Max, succeeded on217 attempts (65.8%)at $14.30 and, based on estimation matching to open-source models of comparable performance, 800 Wh per attempt.

Developers care about that benefit. In oursurvey with the Yale Program on Climate Change Communication, 80% of more than 1,000 GitHub users expressed interest in tools that make their code more energy efficient.[2]Also, as AI adoption grows across enterprises, optimizing the energy and resource use of coding agents is becoming an increasingly resonant topic.[10]

Figure 1.Copilot Fusion Max had 18 more successful attempts. We estimate energy savings of 36% to 46% per attempt when we hold the runner-up at 800 Wh. Energy is estimated based on token usage and not measured directly from telemetry, with error bars corresponding to the interquartile range (Q1-Q3) across representative model deployments.


## Key Takeaways

1. In a new analysis with Microsoft's AI for Good Lab, Copilot Fusion used an estimated 41% less energy per attempt than the runner-up on Terminal-Bench 4.1.
2. GitHub Copilot Fusion delivers frontier-level coding performance at a lower cost, as demonstrated by recently published benchmarksonArtificial Analysis and Terminal-Bench 4.1.[1][5]New analysis suggests that the same efficiency can also reduce the energy needed to get work done while maintaining excellent coding performance.
3. This analysis estimated the energy used to complete the tasks in the Terminal 4.1 benchmark and builds on Microsoft’s AI for Good Lab’s earlier peer-reviewed work on the energy demand of large language models.[3]We found that Copilot Fusion Maxcost 58% lessand used an estimated41% less energyper attempt than the runner-up at the time of the study, Opus 5.5 Max with Claude Code.
4. Instead of picking the same model for every task in a long coding session,Copilot Fusiondecides and orchestrates which models to call and when.
5. For example, in a pattern called a cascade, an efficient model drafts a solution.


## Why This Matters

Developer productivity is one of the highest-ROI applications of AI today. Copilot is proving that AI can augment — not replace — human expertise, making experienced developers more productive and helping newcomers ramp up faster.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

The technical evolution of Copilot is fascinating from an AI systems perspective. We've moved from **completion-based assistance** (predict the next line) to **agent-mode** (understand the intent, decompose the problem, execute multi-file changes, run tests, iterate on failures). This is a fundamental architectural shift — from a stateless token predictor to a stateful reasoning agent with tool use. What's technically impressive is the context management: Copilot now maintains a working memory of your entire codebase, open issues, PR history, and team conventions. The retrieval augmentation layer that grounds suggestions in *your specific codebase* (not just generic patterns) is what makes the difference between a toy and a production tool. The agentic workflows — where Copilot can plan, execute, verify, and self-correct — represent the state of the art in applied AI agents today.


## Business Translation

**For the C-Suite:** Developer talent is the #1 constraint in digital transformation. Copilot delivers a measurable **25-55% productivity gain** (validated by Microsoft/GitHub research across 1M+ developers). In financial terms: a 500-developer organization saves $15-30M annually in equivalent output — without hiring. More importantly, it reduces **time-to-market** for features, which directly impacts revenue capture. The strategic play isn't just efficiency — it's enabling your existing engineering team to tackle projects that were previously impossible given resource constraints.


---

📖 **[Read the original article](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
