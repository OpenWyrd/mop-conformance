# MOP Conformance Vector Schema

`MOP-001 §9 normative.` Apache-2.0.

A conformance vector is a single self-contained JSON document. One file, one
test. No cross-references, no shared fixtures, no environment. If a runner can
read the vector and write a diff, that's the whole contract.

Two impls (TS reference, Go impl-2, future Rust/Python) MUST round-trip every
vector byte-for-byte after canonicalization. Bytes drift, interop dies.

---

## 1. Top-level fields

```jsonc
{
  "name":             string,   // human-readable, unique within file
  "mop_version":      string,   // pinned, e.g. "MOP-001@0.1.0"
  "category":         string,   // see §3
  "vector_id":        string,   // stable slug, e.g. "envelope-roundtrip-001"
  "spec_refs":        [string], // e.g. ["spec_mop_v1.md §7", "ADR-021"]
  "inputs":           object,   // §4 — every byte that goes in
  "expected_outputs": object,   // §5 — every byte that comes out
  "notes":            string    // human prose; never load-bearing
}
```

All binary fields are **base64url, no padding** (RFC 4648 §5). Hex is only
permitted for fields that are conventionally hex in the wider crypto literature
(SHA-256 digests, secp256k1 raw scalars in test fixtures); when used, the field
name MUST end in `_hex`.

Numbers are JSON numbers (IEEE-754 doubles) only when they fit safely in 2^53.
Anything that could exceed — uint64 timestamps, expiries — is a decimal string
in a `_str` field. The runner casts to bigint.

---

## 2. Determinism contract

Vectors MUST eliminate every non-deterministic input the protocol normally
draws from CSPRNG:

- **Handle** — supplied as `inputs.handle_b64u` (12 random bytes per
  `compose.ts:91`); MUST NOT be regenerated.
- **AES-GCM IV** — supplied as `inputs.iv_b64u` (12 bytes per
  `envelope.ts:58`); MUST NOT be regenerated.
- **BIP-39 seed** — supplied as `inputs.seed_hex` (64 bytes); MUST NOT be
  derived from a fresh mnemonic.
- **Schnorr nonce** — BIP-340 deterministic (RFC 6979-ish via tagged hash);
  no extra input needed, but the resulting signature MUST be exact.
- **Clock** — supplied as `inputs.now_ms` and `inputs.publish_timestamp_ms`;
  MUST NOT be `Date.now()`.

Implementations MUST expose a test seam (CLI flag, env var, or signed
`conformance encode` subcommand per `runner/README.md`) that injects these
values. An impl that cannot inject IVs is non-conformant.

---

## 3. Categories (v1 frozen set)

| Category                           | Tests                                                    |
|------------------------------------|----------------------------------------------------------|
| `envelope/round-trip`              | encrypt(plaintext, k_read, handle, expires, replies) → envelope; decrypt back |
| `envelope/aad-tamper-reject`       | flip a bit in AAD inputs, decrypt MUST fail closed       |
| `url/build`                        | (origin, handle, k_read) → fragment URL string           |
| `url/parse-fragment`               | URL string → {handle, k_read} via fragment form          |
| `url/parse-public-legacy`          | path form `/w/{h}/k/{k}` parses; composer never emits it |
| `url/parse-reject`                 | malformed URLs → `{form:"invalid", reason:...}`          |
| `signature/publish-message`        | publishMessage hash + Schnorr sign → signature           |
| `signature/delete-message`         | deleteMessage hash + Schnorr sign                        |
| `signature/fetch-replies`          | fetchRepliesMessage hash + Schnorr sign                  |
| `signature/presence-check`         | presenceCheckMessage hash + Schnorr sign                 |
| `signature/authorship-attestation` | static attestation: signs target_handle only             |
| `signature/verify`                 | (msg, pubkey, sig) → bool; both impls MUST agree         |
| `ecdh/agreement`                   | reserved — secp256k1 ECDH for future ECIES               |
| `aad/canonicalization`             | AAD = ver(1) ‖ handle(12) ‖ expires_be(8) ‖ replies(1)   |
| `aad/permanent-binding`            | ttl=0 ⇒ AAD binds to PERMANENT_EXPIRES_AT_MS, NOT live   |
| `hd/derive-origin-key`             | m/300'/n' (both hardened) → k_origin keypair             |
| `hd/derive-read-key`               | HKDF-SHA256(seed, "", "sendwyrd:k_read"‖n_be4, 32)       |
| `hd/mnemonic-to-seed`              | BIP-39 PBKDF2-HMAC-SHA512                                |
| `base64url/strict`                 | empty, single-byte, edge lengths, padding-MUST-reject    |
| `json/canonicalization`            | JCS / RFC 8785 — key order, escapes, Unicode, numbers    |

Categories not listed here are `[RESERVED]` and MUST be rejected by the runner
(exit 3, unsupported).

---

## 4. `inputs` shape (per category)

### 4.1 `envelope/round-trip`

