# MOP Conformance Runner — CLI Contract

`MOP-001 §9 normative.` Apache-2.0.

Every implementation that claims MOP-001 conformance MUST expose the CLI
described here. The runner is impl-agnostic: it shells out to your binary,
feeds it vectors, parses your stdout, and renders a pass/fail report. Your
binary is the unit under test; the runner is the harness.

If your binary cannot satisfy this contract, you cannot claim conformance.
There is no flexibility here — interop is a yes/no property.

---

## 1. Subcommands

```
<binary> conformance encode --vector <path>
<binary> conformance decode --vector <path>
<binary> conformance verify --vector <path>
<binary> conformance categories
```

### 1.1 `conformance encode`

Reads a vector, runs the **producer** side of the operation (encrypt, sign,
build URL, derive key, canonicalize JSON), and emits a single JSON document on
stdout describing actual outputs and their diff vs the vector's
`expected_outputs`.

Inputs the binary MUST inject from the vector (no CSPRNG calls):

- AES-GCM IV
- 12-byte handle bytes
- BIP-39 seed (skip mnemonic-to-seed)
- HD index `n`
- Clock (`now_ms`, `publish_timestamp_ms`, etc.)

If your impl cannot inject IVs/handles/clocks, you MUST add a build flag
(`--features conformance` or equivalent) that exposes a test seam. Conformance
binaries SHOULD NOT ship to production; they exist for CI.

### 1.2 `conformance decode`

Reads a vector encrypted/signed form, runs the **consumer** side (decrypt,
verify, parse URL), emits actual decoded outputs + diff. Used for vectors that
are bound to the reference impl's outputs (e.g. you cannot regenerate an
envelope deterministically without injection seams, but you can decode one).

### 1.3 `conformance verify`

Convenience: encode + decode + assert round-trip equality. Vectors that
specify both `inputs` and `expected_outputs` for a round-trip category
(`envelope/round-trip`) MAY be run via `verify` alone.

### 1.4 `conformance categories`

Emits the JSON list of supported categories, e.g.

```json
{"supported": ["envelope/round-trip", "url/build", "url/parse-fragment"]}
```

Used by the runner to skip vectors with `category` your impl doesn't claim.
Skipping is exit code 3, not 0.

---

## 2. Stdout format

Exactly one JSON document, written to stdout. Nothing else on stdout — logs go
to stderr. Trailing newline OK. Pretty-printing OK; JCS not required for
runner output.

```jsonc
{
  "vector_id":      string,
  "category":       string,
  "result":         "pass" | "fail" | "parse_error" | "unsupported",
  "actual_outputs": object,            // mirrors expected_outputs shape
  "diff":           [DiffEntry],       // empty on pass
  "impl_name":      string,            // e.g. "sendwyrd-ts@0.1.0"
  "impl_commit":    string,            // git sha
  "duration_ms":    number,
  "warnings":       [string]           // optional; non-fatal soft-fails
}
```

```jsonc
DiffEntry := {
  "path":     string,    // JSON pointer, e.g. "/expected_outputs/envelope_b64u"
  "expected": <any>,
  "actual":   <any>,
  "kind":     "value_mismatch" | "missing_actual" | "extra_actual" | "type_mismatch"
}
```

Binary fields in `diff` MUST be base64url; the runner shows hex in the rendered
report but vectors are the source of truth.

---

## 3. Exit codes (normative)

| Code | Meaning                                                        |
|------|----------------------------------------------------------------|
| 0    | `result == "pass"` — every assertion held byte-for-byte        |
| 1    | `result == "fail"` — at least one diff entry                   |
| 2    | `result == "parse_error"` — vector malformed, schema violation |
| 3    | `result == "unsupported"` — category not implemented, or `expected_outputs` contains `[COMPUTE:]` sentinel |

Code 3 is NOT a failure for CI gating: it means "this binary cannot speak to
this vector." CI fails the run if and only if the count of expected categories
exceeds `categories` output, OR exit 1 occurred.

The runner aggregates: 0 if every vector is 0 or 3, 1 if any vector is 1, 2 if
any vector is 2. Exit 3 is informational at the aggregate level.

---

## 4. stderr / logging

stderr is unstructured. Recommended: one line per major step, prefixed with
`[conformance]`. The runner captures stderr and attaches it to the report on
failure but does NOT parse it.

Implementations MUST NOT print to stdout for any reason other than the result
JSON. A stray `console.log` in a helper breaks the runner.

---

## 5. Determinism guarantees

A conformance binary is deterministic by construction:

- **No CSPRNG.** Every random byte comes from the vector. If your code paths
  call `crypto.getRandomValues` / `rand.Read` / `os.urandom`, you MUST gate
  them behind a test seam that returns vector bytes when active.
- **No clock.** Every `Date.now()` / `time.Now()` reads from the vector.
- **No env-dependent canonicalization.** No `LC_COLLATE`-sensitive sorts; JCS
  is byte-sorted.

Two runs of the same binary on the same vector MUST produce byte-identical
stdout. CI compares stdout byte-for-byte across re-runs as a deterministic
sanity check before comparing across impls.

---

## 6. Reference invocation

```
sendwyrd-ts conformance encode --vector vectors/v1/00-canonical-envelope.json
```

```
mop-go conformance encode --vector vectors/v1/00-canonical-envelope.json
```

The runner (`runner/main.{ts,go,py}`, TBD) walks `vectors/v1/**.json`, fans
out to all registered impls, collects stdout, computes pairwise diff, fails
the build if any pair disagrees. A vector with `[COMPUTE:]` sentinels is
populated by the TS reference run, then committed back into the vector file —
that commit promotes the vector to "load-bearing" for all other impls.

---

## 7. Versioning

Vectors are versioned by directory: `vectors/v1/`, `vectors/v2/`. A binary
MAY support multiple versions; `conformance categories` SHOULD report which
versions it claims (extension):

```json
{"supported": [...], "vector_versions": ["v1"]}
```

MOP-001 freezes `v1`. New protocol features ship in `v2/` without breaking
existing impls.

---

## 8. Non-goals

- The runner is NOT a fuzzer. Vectors are hand-written or generated from the
  reference impl. Fuzzing belongs in each impl's own test suite.
- The runner is NOT a benchmark. `duration_ms` is reported but not asserted.
- The runner does NOT execute network calls. Publish/fetch/delete signatures
  are tested as pure crypto, not against a live relay. End-to-end relay
  conformance is a separate suite (TBD).
