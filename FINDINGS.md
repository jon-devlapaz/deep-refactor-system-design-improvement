# Findings, learnings, and antipatterns

This is a running, append-only navigation log. Raw run evidence belongs in versioned iteration receipts; this file summarizes reusable observations and retains adverse evidence.

## 2026-08-09 · Initial system research

### Findings

- In a bounded GitHub search completed on 2026-08-09, no inspected public project combined isolated target-code mutation, hard behavior gates, blinded fresh-reader evaluation, automatic rejection, durable learning, and explicit stopping in one qualified drop-in harness. This is search coverage, not proof that no such project exists.
- OpenHarness supplies useful execution primitives, including clean agent runs, permissions, worktrees, checkpoints, verification, telemetry, and evaluation infrastructure.
- Better Harness supplies an evidence-bounded review and learning model, but reviews the surrounding agent workflow rather than running this target-code optimization loop.
- OpenAI's Agentic Legibility supplies useful repository-visible sensors, but its own contract treats them as heuristics and excludes entropy control.
- Existing optimization loops commonly collapse performance into a scalar. That is unsafe when correctness, semantic comprehension, context cost, and architecture proxies have different decision roles.

### Learnings

- The potentially novel contribution is the fitness protocol connecting refactoring to fresh-reader performance, not worktree or agent orchestration mechanics.
- The decisive outcome should be a representative follow-up change, not a documentation score or comprehension questionnaire alone.
- Skills and personas are mutation policies. A controller must own lifecycle, authority, evidence, rollback, and stopping.
- Search over refactorings is discrete and constrained. “Gradient descent” is a metaphor; constrained local or Pareto search is the more accurate model.
- Architecture is partly shared understanding, but repository legibility cannot replace domain conversations, pairing, or accountable human judgment.

### Antipatterns

- **Self-grading mutator:** allowing the same context that proposed a change to evaluate and retain it.
- **Scalar architecture score:** allowing a weighted number to hide a failed invariant or semantic regression.
- **Documentation theater:** improving files that a rubric recognizes without improving a real next change.
- **Unbounded cleanup:** beginning with the entire repository or batching unrelated refactorings.
- **Terminology laundering:** calling behavior-changing migration work “refactoring” to imply lower risk.
- **Harness bureaucracy:** spending more on experiment machinery than the plausible cost of the change it protects.
- **Success-only memory:** preserving accepted candidates while discarding rejections, uncertainty, or adverse evidence.

### Unknowns

- Whether fresh-agent comprehension correlates strongly enough with junior-engineer comprehension to use one as a proxy for the other.
- Whether three paired trials provide sufficiently stable direction for useful decisions on current agent models.
- Which context-cost measures predict reduced rework rather than merely faster but shallower answers.
- Whether the experiment premium is justified for ordinary refactorings outside high-entropy boundaries.
