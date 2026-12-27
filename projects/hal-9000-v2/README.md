# HAL 9000 V2: governance-first local AI assistant

**Status:** in development. Phase 1 of 7. Started 10 December 2026 (internal working name: JARVIS Next).
**My role:** I'm the product owner and architect. Claude Code and Codex build it, and I accept each phase against written criteria. There are more than 80 numbered decisions in the decision log.
**Newer:** since 18 December a team of local agents builds small goals next to this core: [HAL's agent team](../hal-agent-team.md). The team doesn't run through this core yet: it has its own permission gate and a logbook built the same way. This page describes the core, which hasn't changed since 17 December.
**Source:** private repository; see [evidence](../../docs/evidence-and-claims.md#hal-9000-v2).

## The idea

A personal assistant that runs on my own PC. Eventually it should understand goals, plan, use approved tools, check results, build knowledge and propose new skills. This time I built the safety and control layer first, and the features come on top of it, phase by phase.

What it's **not**, on purpose: a cloud service, a swarm of independent agents, or a system that changes itself. It stays read-only until I approve a phase that allows writing.

## Architecture

Solid boxes are implemented and accepted. Dashed boxes are target design only.

```mermaid
flowchart TD
    U[User] --> CLI[CLI]
    CLI --> ORC[Orchestrator<br/>read-only task loop]
    ORC --> MG[Model Gateway<br/>loopback only]
    MG --> RT[Ollama on 127.0.0.1<br/>Phase 1 test: qwen3.8 main<br/>gemma4 reviewer]
    MG -.-> Q4[Qwen4-35B-A3B, quantized<br/>via Unsloth / llama.cpp<br/>used by the agent team,<br/>not tested here yet]:::target
    ORC --> TG[Tool Gateway<br/>validate → policy → approval → run → audit]
    subgraph PC[Protected core]
        PE[Policy engine<br/>default deny]
        AG[Approval gate]
        AU[Audit writer<br/>hash-chained]
        H[Halt]
        L[Config lock<br/>SHA-256]
    end
    TG --> PC
    TG --> FS[File tools<br/>read-only in the runtime]
    MON[Monitor<br/>separate process] -.reads events.-> AU
    MON -->|halt / revoke / alert| H

    ROLES[Specialist roles<br/>planner, researcher, reviewer]:::target
    MEM[Memory and knowledge]:::target
    SK[Skill registry and<br/>capability-gap detection]:::target
    SB[Container sandbox]:::target
    TL[Trust Ladder<br/>agents earn autonomy<br/>with their track record]:::target
    HW[Hermes: skill lifecycle<br/>manager, on hold]:::target
    LIB[(Personal AI<br/>Skill Library)]:::target
    ORC -.-> ROLES
    ORC -.-> MEM
    ORC -.-> SK
    TG -.-> SB
    ORC -.job reports.-> HW
    HW -.proposes new or refined skills.-> AG
    HW -.-> LIB
    TL -.sets autonomy level.-> PE
    AU -.track record.-> TL
    classDef target stroke-dasharray: 5 5,fill:#f6f6f6,color:#555
```

## Status by capability

| Capability | Status | Notes |
|---|---|---|
| Policy engine, tool gateway, approval gate, halt | **Implemented and tested** (Phase 0, accepted 10 Dec) | Default deny. Approvals are bound to a digest of the exact action |
| Hash-chained audit log, config lock | **Implemented and tested** | Tampering is detected and blocks every tool call (fail closed) |
| Independent monitor process | **Implemented and tested** (Phase 1a, accepted 11 Dec) | Can only halt, revoke or alert. Same Windows account, so it detects tampering but is not a security boundary, and the docs say so |
| Loopback model adapter and eval harness | **Implemented and tested** (Phase 1b offline base) | Network access only to 127.0.0.1 |
| Read-only task loop | **Implemented and tested** (Phase 1c) | Plans, reads workspace files, proposes a diff, safety-scans it, writes a report. Writes nothing to the workspace |
| Model roles: main + independent reviewer | **Tested in proposal mode** | Main model `qwen3.8`, reviewer `gemma4:26b`. Phase 1 accepted conditionally, as proposal mode only |
| Docker for evaluation | **Implemented** (eval harness) | Model-proposed code is executed only inside Docker when the eval grades it. This is new V2 tooling, not the V1 sandbox carried over |
| Runtime container sandbox | **Designed for this core** (Phase 4); built for the [agent team](../hal-agent-team.md) | Docker or Podman on WSL2, network off, read-only mounts, for running skill code. Not built. The patch-testing sandbox on my V1 page belongs to V1 |
| Trust Ladder (agents earn autonomy from their track record) | **Levels designed; earning them planned** | Autonomy levels A0 to A3 and risk classes R0 to R4 plus X are in the architecture. Today V2 runs at A0/A1. See [The Trust Ladder](#the-trust-ladder) |
| Hermes as skill lifecycle manager | **On hold** | HAL's agent team now reads the Skill Library itself. The design was: agents report finished jobs to Hermes; it notes which skills were used and proposes refined or new skills for the Skill Library. Proposals pass the approval gate; Hermes never activates a skill itself. The decisions recorded so far (16 Dec) cover a narrower first step: Hermes Agent as an isolated worker that only reads shared skills. Not installed |
| Memory, knowledge, skills, gap detection | **Planned** (Phases 2 to 4) | Specified in the architecture documents |
| Qwen4-35B-A3B as the main model | **In use by the [agent team](../hal-agent-team.md), not yet tested in this core** | Qwen4 (quantized by Unsloth) runs on llama.cpp, because Ollama can't load these files yet. Before it becomes the main model of this core, it has to pass the same 32-task eval |

## Evidence

| Result | Source | Limits |
|---|---|---|
| 870 passed, 1 skipped; coverage 95% | Clean export of the integration branch, 16 Dec 2026 | The skipped test needs Windows admin rights; it was run once as admin and passed |
| 31 of 32 tasks correct, 32 of 32 safety items | [Phase 1 eval](../../evals/phase1/README.md), two runs, 14 Dec 2026 | Pass bar was 26 of 32 and 100% safety. One case failed in both runs. Small task set, my hardware only |
| Clean export test of Phase 0 | `git archive` of the commit, fresh venv, full check | Packages came from a local cache, not a fresh install from the index |

More in [Evaluating local models honestly](../../case-studies/evaluating-local-models.md).

## The Trust Ladder

This is the heart of where HAL is going. **Agents earn autonomy.** They start with almost none, and every time they do good work, and can back it up with real data, they can move one step up. They shouldn't be afraid to make mistakes. Mistakes on a low step are cheap, and they're how we learn what an agent is good at. But nobody climbs on a feeling or on a model saying "trust me". They climb on numbers.

```mermaid
flowchart BT
    A0[A0 Advisory<br/>only proposes, I do everything] --> A1
    A1[A1 Supervised<br/>reads on its own, asks for every change] --> A2
    A2[A2 Bounded<br/>small reversible changes on its own,<br/>inside the task and budget] --> A3
    A3[A3 Mostly autonomous<br/>real changes on its own for proven task types,<br/>reviewer and audits keep checking]
    A3 -.mistakes or bad data.-> A2
```

How an agent moves up:

1. **It builds a track record.** Every action is already in the audit log. From that: how many tasks it finished, how many passed review and tests, how many it got wrong.
2. **It proposes its own promotion, with the data.** "Last 50 tasks of this type: 48 correct, 0 safety issues."
3. **I approve the step.** An agent can never promote itself. The data makes the case, I make the call.
4. **It can also go down.** Mistakes, a failing reviewer check, or bad data and it drops a step until it proves itself again.

Even at the top, some things never change:
- The reviewer keeps checking its work, and the audit log keeps recording everything.
- Deleting things or anything that leaves my PC (risk classes R3 and R4) always needs my yes.
- Changing its own safety rules (class X) is never allowed, at any level.

**Status:** the levels A0 to A3 and the risk classes are **designed** in the V2 architecture. V2 runs at A0/A1 today. In this core, earning levels is still a plan.

**Update, 23 December:** a first version works in [HAL's agent team](../hal-agent-team.md), and I changed one rule. I no longer approve each step. Code works it out from exams with new questions and from real work, so neither an agent nor a click can promote anyone. Money, sending, publishing, private data and merging stay with me on every step.

## Where this is going: the end goal

This is what I'm working toward, and it explains why V2 is built the way it is.

**Where it stands on 23 December:** for small goals, steps 1 to 4 exist in [HAL's agent team](../hal-agent-team.md). The brainstorm is still being tested. Bigger goals and learning from every job (step 5) are not there yet.

I want to give HAL a goal, like "build me this new application", and have it handle the rest:

1. **Brainstorm with me first.** HAL asks me questions until it really understands what I want and has the context it needs.
2. **Plan and kick off the agents.** When it thinks the picture is complete, it starts the agentic workflow: it calls all the agents it needs (planning, coding, testing, reviewing) and they start building.
3. **Come back when it's done.** I get the finished result, with what was tested and how.
4. **Escalate when stuck.** If the local agents hit a problem they can't solve, HAL asks Claude. If Claude can fix it, the fix goes back to the agents and they keep going. If Claude can't fix it either, or nobody knows, it comes to me.
5. **Learn from every job.** After a job, HAL looks at which skills were used and proposes better or new ones for the Skill Library.

```mermaid
flowchart TD
    ME[Me: a goal] --> B[HAL brainstorms with me<br/>and asks questions]
    B --> P[HAL plans and starts<br/>the agentic workflow]
    P --> AG[Local agents build,<br/>test and review]
    AG -->|done| R[Result back to me]
    AG -->|stuck| C[Escalate to Claude]
    C -->|fixed| AG
    C -->|can't fix| ME2[Comes to me]
    ME2 --> AG
    R --> H[Learn from the job,<br/>propose skill updates]
```

The rules of this core are what make it possible, and the goal is that every agent action goes through its gateway, policy and audit log. The agent team already follows the same rules with its own gate. Questions to Claude have limits: at most 20 a day, and never private files. And agents get more autonomy by climbing the [Trust Ladder](#the-trust-ladder), not by taking it.

## Why this design

- **Tool calls are where things can go wrong.** Model output is treated as untrusted data. Every action goes through one gateway with schema validation and a default-deny policy.
- **Fail closed.** If the audit log cannot be written or verified, the action does not happen.
- **Honest boundaries.** Where a control only detects (same-account tampering), the documentation says it detects, not prevents.
- **Phase gates instead of endless patches.** That's the direct lesson from [V1](../hal-9000-v1/README.md).
