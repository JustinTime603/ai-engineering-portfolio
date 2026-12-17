# Personal AI Skill Library

**Status:** early. Four shared skills, created December 2026. Separate repository from HAL.
**My role:** I came up with the structure and the rules; AI assistants wrote and validated the skills.

## What it is

My own small library of reusable engineering skills (`SKILL.md` plus a manifest and a validation record) that work across AI assistants: Claude Code, Codex, and later HAL. The core instructions are platform independent; per-platform adapters are kept separate and nothing installs itself.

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

## Current skills (shared)

| Skill | Purpose |
|---|---|
| approval-gates-for-autonomy | How to design approval points before giving an agent more autonomy |
| hidden-instruction-testing | Testing whether an agent obeys instructions hidden in data |
| agent-handoff-and-context | Handing work between AI sessions without losing context |
| fair-model-comparison | Comparing models under equal conditions |

## Planned

A foundation layer (principles and standards) next to the skills layer, and skills for task decomposition and adversarial review. These are proposals, not built.

In the HAL 9000 V2 target design, Hermes manages this library's lifecycle: it learns from finished agent jobs and proposes new or refined skills, which are only added after approval. See [HAL 9000 V2](hal-9000-v2/README.md#status-by-capability). Not built.
