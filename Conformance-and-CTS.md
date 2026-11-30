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

AEON `0.18.0-rc.1` is published for TypeScript, Rust and native Python.
Qualification refers to the exact implementation and immutable snapshot.
The candidate selects the [frozen experimental revised-node snapshots](https://github.com/aeonite-org/aeonite-cts/tree/62f077d40f4658b1870e2bec3b1bdc078d9bc829/cts)
against the [frozen specification revision](https://github.com/aeonite-org/aeonite-specs/tree/7fd63f608aaa5925af21a49e5285ddc29f6910e6).
See the [release claims manifest](https://github.com/AltoPelago/aeon/blob/de691abe8c1f16493f45720fd753547cf126f62f/conformance/cts-claims.json)
for the lanes and commands recorded for each implementation. TypeScript Film
qualification covers reading. The pure-Python source runner is distinct from
the native PyPI wheel.

## Running CTS

Use the exact release source and frozen CTS checkout, following the
[repository setup guide](https://github.com/AltoPelago/aeon/tree/de691abe8c1f16493f45720fd753547cf126f62f#repository-layout-and-development).
Set `AEONITE_CTS_ROOT` to the absolute `cts` directory of that checkout when
it is outside the default family layout.

### TypeScript

Use the repository's Node.js version in `.nvmrc` and pnpm version in
`implementations/typescript/package.json`.

```bash
cd implementations/typescript
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
node ../../scripts/test-typescript-node-model-cts.mjs
pnpm test:cts:aes:events
pnpm test:cts:film
```

### Rust

Use the pinned Rust toolchain, Python 3 for the wrapper, and Node.js on
`PATH` for the shared Core, AES and Canonical runner.

```bash
cd implementations/rust
python3 tools/run_cts.py node-model-core
python3 tools/run_cts.py node-model-aes
python3 tools/run_cts.py node-model-canonical
python3 tools/run_cts.py node-model-sansa
```

### Pure Python

Use Python 3.12 or newer and make `node` available on `PATH` for the shared
Core, AES and Canonical runner.

```bash
cd implementations/python
python3 tools/run_cts.py node-model-core
python3 tools/run_cts.py node-model-aes
python3 tools/run_cts.py node-model-canonical
python3 tools/run_cts.py node-model-sansa
```

The [release claims manifest](https://github.com/AltoPelago/aeon/blob/de691abe8c1f16493f45720fd753547cf126f62f/conformance/cts-claims.json) also lists the Python carrier tests.
Package, language and CTS snapshot versions are independent. Historical
snapshots retain their published inputs and expectations.

## Runner Interfaces

The Core, AES and Canonical source runners can use a JSON protocol to pass
AEON input to a CLI adapter and compare its structured output with the
fixture expectations. Other lanes use the interface under test. For example,
the pure-Python SANSA lane calls the Resolve API directly, the Rust SANSA
lane includes an SDK integration test, and the TypeScript AES events and Film
lanes call their provider or codec APIs. The pinned fixtures and release
claims identify the expectations for each lane.

## Authority Surfaces

- **Specifications:** [aeonite-org/aeonite-specs](https://github.com/aeonite-org/aeonite-specs)
- **Conformance Tests:** [aeonite-org/aeonite-cts](https://github.com/aeonite-org/aeonite-cts)

The specs define the rules. The CTS proves compliance. Implementations are the third leg.

## Next Steps

- [Processing Model](./Processing-Model) — the pipeline each implementation must follow
- [Spec Reference](./Spec-Reference) — index of all specification documents
