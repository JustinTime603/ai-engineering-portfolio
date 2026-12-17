# HAL 9000 V1: local coding-agent platform

**Status:** historical, October to December 2026. Originally built under the working name JARVIS.
**My role:** I was the product owner and architect. Claude wrote almost all of the code, under my direction.
**Source:** private repositories; this page summarises them (see [evidence](../../docs/evidence-and-claims.md#hal-9000-v1)).

## What it did

A local AI platform where models on my own PC (through Ollama) write, review and test code, and I approve every change. No cloud API needed.

It started on 31 October 2026 as a small Python coding agent: an Ollama client, workspace-confined file tools, an approval policy and a restricted command runner, with tests. From 10 November it grew into a much bigger system in a second repository, and by 9 December it was at work package 207.

## Architecture (as built, historical)

```mermaid
flowchart TD
    O[Owner] -->|approves plan| P[Planner]
    P --> W[Writer model<br/>proposes one file]
    W --> T[Second model<br/>writes tests]
    W --> QA[QA reviewer]
    W --> SR[Security reviewer]
    QA -->|one rejection stops the chain| S
    SR --> S[Docker sandbox<br/>runs tests on a copy]
    T --> S
    S --> A{Owner approves?}
    A -->|yes| M[Apply, checkpoint,<br/>tag + bundle]
    A -->|no / failure| R[Retry with the error<br/>max 3, store a lesson]
    R --> W
    PC[(Protected core:<br/>checksummed files)] -.server refuses to start if changed.- M
```

Other parts: model routing (tasks classified by complexity, models chosen by capability profile, local by default, cloud only with an explicit budget), a specialist agent team, an autonomous execution engine (goal list, plan, approve, execute, checkpoint, resume after restart), a run queue, a web dashboard (Dutch and English), local speech recognition and speech output, and a pass-rate meter with confidence margins.

## What worked

- **Sandbox-first changes.** A security milestone made a patch unapprovable unless a test run on an isolated copy passed, bound to the exact patch content. Zero tests, all skipped, a timeout or a sandbox error did not count as a pass.
- **Finding and fixing real security bugs.** That same milestone reproduced and fixed an owner token leaking through a dashboard cookie, a path that let the agent overwrite its own audit and approval databases, and host-side execution of agent code.
- **Protected core.** Nine safety-critical files were pinned by checksum; the server would not start if one changed.
- **Measured results.** The final report records 1,204 unit/API tests passing, and an engine run with a real local model completed 13 of 15 small goals (reported margin 62 to 96%).

## What did not work

- I never designed the architecture up front. I added features as I found out what was possible.
- More than 200 work packages, a lot of them as patches through an automated merge pipeline. Integrating them became my main job.
- The system got hard to understand. The dashboard, for example, ended up as one big block of HTML inside the API code.
- The review chain caught problems, but it couldn't make the overall way of working feel right.

That's why I stopped and built [HAL 9000 V2](../hal-9000-v2/README.md). The full reasoning is in [From patches to foundations](../../case-studies/from-patches-to-foundations.md).

## Test evidence and limits

| Result | Environment | Limits |
|---|---|---|
| 430 passed, 8 skipped | Windows baseline, 10 Nov 2026 | Commit message of the baseline |
| 476 passed, 0 failed | Linux cloud container, security milestone | Not run on Windows or WSL2 after the changes; container layer tested through the generated `docker run` command and a test double, not a live Docker daemon |
| 1,204 unit/API tests passing | Final report, 9 Dec 2026 | As reported; not independently reproduced |
| 13 of 15 goals | Real local model, small goals | Two failures shared one pattern; the prompt fix (WP206) was not measured separately |
