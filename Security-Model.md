# AEON Security Model

AEON is designed around a **zero-trust processing model**.

An AEON document may declare structure, type hints, references, profiles, schemas, or intentions — but none of these declarations are self-authenticating. A document is allowed to **claim** things about itself; it is never allowed to **prove** them.

> **Documents declare intent. Consumers decide trust.** 

This principle governs the entire AEON pipeline.

---

## 1. Security posture

AEON assumes that all input may be:

* malformed
* misleading
* structurally inconsistent
* semantically false
* intentionally crafted to trigger unsafe behavior

To address this, AEON enforces a **layered processing model** where each stage has strictly limited authority.

No stage may assume guarantees that belong to another stage.

---

## 2. Trust questions are separate

AEON validity is only one trust question.

A valid document is not automatically intact, authentic, authorized, or true.

| Layer | Question | Established by |
| --- | --- | --- |
| Validity | Is this valid AEON under the selected processing policy? | Lexer, parser, Core, validators |
| Integrity | Has the content changed since it was hashed or signed? | Hashes, signatures, integrity envelopes |
| Authenticity | Who created or signed this document? | Identity systems, certificates, public keys, trust chains |
| Authority | Is this source permitted to make this claim? | Consumer policy, governance, domain authority |
| Truth | Does reality match the claim? | Evidence, observation, audit, corroboration |

AEON can help preserve and check claims at the transport and validation layers.
It cannot prove author intent, source authority, external-world state, or truth.

Digital signatures are part of provenance and integrity. They can show who signed
some bytes and whether those bytes changed after signing. They do not prove that
the signer was honest, competent, authorized, or correct.

---

## 3. Layered guarantee model

AEON is not a chain of trust.
It is a chain of constrained guarantees.

Each layer certifies exactly one dimension of correctness.

### Lexer and parser — Syntax authority

The lexer tokenizes input. The parser determines whether the token stream forms
valid AEON syntax.

It does not guarantee structure, validity, identity, or meaning.

---

### AEON Core — Structure and identity authority

AEON Core guarantees that the document forms valid structure and can be expressed as an **Assignment Event Stream (AES)**.

It enforces:

* canonical paths
* uniqueness (no duplicate paths)
* ordering
* reference legality (no forward or self references)

AEON Core is the last stage that preserves what was written without interpreting domain meaning.
AES is the sole semantic output of AEON Core.

---

### AEOS — Form authority

AEOS guarantees that the document matches expected **form**.

It may validate:

* required bindings
* literal kinds
* structural constraints
* pattern constraints

AEOS MUST NOT:

* coerce values
* materialize references
* inject defaults
* compute derived values
* interpret meaning

By default, AEOS does not resolve references. With explicit schema opt-in, AEOS
may follow a bounded reference chain structurally so it can validate terminal
literal form. This does not rewrite AES, materialize the document, or move
meaning into validation.

> AEOS validates representations, not interpretations. 

---

### Consumer-selected Tonic or materializer — Meaning authority

A trusted, consumer-selected Tonic or materializer is the layer allowed to
interpret meaning.

It may:

* resolve references
* coerce values
* enforce domain rules
* construct runtime objects

It MUST:

* operate deterministically
* not mutate AES
* not override upstream failures
* run only because the consumer selected it, not because the document requested it

> Meaning exists only at this layer. 

---

## 4. Deferred meaning

A core AEON invariant is:

> **Meaning is deferred until explicitly interpreted.**

Example:

```aeon
reason = "I’m friends with the server"
```

This may pass:

* syntax
* structure
* schema validation

and still be rejected at the Tonic layer.

AEON preserves the claim.
It does not endorse the claim.

---

## 5. Advisory declarations and contract verification

Headers, profiles, schemas, and datatype hints are **claims**, not proofs.

Critical distinction:

**Bad (document self-authenticates):**
```
Client: "I am a valid document. Trust me because I say so."
Server: "Ok, you must be valid."
```

**Good (consumer verifies against their contract):**
```
Client: "I claim to follow profile X."
Server: "I have profile X on file. Let me check if you match."
```

In AEON terms:

```aeon
a:number = 0
```

The document **claims** `a` is a number. The consumer **verifies** whether this claim matches their contract. The document does not define the contract; the consumer does.

The same rule applies to document-declared modes, profiles, schemas, and
contracts. A declaration such as `aeon:mode`, `aeon:profile`, or a claimed schema
ID is a routing hint or claim until trusted consumer policy accepts it.

They MUST NOT:

* select execution behavior automatically
* grant authority
* override consumer policy

Consumers must explicitly decide:

* which schemas to trust (by checking them against known, trusted sources)
* which profiles to allow (by comparing to their own profile definitions)
* which tonics to execute (by verifying the Tonic's security properties, not trusting the document's recommendations)

> A document must never select its own trusted execution surface. Consumers bring their own contracts and verify documents against them.

---

## 6. AES as the trust boundary

The **Assignment Event Stream (AES)** is AEON’s stable security boundary.

AES preserves:

* canonical paths
* lexical order
* original value forms
* spans and provenance
* symbolic references

AES does not:

* resolve references
* coerce values
* materialize runtime objects

This prevents premature interpretation and ensures a fully auditable representation of input. 

---

## 7. Validation is not interpretation

AEOS and conformant validators:

* consume AES as read-only
* preserve ordering and spans
* emit diagnostics only

They MUST NOT:

* transform values
* materialize references
* interpret semantics
* materialize objects

Validation constrains form.
It does not create meaning. 

---

## 8. Reference safety

AEON enforces strict reference rules:

