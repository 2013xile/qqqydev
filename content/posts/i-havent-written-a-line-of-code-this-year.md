---
title: "I haven't written a line of code this year: what worked and what broke"
date: "2026-12-06T01:18:00+08:00"
categories:
  - "AI"
---

I haven't written a single line of code by hand this year.

Most days now, I describe what I want to build, sign off on a plan, and let a group of agents work through the issues in parallel. Plenty of days, I get everything done from my phone without opening my laptop.

Three months ago, we started building a platform to coordinate those agents. The first version took a week. Getting it to work reliably took another two months.

Writing code turned out to be the easy part. Here is what actually broke—and what we changed.

---

## How I got here

For the past few years, I worked on NocoBase, a no-code platform. This year, AI forced us to rethink the whole product. Our honest take was that traditional no-code platforms probably won't be widely needed anymore.

Three months ago, we started building NocoBase 3. The short version: every new application repeats the same plumbing—stack choices, auth, SSO, permissions, notifications, and approvals. Ask an AI to build those from scratch and it invents a different design every time. We wanted to stop agents from reinventing the plumbing every time they built an application.

Early on, we used NocoBase 3 to help Sungrow, a large multinational company, replace their legacy Excel-based workflows. Having agents write code made us much faster, yet as the system grew, incoming requests still swamped our tiny team.

So we threw together a simple ticket system. Their PMs filed tickets directly. Our agents picked them up, analyzed the requirements, and wrote the code, while humans only stepped in for final acceptance. That cut out the game of telephone between people and agents—and let agents work asynchronously, even while we slept.

That experiment made one thing obvious: a base framework isn't enough. Teams need a shared place to coordinate multiple agents from design and coding through preview, testing, and release. Inspired by Multica, we started building NocoBase Studio. Our goal from day one was to bootstrap it—to use Studio to build itself.

---

## "Burying my talent in yesterday," and a week of spinning fans

Sitting down to build Studio, I felt excited—and unexpectedly sad.

Right around then, a DeepSeek engineer published an essay that made the rounds: *I Had to Bury My Talent in Yesterday*. It hit close to home. I started coding as a kid, typing programs line by line out of textbooks, and always figured I'd keep writing code until I grew old. I hadn't expected that making software easier to build would make me miss writing it so much. The long nights hunting down a stubborn bug—and the rush when it finally clicks—are gone. For now, my background in architecture and system design still lets me steer the agents, though who knows how long even that lasts. The world moves on either way. All I can do is accept it and bury my talent in yesterday, too.

With that running through my head, I built v1 of Studio purely through vibe coding—on top of our own framework, talking directly to Claude Code.

Studio wasn't a trivial app. I spent the whole time checking what the agents produced, verifying details, and pulling them back when they drifted. For a full week I barely stopped. Claude Code kept around 10 sub-agents running in parallel, burning up to 2.5 billion tokens a day across all those sessions, and kept grinding while I slept. My first-gen Apple Silicon MacBook Pro sat pinned at 100% CPU the entire time. Its fans probably spun more in that one week than in the previous four years combined.

At the end of the week, I deployed v1 to our team server. With Claude Opus 5.5 doing the heavy lifting, how much of the system already worked after seven days was startling—before, this would have taken us months.

Actually using it every day was another story. The next two months went into fixing everything that broke.

---

## Dropping fixed workflows for a Lead Agent

In v1, I designed Studio like a conventional engineering tool where humans stay in control at every step. I built a configurable state machine so you could pick exactly which stages required a human to sign off.

In practice, that killed throughput. Agents constantly stalled waiting for someone to approve the next step. Put a human in the critical path and "parallel multi-agent work" falls apart—your concurrency drops to however many issues one person can babysit at once.

So we ripped out the fixed workflow and introduced a **Lead Agent**. Instead of hard-coded transitions, we steer the process with skills and prompts. The Lead Agent matches each step to whichever specialist agent is best suited for it:

1. The Lead Agent picks an agent to draft a technical plan.
2. Based on complexity, it decides whether the plan needs the issue owner's sign-off.
3. If not, it moves straight into implementation, followed by automated code review.
4. Once review passes, it posts a delivery report for final human acceptance.

To balance cost and quality, we route different stages to different models:

