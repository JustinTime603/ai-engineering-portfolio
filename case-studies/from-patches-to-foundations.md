# Case study: from patches to foundations

**Projects:** HAL 9000 V1 → HAL 9000 V2 · **Period:** October to December 2026

## Starting point

I started V1 while I was still figuring out what local models and coding agents could even do. Every time I found out something was possible, it became a feature. Claude built it; I directed, reviewed and decided.

## What happened

| Date | Event |
|---|---|
| 26 Oct | Day one: oldest file in my AI folder |
| 31 Oct | Compact coding agent: Ollama client, confined file tools, approval policy, restricted command runner |
| 10 Nov | Larger platform baseline: 430 tests passing |
| 10 Nov | Security milestone: sandbox-first patch testing, three real security bugs fixed |
| Nov to Dec | Work packages up to WP207: dashboard, autonomous engine, voice, run queue, automated merge pipeline |
| 9 Dec | Final report: 1,204 tests passing, 13 of 15 small goals completed by a local model |
| 10 Dec | V2 Phase 0 starts from a written architecture |

The ideas in V1 were good: sandbox tests, separate QA and security reviews, a protected core, me approving changes. The problem was how the work was shaped. More than 200 work packages, a lot of them going through a patch-and-merge pipeline, meant most of my time went into integrating and fixing instead of building the system I actually wanted. And it got hard to understand how it all fit together.

## The decision

Stop adding patches and rebuild. Not because patches are bad. They're the right tool for controlled changes to a stable system. But there was no stable system underneath to change.

## What V2 does differently

| V1 | V2 |
|---|---|
| Features first, safety added along the way | Safety core first (policy, gateway, audit, halt, monitor), capability after |
| Work packages and patches | Seven phases, each with written acceptance criteria and my explicit acceptance |
| Decisions in chat history | A numbered decision log (80+ entries) and open-question list |
| A second model's review as a gate | A second model can block but never approve; "found nothing" adds no trust |
| Test counts as the headline | Evals with an all-or-nothing safety bar, failures read individually |
| One AI assistant | Claude and Codex both work on it, coordinated through a shared handoff file |

## Cost of the change

V2 is slower to show features. After a week it reads files and proposes changes, while V1 had a dashboard, voice and an autonomous engine. I'm fine with that. What V2 does, I can explain and trust.

**Update, 23 December:** since 18 December a [team of agents](../projects/hal-agent-team.md) builds small goals next to this core. It grew fast, so I watch for my V1 mistake: a change only goes in after the full test run, and "better" has to come from an exam with new questions.

## What I'd tell a team

Experimenting is the right way to find out what's possible. But once you know what you want to build, write the architecture down before the next feature, and make "accepted" actually mean something.
