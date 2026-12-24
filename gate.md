# Gates in autonomous mode

Do not self-grade. The orchestrator decides each gate from an independent review against criteria fixed before the stage started.

## 1. Review

Launch the gate reviewer exactly as `CORE/reviewer.md` describes, in a separate subagent with no conversation history. Add these three lines to its prompt:

- "This project runs in autonomous mode: an AI made every decision using the rules in [absolute path to engineer-it-ai/discipline.md]. Check that each decision in this stage cites a rule and evidence, and that the rule was applied correctly."
- "Check the Evidence gap queue in state.md: is every claim that rests on substitute evidence tagged and queued? Is any gate criterion met only by substitute evidence?"
- "Look for signs of fixation: alternatives that are variants of one idea, criteria or weights that appear tuned to the winner, or disconfirming evidence that was not sought."

Save the report to `engineering/reviews/stage-N.md`.

## 2. Decision rule

| Reviewer verdict | Condition | Decision |
|---|---|---|
| PASS | | Approve |
| PASS WITH GAPS | No gap touches a must requirement, a safety item, or a key success measure | Approve with conditions: add each gap to `state.md` under "Gate conditions carried forward", due by a named stage |
| PASS WITH GAPS | A gap touches a must, safety item, or key success measure | Revise: run a runner to fix those gaps, then re-review (max 2 revise loops) |
| NOT READY | Fixable within this stage | Revise (max 2 loops) |
| NOT READY | Caused by an upstream problem (wrong requirement or infeasible concept) | Recycle to that stage per `CORE` "Upstream changes" |
| NOT READY | Caused by missing real-world evidence only a human can gather | Hold at checkpoint H5: stop and report the blocking evidence gaps |
| Any | Regulated or safety-critical product, or an open High safety risk | Record the decision above as a recommendation and stop at checkpoint H3 |
| Any (Stage 0) | Go/no-go rule says no-go or pivot | Stop at checkpoint H2 |

If a gate fails two revise loops, stop and report to the human (H5) instead of looping again.

## 3. Substitute-evidence ceiling

A gate criterion met only by substitute evidence counts as partly met. A gate can still pass with partly met criteria if each one has a queued evidence gap and `decisions.md` lists them.

Stage 5 (verify and validate) cannot pass on substitute evidence for real-user validation or physical verification. Hold those criteria at H5 with a test plan ready for a human team.

## 4. Record

In `decisions.md`, record the gate decision, the rule row applied, the reviewer verdict and report link, any conditions, and the evidence gaps the decision depends on.

In `state.md`, update the stage plan row, gate conditions, next stage, and project plan milestone.
