# AEON

**A human-readable, typed, semantics-first data notation.**

AEON is designed for documents that need more structure and meaning than plain JSON or YAML, while still staying readable and writable by people. It sits somewhere between JSON and XML: structured data front and center, with clear separation of concerns.

```aeon
app:object = {
  name:string = "Hello World"
  version:number = 1
  active:switch = on
  tags:list = ["demo", "wiki"]
}
```

### Design principles

- **Explicit datatypes** — every value declares what it is
- **No implicit coercion** — the parser never guesses
- **Deterministic parsing** — same input, same output, always
- **Layered processing** — structure, validation, and meaning are separate concerns

---

## Beginner — Learn AEON

1. [Introduction](./Introduction) — Learn AEON in 5 minutes: syntax, types, values, references, modes
2. [Structure & Syntax](./Structure-Syntax) — Bindings, separators, objects, lists, tuples, layout rules
3. [Value Types](./Value-Types) — All scalar, container, and reference type families
4. [Quick Start](./Quick-Start) — Install a library, parse your first `.aeon` file (TypeScript, Rust, Python)
5. [Examples](./Examples) — Real-world AEON documents: config files, signed envelopes, data interchange

## Advanced — Use AEON Well

6. [Addressing & References](./Addressing-and-References) — Canonical paths, clone vs pointer references, legality rules
7. [Comments & Annotations](./Comments-and-Annotations) — Plain comments, structured channels, attachment behaviour
8. [Canonical Form](./Canonical-Form) — Deterministic rendering for hashing, signing, and diffing
9. [AEOS Schema Validation](./AEOS-Schema-Validation) — Writing schemas, constraints, result envelopes, diagnostic codes
10. [Contracts & Profiles](./Contracts-and-Profiles) — Contract identifiers, profile declarations, trusted registries
11. [Security Conventions](./Security-Conventions) — Integrity, signatures, encryption: the GP security envelope

## Implementer — Build AEON Tools

12. [System Architecture](./System-Not-Format) — The AEON → AES → AEOS → Tonic pipeline
13. [Processing Model](./Processing-Model) — What each phase emits, consumes, and guarantees
14. [Security Model](./Security-Model) — Zero-trust processing, AES as trust boundary, fail-closed behaviour
15. [Meaning & Parser Decisions](./Meaning-and-Parser-Decisions) — Why parser decisions must be visible; consumer-brings-the-contract
16. [Configuration Carcinisation](./Configuration-Carcinisation) — Why configs evolve into hidden languages, and how AEON contains it
17. [Conformance & CTS](./Conformance-and-CTS) — Validating an implementation against the conformance test suites
18. [Spec Reference](./Spec-Reference) — Index of all normative specification documents

---

## Links

- **Specifications:** [aeonite-org/aeonite-specs](https://github.com/aeonite-org/aeonite-specs)
- **Conformance Tests:** [aeonite-org/aeonite-cts](https://github.com/aeonite-org/aeonite-cts)
- **Implementations:** v0.9.0 in [TypeScript](https://github.com/aeonite-org/aeonite), [Rust](https://github.com/aeonite-org/aeonite), and [Python](https://github.com/aeonite-org/aeonite)
- `structure-syntax-v1.md`
- `value-types-v1.md`
- `addressing-references-v1.md`
- `comments-annotations-v1.md`
