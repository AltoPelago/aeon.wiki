# Contracts and Profiles

AEON documents can declare which published contracts they target. Contracts define the validation and processing rules a consumer should apply.

## What Is a Contract?

A contract is a published artifact — a profile or schema — that defines expectations for a document's structure and types.

Contracts are distinct from:

- the AEON language version (that's the spec)
- implementation package versions (that's the library)
- consumer-specific business logic (that's your code)

## The Boundary Model

AEON splits authority into three layers:

| Layer | Responsibility |
|---|---|
| **AEON Core** | Lexing, parsing, canonical paths, reference legality, mode enforcement |
| **Contract layer** | Published profile/schema identifiers, structural validation, trusted resolution |
| **Consumer layer** | Allowlist policy, runtime objects, domain meaning beyond the contract surface |

Documents do not control the consumer. Header contract identifiers are routing hints, not commands.

## Declaring Contracts

A document declares its target contracts in the header:

```aeon
aeon:mode = "strict"
aeon:profile = "aeon.gp.profile.v1"
aeon:schema = "aeon.gp.schema.v1"
```

Or using the full header form:

```aeon
aeon:header = {
  mode:string = "strict"
  profile:string = "aeon.gp.profile.v1"
  schema:string = "aeon.gp.schema.v1"
}
```

These are claims. The consumer verifies them against a trusted registry.

## Baseline Contracts

AEON v1 defines canonical general-purpose baseline contracts:

- **Profile:** `aeon.gp.profile.v1`
- **Schema:** `aeon.gp.schema.v1`

These are official and published, but they are not implicit defaults. When no trusted external selection chooses a profile or schema, Core-only processing applies.

## Contract Artifacts

Authoritative contract artifacts are AEON files (not JSON):

- Registry `path` values point to `.aeon` authoritative artifacts
- Derived JSON snapshots may exist for tooling, but are non-authoritative
- Contract authority resides in the AEON source artifact

## Profiles

Profiles define optional, named semantic layers for AEON documents. They allow specialised behaviour while keeping the core minimal:

- Output transforms (e.g., JSON projection)
- Optional syntactic features (e.g., node trees)
- Domain-specific typing or validation
- Host integration rules

Profiles are **explicit**, **opt-in**, and **non-breaking** to AEON grammar.

```aeon
aeon:header = {
  profile = "aeonite.spreadsheet.v1"
}
```

## Trusted Resolution

Document-declared contract identifiers do not self-activate. The consumer decides which contracts to trust:

**Bad (document self-authenticates):**
```
Document: "I follow profile X. Trust me."
Consumer: "Ok."
```

**Good (consumer verifies):**
```
Document: "I claim to follow profile X."
Consumer: "I have profile X in my trusted registry. Let me verify."
```

In practice, trusted resolution uses a registry file:

```bash
aeon-cli bind --contract-registry registry.json input.aeon
```

The registry maps contract identifiers to artifact paths and SHA-256 hashes for verification.

## What Contracts Do Not Do

Contracts do not:

- execute code
- grant authority
- override consumer policy
- self-activate from document headers

They are a structured way for documents to declare intent and for consumers to verify that intent against their own trusted surface.

## Next Steps

- [Security Conventions](./Security-Conventions) — the GP security envelope conventions
- [Security Model](./Security-Model) — the zero-trust processing model behind all of this
- [Spec Reference](./Spec-Reference) — link to the full contracts specification
