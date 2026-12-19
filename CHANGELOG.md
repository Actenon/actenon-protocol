# Changelog

All notable changes to `actenon-protocol` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the protocol-specific extensions described in [VERSIONING.md](VERSIONING.md).

Note: the version below is the **Python package** version (what `pyproject.toml`,
git tags, and PyPI carry). The **wire protocol** version is declared separately in
[`python/actenon_protocol/version.py`](python/actenon_protocol/version.py)
(`PROTOCOL_VERSION`) and only changes when wire semantics change. The two may
legitimately diverge; see VERSIONING.md § "Protocol version vs package version".

## [1.6.1]

### Changed

* `ecosystem.yaml` (packaged as `actenon_protocol/data/ecosystem.yaml`) now
  lists `actenon-scan` as step 1 and `actenon-airlock` as step 2, and describes
  `actenon-permit`, `actenon-kernel` and `actenon-protocol` as internal layers.
  The README tables in scan, permit and kernel are rendered from this file.
  No wire-format, schema, vector or API changes; wire version stays `1.3.0`.

## [1.6.0]

### Added

* Wire 1.3.0: optional signed `extensions.effect` reservation reference and normative `ACTENON-EFFECT-1` profile. An explicitly configured effect-protected edge must verify ownership and exact action/target/parameters against an atomic ledger. Legacy extension-ignoring verifiers do not acquire this guarantee.
* Portable effect descriptors and SHA256 identity helpers in Python and Node.js TypeScript. Exact and reviewed semantic projections are distinct; attempts, grants and trace nonces do not define a logical effect.
* Consequence evidence distinguishes COMMITTED, NOT_EXECUTED and AMBIGUOUS without renaming stable receipt/result enums. Timeout after dispatch is not non-execution; ambiguity holds the reservation and budget pending trusted reconciliation.
* 27 locked vectors, exercised by the standalone runner, JSON Schemas, Python models and TypeScript helpers. Existing 129 vectors remain byte-identical.

### Fixed

* Strict wire parsing retains arbitrary-precision integers in both TypeScript
  packages and Python. TypeScript now exposes `parseStrict` alongside effect
  helpers; safe integers remain `number`, larger values become `bigint`.
* Canonicalisation runners no longer skip valid large integers or lexical
  floats. Five new frozen vectors cover adjacent large effect amounts, a negative
  arbitrary-precision amount, rounded fractional input and escaped duplicate
  members. All original 156 vector files remain byte-identical.

### Scope

* This is the portable contract and reference implementation, not completed runtime/ledger integration. PostgreSQL coordination, executor ownership, resource verification, reconciliation and full SDK differential testing must pass before effect-protected execution is claimed. No package or tag is published by this change.

## [1.5.0]

### Security

* **`SCOPE_CAPABILITY_MISMATCH` and `SCOPE_MODE_INVALID` are canonical refusal codes.** Package 1.4.0 required verifiers to emit them ([`protocol/13-edge-binding.md`](protocol/13-edge-binding.md)) while the catalogue aliased both to `PARAMETER_MISMATCH`. Trusted disclosure of an edge allow-list failure therefore looked like a parameter mismatch. Public disclosure is still `PROOF_INVALID`. The action hash may match and the refusal is still the capability check.
* **A proof token is not accepted on length or shape.** A verifier that reported any string of 16 or more characters, a `v1.` prefix, or well-formed JSON as a valid proof is non-conformant. No trust root is `ISSUER_UNTRUSTED`. A forged signature is `SIGNATURE_INVALID`. `unauthenticated_refusal` has no token-length argument.
* **Issuers MUST NOT widen an empty capability set.** `scope_capabilities_for_mint` refuses an empty sequence and any capability containing `*`, `?`, `[`, or `]`. The attempted action and `*` are not substitutes. Verification of an omitted allow-list is exactly the intent's own capability; an empty tuple authorises nothing.

### Added

* **Wire `1.2.0`.** Optional `ExecutionProof.extensions`, with `extensions.authority` `{issuer, grant_id, revocable}`. This is the signed grant reference Permit embeds and Airlock's revocation checker reads. Existing 1.0.0 and 1.1.0 artefacts stay valid.
* [`protocol/14-capability-provenance.md`](protocol/14-capability-provenance.md) and [`docs/CAPABILITY_PROVENANCE.md`](docs/CAPABILITY_PROVENANCE.md). The second file is the pin dependents should use. Nothing here is published to PyPI or npm.

### Versioning

