# Night Shift: letting my own local model build overnight

**Status:** finished experiment, 16 to 17 December 2026. It grew into [HAL's agent team](hal-agent-team.md), which I use now.
**Who built it:** my own local model. Qwen4-35B-A3B, a quantized GGUF, running in Unsloth Studio on my RTX 4090 at about 134 tokens per second with a 32K context window. No Claude, no cloud. I wrote the prompts together with ChatGPT, which I used as a prompt-engineering partner.

## The idea

I wanted to find out: can a local model on one GPU build a real project on its own while I sleep?

Before that, I tested Qwen4 with smaller things in Unsloth Studio. Explain models vs. agents vs. orchestrators, write a function with tests, review a buggy function and find the edge cases, build a small multi-file task manager. Then I had another local model (Qwen3-Coder) review that task manager. That went well enough that I wanted to try something way bigger.

## How a Night Shift works

```mermaid
flowchart LR
    P[Me + ChatGPT<br/>write a strict prompt] --> A[Stage A: model inspects<br/>and writes a plan,<br/>then STOPS]
    A --> C{I approve a<br/>checklist}
    C --> B[Stage B: up to 4 hours<br/>on its own]
    B --> K[Checkpoint after<br/>every phase]
    K -->|context or tool<br/>budget runs out| R[Honest status report,<br/>I resume it]
    R --> B
    K --> F[Final report +<br/>lessons learned]
```

**The problem I had to solve first.** In my first Night Shift attempts, Unsloth Studio kept stopping to ask me to approve things. That kills the whole idea of building while I sleep. So I changed the setup: **all the permission questions come first.** In the first ten minutes the model inspects everything, writes down every decision and permission it will need as an approval checklist (like "may I use FastAPI and SQLite", "may I create the app in this folder", "localhost only"), and stops. I go through that list once. After that it just builds, inside exactly what I approved, without asking again.

It's the same idea as the [Trust Ladder](hal-9000-v2/README.md#the-trust-ladder) in HAL: decide the boundaries up front, then let the agent work freely inside them.

The prompt says what to build, what it's not allowed to touch, the time budget, the definition of done, and that it has to keep checkpoints and an honest log. First the model only looks around and writes a preflight report, a plan and an approval checklist. Then it stops. Only after I approve the checklist does it start building.

**Fun fact:** ChatGPT planned the build at about 4 hours, so the prompt got a 4-hour budget. In the end Qwen4 finished it in about 30 minutes of actual work. That's my own timing, not something the logs measured, but it shows how far off plans for AI work can be, in both directions.

The 32K context filled up regularly, and a couple of times it ran out of tool calls. Each time it wrote down exactly where it was and what wasn't done yet. I started a new session with a resume prompt, and it continued from the checkpoint instead of starting over.

## What it built

**1. An agent runtime foundation.** Task lifecycle, a default-deny permission manager, a tool executor, protection against path escapes, checkpoints so a task can resume after a crash. Standard library only, 69 tests passing.

Then I made it audit its own work, over several milestones:
- **1.1:** fix four hardening findings, with regression tests.
- **1.2:** an *independent* audit. It had to do a blind review first and "freeze" its findings before reading the earlier reports, so it couldn't just agree with itself. It found one real low-to-medium gap: the path check only covered parameters with fixed names.
- **1.3 and 1.4:** fix that gap, 17 more regression tests, and release checks with checksums of the snapshot.

**2. The Local AI Model Lab.** A localhost-only FastAPI app to keep track of my local models (GGUF files and Ollama models), register them with duplicate detection, compare them and export the results. Phase 2 added a runtime registry that sends each model to the right runtime, with an inference gate that's closed by default.

Important: **the Model Lab doesn't run real inference.** Benchmarks use a mock executor and every result is labelled `mode: "mock"`. That was on purpose for a first version.

## Results

| Result | Limits |
|---|---|
| Runtime foundation: 69 of 69 tests, plus regression tests per milestone | Run by the model on my PC |
| Independent audit (Milestone 1.2): PASS with documented remaining risks | The model audited code it wrote itself, even with the blind-review rule |
| Model Lab: 82 tests passing (51 from v1.0, 31 for the runtime registry) | Run by the model on my PC (Windows 11, Unsloth Studio's Python) |
| Model Lab: 18 of 18 end-to-end API checks, including surviving a server restart | HTTP level only; nobody clicked through the dashboard in a browser |

**What came next:** the idea lives on in [HAL's agent team](hal-agent-team.md). The biggest change is that no agent approves its own work there. Since 21 December the model runs on llama.cpp instead of Unsloth Studio, and HAL starts and stops it. The Model Router I had planned here was never built.

## What I learned

The part I liked most: the model wrote its own lessons-learned file with **eight real mistakes it made and why.** Most of them were tests written against an API it imagined instead of the real code. That's the exact same problem I had with coding agents in my first week. This time the process caught it, and it wrote down how to prevent it. It even turned that into a reusable skill: keep the code and the tests in sync.

It also said honestly what it couldn't check, like the browser test and real inference.

And it showed me that a quantized local model on one 24 GB GPU can do hours of real, structured work, as long as the prompt, the checkpoints and the boundaries are good enough. The model isn't the hard part. The process around it is.
