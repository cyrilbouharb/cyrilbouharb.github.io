---
title: "Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong"
date: 2026-12-29
tags: ["Data & AI", "AI Agents"]
categories: ["analysis"]
source_url: "https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/"
description: "The co-creator of bcrypt talks about writing crypto code in Canada, the alleged birth of the hackathon, Google Safe Browsing, securing AI agents, cybersecurity EDM, and the forge.
The post Niels Provo"
---

There's been an important development in the **AI Agents** space that caught my attention, and I wanted to break it down — not just what was announced, but why it matters and how it fits into the bigger picture.

## What's New

In April 2026, Anthropic announced that its Mythos model had found a serious vulnerability in OpenBSD, the security-focused open source operating system. When Niels Provos heard about it, he did what any curious engineer would do: he downloaded theGit repoand started reading through old commit messages. There, from November 1998, washis own commitadding TCP selective and forward acknowledgements.

> A key vulnerability that they found with this great new Mythos model was something that I was responsible for. That is just crazy.— Niels Provos

A key vulnerability that they found with this great new Mythos model was something that I was responsible for. That is just crazy.

He hadn’t thought about that code in decades, and it’s easy to assume that old code is safe. The bug sat undiscovered for 27 years, but that didn't make it harmless. “If anybody knows about it, they can bring any of these machines down with just a packet,” he told me.

### Writing crypto code from across the border

Niels didn’t start out in computer science. “I thought physics was cool,” he said. Physics alone seemed a little boring, so he added mathematics, and he ended up volunteering as the sysadmin for the physics network. Computer science won out because of how quickly you could see results. “Very low bar to entry, very, very quick and easy gratification,” he said.

He chose the University of Michigan for his PhD for an unusual reason: it was close to Canada. At the time, the United States restricted the export of cryptography software, but code written in Canada could be shared with the whole world.

> We literally drove over the border. We sneaked into the labs of the University of Windsor, disconnected their lab computers to hook in our laptops, and then ended up coding in Canada to get the crypto stuff done.— Niels Provos

We literally drove over the border. We sneaked into the labs of the University of Windsor, disconnected their lab computers to hook in our laptops, and then ended up coding in Canada to get the crypto stuff done.

### The password problem that led to bcrypt

Even as an undergraduate, Niels was finding cracks in how systems handled passwords. Back then, a system called Yellow Pages let any student log in to any computer on the network. It also meant that anyone could typeypcat passwdand see the entire password database. The passwords were hashed, but with an algorithm that was showing its age.

Niels asked friends at universities across Germany to run the command and email him their password databases, to see how many he could crack. It turned out to be a lot. The administrators at those universities were not happy with him. “There was no hacking involved, but these commands readily gave up all the data,” he said.

While at Michigan, Niels designedbcryptwith David Mazières. The password hashing algorithm is built around a simple idea: as computers get faster, you should be able to make hashing slower.

> Every year the passwords that you thought last year were perfectly fine were twice as easy to guess as before. And so, with bcrypt every year you could just tune it.— Niels Provos


## Key Takeaways

1. In April 2026, Anthropic announced that its Mythos model had found a serious vulnerability in OpenBSD, the security-focused open source operating system.
2. A key vulnerability that they found with this great new Mythos model was something that I was responsible for.
3. He hadn’t thought about that code in decades, and it’s easy to assume that old code is safe.
4. Niels has spent his career in the arms race between the people breaking in and the people defending.
5. Niels didn’t start out in computer science.


## Why This Matters

Agentic AI is where the industry is heading. From code generation to customer service to data analysis, agents can handle multi-step workflows that previously required human intervention at every stage. This isn't just automation — it's a fundamentally new way of building software.

This development is particularly significant because it reflects the broader industry shift toward making AI more accessible, enterprise-ready, and integrated into existing workflows. For teams already invested in the Microsoft ecosystem, this is a clear signal of where the platform is heading.


## My Take

The technical frontier in AI agents right now is the **orchestration problem** — how do you reliably coordinate multiple specialized agents, each with different capabilities and knowledge, to solve complex tasks? The key architectural patterns emerging are: **handoff protocols** (A2A for cross-platform agent communication), **governance layers** (constraining agent actions within policy boundaries without killing autonomy), and **state management** (maintaining coherent context as work passes between agents). What I find most technically interesting is the convergence of **code-generating agents** (Copilot, Codex) with **tool-using agents** (function calling, MCP) — agents that can both write *and* execute code create a self-improving loop that's qualitatively different from static automation. The challenge is reliability: current agents succeed ~70-85% on complex tasks. Getting to 99%+ requires better evaluation frameworks, graceful degradation patterns, and human-in-the-loop checkpoints for high-stakes decisions.


## Business Translation

**For the C-Suite:** AI agents represent the next wave of operational leverage — not just automating tasks, but automating *judgment*. Early adopters are seeing **40-70% reduction in operational costs** for knowledge work (customer service, compliance review, data analysis). The strategic question isn't whether to adopt agents, but where to deploy them first for maximum ROI. The playbook: start with high-volume, medium-complexity workflows where errors are recoverable (customer inquiries, internal operations), then expand to higher-stakes domains as confidence grows. The organizations that build agent infrastructure now will have a 2-3 year head start when the technology matures.


---

📖 **[Read the original article](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/)** for the full details and official documentation.

*Written by Cyril Bou-Harb — Solution Engineer, Cloud & AI at Microsoft. Opinions and analysis are my own and do not represent Microsoft's official position.*