* Package MINOR `1.4.0` → `1.5.0`. Wire MINOR `1.1.0` → `1.2.0` (optional field, new `internal_code` values). Kernel and Permit drift tests that assert `PROTOCOL_VERSION == "1.1.0"` update that expectation when they take this pin.

## [1.4.0]

### Added

* **`protocol/13-edge-binding.md` (normative).** A protected edge enforces
  what it declares about itself, after the signature verifies:
  * **E1** — the intent's capability is in the edge's `scope_capabilities`,
    compared exactly. An empty declaration refuses. Code
    `SCOPE_CAPABILITY_MISMATCH`.
  * **E2** — every edge `parameter_constraints` member is in the signed
    `scope.parameter_constraints` and canonically equal. Code
    `PARAMETER_MISMATCH`.
  * **E3** — the signed target satisfies at least one edge
    `resource_selectors` entry. Code `TARGET_MISMATCH`.
  * **E4** — `scope.single_use` is `true`. Code `SCOPE_MODE_INVALID`.
  * **E5** — a revocable `extensions.authority` is checked against the
    issuer's revocation source. The edge fails closed when the source is
    unknown or unreachable. Code `AUTHORITY_REVOKED`.
* `05-proof.md` points to it.

### Security

* Verifiers that accepted and then ignored these context fields executed
  actions outside what the edge declared. For example, an edge declaring
  `payments.read` executed a `payments.refund` proof (kernel differential
  corpus `kernel_diff_v1`). From 1.4.0 such verifiers are non-conformant.
  Executable vectors live in actenon-kernel
  (`edge_binding_cases.json`, `edge_revocation_cases.json`), and the Go and
  Rust SDKs vendor them.

### Versioning

* Package MINOR. The wire `PROTOCOL_VERSION` is unchanged at `1.1.0`: no
  field, schema or canonicalisation changed (see the Versioning note in
  13-edge-binding.md).
* The "Actenon-compatible" pass mark is v1.4.0 in README.md, CONFORMANCE.md,
  conformance/RUNNER_SPEC.md and conformance/generate_vectors.py
  (`test_compatibility_mark_is_consistent_everywhere`).

### Fixed

* **The package ships every JSON Schema.** `execution_result.v1.json` (the
  1.1.0 ExecutionResult union) and `boundary_manifest.v1.json` were never
  copied into the package data. Published 1.1.0–1.3.0 could not validate
  execution results, and the standalone conformance runner crashed outside a
  checkout. A test now requires every `schemas/*.v1.json` to ship
  byte-identical, and the runner falls back to the installed package's
  schemas.
* **`@actenon/protocol-types` 1.4.0 imports under plain Node.js.** Published
  1.3.0 does not (reproduced). npm does not allow a version to be
  republished, so the fix ships as 1.4.0, in step with the Python package.

## [1.3.0] — 2026-07-24

### Fixed

* **Version rollback corrected.** PR #7 lowered `pyproject.toml` from `1.2.0` to
  `1.1.0` to match `version.py` and the README badge, at a point where tag
  `v1.2.0` existed and PyPI already served `1.2.0`. That left `main` labelled
  older than the published package, so a source build produced a mislabelled
  artifact. The mismatch it tried to fix was a conflation of the wire protocol
  version (`PROTOCOL_VERSION`, legitimately `1.1.0`) with the package version.
  A published version is never reduced — the package version moves forward to
  `1.3.0`, which also covers the additive changes below.

### Added

