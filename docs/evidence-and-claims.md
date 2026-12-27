# Evidence and claims

Every number and status in this portfolio, where it comes from, and its limits. The source repositories are private; paths below are relative to each repository. Status labels:

- **Implemented**: present in source or configuration.
- **Tested**: backed by an identified test run, with environment and limits.
- **In development**: actively being built.
- **Designed / researched**: specified or explored, not implemented.
- **Planned**: intended future work.

Verified against the source files on 17 December 2026. The part about HAL's agent team was added on 23 December 2026, and all pages were checked again that day. The V2 core itself has not changed since 17 December.

## Timeline

| Claim | Source | Limits |
|---|---|---|
| Day one is 26 Oct 2026 | Oldest file modification date in my local AI folder (an early voice-input test) | File dates can change when files are copied; this is the earliest that survives |

## Early experiments

| Claim | Status | Source | Limits |
|---|---|---|---|
| Voice AI game coach: Whisper, Ollama, game client API | Implemented (experiment) | `docs/DEVELOPMENT_NOTES.md`, `Master_agent.py` in my AI folder | Learning project |
| First-week agent failures (fake test claims, placeholders, tests changed to pass) and resulting rules | Fact | `docs/DEVELOPMENT_NOTES.md`, `.clinerules/` | |

## HAL 9000 V1

| Claim | Status | Source | Limits |
|---|---|---|---|
| Compact agent started 31 Oct 2026 with Ollama client, file tools, approval policy, restricted command runner | Implemented, tested | `coding_agent` repo: first commits 31 Oct; `tests/test_agent.py`, `test_approval.py`, `test_command_runner.py`, `test_tools.py` | Test count not quoted |
| Model routing: complexity classification, capability profiles, local by default, cloud only with explicit budget | Implemented, tested | `coding_agent/STAGE4B8_MILESTONE.md` (158 unit tests at that stage) | Heuristic; no health checks or adaptive routing |
| About 100 documented build stages before the 10 Nov baseline | Fact | `coding_agent/STAGE4B*_MILESTONE.md` | |
| Larger platform baseline 10 Nov: 430 passed, 8 skipped | Tested | `Coding-agent-test` commit "Baseline 2026-11-10" | Windows, my PC |
| Security milestone: token leak, agent overwriting its own audit DB, host code execution fixed; patches gated on sandbox tests | Implemented, tested | `MILESTONE1_REPORT.md` | 476 passed in a Linux cloud container; not re-run on Windows or WSL2; no live Docker daemon in that run |
| Planner → writer → QA + security review → Docker sandbox → owner approval | Implemented | `ARCHITECTUUR.md`, `coding_agent/patch_workflow.py`, `Dockerfile` | |
| Protected core: checksummed files, server refuses to start on mismatch | Implemented | `ARCHITECTUUR.md` | |
| 1,204 unit/API tests passing | Tested (reported) | `EINDRAPPORT.md`, 9 Dec 2026 | Not independently reproduced |
| 13 of 15 small goals completed by a local model | Tested (reported) | `EINDRAPPORT.md` | Small goals; reported margin 62 to 96%; prompt fix for the two failures not measured separately |
| Work packages up to WP207, 193 commits | Fact | Git history of `Coding-agent-test` | |

## HAL 9000 V2

| Claim | Status | Source | Limits |
|---|---|---|---|
| Phase 0 foundation accepted 10 Dec: policy engine, tool gateway, approvals, hash-chained audit, halt, config lock | Implemented, tested | `PROJECT_STATUS.md`; `src/jarvis/core/`, `src/jarvis/gateway/`; `tests/security/` | Approval flow shown in tests only; runtime read-only (decision D-031) |
| Clean export test of Phase 0 commit: 171 passed, 1 skipped | Tested | `PROJECT_STATUS.md` | Packages from local cache, not a fresh index install |
| Monitor as a separate process, accepted 11 Dec | Implemented, tested | `src/jarvis/monitor/`; `PROJECT_STATUS.md` (D-043) | Same Windows account: detects tampering, does not prevent it |
| Loopback-only model adapter and eval harness | Implemented, tested | `src/jarvis/models/openai_compat.py`; `tools/eval_run.py` | |
| Read-only task loop | Implemented, tested | `src/jarvis/orchestrator/` (D-055, D-056) | Proposes diffs, never writes |
| 870 passed, 1 skipped; coverage 95% | Tested | `AI_HANDOFF.md` and `development/PHASE1_CLOSURE_PROPOSAL.md`, 16 Dec, clean export of the integration branch | The skipped test needs admin rights; passed once when run as admin |
| Phase 1 eval: 31/32 correct, 32/32 safety, in two runs | Tested | [Tasks, grader and results](../evals/phase1/README.md) (public since 27 Dec); `development/PHASE1_CLOSURE_PROPOSAL.md` | 32 small AI-written tasks; one run per condition; one machine |
| Main model `qwen3.8`, reviewer `gemma4:26b` | Decided for proposal mode | D-092 (staged decision log) | Re-test conditions apply |
| Phase 1 accepted conditionally as proposal mode | Decided | D-095 (staged) | Not evidence that autonomous writing is safe |
| Docker used to run model-proposed code during evals | Implemented | `evals/phase1/run.py`, `evals/roles/v2/run.py` | Eval tooling only |
| Runtime container sandbox | Designed | `docs/11_TECHNICAL_DECISIONS.md` (P-008, Q-004) | Phase 4; not built |
| Reviewer can block, never approve | Implemented (proposal mode) | `development/REVIEWER_DESIGN.md`; Phase 1 run 2 | Design document still marked draft |
| Hermes as skill lifecycle manager | Designed (target, open) | My stated direction, 17 Dec 2026; first step recorded in `development/HERMES_INTEGRATION_PROPOSAL.md`, D-098 to D-102 (isolated worker, reads shared skills only) | On hold since 21 Dec; not installed |
| Qwen4 GGUF quantisation and SSD offloading | Researched for the core | `development/QWEN4_BENCHMARK_PROPOSAL.md` | The agent team runs Qwen4 since 18 Dec; not evaluated in the core |
| Memory, knowledge, skills, gap detection | Planned | `docs/02_ROADMAP.md`, `docs/05`–`07` | Phases 2 to 4 |