```jsonc
{
  "plaintext_utf8":       string,   // body, ≤ 300 codepoints
  "k_read_b64u":          string,   // 32 bytes
  "handle_b64u":          string,   // 12 bytes
  "iv_b64u":              string,   // 12 bytes
  "expires_at_ms_str":    string,   // uint64 decimal
  "replies_enabled":      boolean
}
```

### 4.2 `aad/permanent-binding`

```jsonc
{
  "plaintext_utf8":       string,
  "k_read_b64u":          string,
  "handle_b64u":          string,
  "iv_b64u":              string,
  "ttl_seconds":          0,                  // sentinel; MUST be 0
  "publish_timestamp_ms_str": string,         // any valid ms
  "replies_enabled":      boolean,
  "_assertion": "AAD MUST bind to PERMANENT_EXPIRES_AT_MS = 253370764800000, NOT publish_timestamp_ms + ttl*1000."
}
```

### 4.3 `signature/publish-message`

```jsonc
{
  "k_origin_priv_hex":      string,           // 32 bytes
  "handle_b64u":            string,
  "envelope_b64u":          string,           // exact bytes from a §4.1 vector
  "ttl_seconds":            number,
  "replies_enabled":        boolean,
  "publish_timestamp_ms_str": string
}
```

### 4.4 `url/build`, `url/parse-*`

```jsonc
{
  "origin":     string,    // "https://sendwyrd.com" or "https://relay.example"
  "handle_b64u": string,   // 16 chars
  "k_read_b64u": string,   // 43 chars
  "input_url":  string     // for parse-* only
}
```

### 4.5 `hd/derive-origin-key`, `hd/derive-read-key`

```jsonc
{
  "seed_hex":   string,    // 64 bytes (BIP-39 seed, post-PBKDF2)
  "n":          number     // unsigned 31-bit integer
}
```

### 4.6 `base64url/strict`

```jsonc
{
  "raw_bytes_hex":  string,    // for encode tests
  "encoded":        string,    // for decode tests
  "must_reject":    boolean,   // true ⇒ decode MUST throw / return error
  "rejection_class": string    // "padding_present" | "non_alphabet_char" | "wrong_length"
}
```

### 4.7 `json/canonicalization`

```jsonc
{
  "object": <any>,                // arbitrary JSON value
  "_note":  "expected_outputs.canonical_utf8 is the JCS form"
}
```

---

## 5. `expected_outputs` shape

Mirrors inputs by category. All binary outputs are base64url. Numeric outputs
that exceed 2^53 are `_str`. Where the protocol has a derived public artifact
(e.g. `k_origin_pub_b64u`), it is included verbatim — runners SHOULD assert all
such derived fields, not just the headline output.

`expected_outputs` MAY contain the literal sentinel `[COMPUTE: from reference impl]`
for fields that have not yet been populated by the TS reference. CI populates;
humans review the diff; humans commit. Vectors with sentinels MUST NOT block
release — the runner skips them with exit 3.

---

## 6. AAD-binding edge case (the footgun)

The `aad/permanent-binding` category exists because `compose.ts:100-103` and
`envelope.ts:151-165` together encode a non-obvious invariant:

> When `ttl_seconds == 0`, the AAD `expires_at_be` field MUST be the constant
> `PERMANENT_EXPIRES_AT_MS = 253_370_764_800_000`, not `now_ms + 0`.

An impl that "helpfully" computes `expires_at = now_ms` for ttl=0 will produce
envelopes that decrypt fine on its own clock but fail tag verification against
the reference impl. The vector MUST exercise both encrypt and decrypt against
this constant.

Permanent rows also break any future "decrypt your own attestation history"
flow that reads `expires_at` from server state — the server returns the
constant, but a client that stores a different value (e.g. `0`, `null`) loses
the AAD binding. Vectors document this explicitly so impls don't reinvent
storage shapes.

---

## 7. JSON canonicalization (RFC 8785 / JCS)

The protocol does NOT canonicalize the publish payload JSON — signatures are
over a binary-concatenation message (`sign.ts`), not over JSON. JCS appears in
two surfaces:

1. **Vector files themselves** — to make `git diff` of vectors meaningful.
2. **Future federation surfaces** (relay-to-relay sync, registry metadata).

JCS rules (RFC 8785 §3):

- Keys sorted lexicographically by UTF-16 code units.
- Numbers: integers as integers; floats per ECMA-262 7.1.12.1 (no trailing
  zeros, no `+` exponent sign, `-0` becomes `0`).
- Strings: `\uXXXX` for control chars only; HTML-unsafe chars (`<`, `>`, `&`)
  are NOT escaped. Non-BMP chars are surrogate pairs.
- No insignificant whitespace.
- `null` and absent fields are NOT equivalent — vectors test both.

---

## 8. Runner contract (summary)

See `runner/README.md`. Exit codes are normative:

| Code | Meaning                                    |
|------|--------------------------------------------|
| 0    | actual == expected, byte-for-byte          |
| 1    | mismatch (diff written to stdout as JSON)  |
| 2    | parse error (vector malformed)             |
| 3    | unsupported (category not implemented, or `[COMPUTE:]` sentinel present) |