- **Design & code review:** GPT 6.2 Astra or Claude Opus 5.5
- **Implementation:** GPT 6.2 Sol
- **Frontend UI:** mostly Claude Opus 5.5

We also noticed that small jobs—fixing a minor bug or tweaking copy—don't need a full multi-stage pipeline. So we added skill-based custom workflows so lightweight tasks can take a shorter path.

---

## Handoff drift, and speeding up the toolchain

Once the team started trying Studio, the feedback was blunt: compared to running a local agent directly, tasks in Studio took longer, burned more tokens, and came out worse.

Two things were behind it.

**First, context fell apart across handoffs.** In Studio, the Lead Agent hands steps across multiple worker agents, which naturally bloats context. Early on, we summarized and compressed context at each handoff. On long-running issues, requirements drifted a little more every time they were paraphrased. Whenever a human dropped in a new instruction mid-task, the next agent would fixate on the latest comment and lose track of earlier constraints.

Three changes fixed most of this:

- Wake the Lead Agent less often so the worker agent can stay on the job uninterrupted.
- Stop summarizing at handoffs. Pass raw comment and attachment IDs and direct references—no paraphrasing, no editorializing.
- Maintain a **living spec** that tracks evolving requirements and gives incoming agents a single source of truth.

**Second, our own toolchain was slowing the loop down.** Autonomous agents live in a tight edit–build–lint–test cycle, and our checks were regularly hitting memory limits and dragging out every turn. Upgrading the base framework from TypeScript 6 to TypeScript 7 and swapping ESLint for Oxlint cut full-repo type-aware linting from 2–3 minutes down to about 5 seconds, and brought warm frontend typechecks down to ~1 second with under 1 GB of memory. That sped up every agent run and let each runner handle more concurrent issues.

---

## Multiple runners and disk exhaustion

Unlike tools like Multica, Studio lets different agents on different runner machines work on the same issue—and if one runner goes down, another can take over.

That flexibility came with two very practical operational headaches:

- **Runner affinity:** Even though an issue can fail over to another machine, we schedule its steps back onto the same runner whenever possible. Staying in the same working directory saves us from re-cloning the repo and reinstalling dependencies over and over.
- **`node_modules` eating the disk:** Because our framework is built on Node.js, per-issue dependency folders blow up fast. We put three guardrails in place: delete workspaces as soon as an issue finishes, periodically prune `node_modules` and other regenerable artifacts from idle directories, and enforce a free-space floor—once a runner hits the limit, it stops claiming new jobs before the disk fills up and takes the machine down.

---

## Going YOLO on permissions, isolating the environment

Early on, we locked down what agents were allowed to run. It backfired for the same reason fixed workflows did: agents kept pausing to ask for permission and never got up to speed.

Eventually we opened permissions up and let agents run in YOLO mode. Instead of gating commands in software, we moved safety to the infrastructure layer: runners live in isolated containers or VMs with strict inbound and outbound port restrictions. Agents get more freedom to operate, while we limit the blast radius at the infrastructure level.

---

## Performance, architecture, and test bloat

Today's models are good at getting features working. Performance and complex architecture are another story. During rapid early iteration you rarely notice; once you hit production and real data accumulates, all of it surfaces at once.

We kept running into the same patterns: querying inside a loop instead of batching, reusing one kitchen-sink endpoint that returns every field when a view only needs one, and stacking real-time WebSockets on top of fallback polling until request counts multiplied. Once features settled down, I went back and optimized almost every page, then wrote those lessons back into our base framework as skills.

We also added a Quality module to Studio to run post-hoc checks on projects and completed issues—covering security, performance, and permissions—to catch systemic issues that slip past feature work.

Automated tests became a headache of their own. Agents happily write plenty of tests, yet over time the suite turns into a black box. They regularly generate noisy, low-value checks—asserting static copy, or verifying that a deleted feature stays deleted. Some tests drag down CI; E2E suites get flaky. Every so often, we still have to step in and prune the test suite by hand.

---

## Where things stand today

Two months in, Studio is stable enough that I use it every day to build itself, and we're still refining it.

I used to think that once AI could write good enough code, most of the hard parts of software development would fade away. Instead, the bottlenecks just moved. Writing code got cheap. Coordinating work, preserving intent, managing complexity, and verifying that a system actually holds up in production did not.

I spend far less time typing code now, and no less time thinking about software.

And sometimes, I still miss the keyboard.
