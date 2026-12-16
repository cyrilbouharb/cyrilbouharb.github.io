---
title: "How to use evals to make GitHub Copilot more effective"
date: 2026-12-16
tags: ["Copilot", "GitHub Copilot", "GitHub", "AI Agents"]
categories: ["analysis"]
source_url: "https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/"
description: "This step-by-step guide will help you make and improve the skills you use every day.
The post How to use evals to make GitHub Copilot more effective appeared first on The GitHub Blog."
---

There's been an important development in the **GitHub Copilot** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

You use skills to get GitHub Copilot to handle your recurring tasks. But how do you know a skill actually gets every part of the job right, with different inputs and different models? An eval checks that. It runs your task and compares the results to what you expect.

In this walkthrough, you'll pick a task from your own work, or use our example, and decide what a good result looks like. You'll useGitHub Copilot Evalsto turn those expectations into an eval. Then you'll build the skill, run the eval to see what needs fixing, and use GitHub Copilot Evals to help fix it. You'll also compare how your skill performs with different models to see which one works best with it.

GitHub Copilot Evals lets you create, run, and review evals by chatting with Copilot. The GitHub Copilot Evals Canvas gives you another way to do the same things: draft and save evals, run them, and read the results.

### Evaluate a skill you already use

Use this guide to evaluate an existing skill. Even if you use it every day, it's worth writing down the job the skill does (or at least the job you think it does), what a good result looks like, and your success criteria.
Those become an eval that shows whether the skill really does all of that, and does it consistently.

### Before you begin

- Install the tools:Follow theGitHub Copilot Evals getting started guidefor the VS Code extension, VS Code Agents, Visual Studio, the GitHub Copilot app, or Copilot CLI. Pick your tool on that page.

- Open your project:Open and trust a local project folder. You'll save the skill and eval there.If you're evaluating an existing skill, open the project folder that has its files. If the skill is only installed in your Copilot settings, you can copy its folder into your project.GitHub Copilot app only: start a session attached to that folder rather than a standalone chat. If the Canvas asks you to choose a project folder, choose the same one. If your chat is attached to a different folder, start a new session in the right one.

- If you're evaluating an existing skill, open the project folder that has its files. If the skill is only installed in your Copilot settings, you can copy its folder into your project.

- GitHub Copilot app only: start a session attached to that folder rather than a standalone chat. If the Canvas asks you to choose a project folder, choose the same one. If your chat is attached to a different folder, start a new session in the right one.


## Key Takeaways

1. You use skills to get GitHub Copilot to handle your recurring tasks.
2. In this walkthrough, you'll pick a task from your own work, or use our example, and decide what a good result looks like.
3. GitHub Copilot Evals lets you create, run, and review evals by chatting with Copilot.
4. Use this guide to evaluate an existing skill.
5. Think about a task you do regularly, especially one where you repeat instructions or make corrections, such as preparing your weekly update, summarizing meeting notes into action items, or reviewing a pull request description.


## Why This Matters

Developer productivity is one of the highest-ROI applications of AI today. Copilot is proving that AI can augment — not replace — human expertise, making experienced developers more productive and helping newcomers ramp up faster.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

The technical evolution of Copilot is fascinating from an AI systems perspective. We've moved from **completion-based assistance** (predict the next line) to **agent-mode** (understand the intent, decompose the problem, execute multi-file changes, run tests, iterate on failures). This is a fundamental architectural shift — from a stateless token predictor to a stateful reasoning agent with tool use. What's technically impressive is the context management: Copilot now maintains a working memory of your entire codebase, open issues, PR history, and team conventions. The retrieval augmentation layer that grounds suggestions in *your specific codebase* (not just generic patterns) is what makes the difference between a toy and a production tool. The agentic workflows — where Copilot can plan, execute, verify, and self-correct — represent the state of the art in applied AI agents today.


## Business Translation

**For the C-Suite:** Developer talent is the #1 constraint in digital transformation. Copilot delivers a measurable **25-55% productivity gain** (validated by Microsoft/GitHub research across 1M+ developers). In financial terms: a 500-developer organization saves $15-30M annually in equivalent output — without hiring. More importantly, it reduces **time-to-market** for features, which directly impacts revenue capture. The strategic play isn't just efficiency — it's enabling your existing engineering team to tackle projects that were previously impossible given resource constraints.


---

📖 **[Read the original article](https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
