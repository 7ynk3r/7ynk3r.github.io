---
layout: post
title: "Treat Agents as Members of Your Team"
date: 2026-12-21
description: "Give each agent its own identity and put it in the development funnel you already have, where tickets from any source are tracked in one place, humans and agents work them as teammates, and the output can be a pull request, a doc, or a customer follow-up."
---

I've spent a good part of the last few months talking about how to bring agents into our work, some with my own team about how to better automate our systems, and some with other teams about how they plan to approach and solve their problems. What kept coming up surprised me. More than once, a team working out how to use agents ended up planning a funnel parallel to the one engineering already has, recreating artifacts and state for things that already exist.

Sometimes that meant another place to keep the list of things to do. Sometimes it meant a new dashboard to unify tasks in one place, when we already have Jira boards for that. Either way, engineers and everyone else ended up checking two dashboards, and the new one didn't have the actions or flexibility of the boards we already use. The agents were producing real pull requests, and those pull requests were getting deployed. Nobody was doing anything wrong. The trouble was that their work lived in a second funnel that copied pieces of the first one, and copies drift.

## Why a parallel funnel breaks

A parallel automation funnel starts as a convenience. Someone gives the agents a queue of their own, a place to drop results, and a review step tuned for machine output. For a week it looks tidy.

Then the gaps start to show. A bug comes in through Jira, and somebody has to retype it into the automation queue. An agent finishes something, and somebody has to carry the result back to the board so the team can see it. Two places track status, so planning turns into matching one list against the other. When an agent's change breaks something, nobody can say from the board who did it or who owns the fix. And because the second funnel has its own review, the standards quietly split into what we expect from people and what we let agents get away with.

<figure>
  <img src="{{ '/assets/diagrams/agents-as-users/a-shared-vs-parallel.svg' | relative_url }}" alt="Two panels. On the left, a parallel funnel: your development funnel sits above a separate automation funnel, and the dashed arrow between them is crossed out as breaking at the handoff, leading to problems piling up with nobody owning the agent's work. On the right, one shared funnel: PMs, support, engineers, and agents all file tickets onto one ticket board where engineers and agents work as teammates. Handoffs by reassignment go agent to agent, agent to human, human to agent, and human to human. The outputs are whatever the task needs: a pull request, a doc, a customer follow-up, or a config or ops change.">
  <figcaption>A second funnel breaks where it meets the first. In one funnel, anyone can file a ticket, humans and agents hand work to each other, and the output fits the task.</figcaption>
</figure>

## Tickets are where tasks live

A ticket is a tool for keeping track of a task, and it doesn't matter who created it. A PM files one for a feature, support files one for a customer complaint, an engineer files one for a cleanup he noticed, and an agent can file one too. All of those land in the same place, and that is what makes the board useful: one list of what needs doing, whoever asked for it.

## Give the agent an identity

The fix is to treat the agent as a user of the system you already have, rather than a system bolted onto the side. Give it an identity the way you would for a new engineer joining on Monday.

That means a Jira account that tickets can be assigned to and that people can tag in a comment. A Slack account people can message, and that the agent can post as, so its questions and updates show up under its own name. An email address it can receive mail at, for the reports that still arrive that way. And resource access granted the same way it is granted to anyone else, through the same requests and the same approvals.

Once the agent is a user, the tools you already run cover the rest. Because it has an identity, you can give it a token budget, so its spend belongs to someone instead of disappearing into a shared key. It can be listed in code ownership, so the parts of the codebase it looks after are written down next to the people who look after theirs.

<figure>
  <img src="{{ '/assets/diagrams/agents-as-users/a-agent-identity.svg' | relative_url }}" alt="The agent's identity sits in the center, connected to a Jira account, a Slack account, an email address, resource access granted like any user, a token budget, and code ownership. An arrow drops to a box showing that it hands tickets to teammates by reassignment: agent to agent, agent to human, human to agent, and human to human.">
  <figcaption>One identity carries the agent's accounts, access, budget, and ownership. With it, the agent hands tickets to teammates the way anyone does.</figcaption>
</figure>

## Every team owns its agents

Identity also settles who is responsible. Platform, product, infra, and the app owners can each own their own agents, with their own adoption pace and their own permissions. The platform team might let its agent open pull requests across shared libraries. An app owner might give its agent code ownership of one service and nothing else. Infra might keep its agent away from email entirely. None of that needs a central automation platform to arbitrate, because permissions already work per user.

Teams don't adopt agents at the same speed. A single central setup built for the team furthest ahead pushes cautious teams faster than they want to go, and one built for the cautious teams holds the others back. When each team owns its own agents, every team can move at its own pace inside the same funnel.

## Teammates who hand work to each other

With agents as users, humans and agents work the same tickets as teammates. Different agents take care of different kinds of tasks, the same way different people do. A ticket can start with one agent, move to another agent that knows that part of the system, and end with an engineer who talks to the customer. Each of those moves is a reassignment, and it works in every direction: agent to agent, agent to human, human to agent, and human to human.

The output depends on the task. For engineering work it is often a pull request, and that pull request is how the progress shows up and what gets deployed, so it goes through the same review as anyone else's. Other tickets end in a doc, a follow-up with a customer, or a config change. The ticket records that the task got done, whatever form the result took.

## When to question the funnel itself

Only once humans are fully out of the loop should you ask whether the funnel itself, Jira or whatever you use, still earns its place. I suspect tickets will stay even then. Tickets are where humans interact with the work, and the work isn't only code: an incident to investigate, a customer issue to untangle, a migration to schedule. People will still want to see it, pick it up, and hand it on.

So treat your agents as members of your team. Give each agent an identity, put it in the funnel you already have, and let humans and agents hand work to each other as teammates.
