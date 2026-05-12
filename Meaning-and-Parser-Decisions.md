# AEON and the Meaning of Meaning

## What Parsers Decide, and Why That Matters

---

## Part 1: The Parser's Implicit Problem

A parser's job is simple:

**Ingest data. Materialize a result.**

The consumer gets an output—often a materialized data structure, an interpreted value, or a decision—with no visibility into how it got there.

This seems fine in a programming language. There, the consumer *understands the context*. They know what their code is supposed to do. They can reason about types, reason about coercion rules, and code defensively around the language's semantics.

But at system boundaries—where data moves between formats, between applications, between organizations—the consumer often has **no control** and **no visibility** into what the parser decided.

This is where the problem lives.

### What Parsers Implicitly Decide

When a parser reads data, it makes countless decisions:

* Is this a string or a number?
* Should I coerce this into something else?
* What does this value mean in context?
* Should I infer a type?
* Is there a canonical form?
* How do I handle ambiguous cases?

For most parsers, **these decisions are invisible**. The consumer gets a result and has to assume it's correct.

Example:

```
parser: "0" → ?
```

The parser must decide what "0" means. Is it:

* the string "0"?
* the number 0?
* false (some language coercion)?
* a toggle/boolean?

Different parsers make different decisions. This is chaos at scale.

---

## Part 2: Why This Works Until It Doesn't

Most of the time, data moves within a single system, or between systems with compatible parsers. Implicit decisions work fine.

Until someone mixes systems.

### 🧨 Real-World Failures

These five cases show what happens when parser decisions collide:

#### 1. Coercion Collapse (JavaScript)

When a JavaScript parser encounters data, it makes coercion decisions:

```js
"0" == false // true
```

The parser decided:
* "0" → convert to number 0
* false → convert to number 0
* 0 == 0 → true

The **consumer had no choice** in this decision. The parser made it implicitly.

**The problem:** This breaks when the consumer actually wanted to know if the string and boolean are the same *without coercion*. No visibility. No option to refuse.

---

#### 2. Implicit Typing Collapse (YAML — The Norway Problem)

```yaml
- NO
```

The YAML parser decided:
* "NO" is not a string
* It looks like a boolean keyword
* Convert to false

The developer meant: `"NO"` (country code for Norway)

**The problem:** The parser made a decision about meaning without context. The consumer has no way to override this. The value is silently reinterpreted.

---

#### 3. Context Collapse (JSON)

```json
{ "value": 0 }
```

The JSON parser decided:
* This is a number
* No unit information
* No context
* That's all I know

The consumer later receives this and has to guess: Is it temperature? Age? Price? Count?

**The problem:** The parser stripped information (context) that the consumer might need. And since all JSON numbers look the same, there's no way for the next system to know what information was lost.

---

#### 4. Semantic Equality Trap (IEEE 754 / SQL NULL)

```js
NaN === NaN // false
```

The parser (or underlying spec) decided:
* NaN is not equal to anything, mathematically speaking
* This is correct by IEEE 754 standards

The consumer might expect:
* Identical values should compare equal
* I should be able to validate this in a schema

**The problem:** The parser enforced a semantic rule that prevents basic operations the consumer might need.

---

#### 5. Representation Leakage (Floating Point)

```js
0.1 + 0.2 === 0.3 // false
```

The parser (and the system underneath) decided:
* Numbers are stored in binary
* Precision is approximate
* This is just how it is

The consumer expected:
* Decimal values should stay exact
* 0.1 + 0.2 should equal 0.3

**The problem:** Parser decisions about *how* to store data leaked into the *semantics* of the data itself. The consumer has no way to prevent this.

---

### The Pattern

All five failures share one characteristic:

> **The parser made a decision about meaning and did not surface it.**

The consumer had no visibility, no choice, and no way to know what the parser decided.

#### Why This Matters Across Systems

In a single language, you can read the docs and learn the rules. You can code defensively.

But when JSON talks to YAML talks to SQL talks to JavaScript:

* Each system makes its own implicit decisions
* These decisions are often incompatible
* No specification constrains them
* Implementations vary wildly
* The consumer is blindfolded

The worst part: the **most popular formats have deliberately avoided this problem**. JSON, YAML, TOML—they all defer these decisions to consumers or implementations. This creates the illusion of simplicity while hiding cascading incompatibilities.

---

## Part 3: The Core Insight

Most systems fail at system boundaries because:

> **Parsers make implicit decisions about meaning, and those decisions are invisible to consumers.**