* references must target already-bound paths
* forward references are forbidden
* self-references are forbidden
* cycles are unrepresentable in valid AEON

These constraints prevent reference confusion and recursive hazards at the language level. 

Downstream reference behavior must be explicit and controlled.

---

## 9. Tonic as a security boundary

Tonics are a critical security boundary. They must be selected by consumer
policy, not by document self-assertion.

The key enforcement: **AES is immutable**.

A consumer-selected Tonic or materializer may interpret AES arbitrarily:

```
AES: a:string = "0"
Tonic/materializer interprets: a as number 0
Runtime: a = 0 (materialized)
```

What a Tonic or materializer absolutely CANNOT do:

```
AES: a:string = "0"
Tonic/materializer says to Core: "Rewrite this to a:number = 0"
❌ Forbidden. AES is append-only and immutable.
```

This immutability is what guarantees:
* Original claims are permanently preserved
* Interpretation is auditable (we can always see what the input was)
* Determinism is maintained (n = "0" always produces a string event in AES, even if a Tonic materializes it differently)
* Multiple interpretations can occur against the same AES without corrupting the source

Tonics MUST NOT:

* re-parse AEON text
* attempt to modify AES
* suppress upstream errors
* allow documents to select execution behavior
* allow annotations or hints to override policy

Reference handling must be explicit and budgeted.

Safe default:

* `preserve` (no dereferencing)

More permissive modes require strict limits and cycle strategies.

See [Operational Security Knobs](./Operational-Security-Knobs) for the current
implementation-facing limits and CLI flags.

---

## 10. Pre-materialization validation

A critical practical benefit of layered separation: **validation occurs before meaning is materialized**.

Traditional parsers:
```
Input → Materialize → Consumer validates (too late)
```

AEON pipeline:
```
Input → AES (immutable) → AEOS validates form → 
If valid, consumer-selected Tonic/materializer interprets → If invalid, reject before materialization
```

This means consumers can reject input at the validation layer without ever materializing it into runtime objects.

Example:

```aeon
temperature:number = 0
```

* Syntax: valid ✅ (lexer and parser)
* Structure: valid ✅ (AEON Core)
* Form: valid ✅ (AEOS confirms it's a number)
* Meaning: rejected ❌ (consumer-selected Tonic: "We expect Celsius. This document claims no unit. Reject.")

**Result:** The document is rejected before any runtime interpretation. No materialized object. No downstream error handling needed.

Other parsers can't do this because they've already materialized the data. AEON catches errors at the boundary, before they propagate.

---

## 11. Fail-closed behavior

Security-sensitive AEON systems should fail closed:

* syntax failure → stop
* structure failure → no AES
* schema failure → no interpretation (by default)
* tonic failure → no runtime output

No silent recovery into trusted output.
No partial trust.

Parser or tooling recovery modes may exist for editors, diagnostics, or repair
workflows. Recovery output must not be treated as trusted AES for validation,
materialization, signing, or policy decisions.

---

## 12. Why AEON separates layers

AEON enforces single-dimension layers as a **security and correctness requirement**.

### 12.1 The problem with combined layers

Systems that combine parsing, validation, coercion, and interpretation introduce hidden coupling:

* validation may silently mutate data
* interpretation may occur before correctness is proven
* errors become ambiguous
* trust is implicitly escalated

This leads to a critical failure:

> **the system trusts conclusions it never explicitly proved**

---

### 12.2 Single-dimension constraint

AEON enforces:

> **Each layer may verify only one dimension of correctness.**

This ensures:

* syntax is independent of structure
* structure is independent of validity
* form is independent of meaning
* meaning is independent of input claims

---

### 12.3 Prevention of implicit trust escalation

Example:

```json
{ "age": "42" }
```

Typical systems:

1. parse → string
2. validate → numeric-like
3. coerce → 42
4. interpret → trusted number

Trust is silently escalated.

In AEON:

* AEOS may confirm it is *integer-representable*
* but it MUST NOT convert it
* only a trusted, consumer-selected Tonic or materializer may decide meaning

> No layer can upgrade trust without explicit authority.

---

### 12.4 Composability and auditability

By isolating concerns:

* implementations are independently testable
* bugs are localized
* behavior is deterministic
* schemas and tonics are interchangeable

Each layer remains simple and auditable.

---

### 12.5 Observability

Because AEON preserves AES before interpretation:

* original input remains inspectable
* multiple validations can be applied
* interpretation is reproducible
* diagnostics are phase-specific

No information is lost to early transformation.

---

### 12.6 Failure isolation

Failures are precise:

* syntax → lexer
* structure → core
* form → AEOS
* meaning → tonic

Each failure corresponds to a specific unproven guarantee.

---

### 12.7 Determinism and non-interference

Layers do not overlap responsibilities:

* earlier guarantees cannot be altered
* validators cannot depend on interpretation
* materializers cannot rewrite input semantics

> No stage may reinterpret guarantees it did not establish.

---

## 13. Security summary

AEON’s security model is defined by these principles:

* **Input may claim; input may not authorize**
* **Each layer proves exactly one thing**
* **Validation constrains form, not meaning**
* **Meaning is deferred to trusted, consumer-selected materializers**
* **AES is the stable trust boundary**
* **No stage may assume unproven guarantees**
* **Signatures establish provenance and integrity, not truth**

In short:

> **AEON does not trust documents to explain themselves.
> It requires every claim to be independently verified before meaning is allowed to exist.**

And practically:

> **AEON allows consumers to validate and reject input before it materializes, catching errors at system boundaries instead of in runtime.**

---

## 🔥 Final principle

> **One layer, one truth.
> Anything more is a security risk.**
