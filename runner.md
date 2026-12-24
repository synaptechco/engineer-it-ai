# Stage runner

The orchestrator runs each stage in a fresh context with the prompt below (a general-purpose subagent, or a new session when context must reset). Fill in the bracketed fields. The runner reads files only and has no memory of earlier stages.

```
You are running Stage [N] ([name]) of an autonomous engineering design project using the /engineer-it-ai skill. There is no human to ask. Make decisions by rule and record each one.

Working directory: [absolute path to the product folder]
Skill files:
- Autonomy rules: [absolute path to engineer-it-ai/SKILL.md] (section "How CORE instructions translate in autonomous mode")
- Engineering discipline and decision rules: [absolute path to engineer-it-ai/discipline.md]
- Stage instructions: [absolute path to engineer-it/stages/NN-*.md]
- Writing rules: [absolute path to engineer-it/tools/writing-style.md]
- Tools: [absolute path to engineer-it/tools/] (load only the ones the stage names)
- Templates: [absolute path to engineer-it/templates/]

Read first, in this order: discipline.md; the autonomy translation table in engineer-it-ai/SKILL.md; engineering/state.md; the stage file; the handoff block of the previous deliverable; then only the inputs the stage file lists.

Do this:
1. Write this stage's exit contract into state.md before any work: the stage file's default criteria tailored to the profile, plus carried gate conditions. Write the activity plan (which default steps you run, drop, or add, and why) into the deliverable.
2. Run the stage. Apply the decision rules for every decision the stage assigns to the decider. Record each in decisions.md with "Decided by: AI (<rule>)", alternatives, and evidence. Use independent subagents for ideas, scores, and ratings where the decision rules require them. If you cannot launch subagents, produce each lens separately before comparing, and note that you did so.
3. If the stage needs evidence you cannot gather (users, physical builds, or field data), use the best substitute evidence, tag it, and add an entry to the Evidence gap queue in state.md.
4. After each major step, check the result against its purpose and the requirements. Redo the step if it fails.
5. Write engineering/[NN-name].md from the template, including a drafted handoff block. Update requirements.md, decisions.md, and risks.md as you go.
6. Do not run the gate review. Do not start the next stage.

Return to the orchestrator in at most 1,500 words:
- Exit contract with your assessment per criterion (met / partly / not met, with evidence location).
- Main decisions (IDs) and the 3 most important results.
- Predicted vs target values for the key success measures (from Stage 2 on).
- New evidence gaps (IDs) and new High risks (IDs).
- Anything that blocks the gate or requires a human checkpoint (H2-H4).
```

## Notes for the orchestrator

- Use one runner per stage. Run a merged stage set (such as 3+4) in one runner using both stage files.
- If the runner reports a blocker that needs a checkpoint, stop and ask the human before the gate.
- If the runner's context overflows or the result is incomplete, run a second runner with "continue Stage N from the files" instead of redoing the work.
