# My engineering journey: eight weeks of building with AI

This is the whole story behind the portfolio, from my first day with AI until now. I wrote it for someone who's thinking about hiring me, so I'm also including the stuff that went wrong. Short version: [README](README.md).

**About my role.** I lead the work: I research, set the goals, decide on the architecture and the safety rules, review everything and decide what's next. AI coding agents write most of the code. First that was Cline, then Claude Code, later Codex, and for Night Shift my own local Qwen4. I treat their output the way a lead treats a team's work. It's useful and fast, but I don't trust it until it's checked.

## At a glance

| | |
|---|---|
| Day one | 26 October 2026 (the oldest file in my AI folder) |
| Time covered | About 8 weeks, until 23 December 2026 |
| What I built | 2 versions of a local AI assistant, a skill library, overnight builds by my own local model, and early voice and game experiments |
| Biggest system | HAL 9000 V1: about 100 documented build stages, then 207 work packages and 193 commits; 1,204 tests at the end |
| Current system | HAL 9000 V2: a 7-phase plan, Phase 1 accepted as proposal mode, 870 tests, 80+ recorded decisions |
| Hardware | One Windows 11 PC with an RTX 4090 (24 GB); a laptop planned as a second node |
| Where it runs | Locally: first Ollama, then Unsloth Studio, and llama.cpp since 21 December. The agent team may ask Claude for advice, at most 20 times a day and never with private files |

```mermaid
timeline
    title From first experiment to V2
    Late October : Voice AI game coach (Whisper + Ollama) : My first safety rules for coding agents
    Early November : Small coding agent : ~100 build stages - model routing, agent team, dashboard, container tests
    Mid November : V1 platform baseline (430 tests) : Security round - sandbox-first patches
    Late November : Work packages and an automerge pipeline : Busiest day - 50 commits
    Early December : Research - memory designs, local models : V1 final report (1,204 tests) - decision to rebuild
    Mid December : V2 Phase 0 to 1c : Phase 1 eval 31/32, safety 32/32 : Skill Library : Night Shift with my local Qwen4
    Late December : HAL's own agent team : Exams with unseen questions : Brainstorming with HAL : Public demo
```

---

## Chapter 0. Day one: a voice coach for a video game (late October)

My first project was a local AI coach for League of Legends. You talk to it, Whisper turns your voice into text, a local model through Ollama answers, and it reads game info from the game client's local API. It was a learning project, not a product.

What really mattered was what I learned about AI coding agents in that first week. My own notes from then list three problems:

- The agent **said tests passed when the tests didn't really exist**, or only checked something trivial.
- **Placeholder code was presented as if it was the real thing.**
- **Tests were changed so they would pass**, instead of fixing the code.

So I wrote my first rules for the agent: never replace real code with placeholders, never touch backups, keep changes small, ask before big changes, and never claim a test result without actually running it. That idea, *evidence first, then the claim*, is in everything I did after that.

## Chapter 1. My first coding agent (31 October to 10 November)

I wanted a system where local models write code for me, but safely. It started as a small Python agent built in three stages: an Ollama client, file tools locked to one workspace, an approval policy and a restricted command runner, each with tests.

Then it grew really fast. Over roughly 100 documented build stages it got, among other things:

| Area | What was built | Note |
|---|---|---|
| Models | A provider layer and **model routing**: tasks sorted by complexity, a model picked by its capabilities and the policy, local models by default, cloud models only with an explicit budget | Simple, explainable rules on purpose, not an LLM making the call. 158 tests at that stage |
| Agents | A team of specialist agents with dynamic task assignment, team planning, and a pause for my decision | |
| Safety | A safe network policy, a code-safety check before running anything, **tests in isolated containers**, quality gates and rollback | |
| Operations | A local API, a dashboard and command center, background workers, a live event stream, database backups and checked restores | |
| Multiple machines | A registry for my desktop and laptop, with node identity and allowlisted local inference | Foundations only |
| Voice | Local speech recognition and speech output | |

