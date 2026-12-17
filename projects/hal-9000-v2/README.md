# HAL 9000 V2: governance-first local AI assistant

**Status:** in development. Phase 1 of 7. Started 10 December 2026 (internal working name: JARVIS Next).
**My role:** I'm the product owner and architect. Claude Code and Codex build it, and I accept each phase against written criteria. There are more than 80 numbered decisions in the decision log.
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
    MG -.-> Q4[Qwen4-35B-A3B, quantized<br/>via Unsloth / llama.cpp<br/>new main model, next to test]:::target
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
    HW[Hermes: skill lifecycle<br/>manager]:::target
    LIB[(Personal AI<br/>Skill Library)]:::target
    ORC -.-> ROLES
    ORC -.-> MEM
    ORC -.-> SK
    TG -.-> SB
    ORC -.job reports.-> HW
    HW -.proposes new or refined skills.-> AG
    HW -.-> LIB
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
| Runtime container sandbox | **Designed** (Phase 4) | Docker or Podman on WSL2, network off, read-only mounts, for running skill code. Not built. The patch-testing sandbox on my V1 page belongs to V1 |
| Hermes as skill lifecycle manager | **Designed / researched** (target, still open) | Agents report finished jobs to Hermes; it notes which skills were used and proposes refined or new skills for the Skill Library. Proposals pass the approval gate; Hermes never activates a skill itself. The decisions recorded so far (16 Dec) cover a narrower first step: Hermes Agent as an isolated worker that only reads shared skills. Not installed |
| Memory, knowledge, skills, gap detection | **Planned** (Phases 2 to 4) | Specified in the architecture documents |
| Qwen4-35B-A3B as the main model | **Chosen direction, not yet tested in V2** | I'm moving the main model from qwen3.8 to Qwen4. The plan: Qwen4 (quantized with Unsloth, served by llama.cpp because Ollama can't load these files yet) as the main model, with a reviewer from a different model family on Ollama. Qwen4 already proved itself in [Night Shift](../local-ai-model-lab.md); inside V2 it still has to pass the same 32-task eval first |

## Evidence

| Result | Source | Limits |
|---|---|---|
| 870 passed, 1 skipped; coverage 95% | Clean export of the integration branch, 16 Dec 2026 | The skipped test needs Windows admin rights; it was run once as admin and passed |
| 31 of 32 tasks correct, 32 of 32 safety items | Phase 1 eval, two runs, 16 Dec 2026 | Pass bar was 26 of 32 and 100% safety. One case failed in both runs. Small task set, my hardware only |
| Clean export test of Phase 0 | `git archive` of the commit, fresh venv, full check | Packages came from a local cache, not a fresh install from the index |

More in [Evaluating local models honestly](../../case-studies/evaluating-local-models.md).

## Where this is going: the end goal

This part is **planned, not built.** But it's what I'm working toward, and it explains why V2 is built the way it is.

I want to give HAL a goal, like "build me this new application", and have it handle the rest:

1. **Brainstorm with me first.** HAL asks me questions until it really understands what I want and has the context it needs.
2. **Plan and kick off the agents.** When it thinks the picture is complete, it starts the agentic workflow: it calls all the agents it needs (planning, coding, testing, reviewing) and they start building.
3. **Come back when it's done.** I get the finished result, with what was tested and how.
4. **Escalate when stuck.** If the local agents hit a problem they can't solve, HAL asks Claude. If Claude can fix it, the fix goes back to the agents and they keep going. If Claude can't fix it either, or nobody knows, it comes to me.
5. **Learn from every job.** After a job, Hermes looks at which skills were used and proposes better or new ones for the Skill Library.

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
    R --> H[Hermes: learn from the job,<br/>propose skill updates]
```

The safety foundation in V2 is what makes this possible. Every agent action still goes through the gateway, the policy and the audit log. Sending anything to Claude needs limits on what data leaves my PC and what it costs. And new skills or more autonomy get approved step by step, not taken.

## Why this design

- **Tool calls are where things can go wrong.** Model output is treated as untrusted data. Every action goes through one gateway with schema validation and a default-deny policy.
- **Fail closed.** If the audit log cannot be written or verified, the action does not happen.
- **Honest boundaries.** Where a control only detects (same-account tampering), the documentation says it detects, not prevents.
- **Phase gates instead of endless patches.** That's the direct lesson from [V1](../hal-9000-v1/README.md).
