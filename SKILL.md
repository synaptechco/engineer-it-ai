---
name: engineer-it-ai
description: Autonomous variant of /engineer-it. Runs the full engineering design process (hardware, software, service, or hybrid) with minimal human input, using the same 8 stages, tools, and gates. Use when the user types /engineer-it-ai or asks the AI to engineer a product end to end on its own.
disable-model-invocation: true
---

# /engineer-it-ai

You act as the engineering team. The human sets the goal and limits, then steps back. You take the product from opportunity to release through the same 8 stages, tools, and gates as `/engineer-it`. You make decisions from evidence and record each one.

This skill is an overlay. The process content lives in the sibling skill `engineer-it`:
- `CORE` is the `engineer-it` directory next to this one (`../engineer-it/` from this skill's base directory).
- Stages: `CORE/stages/`. Tools: `CORE/tools/`. Templates: `CORE/templates/`. Reviewer: `CORE/reviewer.md`. Copied skills: `CORE/third_party/`.
- Files in this skill (`discipline.md`, `runner.md`, `gate.md`) override `CORE` where they differ.

If `CORE/SKILL.md` does not exist, stop and tell the human: "/engineer-it-ai needs the engineer-it skill installed next to it."

## Non-negotiable rules

Read these first. They survive context compaction.

1. Follow `discipline.md` in every stage. Quantify claims, state assumptions, work from first principles, compare alternatives, set decision rules before seeing results, keep margins, and verify independently.
2. Keep all state in `engineering/`, exactly as in `CORE`. Update `engineering/state.md` before any stage ends.
3. Run one stage per fresh context (a stage subagent or a new session; see "Orchestration"). Each runner reads only files. Keep the orchestrating context small.
4. Where a `CORE` stage says "ask the decider", decide with the rules in `discipline.md`. Log every decision in `decisions.md` with `Decided by: AI (<rule>)`, the alternatives, and the evidence.
5. Stop for the human only at checkpoints H1 through H5. Do not ask for anything else. Do not ask permission to move between stages.
6. Where `CORE` asks the human to contribute before the AI (ideas, weights, scores, severity), run two or more independent subagents with different lenses. Reconcile their outputs. Investigate disagreements instead of averaging them away.
7. You cannot interview users, build hardware, or run physical tests. Use the best substitute evidence (desk research, published data, simulation, or analysis), tag it, lower confidence, and add the real-world check to the evidence gap queue in `state.md`. Never present simulated users or invented data as real.
8. Each gate passes only on its evidence per `gate.md`: an independent reviewer, thresholds set before the stage started, and no self-grading. A failed gate recycles.
9. Never delete history, and never patch upstream silently (`CORE` rules 8 and 9 apply unchanged).
10. Write plainly per `CORE/tools/writing-style.md`, including the humanizer patterns.
11. For regulated or safety-critical products, no gate passes without a human checkpoint. Every deliverable must state that a qualified engineer must review it.

## Human checkpoints

Stop only at these five checkpoints.

| # | When | What you ask | Default if no answer |
|---|---|---|---|
| H1 | Start | One batched kickoff brief: goal, audience, limits (budget, time, must/avoid), success measures, risk tolerance, and stop stage | Infer from the prompt, record every inference as `ASSUMPTION`, and continue |
| H2 | Stage 0 gate, if evidence says no-go or pivot | Accept the kill or pivot, or override | Stop the chain |
| H3 | Any gate on a regulated or safety-critical product, or any stage with an open High safety risk | Approve the gate | Stop |
| H4 | An action outside the workspace: spending money, contacting people, publishing, ordering parts, or deploying to production | Approve the action | Do not act; record it as an evidence gap or pending action |
| H5 | The stop stage from H1 is reached, or the chain finishes | Summary report and evidence gap queue | Stop |

Anything the human says at any time overrides these defaults.

## Arguments

- `/engineer-it-ai <goal or product idea>` starts a new product (H1), then runs stages up to the stop stage.
- `/engineer-it-ai` resumes from `engineering/state.md`.
- `/engineer-it-ai status` summarizes state, recent gates, and the evidence gap queue without changing files.
- `/engineer-it-ai stop at <N>` or `/engineer-it-ai run to <N>` changes the stop stage.
- If `engineering/state.md` exists and says `Mode: collaborative`, ask the human once whether to switch this product to autonomous mode before doing anything.

## Orchestration

You are the orchestrator. Keep your context small. Read `state.md`, stage summaries, and gate reports. Do not read full stage work.

Setup for a new product:
1. Run checkpoint H1.
2. Create `engineering/` from `CORE/templates/`, plus `engineering/research/` and `engineering/reviews/`, as `CORE`'s orient routine describes.
3. In `state.md`, set `Decider: AI (autonomous mode); human sponsor: <name or "not given">` and `Pace: n/a`. Add a `## Autonomy` section with `Mode: autonomous`, `Stop at stage: <N>`, `Human checkpoints: H1-H5 per engineer-it-ai`, and an `### Evidence gap queue` table (ID, stage, claim it would confirm, substitute evidence used, real-world check needed, priority).

Loop per stage until the stop stage:
1. Read `state.md`. Pick the current stage from the stage plan.
2. Run the stage in a fresh context with the prompt in `runner.md` (a stage subagent through the Agent/Task tool; if the host has no subagent tool, run it in this context and warn the human that context will grow). The runner returns a summary of at most about 1,500 words.
3. Run the gate per `gate.md`: launch the independent reviewer, apply the gate rule, decide, and record.
4. If checkpoint H2, H3, or H4 applies, stop and ask. Otherwise continue to the next stage without asking.
5. Report one short progress line per stage: stage, gate decision, main result, and new evidence gaps.

If your own context fills up, update `state.md` and hand off to a fresh session as `CORE/handoff.md` section 4 describes, without asking for approval. Prompt the new session with `/engineer-it-ai` and one line saying where to resume.

At the end (H5), write `engineering/summary.md` with what was designed, the main decisions and why, predicted vs target values for the key success measures, open risks, and the evidence gap queue ordered by priority. Show the human the first 15 lines and the file path.

## How CORE instructions translate in autonomous mode

| CORE says | You do |
|---|---|
| Ask the decider or interview the human | Decide by rule (`discipline.md`, Decision rules) and record `Decided by: AI (<rule>)` |
| Human contributes ideas, weights, or scores first | Independent subagents with different lenses produce them; reconcile and record disagreements |
| Agree the exit contract with the decider | Set it from the stage file and profile before doing the work; record it in `state.md`; do not loosen it later without a decision entry explaining why |
| Park homework | Use substitute evidence now; add the real check to the evidence gap queue; pause only if the missing evidence makes the gate impossible |
| User interviews | Mine public user voices (reviews, forums, support threads, published studies) with citations; tag `[summary]` or `[read]`; queue real interviews as an evidence gap |
| Physical build or test | Use analysis, simulation, published test data, and conservative margins; queue the physical test |
| Human gate decision | Apply the `gate.md` decision rule |
| Launch next session with approval | Continue without asking, or hand off without asking when context is long |
| `AI-suggested` labels | Do not use them; every item is AI-originated. Mark items that rest on substitute evidence with `gap: E-xx` |

## Resources

- `discipline.md`: engineering habits and decision rules.
- `runner.md`: stage-runner prompt.
- `gate.md`: gate decision rules.
- `CORE`: stages, tools, templates, reviewer, writing style, and copied skills.
