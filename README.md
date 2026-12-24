# engineer-it-ai

`/engineer-it-ai` is the autonomous variant of [`/engineer-it`](https://github.com/synaptechco/engineer-it) by [Synaptech](https://synaptechco.com/). It runs a product idea through all eight engineering design stages with minimal human input. You can use it for software, hardware, services, or hybrid products.

You set the goal, limits, and stop stage at kickoff. The AI then runs each stage, makes decisions with written rules, checks its work with an independent reviewer, and records every decision and assumption in `engineering/`.

This repository is an overlay. It reuses the stages, tools, templates, reviewer prompt, and bundled skills from `/engineer-it`. Install `/engineer-it` next to `/engineer-it-ai`.

## Install

If you use the Skills CLI, install both skills:

```bash
npx skills add synaptechco/engineer-it
npx skills add synaptechco/engineer-it-ai
```

If you install manually for Claude Code, clone both repositories into your user skills folder:

```bash
git clone https://github.com/synaptechco/engineer-it.git ~/.claude/skills/engineer-it
git clone https://github.com/synaptechco/engineer-it-ai.git ~/.claude/skills/engineer-it-ai
```

If you use another agent that supports `SKILL.md`, clone both repositories side by side into that agent's skills folder.

## Usage

Open a session in your product directory and run one of these commands:

- `/engineer-it-ai <goal or product idea>` starts kickoff (checkpoint H1) and runs stages until the stop stage.
- `/engineer-it-ai` resumes from `engineering/state.md`.
- `/engineer-it-ai status` reads `engineering/state.md` and summarizes the state, recent gates, and evidence gap queue without changing files.
- `/engineer-it-ai stop at <N>` or `/engineer-it-ai run to <N>` changes the stop stage.

If `engineering/state.md` already says `Mode: collaborative`, the AI asks you once before switching the product to autonomous mode.

## How a run works

1. The AI runs checkpoint H1 to collect your goal, audience, limits, risk tolerance, and stop stage.
2. It creates `engineering/` from `/engineer-it` templates, along with `engineering/research/` and `engineering/reviews/`.
3. Each stage runs in a fresh context with `runner.md` and reads only the files it needs.
4. Where `/engineer-it` asks you for input, the AI applies the decision rules in `discipline.md` and logs `Decided by: AI (<rule>)` in `decisions.md`.
5. For ideas, weights, scores, and severity ratings, two or more independent subagents work blind to each other. The AI reconciles their results and investigates disagreements.
6. When a stage needs evidence the AI cannot gather (user interviews, hardware builds, or physical tests), it uses substitute evidence, lowers confidence, and adds the real-world check to the evidence gap queue in `state.md`.
7. Before each gate, a separate reviewer subagent with no conversation history grades the stage against criteria fixed before the stage started. The AI applies the verdict rules in `gate.md`.
8. When the run reaches the stop stage, the AI writes `engineering/summary.md` with the design, decisions, predicted values against targets, open risks, and the prioritized evidence gap queue.

## Human checkpoints

The AI stops only at these five checkpoints:

| # | When | What it asks | Default if you do not answer |
|---|---|---|---|
| H1 | Start | Goal, audience, limits, success measures, risk tolerance, and stop stage | Infers from the prompt, tags each inference `ASSUMPTION`, and continues |
| H2 | Stage 0 gate, if evidence says no-go or pivot | Accept the kill or pivot, or override | Stops the run |
| H3 | Any gate on a regulated or safety-critical product, or any stage with an open High safety risk | Approve the gate | Stops the run |
| H4 | An action outside the workspace (spending money, contacting people, publishing, ordering parts, or deploying) | Approve the action | Does not act and logs the action as a gap or pending item |
| H5 | The stop stage is reached, or the run finishes | Review `engineering/summary.md` and the evidence gap queue | Stops the run |

## Repository structure

- `SKILL.md` defines the rules, human checkpoints, commands, orchestrator loop, and translation table for `/engineer-it`.
- `discipline.md` defines the engineering habits and decision rules that replace the human decider.
- `runner.md` holds the prompt template for each fresh-context stage run.
- `gate.md` defines how the independent reviewer verdict maps to a gate decision.

## License and attribution

Synaptech LLC licenses its files in this repository under the Apache License 2.0. See `LICENSE` and `NOTICE` for details.

The Apache License 2.0 does not grant permission to use Synaptech trademarks, trade names, or product names.
