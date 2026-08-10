# Architecture contract

## Decision

Build a host-agnostic experiment controller. Use coding-agent products through adapters; do not place lifecycle authority inside an agent prompt, skill, plugin, or vendor-specific harness.

The first adapter candidate is OpenHarness v2.47.0 at inspected commit `2a7b7b8e1c0b132241d0eebb906dc86863ca19d8` because it exposes clean sessions, working-directory control, permission gates, telemetry, worktrees, and evaluation primitives. This is a research conclusion, not an adopted dependency.

## Outcome

For one bounded subsystem and one representative future change, determine whether a behavior-preserving structural change makes the next correct change clearer and cheaper for a fresh reader.

The experiment optimizes neither source-code aesthetics nor the number of modules. Its outcome is changeability.

## Authority boundary

Only `RefactorController` may:

- create or discard candidate workspaces;
- advance the state machine;
- enforce budgets and stop conditions;
- ask the evaluator for a decision;
- retain a candidate;
- write the authoritative iteration receipt.

The mutator may edit only its candidate workspace. The reader is read-only. The evaluator observes evidence but does not modify code. Human review remains mandatory during the proof of concept.

## Invariants

1. Exactly one candidate mutation is evaluated per iteration.
2. Reader tasks and rubrics are frozen before the baseline.
3. Baseline and candidate readers use equivalent models, tools, limits, and repository access.
4. Readers receive no diff, planner rationale, previous session, or variant label.
5. Hard behavior and safety gates cannot be outweighed by soft metrics.
6. Raw observations remain available; aggregates never replace them.
7. Rejected candidates do not alter the source branch.
8. Uncertainty can produce `escalate`; the system is not forced to accept or reject.
9. Every transition produces a durable receipt.
10. Public or operational contract changes leave the refactoring protocol and enter a future migration protocol.

## Four modules

### `RefactorController`

**Promise:** run one bounded experiment from a known revision to a retained, rejected, escalated, or stopped result.

It hides worktree mechanics, state transitions, iteration limits, risk policy, and cleanup. Callers supply an outcome and evidence boundary, not shell commands for each lifecycle step.

```text
RefactorController.run(RunSpec) -> RunResult
```

### `AgentRuntime`

**Promise:** execute one isolated mutation session or one clean reader session and return raw, provider-neutral evidence.

It hides provider APIs, model configuration, tool protocols, token accounting, and process cleanup.

```text
AgentRuntime.mutate(MutationTask) -> MutationEvidence
AgentRuntime.read(ReaderTask)     -> ReaderEvidence
```

Mutator and reader calls always create distinct sessions. Implementations must make prior context an explicit input; absence means clean context.

### `FitnessEvaluator`

**Promise:** measure a workspace under a frozen protocol and decide whether candidate evidence is admissible, improved, regressed, or inconclusive.

It owns hard gates, reader-probe execution, aggregation, tolerances, architecture sensors, comparison, and uncertainty. These responsibilities share the same knowledge and therefore belong behind one interface.

```text
FitnessEvaluator.measure(Workspace, TaskPack) -> FitnessSnapshot
FitnessEvaluator.compare(base, candidate)     -> Decision
```

### `EvidenceStore`

**Promise:** preserve an append-only, schema-versioned account of actions, raw observations, decisions, findings, antipatterns, and uncertainty.

It hides storage format and indexing. Agent memory may help a session but is never authoritative history.

```text
EvidenceStore.record(RunEvent)
EvidenceStore.load(RunId) -> RunHistory
```

## State machine

```text
CREATED
  -> BASELINED
  -> PLANNED
  -> MUTATED
  -> VERIFIED
  -> PROBED
  -> DECIDED
       -> RETAINED
       -> REJECTED
       -> ESCALATED
  -> STOPPED
```

Invalid transitions fail closed. A failed hard gate goes directly from `VERIFIED` to `REJECTED`. An unavailable gate goes to `ESCALATED`, because absence of proof is not a failed behavior test and is not permission to continue.

## Fitness model

For workspace `x`:

```text
F(x) = {
  H: hard gate evidence,
  S: semantic comprehension evidence,
  C: context-cost evidence,
  A: architecture-sensor evidence
}
```

- `H` includes tests, type checking, builds, contracts, security checks, and repository-specific invariants.
- `S` includes correct owner selection, dependency understanding, invariant recall, and follow-up change correctness.
- `C` includes tokens, files inspected, tool calls, elapsed time, and rework.
- `A` may include dependency direction, change amplification, coupling, legibility, and interface-depth proxies.

`A` is diagnostic. It cannot compensate for failed `H` or degraded `S`.

## Decision policy

A candidate is eligible for retention only when:

```text
all hard gates pass

and semantic comprehension does not regress beyond its declared tolerance

and at least one semantic, context-cost, or architecture measure
improves beyond its declared minimum effect

and no counter-metric regresses beyond its declared tolerance
```

The policy is a constrained Pareto comparison, not a weighted universal score. The receipt records every decisive measure and tolerance.

During the proof of concept, an eligible result is `escalate` until a human explicitly confirms retention.

## Stop policy

Stop when any of these is true:

- the acceptance boundary is proven;
- no legal bounded candidate remains;
- three consecutive candidates produce no accepted improvement;
- a required hard gate cannot execute reliably;
- the reader protocol is unblinded or inconsistent;
- probe variance prevents a trustworthy comparison;
- the scope, owner, or contract boundary becomes ambiguous;
- a candidate changes an unauthorized public or operational contract;
- the time, cost, turn, or iteration budget is exhausted.

## Premium and countercase

This harness adds experiment design, repeated agent runs, evidence storage, review, and maintenance. Those costs are justified only when they reduce the cost or risk of subsequent valuable changes.

Failure modes include:

- optimizing code for a rubric instead of domain behavior;
- mistaking model familiarity for human comprehension;
- creating an architectural approval bottleneck;
- making obvious refactorings more expensive than their risk warrants;
- improving local scores while degrading global conceptual integrity;
- generating findings and documentation that nobody uses;
- trusting weak tests to prove behavior preservation.

If comprehension proxies improve but representative follow-up changes do not, the fitness protocol has failed and must not be expanded.

## Adapter boundary

The first implementation should consume only a host's public SDK or headless CLI. It should not import unstable internal controller, evaluator, or worktree classes.

An adapter must provide:

- an explicit working directory;
- clean and optionally seeded sessions;
- read-only and mutating permission modes;
- tool-call evidence;
- token, cost, turn, and elapsed-time evidence;
- cancellation and hard limits;
- provider and model identification.

Changing the host adapter must not change task packs, decision policy, evidence schemas, or experiment semantics.
