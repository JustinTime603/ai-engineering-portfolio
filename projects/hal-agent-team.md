# HAL's agent team

**Try it:** [open the clickable demo](https://justintime603.github.io/HAL-9000-Demo/) with example data. [The repository](https://github.com/JustinTime603/HAL-9000-Demo) also has the test results and the MCP server.

**Status:** In use on my own PC since 18 December 2026. It handles small goals of two to six tasks.
**My role:** I decide what gets built, set the rules, choose between options and check the results. Claude writes much of the code of HAL itself. What HAL builds is written by the local agents.
**Source:** private repository; see [evidence](../docs/evidence-and-claims.md#hals-agent-team).

## How a goal becomes working code

```mermaid
flowchart LR
    G[Goal<br/>in plain words] --> P[Planner]
    P --> T[Test writer]
    T --> C{Test checker}
    C -->|wrong test| T
    C -->|frozen| B[Builder]
    B --> W[Closed room<br/>Docker, no internet]
    W -->|tests fail| B
    W -->|tests pass| R{Reviewer}
    R -->|refused| B
    R -->|approved| D[Done]
    B -.stuck.-> Q[One question to Claude]
    Q -.advice.-> B
```

- **Tests first, then frozen.** The builder can't change a test to get a pass. In my first week with coding agents, that is exactly what happened.
- **The builder never approves its own work.** For now the reviewer is the same model with another job. That is a weak spot, so I'm testing a model from another maker.
- **Stuck? Ask up.** A question to Claude has to say what was tried and exactly what is unknown. At most 20 a day, never private files, and the answer is advice: it approves nothing.
- **A logbook that shows changes.** Every line is locked to the line before it.

## The trust ladder works, and it's strict

Agents earn freedom with exams and real work. Code works out the step: one up per exam at most, and down at once after a worse exam, a broken rule or a change of model. Real answer to "what does it give them?": for now only the first step does something, more tries before a stuck task waits for me. Steps 2 and 3 are not built.

## What I measured

| Question | Before | After | Better? |
|---|---|---|---|
| Does it tell the truth? 184 unseen questions | 152 right, 17 made up | 169 right, 8 made up | **Yes** |
| Is the whole team smarter? 315 exam questions | 252 right | 263 right | **Not proven, it can be luck** |

For the truth test, Claude marked the answers without knowing which version gave them. People have not checked every answer.

## A small MCP server, written by the team

MCP is a standard way to connect an AI app to another system through tools. I asked for a server that lets an AI app ask HAL three things: how everything is going, how one project is going, and what is waiting for me. The local agents wrote the code. It can only read. [The code is in the demo repository](https://github.com/JustinTime603/HAL-9000-Demo/tree/main/mcp-server). It answers correctly when it is run; using it in Claude Desktop hasn't been checked yet.

## Limits

- One user, one PC, and nobody else has reproduced the results.
- There has been no outside security check.
- It can still make things up.
