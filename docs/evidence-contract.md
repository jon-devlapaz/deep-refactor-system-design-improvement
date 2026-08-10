# Evidence contract

## Purpose

The evidence store preserves enough information to replay the decision without turning agent memory or prose summaries into authority.

The authoritative artifact for one candidate is an iteration receipt conforming to [`iteration-receipt.schema.json`](../schemas/iteration-receipt.schema.json).

## Evidence classes

Keep these classes distinct:

| Class | Examples | Decision role |
|---|---|---|
| Hard gate | Test exit, build result, contract check | Eligibility constraint |
| Semantic probe | Owner selection, invariant recall, follow-up correctness | Primary changeability evidence |
| Context cost | Tokens, files, calls, time, rework | Efficiency evidence |
| Architecture sensor | Dependency direction, coupling, legibility | Diagnostic evidence |
| Human judgment | Review finding, accepted alternative, risk escalation | Accountable decision |
| Unknown | Missing coverage, unstable probe, unavailable tool | Blocks or lowers confidence |

No class silently substitutes for another.

## Receipts

Each state transition appends a receipt event. The final iteration receipt includes:

- schema and policy versions;
- run and iteration identifiers;
- base revision and bounded scope;
- frozen objective, hypothesis, and invariants;
- patch digest and touched paths;
- hard-gate observations;
- blinded trial observations;
- architecture sensors;
- raw and aggregate measures;
- outcome and reasons;
- findings, antipatterns, and unknowns;
- timestamps and tool/model identities.

Store content digests for task packs, policies, prompts, and patches so evidence can be associated with the exact protocol used.

## Append-only learning

Accepted and rejected candidates have equal evidentiary status. Never delete a rejection because a later candidate succeeded.

Reusable observations belong in [`FINDINGS.md`](../FINDINGS.md) only after the run receipt exists. The findings log is a navigational summary, not the raw record.

Classify entries as:

- **Finding:** an observed condition tied to evidence.
- **Learning:** a reusable interpretation supported by one or more findings.
- **Antipattern:** a recurring move that increased risk, ambiguity, or experiment cost.
- **Unknown:** an unresolved condition that could change the decision.

## Privacy and containment

Agent transcripts and patches may contain proprietary code, credentials, or user data. A future implementation must:

- redact secrets before durable storage;
- make transcript retention explicit;
- keep local run artifacts ignored by default;
- separate shareable summaries from restricted raw evidence;
- record when redaction prevents full replay;
- never publish a run artifact merely because the controller repository is public.

## Evidence quality rules

- Record command, working directory, exit status, and timestamp for executable checks.
- Record the exact model/provider identifier when available; label it unknown otherwise.
- Preserve failed parses and unavailable telemetry instead of inventing defaults.
- Do not convert confidence into correctness.
- Do not call a score causal evidence without a controlled comparison.
- Do not call a controlled comparison general evidence beyond its subsystem, task, and model population.
- A later comparable change is stronger evidence than an immediate comprehension questionnaire.
