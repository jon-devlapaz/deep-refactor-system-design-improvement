# Pilot protocol

## Purpose

Test whether one behavior-preserving refactoring improves a representative next change. The pilot is an experiment, not a repository cleanup campaign.

## Entry conditions

Begin only when all conditions hold:

- A bounded subsystem has a named owner or ownership hypothesis.
- A real upcoming change is known and currently difficult to locate or reason about.
- Existing behavior can be protected by executable gates.
- The candidate can be isolated and discarded.
- A human reviewer can judge the answer key and final patch.
- The experiment fits within declared time, cost, and iteration budgets.

Do not begin with an entire repository.

## Choose the first change

Prefer a case where one changeable decision is duplicated or leaked across modules. The first permitted refactoring form is:

> Localize one leaked decision behind one stable contract without changing externally observable behavior.

Examples include parsing rules, retry policy, source classification, serialization, or validation knowledge duplicated across callers.

Avoid for the first pilot:

- public API redesign;
- schema or data migration;
- concurrency or distributed consistency changes;
- broad renaming campaigns;
- framework replacement;
- test-poor critical paths.

## Freeze the task pack

Create three tasks before any mutation:

1. **Owner localization:** Where should behavior `X` change, and which contract owns it?
2. **Impact prediction:** If contract `Y` changes, which modules, callers, invariants, and tests are affected?
3. **Safe extension:** What is the smallest complete change for behavior `Z`, and how should it be verified?

The answer key records required facts and acceptable alternatives. Store it outside the mutator's context. Validate the pack against [`task-pack.schema.json`](../schemas/task-pack.schema.json).

## Baseline

Run at least three clean reader trials against the base revision.

For each trial, record:

- model and version;
- system instructions and available tools;
- task order;
- semantic answer;
- files opened;
- tool calls;
- input and output tokens;
- elapsed time;
- confidence;
- proposed change owner;
- proposed verification.

If possible, include at least one human reader. Human and agent results remain separate; neither is a substitute for the other.

## Candidate

Ask the mutator for two to four bounded hypotheses, but execute only one candidate. The candidate must state:

- the complexity symptom;
- the knowledge that currently leaks;
- the proposed owner;
- behavior that must remain invariant;
- expected reader improvement;
- touched scope;
- rollback path.

Apply it in an isolated worktree. Do not batch unrelated cleanup.

## Hard verification

Run the frozen repository-specific gate set. Typical gates include:

- formatter check;
- linter;
- type checker;
- unit tests;
- integration or acceptance tests;
- contract or property tests;
- build;
- repository-specific boundary checks.

A check proves only its stated invariant. Record unavailable coverage explicitly. Any failed required gate rejects the candidate.

## Blinded candidate probes

Run at least three new reader trials against the candidate.

Readers must not receive:

- the diff;
- the refactoring hypothesis;
- baseline results;
- the candidate label;
- prior reader or mutator sessions;
- findings that reveal the expected answer.

Use equivalent model, tool, budget, and task settings. Randomize variant order when the execution environment permits it.

## Follow-up change

The highest-value probe is an actual representative change, performed by a fresh reader in a disposable candidate workspace.

Record:

- whether the correct owner was changed;
- unnecessary files touched;
- behavior and regression correctness;
- review corrections;
- reverted work;
- elapsed time and context consumed.

The implementation is experiment evidence. It does not automatically become product code.

## Decision

Compare medians while preserving every raw trial. Three trials characterize obvious instability; they do not establish statistical proof.

An eligible candidate must:

- pass every hard gate;
- avoid material semantic regression;
- improve at least one declared outcome beyond its minimum effect;
- avoid unacceptable counter-regression;
- receive human confirmation.

Use `escalate` when evidence is inconsistent or incomplete.

## Stop conditions

Stop the pilot when:

- a candidate meets the frozen acceptance boundary;
- three candidates fail to improve the outcome;
- measurement cost exceeds the plausible value of the next change;
- tasks or rubrics were contaminated after seeing a candidate;
- hard gates are inadequate to support behavior-preservation claims;
- the work requires a migration rather than a refactoring protocol.

## Pilot report

The report should answer only:

1. What next change was being made cheaper or safer?
2. What behavior remained invariant, and which checks exercised it?
3. What changed structurally?
4. What did fresh readers do differently?
5. Did a representative follow-up change improve?
6. What regressed or remained unknown?
7. Was the candidate retained, rejected, or escalated, and why?
8. What should be removed from the protocol before another run?