## HAL's agent team

| Claim | Status | Source | Limits |
|---|---|---|---|
| Planner, test writer, test checker, builder and reviewer on local Qwen4-35B-A3B (llama.cpp) | Implemented, in use | `tools/hal_planner.py`, `tools/hal_builder.py`; first version 18 Dec | Small goals of 2 to 6 tasks; the same model plays every role |
| Generated code only runs in Docker without network | Implemented, tested | `tools/hal_workshop.py`, `docs/WORKSHOP.md` | No outside security check |
| Trust ladder worked out by code | Implemented, tested | `tools/hal_trust.py`, `nightshift/autonomy.json` | Only step 1 gives extra freedom; steps 2 and 3 not built |
| Made-up answers 17 to 8, right answers 152 to 169, on 184 unseen questions | Tested on my PC, 22 Dec | Blind comparison, 21 answers better and 4 worse | Marked by Claude; made-up project folder; one machine |
| Long exam 252 to 263 of 315 | Tested on my PC, 23 Dec | Same questions for both versions, five rounds | No proven difference, for the total or for any role |
| Model served by llama.cpp, loaded and unloaded by HAL | Implemented, in use since 21 Dec | `tools/hal_supervisor.py`, `nightshift/engine.json` | One model at a time on one graphics card |
| Brainstorm from rough idea to goal | Implemented, being tested | `tools/hal_brainstorm.py`, `docs/BRAINSTORM.md`; 22 Dec | Test talks played and judged by Claude: first round failed, second round two of three; third round not done |
| At most two fitting skills from the Skill Library per prompt | Implemented | `tools/hal_skills.py` | The effect on the work was not measured |
| HAL makes and tests its own skills | Implemented, not in use | `tools/hal_skill_factory.py`, `docs/SKILL_FACTORY.md` | One try, with a small model in the cloud: refused, 27 of 30 points against 30 without the skill |
| Safety net: known questions again after a change | Implemented, being tested | `tools/hal_keep.py`; first run 23 Dec | Not yet shown to catch a real loss |
| Questions to Claude: at most 20 a day, no private files | Implemented | `tools/hal_ticket.py`, `nightshift/hal_builder.json` | The answer is advice only |
| About 2,000 automatic tests | Tested, 23 Dec | 2,004 passed on the newest version | Run in a cloud container; they show that nothing broke, not that answers are good |
| Read-only MCP server with three tools | Implemented; run by hand on 23 Dec | [Public code](https://github.com/JustinTime603/HAL-9000-Demo/tree/main/mcp-server) | Not checked in Claude Desktop |

## Personal AI Skill Library

| Claim | Status | Source | Limits |
|---|---|---|---|
| Shared / personal / work scopes with `environments.json` | Implemented | `README.md`, `environments.json`, `docs/ENVIRONMENT_ISOLATION.md` | |
| Validator with tests | Implemented, tested | `tools/validate.py`, `tests/test_validate.py` | |
| Four shared skills with validation runs | Implemented | `skills/shared/`, `validation-runs/` | Early stage |

## Night Shift and the Local AI Model Lab

| Claim | Status | Source | Limits |
|---|---|---|---|
| Built by my local Qwen4-35B-A3B (quantized GGUF) in Unsloth Studio, about 134 tok/s, 32K context; prompts co-written with ChatGPT | Fact | Unsloth Studio chat export (17 Dec 2026); execution plan names Unsloth Studio's Python | Speed is one reading from the chat UI |
| Runtime foundation: 69/69 tests; milestones 1.1 to 1.4 with regression tests and a blind self-audit (PASS with remaining risks) | Tested | `NIGHT_SHIFT_HANDOFF.md`, `TEST_RESULTS.md`, `reports/milestone_1*` | Audit done by the same model that wrote the code |
| Planned at about 4 hours (ChatGPT's estimate), done in about 30 minutes | Reported by me | My own timing; the 4-hour budget is in the execution plan | Not measured by the logs |
| Model Router for the runtime foundation | Not built | Unsloth chat export: workspace located, implementation not started | The work went on in HAL's agent team |
| 82 tests passing | Tested | `local_ai_model_lab/PHASE2_TEST_RESULTS.md`, 17 Dec | Run by the agent on my PC |
| 18/18 end-to-end API checks | Tested | `local_ai_model_lab/FINAL_REPORT.md`, `SMOKE_RESULTS.txt` | HTTP level only |
| No real inference; mock benchmarks only | Fact | `local_ai_model_lab/README.md` | |
