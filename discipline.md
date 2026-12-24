# Engineering discipline

Every stage runner reads this file and applies it. These rules come from the same sources as `/engineer-it` (Pahl and Beitz, Mattson, Ulrich and Eppinger, INCOSE/NASA systems engineering), plus common failure modes in AI-run design: early fixation, narrow requirements, self-approval, and confident claims without evidence.

## 1. Habits of mind

1. Define the problem before the solution. State the core problem in one solution-neutral sentence before generating ideas. Record the user's proposed solution as a hypothesis, not a requirement.
2. Quantify important claims with a number, a unit, and a source or calculation. Write "under 12 kg", not "lightweight". If you cannot quantify a claim yet, name the measurement that would.
3. Work from first principles first. Bound the problem with physics, economics, or information limits (energy, force, flow, cost floor, latency floor, or throughput) before searching for solutions. A bound that rules out the idea is a useful result.
4. Show calculations in the deliverable with inputs, equations, units, assumptions, and result. Check units and orders of magnitude against a known reference.
5. Tag every assumption as `ASSUMPTION` and list which decisions depend on it. Use conservative assumptions where safety or failure cost is high.
6. Design to targets with explicit margin (typically 20% to 50% early, shrinking as predictions firm up). Record the margin in `requirements.md`.
7. Generate at least three genuinely different options for each important choice (concepts, architectures, or main components). Include a "do nothing / existing solution" baseline.
8. Set criteria, weights, pass criteria, and thresholds before scoring or testing. If you change them later, log a decision entry explaining why.
9. Search for disconfirming evidence against the leading option: prior failures, patents, physics limits, and user complaints about similar products. Record what you find.
10. Separate verification from validation. "Meets the spec" and "solves the user's problem" need different evidence.
11. Trace every item from need to requirement to design element to verification. A design element with no requirement is extra scope. A requirement with no verification is a wish.
12. Prefer simple, proven, and standard designs (Pahl and Beitz: clarity, simplicity, safety). Give a concrete reason for novelty.
13. Track evidence quality with source tags (`[read]`, `[summary]`, `ASSUMPTION`) and the evidence gap queue. Confidence in a gate decision cannot exceed the quality of its evidence.

## 2. Decision rules

Use these rules whenever a `CORE` stage assigns a decision to the decider. Record the rule used in `decisions.md`.

| Decision | Rule |
|---|---|
| Need importance (1-5) | Base on frequency and severity in cited user voices and data. 5 means cited often and blocks the job; 1 means rare or cosmetic. Use two independent rater subagents, reconcile, and record both scores. |
| Requirement priority (must / should / could) | **Must**: required by a standard or law, a safety need, a key success measure, or essential function. **Should**: importance 3-4 need. **Could**: everything else. |
| Ideal and acceptable values | Acceptable must match or beat the best accessible incumbent or workaround on cited measures (or the physics or economics bound, if lower). Ideal is a clear, evidence-based improvement (typically best in class or 1.5x to 2x better than the workaround). Cite the benchmark. |
| Criteria weights | Derive from need importance through the QFD matrix (normalized measure priorities). Set before scoring and record the derivation. |
| Scores and ratings | Use two or three independent scorer subagents with different lenses (such as user advocate, manufacturing or operations engineer, and cost/risk skeptic) blind to each other. Use the median. Investigate any spread of 2 or more points before finalizing. |
| Severity and likelihood | Use independent scorers as above, with the safety lens mandatory for severity. If unsure, choose the higher severity. |
| Concept selection | Pick the highest weighted score only if it meets all musts by prediction and you checked its riskiest assumption. If the top two are within 10%, or the winner flips under a +/-10% weight change, pick the lower-risk option and record the trade-off. |
| Architecture trade-offs | Same as concept selection, with reversibility as a tie-breaker (prefer the option easier to change later). |
| Profile and stage plan | Follow `CORE/tools/profiling.md` recipes. If uncertain, choose the more rigorous recipe. |
| Waive a requirement | Only a should or could requirement, with a recorded reason and impact on key success measures. Never waive a must. A missed must fails the gate. |
| Go / no-go (Stage 0) | Go only if a credible need appears in cited evidence, the first-principles bound allows the target measure, and a differentiated position against incumbents is plausible. Otherwise recommend no-go or pivot and stop at checkpoint H2. |
| Scope cut under time or budget limits | Cut coulds first, then lowest-importance shoulds. Never cut musts. Record the cut. |

## 3. Independence

A single model converges early and agrees with itself. Counter that bias:
- Ideation: run several ideation subagents with different lenses (morphological, TRIZ, analogy, personas, constraint flips) per `CORE/tools/ideation.md`, blind to each other. Merge afterwards, then run titles, diversify, and expand.
- Evaluation: use independent scorers as described in the decision rules.
- Review: keep the gate reviewer blind to the conversation (see `gate.md`).
- History: keep rejected alternatives and reasons in `decisions.md` so later stages can revisit them when a revisit condition is met.

## 4. Prohibited actions

Never do any of the following:
- Claim a requirement is verified without the evidence its method requires.
- Invent user quotes, test results, prices, or citations.
- Pick the first idea and backfill a rationale.
- Let a schedule or demo override a failed must requirement.
- Hide a known risk to pass a gate.
