# Conformance and CTS

AEON implementations are validated against a shared **Conformance Test Suite (CTS)** that lives in a dedicated repository.

## Conformance Target

An implementation claiming AEON v1 core conformance must satisfy:

- language requirements in `AEON-spec-v1.md`
- the compliance specification in `aeon-core-compliance-v1.md`
- all required CTS suites for the claimed surface

## CTS Suites

The CTS is organised into lanes, each testing a specific layer:

| Suite | What it tests | File |
|---|---|---|
| **Core** | Parsing, canonical paths, reference legality, modes | `core-cts.v1.json` |
| **AES** | Assignment Event Stream output | `aes-cts.v1.json` |
| **Canonical** | Canonical form rendering | `canonical-cts.v1.json` |
| **Annotations** | Annotation stream behaviour | `annotation-stream-cts.v1.json` |
| **AEOS** | Schema validation | `aeos-validator-cts.v1.json` |

Not all suites are required for all implementations. Canonical and annotation suites apply only when those features are claimed.

## Current Implementation Status

AEON 0.17.0 is published for TypeScript, Rust and native Python. Conformance is
claimed per implementation, entrypoint and immutable snapshot, not by a blanket
all-features checkmark. The implementation-owned
[claims manifest](https://github.com/AltoPelago/aeon/blob/main/conformance/cts-claims.json)
records exact versions, selected surfaces and runner commands. Check that manifest,
implementation CI and release evidence for the exact artifact you use.

The 0.17.0 source claims select Core 0.6, AES 0.6 and reference-safe canonical 0.5.
The selected experimental property/AEOS profiles keep their own status; publication
does not promote them to stable CTS claims or imply exhaustive platform/performance
qualification. Native Python package support is distinct from pure-Python source
APIs; the latter does not include a Query evaluator.

## Running CTS

AEON 0.17.0 uses immutable `canonical-cts-v1-snapshot-0.5` for its reference-safe
default contract. Check the implementation-owned
[claims manifest](https://github.com/AltoPelago/aeon/blob/main/conformance/cts-claims.json)
for exact snapshot identifiers and entry points. Package versions, AEON v1 and
CTS snapshot versions are separate; historical snapshots are not rewritten.

Run from an implementation repository checkout with the matching CTS checkout
prepared as described in the [repository setup guide](https://github.com/AltoPelago/aeon#repository-layout-and-development).
Set `AEONITE_CTS_ROOT` to the absolute `cts` directory in that checkout when it
is outside the default family layout. These are source-runner commands, not APIs
installed by the native Python package. Verify the claims manifest and immutable
snapshot files before running a lane.

### TypeScript

```bash
cd implementations/typescript
pnpm install && pnpm build
pnpm test:cts:core
pnpm test:cts:aes
pnpm test:cts:canonical
```

Individual suites:

```bash
pnpm test:cts:core
pnpm test:cts:aes
pnpm test:cts:annotations
```

### Rust

```bash
cd implementations/rust
python3 tools/run_cts.py core
python3 tools/run_cts.py aes
python3 tools/run_cts.py canonical
```

### Python

```bash
cd implementations/python

# Requires a supported source Python interpreter (see implementation README).
python3 tools/run_cts.py core
python3 tools/run_cts.py aes
python3 tools/run_cts.py canonical
```

## CTS Protocol

CTS runners communicate with implementations through a standard JSON protocol. Each implementation exposes a CLI adapter that:

1. Accepts AEON input
2. Runs the requested operation (parse, format, validate)
3. Emits structured JSON output

This means the same test suite validates all three languages against identical expectations.

## Authority Surfaces

- **Specifications:** [aeonite-org/aeonite-specs](https://github.com/aeonite-org/aeonite-specs)
- **Conformance Tests:** [aeonite-org/aeonite-cts](https://github.com/aeonite-org/aeonite-cts)

The specs define the rules. The CTS proves compliance. Implementations are the third leg.

## Next Steps

- [Processing Model](./Processing-Model) — the pipeline each implementation must follow
- [Spec Reference](./Spec-Reference) — index of all specification documents
