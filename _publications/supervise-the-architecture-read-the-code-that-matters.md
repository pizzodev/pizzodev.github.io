---
layout: publication
title: "Supervise the architecture, read the code that matters"
date: 2026-12-11
category: AI
author: Andrea Gazzi
description: "Robert Martin says he barely reads code anymore. After using agents on real projects, I agree for most software and disagree where a regulator is watching."
---

I listened to Robert Martin on the Hangar DX podcast recently. He said he barely reads code anymore. He sits in a terminal with one agent, tells it what he wants, watches what it does, and keeps an eye on the architecture. He figures that humans are simply too slow at the code level to keep up with agents, so we should step back and supervise from higher up.

I agree with most of that. I also think he's talking from a position where nobody is going to audit him.

## Where he's right

Most code doesn't need a human reading it line by line. Martin keeps his agents in line with unit tests, a metric called CRAP that combines coverage and complexity, and mutation testing. My setup is different in the details, but the idea is the same. I run an architecture review step, I look at the code only at a high level, and I test the result by hand.

That review has paid off more than I expected. It found a component sitting in the wrong place, a few components that were complete clones of each other with no connection to anything, and one that was just dead code that nothing called. All of it passed the tests. Tests tell you the code does what it claims to do, they say nothing about whether the system still makes sense as a whole. Somebody has to look at that, and it's much easier to do from a diagram than from a diff.

## Where I part ways with him

Martin says himself that agents can't be responsible for anything, only humans can. I think that has a consequence he doesn't follow through on. In a heavily regulated domain, you are the one answering for that code. An agent wrote it, but your name is on the sign-off.

So for the parts of a system where a mistake is expensive, I still want to read the code. Not all of it, just the critical bits. Everything around those gets the automated treatment: architecture review, static analysis, linters, coverage. Then a person looks at the code that really matters. How much you read depends on how bad it would be to get it wrong.

"Stop reading code" is fine advice for a prototype or an internal tool. I wouldn't give it to someone whose software moves money.

## Writing is cheap now, so organizing it is hard

Martin's answer to the supervision problem is a live diagram of the system's structure, connected to his agent. I like it. But it only covers one part of what a team needs to keep under control.

LLMs write a lot, very fast. Requirements, specs, documentation, notes. Nobody can keep that organized by hand. If the pile gets messy, the agents lose context and the humans can't find anything, and then nobody is really supervising anything.

This hurts most when the business requirements are detailed and the use cases overlap. A change that looks local can break a flow somewhere else, and neither the agent nor a person skimming a diff will see it unless there's a clear picture of the requirements to check against.

What I want from a knowledge base is pretty simple. It should be short, accurate, easy to browse, and readable by people who aren't developers, so that someone from the business side can review it too. I don't think it's a place to dump whatever the agent produces. As code gets cheaper and harder to read, I suspect this is the thing humans end up owning and checking the most.

## What happens to teams

Martin thinks one person can now do the work of a team, and that we might end up with isolated developers who only talk through narrow interfaces. The host pushed back, arguing that shared understanding and arguing about architecture still matter a lot.

I land somewhere in the middle. Code ships so quickly now that two people working on the same feature step on each other almost immediately, so I've found it's often better to give a feature to one person and keep the boundaries clean. But the same speed means that if two people have different assumptions, the damage builds up in hours. So people end up working alone more, and also needing to talk more, mostly about the edges: contracts, requirements, decisions.

## Where I end up

For most of a system, watching the architecture is enough. Where the stakes are high, a human should still read the code that matters, with automated checks around it. And I think the hard part of working with AI in a team will turn out to be keeping the shared knowledge in good shape, more than getting the code written.

---

*Based on Robert C. Martin's conversation with Ankur Jain on the [Hangar DX podcast](https://www.youtube.com/watch?v=5kCISBJwoZo).*
