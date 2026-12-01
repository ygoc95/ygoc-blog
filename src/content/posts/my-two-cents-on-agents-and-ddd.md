---
title: My Two Cents on Agents & DDD
description: Why DDD is still relevant.
date: 2026-12-01
tags: [agents, ddd, architecture, engineering]
draft: false
---

Agentic coding is on the verge of transforming software engineering. What started as a conversation with ChatGPT to get code snippets has evolved to the point that we implement our own layers of abstraction—harnesses.

I'm not going to delve into agents, vibe coding, etc. But I'm sure you know context management is a bottleneck in most medium to large projects. Even if you carefully create a plan with your agent, the moment you try to add new features or services, it evolves into a *"which component does what"* problem.

Developers can fall into a pitfall of thinking that this is a code or a model problem. There are many models that are more than capable of solving everything. However, one thing they rely on you for (and IMO will for a long time) is the context. They can't magically know your business requirements.

When you work on large-scale, multi-service environments, it's almost a necessity to take a step back and check and connect business flows with the subdomains you have. You want your agents to work on multiple services for your domain. Obviously, as time passes, you will be in need of a larger scale, which will lead to new services, APIs, and jobs. From the moment the first data enters your services, you will be forced to think about how your subdomains connect.

On a broad scale, code should come later. If your business requirements lead you to *"I want to create a user"*, you should also ask: *"What does user mean? What can it do? What properties can a customer have?"* — totally on business context, still no code.

DDD is still relevant because it presents the current situation your business flows in, but also leads the way for code to pinpoint code changes. When there are multiple services involved, agents can be confused. If your project has `user` on service A and the same data as `customer` on service B while being a part of the same bounded context, it silently increases complexity. The basic solution is to either unify the language within that context, or separate them into their own contexts with an anti-corruption layer. Now imagine this situation across multiple related tables and services—business couplings will start to become unmaintainable. Hence, your agents will either use a lot more tokens to understand context or, worse, commit incomplete or incorrect changes.

Agents yearn for well-set boundaries and proper context. So the terms **ubiquitous language** and **bounded contexts** will create the abstract borders for them to better create maintainable, scalable code.

> "How do we apply DDD in the age of agents?"

Just prompt your brain. In other words, think about your core domains, business contexts, and identify their boundaries. Lead the models yourself. Even if agents do all the big work, be in control. Let them do their magic while keeping them on a tight rein.
