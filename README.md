# AI Engineering Portfolio

Hi. I started working with AI on 26 October 2026. Since then I've been building my own local AI system, the kind of thing where AI agents plan, write code, review each other and get better over time, all running on my own PC.

I want to be upfront about one thing: **I didn't write most of this code myself.** Claude did most of it, and later Codex too. What I do is the rest: I research what's possible, decide what we're building and how, set the safety rules, review what comes back, and decide where to go next. Basically I lead the project and the AI is my dev team.

Everything on here links to the actual evidence, and I say how far it was tested. If something is only a plan, I say it's a plan.

## Try my demo

### [▶ Click here to open the demo](https://justintime603.github.io/HAL-9000-Demo/)

[![An idea going through HAL's factory. Click to open the demo.](media/hal-demo.gif)](https://justintime603.github.io/HAL-9000-Demo/)

Follow one small idea through HAL's factory, from the first talk to working code. It's a replay with made-up data, and it runs in your browser. [More about the demo](https://github.com/JustinTime603/HAL-9000-Demo).

## In one minute

| Project | What it is | Status | Evidence |
|---|---|---|---|
| [**HAL 9000 V1**](projects/hal-9000-v1/README.md) | My first big system. A local coding-agent platform: a planner, a writer, QA and security reviewers, tests in a Docker sandbox, and me approving every change | Done, historical (Oct to Dec 2026) | 1,204 unit/API tests reported; a local model finished 13 of 15 small goals on its own |
| [**HAL 9000 V2**](projects/hal-9000-v2/README.md) | The rebuild. This time safety and structure first, features after. Policy engine, tool gateway, tamper-evident audit log, separate monitor, read-only task loop | In development (Phase 1 of 7) | 870 tests passing; 31 of 32 eval tasks right, 32 of 32 safety checks |
| [**HAL's agent team**](projects/hal-agent-team.md) | The part of V2 that really builds: HAL talks a rough idea through with me, then local agents plan it, write tests, write code and review each other in a closed room. With exams and a working trust ladder. **[Open the demo](https://justintime603.github.io/HAL-9000-Demo/)** | In use by me (since 18 Dec) | Made-up answers from 17 to 8 on 184 unseen questions; about 2,000 automatic tests. [All results](https://github.com/JustinTime603/HAL-9000-Demo/blob/main/RESULTS.md) |
| [**Personal AI Skill Library**](projects/personal-ai-skill-library.md) | Reusable skills for my AI assistants, split into shared, personal and work, with a checker. HAL's agents can use them too | Early (4 skills) | Validator with tests; a validation run per skill |
| [**Night Shift + Local AI Model Lab**](projects/local-ai-model-lab.md) | An experiment: I let my own local model (Qwen4, quantized with Unsloth) build a project overnight on its own | Prototype | 82 tests; 18 of 18 end-to-end checks |

## Timeline

| Date | What happened |
|---|---|
| 26 Oct 2026 | Day one. The oldest file in my AI folder |
| 31 Oct | My first coding agent (HAL 9000 V1, small version) |
| 10 Nov | V1 turns into a full platform; big security round |
| 9 Dec | V1 final report: 1,204 tests, 207 work packages. I decide to rebuild |
| 10 Dec | HAL 9000 V2 foundation accepted |
| 16 Dec | V2 Phase 1 accepted; Skill Library started; first Night Shift with my local Qwen4 |
| 18 Dec | HAL's own agent team builds its first task |
| 21 Dec | Generated code runs in a closed Docker room; the team finishes a small MCP server |
| 22 Dec | HAL can brainstorm a rough idea into a goal (still being tested); exams with new questions; the trust ladder is worked out by code |
| 23 Dec | First long exam: 252 to 263 of 315, which isn't proof yet. The demo and the code of the MCP server go public |

So yeah, all of this is about eight weeks of work.

## Skills you can see here

| Skill | Where to see it |
|---|---|
| Agent architecture and system design | [V2 architecture](projects/hal-9000-v2/README.md#architecture), [V1 architecture](projects/hal-9000-v1/README.md#architecture-as-built-historical) |
| Safety and governance for AI agents (default deny, approvals, audit, fail closed) | [V2 status by capability](projects/hal-9000-v2/README.md#status-by-capability) |
| Designing evals and actually reading the results | [Evaluating local models honestly](case-studies/evaluating-local-models.md), [the full Phase 1 eval](evals/phase1/README.md), [HAL's results, with what isn't proven](https://github.com/JustinTime603/HAL-9000-Demo/blob/main/RESULTS.md) |
| Connecting AI apps to other systems (MCP) | [HAL's read-only MCP server, with code](https://github.com/JustinTime603/HAL-9000-Demo/tree/main/mcp-server) |
| Security testing of agents (prompt injection, path escapes, token leaks) | [V1 what worked](projects/hal-9000-v1/README.md#what-worked), [Phase 1 eval](case-studies/evaluating-local-models.md#results) |
| Running local LLMs (llama.cpp, Ollama, quantized GGUF models from Unsloth) | [HAL's agent team](projects/hal-agent-team.md#what-it-runs-on), [Night Shift](projects/local-ai-model-lab.md) |
| Directing AI coding agents (Claude Code, Codex, local models, handoffs between them) | [How I work](#how-i-work), [Night Shift](projects/local-ai-model-lab.md) |
| Making and defending design trade-offs | [Design decisions I'd defend live](docs/design-decisions.md) |
| Knowing when to stop and start over | [From patches to foundations](case-studies/from-patches-to-foundations.md) |

## The biggest lesson so far

With V1 I just kept adding stuff. Every time I learned something new was possible, it became a feature. There was never a real foundation underneath. After 200+ work packages I was spending more time fixing and merging patches than actually getting closer to what I wanted. So I stopped and started V2 from a written architecture, with phases and a decision log.

Patches aren't bad. They're great for changing something that's already stable. But they can't replace a foundation.

The full story: [From patches to foundations](case-studies/from-patches-to-foundations.md).

## How I work

```mermaid
flowchart LR
    R[Research] --> D[Discuss options<br/>with the AI]
    D --> X[Decide and<br/>write it down]
    X --> I[AI builds it]
    I --> E[Check it:<br/>tests, reviews, evals]
    E -->|good| G[Accept the phase /<br/>log the decision]
    E -->|not good| D
```

In V2 every decision gets a number (80+ so far), every phase has written criteria, and nothing counts as done until I accept it against those criteria. A green test run, or another model saying "looks good", is evidence. It's not proof.

The small goals of the agent team work differently: there code decides if a task is done, because the tests are frozen beforehand and a reviewer has to approve. I look at the result, not at every step.

## What's next

I can already give HAL a small goal: it brainstorms with me (new, and still being tested), runs the agents, asks Claude when it's stuck and only comes to me when nobody can fix it ([how that works](projects/hal-agent-team.md)). Next are bigger goals, like "build me a new app". Agents earn more freedom on a [Trust Ladder](projects/hal-9000-v2/README.md#the-trust-ladder): the better their work, backed by real data, the more they can do on their own, while a reviewer keeps checking. [The end goal](projects/hal-9000-v2/README.md#where-this-is-going-the-end-goal).

## Want to go deeper?

1. [Engineering journey](engineering-journey.md): the whole story from day one, chapter by chapter.
2. [HAL 9000 V2 architecture](projects/hal-9000-v2/README.md#architecture): what's actually built and what's still the plan.
3. [Evaluating local models honestly](case-studies/evaluating-local-models.md): the one failed test that taught me the most.
4. [Design decisions I'd defend live](docs/design-decisions.md): six choices, the alternatives, and why.
5. [HAL's agent team](projects/hal-agent-team.md): the newest part, and what the exams do and don't prove.
6. [Evidence and claims](docs/evidence-and-claims.md): where every number comes from, and its limits.

## Stack

Python 3.12/3.13 · pytest, hypothesis, ruff, mypy, uv · FastAPI · SQLite · llama.cpp · Ollama · Unsloth Studio · Docker · Windows 11 with an RTX 4090 (24 GB) · Claude Code, Codex, ChatGPT and local Qwen models

## What I'm not claiming

- I didn't write most of the code by hand.
- V2 isn't a fully autonomous agent (yet). The protected core only reads and proposes. The agent team does build on its own, but only small goals, in its own folders and in a closed room.
- All test results come from my own PC or from cloud containers, as noted per claim. Nobody else has reproduced them.
