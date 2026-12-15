---
title: A Paradigm Shift, Fast and Slow
description: At lunch I said we should review outcomes, not code. A colleague pushed back hard. It made me realize where I am, and where I think we all are.
slug: a-paradigm-shift-fast-and-slow
date: 15/12/2026
img: img/a-paradigm-shift-fast-and-slow.webp
alt: A cartoon orchestra in a grand opera house playing a laptop cello, a tuba of tangled cables and a computer-monitor piano
width: 1184
height: 672
---

Today at lunch I had a discussion with some colleagues about AI agents. I was sharing some of my thoughts from [AI Engineering Summit Tokyo 2026](https://ai-engineering-summit-tokyo.findy-tools.io/2026-winter/en), which I went to the day before.

I talked about the idea of **Outcome Review** rather than Code Review. That looking at every line of code is now in the past. That we need to focus on a higher level, and measure the outcome of each change rather than whether the code is well written.

One of my colleagues pushed back, vigorously. That is not how a programmer should be, he said. We as programmers need to care about the code, and LLMs can't write good code.

It stayed with me after lunch. Not long ago, I would have said exactly the same thing.

tl;dr: **We are in the middle of a paradigm shift. It is not breaking news. But it is a personal realization.**

# Outcome Review

![A cartoon tube factory with conveyor belts everywhere; a robot inspects what comes out of a tube with a magnifying glass while a cat on a ladder watches it through binoculars](img/a-paradigm-shift-fast-and-slow-outcome.webp)

The idea came from Vercel's talk at the summit, [Building Self-Evolving Apps and Agents](https://gamma.app/docs/When-our-agents-build-our-agents-Findy-AI-Engineering-Summit-0mt8lgx0zwacsre) by Lindsey Simon, VP of Engineering at Vercel.

This is how I work on a feature these days:

1. I analyze the problem, with the help of Claude.
2. I let Claude build it.
3. I ask Claude to walk me through the change, so I can click around and test it myself.
4. I take a quick look at the code and ask some follow-up questions.
5. I put it up for review from my colleagues.

To me, that is Outcome Review rather than Code Review. The code is still the fundamental artifact, but it is not my main focus. It's a slight shift in where my attention goes.

I don't care about semicolons, lint rules or variable naming. I still care about code structure, architecture and packages.

# The Code Still Matters

![A horrified developer in an Italian restaurant facing a towering plate of spaghetti full of keyboard keys and chips, a proud chef kissing his fingers](img/a-paradigm-shift-fast-and-slow-spaghetti.webp)

The code is still important. AI agents can create tech debt. They can break things that only show up further down the line.

That is why I still look at the structure, the architecture and the packages. But not at every line.

# How I Got Convinced

![A grumpy man with crossed arms glaring at a robot magician whose top hat produces a glowing smartphone app](img/a-paradigm-shift-fast-and-slow-convinced.webp)

I know I sound like a believer now. I wasn't. I struggled with this, and I resisted.

The coding agents of late 2025 were pretty good. But they made mistakes, and they could not handle large and diverse prompts.

Then they improved, rapidly, all through 2026. First they became better at coding than the average programmer, which means better than me. Now they are better than most programmers. You can throw any thoughts and ideas at them and they handle it. They push back, give counterarguments and correct you.

So I changed, slowly. I was so skeptical. And now I am a believer.

# Fast and Slow

![Agents in black suits and sunglasses rush past at superhuman speed, some running up the walls, around a confused office guy in a cardigan holding a coffee and a laptop](img/a-paradigm-shift-fast-and-slow-fast-slow.webp)

There really is a paradigm shift going on right now. It is happening fast, but also slow.

Fast in the sense that every month a new, more intelligent model comes out, a new capability lets AI do more, and companies embrace these tools at a rapid speed.

Slow in the sense that it takes time for people to embrace this new world. I know, because it took time for me.

We are all on our own journey. A recent episode of the Machine Gods podcast, [The 5 Stages of AI Grief](https://www.npr.org/2026/12/04/nx-s1-6064131/the-5-stages-of-ai-grief), puts it as the five stages of grief: denial, anger, bargaining, depression and acceptance. We are all grieving what we are losing, coping with the change, and slowly accepting and adapting to the new reality.

# The New Problems

![A frazzled many-armed conductor waving batons at a chaotic band of little robots, a hooded figure sneaking in from the side, a giant coin meter spinning above](img/a-paradigm-shift-fast-and-slow-ensemble.webp)

Where I am on my own journey, I am trying to learn what the new problems are.

I have accepted that an AI can now write better code than me. That it can complete a ticket faster than me. That it can read and understand more of the communication that happens all around me than I can.

What is left for me is to orchestrate. I am the conductor, and the AI agents are the ensemble. The challenge is to make sure the agents stay in tune.

In practice, that means setting up the right monitors. Vercel laid this out well in [their talk](https://gamma.app/docs/When-our-agents-build-our-agents-Findy-AI-Engineering-Summit-0mt8lgx0zwacsre), comparing the signals of a web app with the signals of an agent. For a web app you watch things like errors and latency. For an agent you have to care about token cost, turns, tool failures, and so on. And you always work to improve the accuracy, measured on how your product or service actually works.

Then there is steering: what context the agents get, what capabilities they have, and how to keep them secure when anything they read can try to give them instructions ([prompt injection](https://simonwillison.net/tags/prompt-injection/)).

As developers, we have always worried about the code: design patterns, naming, semicolons. Those problems are still here. But a new set of problems has arrived, and that is where I choose to put my attention.
