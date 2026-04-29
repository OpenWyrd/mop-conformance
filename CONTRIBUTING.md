# Contributing to OpenWyrd MOP Conformance

DCO sign-offs (`git commit -s`). No CLA. See [`openwyrd/mop`'s `CONTRIBUTING.md`](https://github.com/openwyrd/mop/blob/main/CONTRIBUTING.md) for the full DCO policy.

## Adding a vector

A new vector PR must include:

1. The vector file under `vectors/vX/<NN>-<short-name>.json` matching the schema in `vectors/SCHEMA.md`.
2. **Rationale**: which edge case this catches that existing vectors don't. "Coverage for X" is not enough — explain the failure mode a non-conforming implementation would exhibit and which spec clause they'd be violating.
3. Fully-specified inputs (seeds, plaintexts, nonces, timestamps — every byte). The reference implementation will fill in `[COMPUTE:]` outputs in CI; you do not need to run the crypto yourself.

## Adding an implementation

1. Implement the CLI contract in `runner/README.md`.
2. Submit a PR adding `results/<impl>/<date>.json` with your run output. CI verifies the result was actually produced by your binary on the stated commit.
3. Once merged, your impl appears in the compliance matrix.

## What gets rejected

- Vectors that test implementation-specific behavior rather than spec-mandated behavior.
- Vectors with under-specified inputs (any non-determinism = unreproducible test).
- Compliance results from a private fork — the binary must be reproducibly built from a public source tree.