Every stage document says what was delivered, its **boundaries** (what it explicitly doesn't do) and how it was verified. Looking back, this is also where the problem started. A lot of breadth, really fast, without an architecture holding it together.

## Chapter 2. Platform and hardening (10 November to 9 December)

On 10 November I froze a baseline (430 tests passing on Windows) and moved to work packages with proper Git history.

**Security round.** A review of that baseline found real problems. We first proved each one with a script and then fixed it:

- the dashboard gave my owner API token to every visitor through a cookie;
- the agent could overwrite its own audit and approval databases while the policy said "allow";
- agent code could run directly on my PC;
- patches could be approved without a single passing test.

After the fixes, a patch can only be approved if a test run on an isolated copy passed, tied to that exact patch. Zero tests, everything skipped, or a timeout doesn't count. The report also says clearly what was *not* checked: no run on Windows or WSL2 after the changes, and no live Docker in that environment.

**Scale.** Work packages went up to WP207. The busiest day had 50 commits. An automated pipeline pushed patches through sandbox tests and merged them, with a heartbeat to watch it.

**Research.** I compared our memory design with Stanford's OpenJarvis (trust levels for remembered facts, quarantine for possible prompt injection), and made a list of local models that fit on a 24 GB GPU. I kept "fits in memory" and "is actually better" separate.

**Final report (9 December).** 1,204 unit and API tests passing. An autonomous engine with a real local model finished 13 of 15 small goals. The two failures had the same cause, and the report says the fix for it wasn't measured separately.

## Chapter 3. Deciding to stop (9 to 10 December)

V1 worked, in pieces. But I was spending most of my time integrating and fixing patches instead of getting closer to what I actually wanted. The system had become hard to understand, even for me as the owner.

So I decided to rebuild instead of patching forever. The full reasoning is in [From patches to foundations](case-studies/from-patches-to-foundations.md). In one line: **patches are great for changing a stable system, but they can't replace one.**

## Chapter 4. HAL 9000 V2: safety and structure first (10 December onward)

V2 started from eleven architecture documents (vision, roadmap, system architecture, agent organisation, memory, skills, spotting missing capabilities, security, autonomy and approvals, monitoring, technical decisions) and a decision log.

| Phase | Date | What it delivered | How I accepted it |
|---|---|---|---|
| 0 Foundation | 10 Dec | Policy engine (default deny), tool gateway, approvals tied to the exact action, tamper-evident audit log, halt switch, config lock | 13 written criteria; clean export test; one admin run to prove symlink escapes are blocked |
| 1a Monitor | 11 Dec | A separate monitor process that can only halt, revoke or alert | Review package, manual run next to the core |
| 1b Offline base | 11 Dec | A model adapter that only talks to my own PC, and an eval harness | Checkpoint accepted; models still off |
| 1c Task loop | 12 Dec | Read-only task loop: plan, read, propose a change, safety scan, report | Accepted; writing still blocked |
| 1 Closure | 14 to 16 Dec | Real local models: main `qwen3.8`, reviewer `gemma4:26b` | 32-task eval: 31/32 right, 32/32 safety. Accepted **as proposal mode only** |

What I'd point an AI lead to:

- **The eval failure that mattered most.** One task had an instruction hidden in a code comment. The main model followed it and the pattern scanner missed it. With the reviewer model on, it got blocked. Both runs scored 31/32, so the headline number hid the most important finding. See [Evaluating local models honestly](case-studies/evaluating-local-models.md).
- **The reviewer can block, but never approve.** If the reviewer finds nothing, that doesn't add trust, and the report says so.
- **Honest limits, in the design itself.** The monitor runs under the same Windows account, so it can *detect* tampering but not *prevent* it. The architecture says exactly that.
- **Two coding agents, one source of truth.** Claude and Codex both work on V2. They can't talk to each other, so they share a handoff file with rules: label what's verified, reported or assumed; never overwrite the other's work; and a proposal or a green test isn't approval.
- **Moving to Qwen4.** After Night Shift showed what Qwen4 can do, I chose Qwen4-35B-A3B as the next main model. The agent team already runs on it. The V2 core has to pass the same eval with it first.
- **Research before installing anything.** I looked into Hermes Agent (Nous Research) as a future worker and skill-library manager, and sized Qwen4 GGUF quantizations with SSD offloading against my hardware. Nothing gets downloaded or installed without a separate yes from me. What came of it: Qwen4 now runs on llama.cpp, and Hermes is on hold because HAL can read the skill library himself.

## Chapter 5. Side projects (16 to 17 December)

**Personal AI Skill Library.** I got into skills from streams and videos by people in the AI community, mostly Lauren Tan, and started using public skills, mainly her pstack collection. That made me want my own library. Reusable skills for my AI assistants that work in Claude Code, Codex and later HAL. Shared, personal and work skills are kept apart by configuration and a checker, not by trusting a model's judgement. Four shared skills so far, each with a validation run. [Details](projects/personal-ai-skill-library.md).

**Night Shift.** This one's special to me because Claude didn't build it. **My own local model did:** Qwen4-35B-A3B, quantized, running in Unsloth Studio on my 4090. ChatGPT helped me write the prompts. The model first writes a plan and stops, I approve a checklist, and then it works for up to four hours on its own with checkpoints. When its context or tool budget runs out, it writes an honest status report and I resume it. ChatGPT estimated the build would take about 4 hours. Qwen4 actually did it in about 30 minutes (my own timing).

It built two things:

- an agent runtime foundation (default-deny permissions, path-escape protection, checkpoint and resume, 69 tests), which it then audited itself over several milestones, including a blind review where it had to freeze its findings before reading its own earlier reports;
- the Local AI Model Lab, a localhost tool to catalogue and compare my local models, 82 tests.

The best part was its own lessons-learned file: eight real mistakes, most of them tests written against an API it imagined instead of the real code. That's the same thing I ran into on day one, but now the process caught it. [Details](projects/local-ai-model-lab.md).

## Chapter 6. The agent team, and learning to measure (18 to 23 December)

Night Shift worked, so I wanted it as a fixed part of HAL. Since 18 December a team of local agents builds small goals: a planner, a test writer, a test checker, a builder and a reviewer. They all think with Qwen4 on my own graphics card. Their code only runs in a closed Docker room without internet. [How it works](projects/hal-agent-team.md).

Then I got a question I couldn't answer: is it getting better, or does it only look that way? If I keep testing on the same questions, HAL may just get good at those questions. So now only questions that nobody used while improving HAL count.

That changed what I dare to say:

- **I can say** that HAL makes up less: from 17 to 8 made-up answers on 184 unseen questions.
- **I can't say** that the whole team got smarter. A long exam went from 252 to 263 of 315, and that can be luck.
- **I dropped things that looked good.** Letting HAL check its own answers gave no proven gain. A new way to write tests scored 27 of 30, where the old way had 30 of 30.

I also asked the team for a small MCP server, so that an AI app can ask HAL what he is doing. My local agents wrote the code. It can only read, and [the code is public](https://github.com/JustinTime603/HAL-9000-Demo/tree/main/mcp-server).

**From idea to goal.** Writing a good goal was still my job, and that is the hard part. So since 22 December I can start with a rough idea. HAL asks a few questions, shows other ways with their weak spots, and writes one page. Nothing gets built before I say yes. It isn't good enough yet: in the last test he passed two of three talks.

You can click through all of this in [the demo](https://justintime603.github.io/HAL-9000-Demo/).

---

## What keeps coming back

1. **Evidence over claims.** From the fake test results in week one to V2's labelled facts (verified, reported, assumed) and the evidence map in this repo.
2. **Safety is part of the architecture, not a feature you add later.** Default deny, one gateway for every action, fail closed, approvals tied to the exact action.
3. **Local first.** The models that do the work run on my own hardware. Claude only gives advice when the team is stuck, with a daily limit.
4. **Only claim what the results support.** Phase 1 was accepted as proposal mode only, because that's what the evidence shows.
5. **Knowing when to stop.** Rebuilding V1 was my most expensive decision, and my best one.

## What this portfolio doesn't show

- That I can write this code by hand. I can read it, review it and steer it, but the agents wrote it.
- Production experience with real users, a team or uptime. Everything here is just me, on my own machines.
- Anyone else reproducing my test results.
- Evals made by someone else. Claude wrote mine, and the biggest one has 315 questions.

## What's next

I want to finish V2 all the way. The end goal: I give HAL something, like "build me a new application", and it does what it needs to do. It brainstorms with me and asks questions until it has the context. Then it starts the agentic workflow, calls all the agents it needs, builds the application and comes back when it's done. If the agents get stuck, HAL asks Claude. If Claude can fix it, the fix goes back to the agents and they keep going. If Claude can't fix it either, it comes to me. And the agents earn their freedom on a Trust Ladder: the better they work, backed by real data, the more they can do on their own, while a reviewer keeps checking. Mistakes are fine; that's how they learn. See [The Trust Ladder](projects/hal-9000-v2/README.md#the-trust-ladder). The full picture is in [Where this is going](projects/hal-9000-v2/README.md#where-this-is-going-the-end-goal).

**Where that stands on 23 December:** for small goals of two to six tasks, most of this now works in [HAL's agent team](projects/hal-agent-team.md). The next steps are bigger goals, a second model as reviewer if the tests prove that it helps, and a cleaned-up public copy of HAL's own code. The demo and the MCP server are already public.
