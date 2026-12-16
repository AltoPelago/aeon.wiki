# AEON

**A human-readable, typed, semantics-first data notation.**

AEON is designed for documents that need more structure and meaning than plain JSON or YAML, while still staying readable and writable by people. It sits somewhere between JSON and XML: structured data front and center, with clear separation of concerns.

```aeon
app:object = {
  name:string = "Hello World"
  version:number = 1
  active:toggle = on
  tags:list = ["demo", "wiki"]
}
```

### Design principles

- **Explicit datatypes** — typed modes make datatype claims visible
- **No implicit coercion** — the parser never guesses
- **Deterministic parsing** — same input, same output, always
- **Layered processing** — structure, validation, and meaning are separate concerns

---

## Start Here

New to AEON? Read these in order:

1. [Introduction](./Introduction) — Learn AEON in 5 minutes: syntax, types, values, references, modes
2. [Key Features](./Key-Features) — The high-level map of what AEON provides as a system
3. [Structure & Syntax](./Structure-Syntax) — Bindings, attributes, anonymous child heads, separators, layout rules
4. [Value Types](./Value-Types) — Scalar, container, trimtick, null, reference, and node families
5. [Quick Start](./Quick-Start) — Install a library, parse your first `.aeon` file (TypeScript, Rust, Python)
6. [Examples](./Examples) — Real-world AEON documents: config files, signed envelopes, data interchange

## Published Packages

The AEON `0.19.0` release is published for TypeScript, Rust and
native Python. AEON remains on the v1 language line.

```bash
npm install --ignore-scripts --save-exact @altopelago/aeon-runtime@0.19.0
cargo add 'altopelago-aeon@=0.19.0'
# In a non-free-threaded CPython 3.12–3.14 virtual environment:
python -m pip install 'altopelago-aeon==0.19.0'
```

See [Quick Start](./Quick-Start) for runnable examples. In 0.19.0, the header
has its own address space and source references stay within the body.
[0.19.0 migration guide](https://github.com/AltoPelago/aeon/blob/0e27a4ccf1d3373a6626d2e707ab7208649b0597/docs/migration-0.19.0.md)

Upgrade readers of shared streams and stores before writers emit empty quoted
node tags. See the
[0.18.1 migration guide](https://github.com/AltoPelago/aeon/blob/c3c741145d4dc8df338f0150cc45b54ca24a4f44/docs/migration-0.18.1.md) for empty tags and opt-in newline advisories. The
[0.18.0 migration guide](https://github.com/AltoPelago/aeon/blob/34b1464bd16ce48b8e71c6df8ac2bf2f2f46f63d/docs/migration-0.18.0.md) covers intrinsic node tags, direct
child paths, changes to portable records, and the independently versioned
SANSA and AES Telex providers.

## Authority and Implementation Surfaces

- **Implementation website:** [aeon.altopelago.com](https://aeon.altopelago.com)
- **Specification website:** [aeonite.org](https://aeonite.org)
- **Implementation repository:** [AltoPelago/aeon](https://github.com/AltoPelago/aeon)
- **Specification repository:** [aeonite-org/aeonite-specs](https://github.com/aeonite-org/aeonite-specs)
- **Conformance repository:** [aeonite-org/aeonite-cts](https://github.com/aeonite-org/aeonite-cts)

AltoPelago owns the maintained implementation surface. Aeonite publishes the
specification and CTS surfaces this implementation follows.

## Common Reader Paths

**I want to write AEON documents**

- [Introduction](./Introduction)
- [Structure & Syntax](./Structure-Syntax)
- [Value Types](./Value-Types)
- [Examples](./Examples)

**I want to validate documents**

- [AEOS Schema Validation](./AEOS-Schema-Validation)
- [Contracts & Profiles](./Contracts-and-Profiles)
- [Conformance & CTS](./Conformance-and-CTS)

**I want deterministic output, hashes, or signatures**

- [Canonical Form](./Canonical-Form)
- [Security Conventions](./Security-Conventions)
- [Security Model](./Security-Model)
- [Operational Security Knobs](./Operational-Security-Knobs)

**I want to implement AEON tooling**

- [Processing Model](./Processing-Model)
- [System Architecture](./System-Not-Format)
- [Spec Reference](./Spec-Reference)

## Language Guide

- [Addressing & References](./Addressing-and-References) — Canonical paths, clone vs pointer references, legality rules
- [Comments & Annotations](./Comments-and-Annotations) — Plain comments, structured channels, attachment behaviour
- [Canonical Form](./Canonical-Form) — Deterministic rendering for hashing, signing, and diffing
- [Key Features](./Key-Features) — Determinism, typed transport, validation layers, annotations, canonical form, and security-oriented design

## Validation, Trust, and Conformance

- [AEOS Schema Validation](./AEOS-Schema-Validation) — Writing schemas, constraints, result envelopes, diagnostic codes
- [Contracts & Profiles](./Contracts-and-Profiles) — Contract identifiers, profile declarations, trusted registries
- [Security Conventions](./Security-Conventions) — Integrity, signatures, encryption: the GP security envelope
- [Operational Security Knobs](./Operational-Security-Knobs) — Input limits, parser depth limits, pattern profile, references, and materialization budgets
- [Conformance & CTS](./Conformance-and-CTS) — Validating an implementation against the conformance test suites

## Architecture and Design Notes

- [Processing Model](./Processing-Model) — What each phase emits, consumes, and guarantees
- [Security Model](./Security-Model) — Zero-trust processing, AES as trust boundary, fail-closed behavior
- [System Architecture](./System-Not-Format) — The AEON → AES → AEOS → consumer-selected Tonic/materializer pipeline
- [Meaning & Parser Decisions](./Meaning-and-Parser-Decisions) — Why parser decisions must be visible; consumer-brings-the-contract
- [Configuration Carcinisation](./Configuration-Carcinisation) — Why configs evolve into hidden languages, and how AEON contains it
- [Spec Reference](./Spec-Reference) — Index of all normative specification documents

---

## Current Baseline

- **Language/spec line:** AEON v1
- **CTS line:** v1. See [Core and AES projection snapshot 0.7 results](./Conformance-and-CTS#current-implementation-status).
- **Published stable release:** 0.19.0
- **Wiki role:** explanatory guide; the spec and CTS repositories remain the authority for normative behavior

## Links

- **Implementation Website:** [aeon.altopelago.com](https://aeon.altopelago.com)
- **Specification Website:** [aeonite.org](https://aeonite.org)
- **Public Wiki:** [AltoPelago/aeon/wiki](https://github.com/AltoPelago/aeon/wiki)
- **Specifications:** [aeonite-org/aeonite-specs](https://github.com/aeonite-org/aeonite-specs)
- **Conformance Tests:** [aeonite-org/aeonite-cts](https://github.com/aeonite-org/aeonite-cts)
- **Implementations:** 0.19.0 in [TypeScript](https://github.com/AltoPelago/aeon/tree/typescript/v0.19.0), [Rust](https://github.com/AltoPelago/aeon/tree/rust/v0.19.0), and [Python](https://github.com/AltoPelago/aeon/tree/python/v0.19.0)
