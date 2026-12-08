---
title: "Copilot Fusion: #1 among coding agents, at one-third the cost"
date: 2026-12-07
tags: ["Copilot", "GitHub Copilot", "GitHub", "Data & AI", "AI Agents"]
categories: ["analysis"]
source_url: "https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/"
description: "Copilot Fusion chooses the models, workflow, and reasoning effort for every turn of an agentic coding task. Here's how we built it, and how it ranked first on the Artificial Analysis Coding Agent Inde"
---

There's been an important development in the **GitHub Copilot** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

An hour-long coding task can take hundreds of model calls. Most of them are routine: read a file, run a test, fix an import. A few decide whether the task succeeds. Send every call to the most capable model and you overpay for the routine ones. Send every call to an efficient model and the hard ones may fail. The engineering problem is telling them apart, turn by turn, without the decision costing more than it saves.

That's the problem GitHub Copilot Fusion is built to solve. On the independent Artificial Analysis Coding Agent Index,Copilot Fusion Max ranks first, at about a third of the cost per taskof Claude Code with Claude Opus 5.5 (max). On Terminal-Bench 4.1, Copilot Fusion Max achieved a 71.2% resolution rate, 5.4 percentage points ahead of leading frontier models Opus 5.5 and Fable 5.2, while costing 88% less than Fable 5.2 and 57% less than Opus 5.5.

Copilot Fusion grew out ofProject HydraFusion, our research preview, and is now generally available on all Copilot plans. You pick an effort level (Standard, High, or Max). For every turn, Copilot Fusion decides which models to use, how they work together, and how hard each one should think.

Which level should you choose? Use Fusion Standard for everyday edits, questions, and quick fixes. Use Fusion High for most feature work and debugging. Save Fusion Max for long, multi-step work such as large refactors, migrations, or hard terminal tasks, where getting it right matters more than cost. Whichever level you pick, Copilot Fusion still adapts turn by turn, so easy steps stay cheap.

### One workflow per turn

With agentic coding, the best answer to your problem may involve more than one model. Instead of picking a single model for each prompt, Copilot Fusion picks a plan: a workflow pattern, plus a model and a reasoning effort for each role in it.

- Single:one model handles the turn. Most turns end here.

- Cascade:an efficient model attempts the task, then a read-only judge scores the result from 1 to 5. A score of 3 or more accepts the draft. Anything lower sends the work to a stronger model to repair.

- Critique:one model drafts, up to three critics from a different model family review the draft, and the original model revises.

### Switching models has a price

Providers cache each model's processed conversation and bill cached reads at about a tenth of the fresh price. Moving a long session to a different model re-bills its entire history.

The hidden cost in multi-model systems is the prompt cache. Our early telemetry showed that only about one in 10 same-model turns for one model family started with a full cache hit, against nearly nine in 10 when that model ran on its own. This was caused by the conversation prefix changing as work moved between roles. That made cache stability a design constraint:

- One root model owns the conversation.Judges and critics read the work and return feedback. They don't take over the main context.

- Keep by default.For a follow-up turn, Copilot Fusion prefers the closest plan that keeps the current root model and workflow shape. In an online experiment, keeping the root by default cut root-model changes from 52% to 37% of turns.


## Key Takeaways

1. An hour-long coding task can take hundreds of model calls.
2. That's the problem GitHub Copilot Fusion is built to solve.
3. Copilot Fusion grew out ofProject HydraFusion, our research preview, and is now generally available on all Copilot plans.
4. Which level should you choose? Use Fusion Standard for everyday edits, questions, and quick fixes.
5. With agentic coding, the best answer to your problem may involve more than one model.


## Why This Matters

Developer productivity is one of the highest-ROI applications of AI today. Copilot is proving that AI can augment — not replace — human expertise, making experienced developers more productive and helping newcomers ramp up faster.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

The technical evolution of Copilot is fascinating from an AI systems perspective. We've moved from **completion-based assistance** (predict the next line) to **agent-mode** (understand the intent, decompose the problem, execute multi-file changes, run tests, iterate on failures). This is a fundamental architectural shift — from a stateless token predictor to a stateful reasoning agent with tool use. What's technically impressive is the context management: Copilot now maintains a working memory of your entire codebase, open issues, PR history, and team conventions. The retrieval augmentation layer that grounds suggestions in *your specific codebase* (not just generic patterns) is what makes the difference between a toy and a production tool. The agentic workflows — where Copilot can plan, execute, verify, and self-correct — represent the state of the art in applied AI agents today.


## Business Translation

**For the C-Suite:** Developer talent is the #1 constraint in digital transformation. Copilot delivers a measurable **25-55% productivity gain** (validated by Microsoft/GitHub research across 1M+ developers). In financial terms: a 500-developer organization saves $15-30M annually in equivalent output — without hiring. More importantly, it reduces **time-to-market** for features, which directly impacts revenue capture. The strategic play isn't just efficiency — it's enabling your existing engineering team to tackle projects that were previously impossible given resource constraints.


---

📖 **[Read the original article](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