This works fine within a single system. It catastrophically fails at boundaries.

---

## Part 4: AEON's Approach

AEON doesn't solve the meaning problem. It solves the **visibility and control** problem.

### What AEON Guarantees

AEON makes a simple promise:

> **AEON will preserve every piece of information it receives, and only make decisions it is qualified to make.**

Crucially: The consumer brings their own contract. AEON validates documents against **consumer-defined** expectations, not the document's self-description.

### What AEON Does NOT Do

AEON does not try to:

* Guess what data means in context
* Interpret "0" as a number, boolean, or age
* Decide whether something is true or false
* Coerce one type into another
* Infer missing information
* Execute or compute

Why? Because **AEON has no context for these decisions**. Only the consumer has that context.

### What AEON Leaves to the Consumer

AEON explicitly leaves these decisions to systems that *do* have context:

* What does "0" mean in this domain?
* Is it valid? Does it pass validation?
* Should it be linked to other data?
* What should happen with this value?
* Is it true or false?

---

## Part 5: What AEON Preserves vs What It Refuses

### Consumer Brings the Contract

Critical point: **The consumer brings their own contract. The document makes claims. AEON validates the document against the consumer's expectations, not the document's self-description.**

Example:
```aeon
a:number = 0
```

* Document claims: `a` is a number
* Consumer contract: `a` must be a number with a unit declared
* AEON validation: Document's claim matches the type, but lacks the required context
* Result: AEON can reject this at validation time, before interpretation

### What AEON Handles

| Layer | AEON's Responsibility |
|-------|----------------------|
| **Representation** | Preserve exactly what was written |
| **Literal Class** | Identify what kind of literal this is (string, number, toggle, null family) |
| **Type** | Track the declared type (if provided) |
| **Schema** | Validate against **consumer-provided** constraints |
| **Explicit Context** | Carry metadata if the consumer provides it |

### What AEON Does NOT Handle

| Question | Why AEON Can't Answer |
|----------|----------------------|
| What does "0" mean? | No domain knowledge |
| Is this true? | No context for truthiness |
| Should I coerce this? | Not AEON's decision |
| Is this equal to that? | No semantics defined |
| What should happen next? | That's for external systems |

### Example: N = "0"

```aeon
n:string = "0"
```

AEON knows:
* representation: `"0"`
* literal class: string
* type: string (declared)
* pattern: matches expectations (if validated)

AEON does NOT know:
* Is this age, temperature, or country code?
* Should it be coerced to a number?
* Is it meaningful in this domain?
* What should the system do with it?

The consumer brings their contract and decides:
- "Our contract requires temperatures to include units" → REJECT
- "Our contract allows strings that look numeric" → ACCEPT
- "Our contract requires a domain reference" → REJECT

AEON validates against the consumer's contract, not the document's claims.

---

## Part 6: Why This Prevents Failures

The five parser problems disappear because AEON constrains where implicit decisions can happen:

### 1. No Coercion

```aeon
a:string = "0"
b:bool = false
```

These remain separate. AEON never forces them into a shared interpretation space. The consumer can compare them if they want, but AEON won't decide for them.

### 2. No Implicit Typing

```aeon
country:string = "NO" 
approve:toggle = no 
```

The type is explicit and bound to the representation. YAML's implicit boolean conversion cannot happen. The parser is constrained by the schema.

### 3. No Context Inference, But Context Can Be Attached

```aeon
temperature:number@{unit="celsius"} = 0
```

If the consumer provides context, AEON preserves it. If they don't, AEON doesn't pretend to know.

### 4. No Forced Semantic Equality

```aeon
a:number = NaN
b:number = NaN
```

These match at the identity level (same value). Whether they're "equal" mathematically is someone else's concern. AEON doesn't enforce it.

### 5. No Execution, So No Representation Leakage

```aeon
a:number = 0.1
b:number = 0.2
```

These are stored as written. AEON does not compute, does not approximate, does not leak representation into semantics. The values are exactly as provided.

---

## Part 7: The Boundary Control

Here's what makes AEON practical: **it's explicit about boundaries**, and **validation happens before materialization**.

### Pre-Materialization Validation

Traditional parsers materialize data regardless:
```
Input → Parsed object → Consumer validates (too late)
```

AEON validates at the boundary:
```
Input → AES → Validate form → 
If valid: interpret → If invalid: reject (no materialization)
```

This means the consumer can reject input **before it becomes meaning**. No contaminated runtime objects. No downstream error recovery needed.

Example flow:

