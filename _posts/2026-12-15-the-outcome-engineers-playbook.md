---
layout: post
title: "The Outcome Engineer's Playbook"
date: 2026-12-15
description: "Five moves for engineers and leads making the shift from shipping code to owning outcomes: get context firsthand, expand into a DRI, organize around feature slices, instrument outcomes, and write tests that let you rewrite anything."
---

On a Monday a few weeks ago my team's board had eleven tickets in the ready column. One of the engineers on my team didn't pick one up. Instead, he spent the morning in the support queue reading the threads behind them. Three of the tickets were the same complaint, filed by three people in three different words: customers couldn't tell whether an import had finished. Two more were workarounds for the same confusion.

By Friday he had shipped one pull request, a clear status on the import screen, and it closed five tickets. That pull request was progress, and it was what got deployed to customers. In the past, we would have put a support person on the customer, support would have passed the issue to the PM, and the PM would have handed it to engineering. The import confusion would normally have traveled that chain, losing a little context at each hop and taking weeks to come back as a fix. This time the engineer went to the source himself and shipped the fix in a week.

Code has gotten cheap. Any computer can produce it, and produce it well, so the scarce skill is deciding what should exist. Engineers are well placed for that because they know what the system can do cheaply, and I expect them to become the most in-demand role. Getting there takes a change in how you work and in how the team is set up. I break it into five moves.

<figure>
  <img src="{{ '/assets/diagrams/outcomes-variant-c/five-moves.svg' | relative_url }}" alt="Five moves in a row: get context firsthand, expand past your layer, organize around feature slices, instrument outcomes and system health, and write tests so you can rewrite freely. A feedback arrow runs from move 5 back to move 1.">
  <figcaption>Two moves are yours, one belongs to leads, and two live in the system. The outcomes send you back to the start.</figcaption>
</figure>

## Move 1: Go get the context firsthand

Leave the editor on purpose. Book time with the product manager, sit with a designer, listen to support calls, ask marketing what people say about the product, and join customer calls whenever you can. Each of them holds a piece of the problem that never makes it into a spec: how the business makes money, why a customer churns, what the angry tickets have in common.

This may mean fewer pull requests in a given week, but the ones you do open still matter, because a merged pull request is what gets deployed and reaches customers. The point is which pull requests you ship. Going firsthand means the problem reaches you with more of its context intact, so fewer pull requests go into building the wrong thing. That import week is the proof I keep coming back to: one pull request, aimed at what customers actually needed.

How you talk decides what you learn, so treat it as a skill. Whatever you understand ends up in the instructions you give the models writing the code, and bad context gets built very efficiently. Be curt, treat support as an interruption, or make a customer feel foolish, and people stop telling you the detail that matters. Bias costs you too. Ask what people actually do, let them finish, and write down what they said rather than what you expected.

<figure>
  <img src="{{ '/assets/diagrams/outcomes-variant-c/context-map.svg' | relative_url }}" alt="Three columns read left to right: context, decisions, output. Product manager, designer, users, support, and marketing join into one arrow that flows into the engineer, who turns context into decisions. From the engineer, one arrow leads to the output, the code it writes, which is only as good as the context. A dashed arrow drops from the engineer to a warning: if the engineer is curt or biased, people stop telling them things.">
  <figcaption>Five sources of context, one person turning it into decisions. The machine only builds what that person understood.</figcaption>
</figure>

Product managers change in this setup too. Their job moves closer to the customer, on calls all the time, because every conversation is critical and the product succeeds or fails with its customers. A PM who works that way feeds you real problems instead of a queue of secondhand requests, which makes move 1 much cheaper.

## Move 2: Expand past your layer into a DRI

The role this playbook builds has a few names. Nowadays it's called software engineer; some people call it the directly responsible individual, or DRI, and others the forward-deployed engineer, or FDE. We used to call it a generalist. An FDE is an engineer embedded directly with customers to see the real problem firsthand and ship the working fix. Palantir popularized the model, and many AI-native companies now rely on it. That's close to what this move asks of you. It's the role I think will be critical, and the traditional backend engineer and frontend engineer will matter less.

