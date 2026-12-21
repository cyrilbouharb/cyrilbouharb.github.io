---
title: "These are the Copilot skills GitHub employees use every day"
date: 2026-12-21
tags: ["Copilot", "GitHub Copilot", "GitHub", "Data & AI", "AI Agents"]
categories: ["analysis"]
source_url: "https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/"
description: "Five GitHub employees share how they work, what they automate, and how you can build a skill of your own.
The post These are the Copilot skills GitHub employees use every day appeared first on The Git"
---

There's been an important development in the **GitHub Copilot** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

You change one sentence in a snippet that other documentation pages reuse. Your pull request shows one changed file. Which documentation pages do you review to see the snippet in context?

Laura Coursen (@lecoursen), a technical writer at GitHub, built a Copilot skill to find and open the pages she needs to check. Laura still does the review.

I like the line Laura drew. She handed off the setup and kept the judgment. Try asking yourself:What do I want Copilot to get ready for me?

Anagent skillis a folder with aSKILL.mdfile that tells Copilot when and how to do a task. You can share that folder with a teammate, review changes in a pull request and improve the instructions together.

### Try your first skill in the GitHub Copilot app

First, teach Copilot to tell articles from shared snippets by looking at their file paths. You don’t need the GitHub Docs repository or any of the example files. Copilot will classify the names you give it.

Download the GitHub Copilot appand sign in. Start a local session in a repository you trust.

### 1. Write the instructions

Ask Copilot to create.github/skills/sort-docs/SKILL.mdin this session using the text below. Review the file in Changes.

```
.github/skills/sort-docs/SKILL.md
```

```
--- 
name: sort-docs 
description: Classify a list of documentation paths before a review. 
--- 
Use only the paths supplied in the prompt. Don't use tools. 
Print one line per path, in order: label, colon, space, path. 
Use these labels: 
- Article for .md paths under content/ 
- Shared snippet for .md paths under data/reusables/ 
- Check manually for everything else
```

```
--- 
name: sort-docs 
description: Classify a list of documentation paths before a review. 
--- 
Use only the paths supplied in the prompt. Don't use tools. 
Print one line per path, in order: label, colon, space, path. 
Use these labels: 
- Article for .md paths under content/ 
- Shared snippet for .md paths under data/reusables/ 
- Check manually for everything else
```


## Key Takeaways

1. You change one sentence in a snippet that other documentation pages reuse.
2. Laura Coursen (@lecoursen), a technical writer at GitHub, built a Copilot skill to find and open the pages she needs to check.
3. Anagent skillis a folder with aSKILL.mdfile that tells Copilot when and how to do a task.
4. First, teach Copilot to tell articles from shared snippets by looking at their file paths.
5. Download the GitHub Copilot appand sign in.


## Why This Matters

Developer productivity is one of the highest-ROI applications of AI today. Copilot is proving that AI can augment — not replace — human expertise, making experienced developers more productive and helping newcomers ramp up faster.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

The technical evolution of Copilot is fascinating from an AI systems perspective. We've moved from **completion-based assistance** (predict the next line) to **agent-mode** (understand the intent, decompose the problem, execute multi-file changes, run tests, iterate on failures). This is a fundamental architectural shift — from a stateless token predictor to a stateful reasoning agent with tool use. What's technically impressive is the context management: Copilot now maintains a working memory of your entire codebase, open issues, PR history, and team conventions. The retrieval augmentation layer that grounds suggestions in *your specific codebase* (not just generic patterns) is what makes the difference between a toy and a production tool. The agentic workflows — where Copilot can plan, execute, verify, and self-correct — represent the state of the art in applied AI agents today.


## Business Translation

**For the C-Suite:** Developer talent is the #1 constraint in digital transformation. Copilot delivers a measurable **25-55% productivity gain** (validated by Microsoft/GitHub research across 1M+ developers). In financial terms: a 500-developer organization saves $15-30M annually in equivalent output — without hiring. More importantly, it reduces **time-to-market** for features, which directly impacts revenue capture. The strategic play isn't just efficiency — it's enabling your existing engineering team to tackle projects that were previously impossible given resource constraints.


---

📖 **[Read the original article](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
