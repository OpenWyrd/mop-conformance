# OpenWyrd MOP — Conformance Suite

Empirical interop proof. A claim of MOP compliance means: "this implementation passes the conformance vectors at MOP version X, on stated date Y." No test pass, no compliance claim.

## What's here

```
mop-conformance/
├── vectors/
│   ├── SCHEMA.md             # JSON schema + categories every vector covers
│   └── v1/                   # Vectors pinned to MOP-001@1.0.x
│       └── 00-canonical-envelope.json
├── runner/
│   └── README.md             # CLI contract every implementation must expose
└── results/                  # CI publishes pass/fail history here (one dir per impl)
```

## How an implementation claims compliance

1. Implement the CLI contract in [`runner/README.md`](runner/README.md).
2. Run every vector in `vectors/v1/` (or whatever MOP-NNN version you target).
3. Publish the resulting JSON to `results/<impl-name>/<date>.json` via PR.
4. CI cross-checks: same inputs, same outputs across implementations.

A green badge on `<impl>` means: most recent run, all vectors at the stated MOP version, passed. The badge updates only on signed PRs from maintainers; you can't self-mint compliance.

## Categories covered at v1

- Envelope round-trip (encrypt → decrypt across impls)
- Capability URL construction + parsing
- ECDSA signature verification (secp256k1)
- ECDH shared-secret derivation (secp256k1)
- AAD canonicalization
- Permanent-row AAD binding (the `PERMANENT_EXPIRES_AT_MS` rule from MOP-001 §7)
- base64url strictness (RFC 4648 §5, no padding, must reject ill-formed)
- JSON canonicalization (RFC 8785 / JCS)

Detailed schema in [`vectors/SCHEMA.md`](vectors/SCHEMA.md).

## License

Apache-2.0. Vendors may ship this suite inside proprietary CI without copyleft drag.

## Contributing

DCO sign-offs (`git commit -s`). New vectors are welcome; PRs must include rationale (what edge case this catches that existing vectors miss). See `mop/CONTRIBUTING.md`.
