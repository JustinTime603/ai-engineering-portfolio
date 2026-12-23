# Personal AI Skill Library

**Status:** early. Four shared skills, created December 2026. Separate repository from HAL.
**My role:** I came up with the structure and the rules; AI assistants wrote and validated the skills.

## How it started

Before December I honestly didn't know what "skills" for AI assistants were. Then I was watching streams and videos from people in the AI community talking about them, mostly Lauren Tan, and I got curious. I started using public skills in my own projects, mainly from her pstack collection (MIT licence), things like "prove it works" and "explain the number". They made such a difference in how my coding agents behaved that I wanted my own library: skills I control, sorted my way, that work across all my AI tools.

## What it is

My own small library of reusable engineering skills (`SKILL.md` plus a manifest and a validation record) that work across AI assistants: Claude Code, Codex and, since 21 December, HAL's agents. The core instructions are platform independent; per-platform adapters are kept separate and nothing installs itself.

## Design

```mermaid
flowchart LR
    SH[shared<br/>generic skills]
    PE[personal<br/>my own AI environment]
    WO[work<br/>professional, no company data]
    PE --> SH
    WO --> SH
    PE x--x WO
```

- **Scope isolation:** personal and work skills may use shared skills, never each other. An `environments.json` file states which categories each environment may load. Isolation is enforced by configuration and a checker, not by a model's judgement.
- **Validation:** `tools/validate.py` checks the library structure and manifests, with its own unit tests. Each skill has a recorded validation run.

## In HAL (added 23 December 2026)

- **HAL reads the library.** It loads one environment at a time and gives a task at most two skills that fit.
- **HAL can make skills too, but they aren't used yet.** Each new skill gets test tasks, done with and without it, and only a clearly better one is kept. The first try was refused: 27 of 30 points with the skill, 30 of 30 without. HAL's own skills stay off until a test shows that the work gets better.

## Current skills (shared)

| Skill | Purpose |
|---|---|
| approval-gates-for-autonomy | How to design approval points before giving an agent more autonomy |
| hidden-instruction-testing | Testing whether an agent obeys instructions hidden in data |
| agent-handoff-and-context | Handing work between AI sessions without losing context |
| fair-model-comparison | Comparing models under equal conditions |

## Planned

Three skills I want next. The first one is a mindset, the other two close the loop:

- **"It's okay to make mistakes."** I think this is one of the most important ones. When an agent feels it must always deliver a perfect answer, it starts making things up: fake results, tests that don't really test anything, confident answers it can't back up. I'd rather hear "I couldn't do this" or "I'm not sure". The skill tells agents: give the best output you honestly can, say clearly what you couldn't do, and that's fine. An honest "no" is worth more than a made-up "yes". It also fits the Trust Ladder, where mistakes on a low step are how agents learn.
- **A structure skill.** When I find a project structure that works (and I think I have one now, from V2: architecture docs, phases with written criteria, a decision log, a handoff file), I want to capture it as a skill so every new project starts with it instead of from scratch.
- **A review skill.** At the end of every project, an agent reviews the whole project: what worked, what didn't, and what we changed along the way and why. Because if we had to change something during a project, good or bad, that usually means a skill behind it also needs to change. Those findings become proposed updates to the skills themselves.

```mermaid
flowchart LR
    S[Skills + structure] --> P[Project]
    P --> R[Review skill:<br/>what worked, what changed, why]
    R --> U[Proposed skill updates]
    U -->|I approve| S
```

So the library keeps improving from real projects, not from guesses.

Also on the list: a foundation layer (principles and standards) next to the skills layer, and skills for task decomposition and adversarial review. These are proposals, not built.

The first plan was that Hermes Agent would manage this library. That is on hold, because HAL now does the first parts himself.
