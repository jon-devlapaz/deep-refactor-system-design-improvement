# Deep Refactor System Design Improvement

An experimental harness for testing whether one behavior-preserving refactoring makes the next correct change clearer to a fresh engineer or coding agent.

## Status

This repository is a proof-of-concept specification. It contains a system contract, evidence schemas, and a bounded experiment. It does **not** yet contain a runnable autonomous refactoring system, and it makes no claim that a codebase can be made perfectly designed.

## Thesis

Maintainability should be judged by the next valuable change:

> Can a fresh reader identify the correct change owner, preserve the relevant invariants, and implement the next change with less rework and no loss of correctness?

The harness tests that proposition with small, reversible changes and explicit evidence.

## The loop

```mermaid
flowchart LR
    B["Freeze outcome and baseline"] --> P["Propose one bounded refactoring"]
    P --> W["Apply it in an isolated worktree"]
    W --> G{"Hard gates pass?"}
    G -->|"no"| R["Reject and record"]
    G -->|"yes"| F["Run blinded fresh-reader probes"]
    F --> D{"Evidence supports improvement?"}
    D -->|"no"| R
    D -->|"uncertain"| E["Escalate to human review"]
    D -->|"yes"| K["Retain candidate"]
    R --> L["Record findings and antipatterns"]
    E --> L
    K --> L
```

The controller owns scope, state, budgets, worktree lifecycle, acceptance, rollback, and stopping. Agents propose changes and perform fresh-reader tasks; they do not grade or retain their own work.

## Working definitions

- **Refactoring:** a change to internal structure that preserves externally observable behavior.
- **Architectural migration:** an intentional change to a public, operational, or data contract. It requires a different protocol and is outside the first pilot.
- **Fresh reader:** a human or agent with no prior session, candidate rationale, diff, or baseline/candidate label.
- **Fitness:** a multidimensional evidence record, not a universal architecture score.
- **Improvement:** all hard gates pass, semantic comprehension does not regress, and at least one maintainability outcome improves without an unacceptable counter-regression.

## Design

The system uses four deep modules:

1. `RefactorController` owns the experiment lifecycle and authority.
2. `AgentRuntime` runs isolated mutator and reader sessions behind a host adapter.
3. `FitnessEvaluator` owns hard gates, probes, comparison, and uncertainty.
4. `EvidenceStore` owns durable facts, decisions, findings, and antipatterns.

See [the architecture contract](docs/architecture.md) and [the evidence contract](docs/evidence-contract.md).

## First proof

The first experiment is intentionally small:

- one bounded subsystem;
- one real upcoming change that is currently difficult to locate;
- one behavior-preserving refactoring;
- three frozen comprehension tasks;
- repeated baseline and candidate trials;
- one real follow-up implementation task;
- human-confirmed retention;
- a maximum of three candidate iterations.

The decisive outcome is not a better rubric score. It is a more correct follow-up change with less rework. See [the pilot protocol](docs/pilot-protocol.md).

## Non-goals

- Perfect or final architecture
- Unreviewed autonomous merging
- Replacing tests, domain expertise, pairing, or design discussion
- Collapsing maintainability into one number
- Rewriting an entire repository in one run
- Rewarding documentation volume or superficial modularity
- Treating an agent's confidence as proof

## Start here

1. Read [ZEN.md](ZEN.md).
2. Read [the architecture contract](docs/architecture.md).
3. Freeze a task pack using [the task-pack schema](schemas/task-pack.schema.json).
4. Run [the pilot protocol](docs/pilot-protocol.md).
5. Record every result using [the iteration-receipt schema](schemas/iteration-receipt.schema.json).
6. Append reusable observations to [FINDINGS.md](FINDINGS.md).

## Validate the specification

```bash
make check
```

The check verifies required artifacts, JSON syntax, relative Markdown links, and trailing whitespace. It does not validate the unimplemented harness or prove the experiment's hypothesis.

## Adjacent foundations

The design intends to build on existing work rather than reproduce it:

- [OpenHarness v2.47.0](https://github.com/zhijiewong/openharness/tree/2a7b7b8e1c0b132241d0eebb906dc86863ca19d8) as a candidate execution adapter, not the system authority
- [Better Harness v0.5.0](https://github.com/QoderAI/better-harness/tree/34e93629239f9ef86eec1aba3bcefc21069ccfe7) for evidence-bounded workflow review and durable findings
- [OpenAI Agentic Legibility](https://github.com/openai/build-hours/blob/6ada288c768249573c6770e1b7983de29690bcf5/24-api-codex/skills/agentic-legibility/SKILL.md) for repository-visible legibility sensors
- [R2E](https://github.com/r2e-project/r2e) for equivalence-testing and dependency-slicing precedent
- Search-based software modularization and multi-objective refactoring research as precedent for discrete, constrained search rather than literal gradient descent

These projects do not endorse this repository. No source code has been copied from them.

## Intellectual context

The working hypothesis is informed by Martin Fowler's public writing on [design stamina](https://martinfowler.com/bliki/DesignStaminaHypothesis.html), [evolutionary design and its enabling practices](https://martinfowler.com/articles/designDead.html), [architecture as important shared understanding](https://martinfowler.com/architecture/), and [human responsibility in agentic programming](https://martinfowler.com/bliki/AgenticProgramming.html).

The architectural fitness-function formulation is associated with Neal Ford, Rebecca Parsons, and Patrick Kua's *Building Evolutionary Architectures*. Fowler is an important contextualizer and cataloger of adjacent ideas, not the inventor or endorser of this system.

## License

[MIT](LICENSE)