* Pre-compiled JSON refusal catalogue (`python/actenon_protocol/data/catalogue.v1.json`)
  and `scripts/compile_yaml_to_json.py` — the package loads the catalogue with zero
  runtime dependencies; YAML remains the human-editable source of truth (PR #7).
* Optional extras `[types]`, `[yaml]`, `[conformance]`, `[all]` replacing the four
  former unconditional runtime dependencies, making the "zero dependencies" claim
  true (PR #7).
* Expanded `refusal_codes.py` catalogue-loading API (PR #7).
* CI: link-check and test baseline fixes (#5), version-drift gate (#8, since
  superseded by the three-way version-coherence gate).

## [1.2.0] — 2026-07-23 (retroactive entry)

Tagged and published without a changelog entry at the time; recorded here after
the fact.

### Added

* Ecosystem table in the README rendered from `ecosystem.yaml`
  (`actenon_protocol.ecosystem`, PR #4).

## [1.1.0] — 2026-07-22 (retroactive entry)

Tagged and published without a changelog entry at the time; recorded here after
the fact.

### Added

* Protocol `1.1.0` (Prompt 9): `ExecutionResult` discriminated union
  (`BrokeredExecutionResult` | `ResourceOwnedExecutionResult`) and per-mode
  state machines. Purely additive over protocol `1.0.0`.
* PyPI publish workflow.

## [1.0.0] — 2026-07-21

### Context

This is the initial release of `actenon-protocol`. It is the formal extraction of the boundary contract that was previously implicit in the four Actenon implementation repositories (`actenon-kernel`, `actenon-permit`, `actenon-cloud`, `actenon-scan`). The audit baseline for this release is the state of those repos at the following commits:

| Repo | Commit SHA | Audit date |
|---|---|---|
| `actenon-kernel` | `2b080d3574312abbca01f426a96f91c8990e344c` | 2026-07-21 |
| `actenon-permit` | `8d66fdac92888d397d01150899846be2090246b3` | 2026-07-21 |
| `actenon-cloud` | `8af48161eeac5a435f8eacbbbd96f40b9565936e` | 2026-07-20 |
| `actenon-scan` | `10c40df621d0ab9720baf25f4cdf644fc2a7fac2` | 2026-07-21 |

### Added

* **Protocol versioning** — `1.0.0`. See [VERSIONING.md](VERSIONING.md).
* **Canonicalisation profile** — `ACTENON-JCS-STRICT-1` is the canonical label. Strict subset of RFC 8785. Rejects floats. 1 MiB max output. 32-level depth limit. See [canonicalisation/ACTENON-JCS-STRICT-1.md](canonicalisation/ACTENON-JCS-STRICT-1.md).
* **Identifier prefixes** — `intent_`, `authz_`, `grant_`, `proof_`, `exec_`, `rcpt_`, `rful_`. See [identifiers/prefixes.v1.yaml](identifiers/prefixes.v1.yaml).
* **Execution modes** — `brokered` and `resource_owned`. Explicit field on every receipt, refusal, and SDK result. See [protocol/03-execution-modes.md](protocol/03-execution-modes.md).
* **Refusal taxonomy** — 20 canonical refusal codes organised in a two-layer disclosure model (`disclosed_code` for public callers, `internal_code` for trusted callers). See [refusals/catalogue.v1.yaml](refusals/catalogue.v1.yaml).
* **Outcome codes** — `EXECUTED`, `REFUSED`, `PARTIAL`, `UNKNOWN`. See [protocol/08-outcome-codes.md](protocol/08-outcome-codes.md).
* **Schemas** — `ExecutionProof`, `ExecutionReceipt`, `ExecutionRefusal`, `issuer_metadata`, `evidence_link`, `AuthorisedExecutionIntent` (referenced only — the lifecycle is owned by Permit/Cloud), `_common`. See [schemas/](schemas/).
* **Conformance vectors** — valid and invalid fixtures for canonicalisation, proof, receipt, refusal, and execution-mode distinction. See [conformance/vectors/](conformance/vectors/).
* **Conformance suite** — Python implementation of `ACTENON-JCS-STRICT-1` plus pytest tests for canonicalisation, schema validation, identifiers, refusal catalogue, and execution modes. See [conformance/python/](conformance/python/).
* **Python types** — `actenon_protocol` package with pydantic models mirroring the JSON Schemas. See [python/](python/).
* **TypeScript types** — `@actenon/protocol-types` package with hand-written types matching the JSON Schemas. See [typescript/](typescript/).
* **OpenAPI components** — OpenAPI 3.1 components referencing the JSON Schemas. See [openapi/components.yaml](openapi/components.yaml).

### Compatibility decisions

The following decisions preserve compatibility with the audited implementation repos. They are listed here so that future maintainers can understand what was preserved and what was changed.

| Decision | Rationale |
|---|---|
| Adopt `ACTENON-JCS-STRICT-1` as the canonical canonicalisation label | This is the label the Python Kernel uses at HEAD (`actenon/proof/canonical.py:20`). The audit (finding K-01) found that TypeScript/Go/Rust SDKs only accept `RFC8785-JCS`, and docs reference a third label `actenon-jcs-sha256-v1` that no implementation accepts. Picking `ACTENON-JCS-STRICT-1` matches the most-recently-updated implementation; the SDKs will be updated to accept it. |
| Accept `RFC8785-JCS` as a deprecated alias | Historical proofs in the wild carry this label. The canonicalisation logic is identical; only the label differs. Rejecting historical proofs would break existing deployments. |
| Reject `actenon-jcs-sha256-v1` | This label appears only in documentation and conformance suite metadata — never in any implementation's accepted set. Removing it eliminates a drift vector without breaking any real proof. |
| Preserve the 16 existing `FailureCode` enum members as aliases | The Kernel's `outcomes.py` defines `ALLOWED`, `APPROVAL_REQUIRED`, `NOT_ACTIVE`, `REVOKED`, `EXPIRED`, `SCOPE_DENIED`, `OUT_OF_SCOPE`, `BUDGET_EXCEEDED`, `RATE_LIMITED`, `ENGINE_ERROR`, `PCCB_REQUIRED`, `SIGNATURE_INVALID`, `ACTION_MISMATCH`, `PCCB_EXPIRED`, `DUPLICATE_REPLAY`, `AUDIENCE_MISMATCH`. The protocol's 20-code catalogue covers all of these (with new canonical names) and adds 4 new codes for provider-side outcomes. Existing implementations that emit Kernel-style codes will continue to work; consumers resolve aliases via the catalogue. |
| Preserve the `grant_` and `act_` prefixes from Permit | These are in active use by Permit's `Grant.id` and `Action.action_id`. Changing them would break existing grant tokens. |
| Add `proof_` as the canonical prefix for `ExecutionProof.id` | The Kernel uses `pccb_id` internally. For the neutral protocol, `proof_` is more universal (the brief mandates the artefact name `ExecutionProof`). The Kernel's internal `pccb_id` is implementation-specific. |
| Add `rcpt_`, `rful_`, `exec_`, `authz_` as new prefixes | These artefacts (receipt, refusal, execution attempt, authority decision) did not previously have canonical prefixes. The protocol establishes them. |
| Reject floats in canonicalisation | This matches the Kernel's existing strict profile. Floats produce non-deterministic bytes across implementations (Python's `repr(0.1)` differs from JS's `(0.1).toString()`). The protocol's conformance suite includes a fixture that proves a float input is rejected. Implementations that need to represent fractional values MUST use integer cents or string-encoded decimals. |
| Make `execution_mode` an explicit field on every receipt, refusal, and SDK result | The brief mandates this. The audit (findings P-01, C-04) found that the absence of an explicit mode allowed the trust boundary to collapse (Permit's bearer token was treated as a boundary control in some paths). Making the mode explicit prevents this collapse. |
| Two-layer disclosure model (`disclosed_code` + `internal_code`) | The audit (findings K-04, C-01) found that the Kernel's `public_generic` vs `trusted_detailed` modes were a source of cross-repo drift (Cloud tests asserted on `SIGNATURE_INVALID` but Kernel emits `PROOF_INVALID` in public mode). The two-layer model makes the disclosure explicit on the wire, so consumers always know which layer they are seeing. |

### NOT changed (intentionally)

The following items were considered and explicitly NOT changed in this release:

* **The Kernel's `FailureCode` enum members.** They remain valid aliases. The protocol does NOT require implementations to rename their internal enums.
* **The Kernel's `PCCBMinter` / `PCCBVerifier` API.** The protocol is wire-level; it does not constrain the implementation's class names.
* **Permit's `Grant` schema.** The Grant is an authority-broker artefact, not a boundary artefact. It is owned by Permit, not by the protocol.
* **Cloud's `IssuedProof` ORM row.** Same reason — Cloud-internal persistence, not a boundary artefact.
* **Scan's guard vocabulary.** Scan is an independent scanner; its guard vocabulary is its own concern.

### Known unresolved questions

These are documented in the completion-gate report and tracked for future minor versions:

1. **Replay-store contract.** The protocol defines `REPLAY_DETECTED` but does not specify the replay-store API. Should the protocol own a `ReplayStore` interface, or is that an implementation concern? (Current position: implementation concern. The protocol only specifies that the verifier MUST consult a replay store.)
2. **Idempotency key.** The audit (finding K-04) found that the Kernel conflates replay with idempotency. The protocol introduces `execution_attempt_id` as the idempotency key (separate from `proof_id` which is the replay key). This separation is documented but not yet tested across implementations.
3. **Issuer-status discovery.** The protocol defines `issuer_metadata` but does not specify how a verifier discovers the issuer's current status (revoked keys, rotated keys). The well-known URL pattern (`.well-known/actenon-issuer/<issuer_id>`) is proposed in `protocol/09-issuer-metadata.md` but not yet conformance-tested.
4. **Multi-issuer proofs.** The current schema assumes a single issuer per proof. UCAN-style delegation chains may require multi-issuer support. Deferred to v1.1.
5. **Cross-language conformance runner.** The current conformance suite is Python-only. A TypeScript port is planned for v1.1 to prove byte-identical canonicalisation across languages.
