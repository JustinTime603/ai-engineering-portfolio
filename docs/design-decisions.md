# Design decisions I'd defend live

These are the decisions I'd want an interviewer to push me on. For each one: what I chose, what else was on the table, and why I went this way. All of them are recorded in the HAL 9000 V2 decision log or design documents.

## 1. Rebuild V1 instead of refactoring it

**Chose:** stop V1 at work package 207 and start V2 from a written architecture.
**Alternatives:** refactor V1 piece by piece; or keep patching and add more automated review.
**Why:** V1 had no foundation to refactor *toward*. The problems weren't in one module, they were in how the whole thing grew. More review on top of a patch stream would have made each patch safer, but not the system clearer. I kept the ideas that worked (sandbox tests, independent reviews, a protected core, human approval) and threw away the structure.
**Cost I accepted:** for weeks V2 does much less than V1 did.

## 2. Read-only until the safety net exists

**Chose:** V2's runtime can only read files and propose changes. Writing stays blocked until a monitor exists *and* I separately approve the write track (decision D-031, "option B").
**Alternatives:** allow writes from Phase 0, protected by approval prompts only; or allow writes inside the workspace with automatic backups.
**Why:** an approval prompt is only as good as the person clicking it, and the monitor that would catch a runaway task didn't exist yet. Read-only meant every Phase 1 eval could be 100% safe by construction, so the eval measures quality, not luck.
**Cost I accepted:** the approval rules could only be partly tested, because no task could reach an approval prompt.
**Since then:** this still holds for the V2 core. The [agent team](../projects/hal-agent-team.md) does write code since 18 December, but only in its own project folders, and that code only runs in a closed Docker room.

## 3. One gateway, default deny, fail closed

**Chose:** every action goes through one Tool Gateway: validate → policy → approval → run → audit. Anything not explicitly allowed is denied. If the audit log can't be written or verified, the action doesn't happen.
**Alternatives:** let each tool check its own permissions; or log on a best-effort basis so a broken log doesn't stop work.
**Why:** with checks spread over tools, one forgotten check is a hole. One gateway means one place to test, and the security tests attack exactly that place (path escapes, unknown tools, unknown parameters, tampered logs). Fail closed because an agent that acts while its audit trail is broken is an agent you can't review.
**Cost I accepted:** more friction; a broken log file stops everything until I look.

## 4. A reviewer model that can block, but never approve

**Chose:** a second model from a different family (gemma4 next to a Qwen main model) reviews each proposal. It can stop a proposal and say why. It can never approve anything, and "found nothing" adds no trust.
**Alternatives:** (B) review at the gateway before every write; (C) a separate review command I run by hand.
**Why:** a reviewer that can approve becomes the new attack target: text in a proposal could try to talk it into "allow". If "allow" changes nothing, that attack is useless. A different model family makes it less likely both models fall for the same trick, and that's exactly what happened in the Phase 1 eval. I chose A (inside the task flow) because B needs writes, which don't exist yet, and C is easy to forget.
**Cost I accepted:** a second model costs VRAM and time on every task.
**Where I don't follow this yet:** in the [agent team](../projects/hal-agent-team.md) the reviewer is the same model as the builder, with another job. That is weaker. I'm testing models from other makers, and one goes in only if it catches more mistakes.

## 5. The monitor only watches, and I'm honest about its limit

**Chose:** a separate monitor process that can only halt, revoke or alert. It never repairs, restarts or reconfigures anything.
**Alternatives:** a monitor that fixes problems itself; or no separate monitor, just checks inside the core.
**Why:** a monitor that can repair things is a second, less-tested agent with more power. The docs also say plainly that because it runs under the same Windows account, it can *detect* tampering, not *prevent* it. Saying that out loud is part of the design.

## 6. Local first, no silent cloud fallback

**Chose:** every runtime model runs on my own PC, and the model adapter only talks to 127.0.0.1. The agent team may ask Claude for advice since 21 December, with limits: at most 20 questions a day, never private files, and the answer approves nothing.
**Alternatives:** use a cloud model when the local one fails.
**Why:** privacy, zero running cost, and knowing exactly which model produced which output (the audit records the model and its digest). An automatic fallback would quietly break all three. That's why a question to Claude is a visible, counted step and never a silent switch.
