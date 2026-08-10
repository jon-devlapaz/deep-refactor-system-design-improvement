# Agent instructions

This repository specifies an experiment; it does not yet implement a production harness.

## Required reading order

1. [README.md](README.md)
2. [ZEN.md](ZEN.md)
3. [docs/architecture.md](docs/architecture.md)
4. [docs/pilot-protocol.md](docs/pilot-protocol.md)
5. [docs/evidence-contract.md](docs/evidence-contract.md)
6. [FINDINGS.md](FINDINGS.md)

## Operating constraints

- Begin with a bounded outcome, authority, invariants, and proof.
- Preserve the strict distinction between refactoring and architectural migration.
- Do not claim behavior preservation without executing the named hard gates.
- Do not collapse hard gates, comprehension, context cost, and architecture sensors into one score.
- Do not let a mutator grade or retain its own change.
- Freeze reader tasks before mutation and keep reader sessions blinded.
- Prefer one reversible candidate over batches of speculative edits.
- Treat measurements as evidence for a decision, not proof of perfect design.
- Record rejected candidates, uncertainty, and adverse evidence in the same durable format as successes.
- Add a new abstraction or artifact only when an existing owner cannot hold the responsibility clearly.

Before claiming the repository is valid, run `make check` and state precisely what it proves.

## Current acceptance boundary

The next milestone is one replayable pilot demonstrating that behavior was preserved and that a fresh reader completed a representative follow-up change more correctly or with less rework. Implementation beyond that pilot is premature.