```aeon
temperature:number = 0
```

* Syntax: valid ✅ (Lexer)
* Structure: valid ✅ (AEON Core)
* Form: valid ✅ (validates type is number)
* Meaning: rejected ❌ (Consumer: "Unit is required. This has none. Reject.")

**Result:** Document is rejected at validation time, before any Tonic interpretation.

### What AEON Guarantees Inside Its Boundary

* No implicit decisions
* No silent coercion
* No invisible type changes
* Decisions are explicit or delegated
* Everything is auditable
* **Validation occurs before interpretation**

### What AEON Acknowledges at Export Boundaries

When AEON data moves to another format (JSON, SQL, a programming language), loss may occur:

```aeon
a:null = !none
b:null = !"unknown"
```

→ JSON:

```json
{ "a": null, "b": "!\"unknown\"" }
```

AEON doesn't hide this. The exporter should:

* Signal that distinctions are lost
* Offer modes (preserve, project, flatten)
* Let the consumer choose

---

## Part 8: Understanding Compression

Some might expect AEON to prevent all loss of meaning. That's impossible and unnecessary.

The actual guarantee:

> **AEON prevents implicit, invisible, uncontrolled decisions about meaning. It surfaces controlled, explicit, auditable ones.**

### Two Types of Compression

#### 1. Normative Compression (Inside AEON)

AEON defines normalization rules:

```aeon
0.000 → 0.0
```

* deterministic
* specified
* identical across implementations

This is acceptable because the rule is part of the contract.

#### 2. Projection Compression (At Boundaries)

When AEON data leaves the system:

* Some distinctions may not be transportable
* Implementations should diagnose this
* Consumers can choose how to handle it

This is acceptable because it's surfaced, not silent.

---

## Part 9: Why This Matters for AI Systems

AI systems are extreme parsers. They:

* Ingest messy input
* Materialize outputs with no visibility into reasoning
* Make implicit assumptions at every step

Current AI pipeline:

```
Input → AI → Output
         (black box)
```

No visibility. No control. The consumer gets a result and has to hope it's correct.

With AEON:

```
Input → AI produces AEON → AEON validates meaning layers → 
Deterministic processor → Output (verifiable, auditable)
```

AEON doesn't make the AI smarter. But it forces every implicit decision into visibility. The consumer knows what was preserved, what was interpreted, what was assumed.

---

## Part 10: The Parser Philosophy

**Programming languages** can make implicit decisions because their consumers understand the language semantics.

**Data formats** cannot, because their consumers span organizations, implementations, and contexts.

**AEON's answer:** Constrain implicit decisions at system boundaries. Make the consumer conscious of what the parser decided. Leave interpretation to systems with actual context.

---

## Closing: What AEON Actually Does

AEON does not solve the meaning problem.

It solves the **visibility and control** problem.

It says:

> "As a parser, I will not make decisions I'm not qualified to make. I will preserve what I know, enforce what I can, and leave the rest explicit for you to decide."

This is not a universal solution. It's a clear boundary. And that boundary is exactly where system compatibility breaks today.

---

## Summary

| Aspect | Traditional Parsers | AEON |
|--------|-------------------|------|
| **Decision visibility** | Implicit | Explicit |
| **Implicit coercion** | Yes—silent | No—refused |
| **Implicit typing** | Yes—silent | No—refused |
| **Context handling** | Ignored or guessed | Preserved if provided, else acknowledged as unknown |
| **Semantic equality** | Enforced | Not defined—left to consumer |
| **Representation preservation** | May leak into semantics | Protected |
| **Consumer control** | None | Full visibility and choice |
| **System boundaries** | Incompatibilities hidden | Incompatibilities surfaced |

---

> **AEON is not about eliminating meaning. It's about making parser decisions visible, so consumers can make their own.**

---

## Appendix: The Security Connection

This parser separation also serves as a **security boundary**.

By keeping decisions separate and visible:

* **Implicit trust escalation is prevented** – Each layer proves only one thing. No silent upgrading of trust.
* **Validation happens before materialization** – Consumers can reject bad data at the form level, not after it's already an object.
* **Audit trails survive interpretation** – The original claim (AES) is immutable. You can always see what was input, before interpretation changed it.
* **AES immutability guarantees determinism** – `n = "0"` will always produce the string "0" in AES, even if later interpreted as something else.

This is why AEON separates layers. It's not just for clarity. It's also to prevent the category of failure where **implicit parser decisions become implicit security vulnerabilities**.

For more on this, see the AEON Security Model document.