Start in whatever lane you're in. Then expand deliberately: if you're on the backend, take the frontend half of the next feature, sit in on the analytics review, own a customer escalation from start to finish. The job will push you to expand anyway. If you don't build that flexibility, you won't do well.

The pushback I hear most is about depth. Somebody has to know the database internals or the rendering performance, and a generalist spread thin won't. I agree depth still matters, which is why I say start in a lane. But depth in one layer doesn't own an outcome. The DRI owns it and pulls in deep knowledge when a problem needs it, and non-functional tests keep that knowledge in the code so the next rewrite doesn't lose it.

## Move 3: Reorganize around feature slices

Managers and leads, this one is mostly yours. A functional team, where product, design, backend, and frontend each own a stage, puts a handoff at every step and leaves the outcome with nobody. A feature team is a team that owns a slice of the product and the outcome of that slice from start to finish.

On a feature team the engineer works with product, design, support, and marketing to get what they need, and nobody has to unblock them first. Because they understand feasibility, cost, and implementation and have learned the business side, they decide what to build and why. They also share the success when the feature works and the failure when it doesn't, and that stake is what keeps the decisions honest.

Before the last two moves, here's the quick diagnostic I run on a team. Each row is a symptom I've learned to look for and the smallest step that starts fixing it.

| Symptom on your team | Move | First step this week |
| --- | --- | --- |
| Engineers hear about customer pain only through tickets | 1. Context firsthand | Each engineer joins one customer or support call |
| "That's a frontend thing" stalls a feature | 2. DRI | Give one engineer a feature across both layers |
| Every feature waits on a product or design handoff | 3. Feature slices | Name one owner per slice, with PM and design beside them |
| Nobody can say whether last month's launch got used | 4. Outcome metrics | Add a usage event and a funnel for that feature |
| Refactors keep getting postponed as too risky | 5. Tests | Write one functional and one non-functional test for the riskiest path |

## Move 4: Instrument product outcomes alongside system health

Most teams already watch the non-functional metrics, how the system runs: performance, cost, complexity, response time, error rate. Keep that. Those numbers would have told me if the import status made the screen slower or more expensive. They couldn't tell me whether customers stopped wondering if their import had finished.

So instrument the functional metrics too, the product outcomes: funnels that show where customers drop off, usage tracked per feature, anything measurable that can live in code. For the import screen, that means counting how often people start an import and how often they come back just to check on it. Once both kinds of signal exist, agents can read them and make decisions alongside the people on the team.

<figure>
  <img src="{{ '/assets/diagrams/outcomes-variant-c/two-dashboards.svg' | relative_url }}" alt="Left: non-functional metrics, latency, cost, complexity, and error rate. Right: functional metrics, a funnel from visit to start to finish and usage per feature. Both feed decisions made by people and agents from the same signals.">
  <figcaption>Non-functional metrics say how the system runs. Functional metrics say whether it worked. Decisions need both.</figcaption>
</figure>

## Move 5: Write tests that let you rewrite anything

Write the outcome down as tests in code. Functional tests check that the system does what the product needs, such as an import showing its status from start to finish. Non-functional tests check how it does it: response time, cost, behavior under load. Together they describe the outcome in a form a machine can check.

Once a system is fully testable this way, it can change endlessly. You can refactor it, swap the implementation, or let an agent rewrite whole parts of it, and the tests tell you whether the product still does its job. If the tests are good enough, you could even rewrite the whole thing in Rust.

Run all five and the job changes shape. You still ship pull requests, and they still show progress, but more of them land on a problem customers actually have, because you spend part of the week with the people who hold the context and own a slice instead of a layer. And the code you deploy can be replaced whenever the business needs it to, because the outcome is measured and the tests say whether it still holds.
