# Canonical Form

Canonical AEON is the deterministic textual form of a document.

It is useful for:

- hashing
- signing
- diffing
- reproducible output
- stable interchange

Parsing and canonicalization are related, but they are not the same thing. A document can be parseable without already being in canonical form.

## Why Canonical Form Exists

Without canonical form, two documents can mean the same thing but still differ textually.

For example:

```aeon
b = 1
a = 2
```

and

```aeon
a = 2
b = 1
```

may describe the same structure, but they are not the same bytes.

Canonicalization gives AEON a stable answer to the question:

“What is the exact textual form this document should have?”

## Basic Canonical Ideas

Canonical AEON normalizes things like:

- binding order
- object key order
- number formatting
- quoting style
- whitespace and indentation
- line endings

## Header

Canonical form emits a normalized header. If no header exists, the canonical form can emit the default header:

```aeon
aeon:header = {
  encoding = "utf-8"
  mode = "transport"
  profile = "core"
  version = "1.0"
}
```

The header comes first. In AEON 0.19.0, reference-safe ordering uses only
body bindings for source references. The native header address space and
the portable projection are described in
[Addressing and References](./Addressing-and-References#header-address-space).

## Ordering

Canonical form orders:

- top-level bindings after the header
- object keys
- attribute keys

At each sortable scope, it emits the smallest eligible decoded key under
Unicode scalar ordering. Eligibility is recalculated after every emission:
references constrain which entries may come next. Dependencies already
satisfied by enclosing scopes do not block the current scope.

List, tuple and node-child positions are preserved. They are not reordered.

### Reference-safe defaults introduced in 0.16.0

The 0.18.0 writers retain `reference-safe-v1`, introduced in 0.16.0.
The release selects the frozen revised-node Canonical snapshot. See
[Conformance and CTS](./Conformance-and-CTS). For example:

```aeon
d = 3
c = 2
b = ~c
a = 1
```

Its canonical body order is `a, c, b, d`: emitting `c` makes `b` eligible before
`d`. A clone or pointer remains a reference to the same target, not an inlined
value. The writer validates authored Core references before sorting or adding
a default header, then validates emitted reference legality. Missing, forward
and self references fail rather than being repaired. Success is not GP profile
or AEOS schema approval.

Historical 0.15.0 output could move a reference before its target. The examples
now exercise the corrected published behavior as ordinary passing tests, not
TODOs. Library callers that need historical source bytes can explicitly select
`lexical-v1`; it does not validate authored references. Consult the installed entry point for supported ordering options. `lexical-v1`
is an ordering option, so it cannot restore the retired grammar or carriers.

Keep stored digests and signatures tied to their original byte contract.
Integrity event hashing and receipt verification retain their separate legacy
assignment projection in 0.17.0; they do not hash the new source ordering.
Canonical source text, portable AES logical bytes and integrity event bytes
are distinct contracts. See the
[0.16.0 migration guide](https://github.com/AltoPelago/aeon/blob/main/docs/migration-0.16.0.md)
for the original ordering change and the [0.17.0 guide](https://github.com/AltoPelago/aeon/blob/main/docs/migration-0.17.0.md)
for the previous reader migration. See the
[0.18.0 guide](https://github.com/AltoPelago/aeon/blob/34b1464bd16ce48b8e71c6df8ac2bf2f2f46f63d/docs/migration-0.18.0.md) for tagged nodes and carrier paths.

## Numbers

Canonical numbers are normalized.

Examples:

```aeon
1_000_000  -> 1000000
.5         -> 0.5
1.0E+03    -> 1e3
```

This helps make equal values render the same way.

## Strings

Canonical strings use consistent quoting and escaping.

In general:

- canonical output uses double quotes
- escaping is kept minimal
- multiline string semantics are normalized consistently

## Separator Literals

Separator literals are also normalized.

Example:

```aeon
size:sep["x"] =^300x250
```

becomes:

```aeon
size:sep["x"] = ^300x250
```

Quoted segments inside separator literals keep their meaning while still following canonical escaping rules.

## References

Canonical form preserves reference intent.

That means:

- clone references stay clone references
- pointer references stay pointer references

Canonicalization must not silently turn one into the other.

## Nodes

A canonical tagged node keeps identity, attributes and datatype on its
declaration, followed by its ordered children:

```aeon
<article\article-1\@{role = "body"}:node("Hello")>
```

Its tag supplies the key in a named scope. Portable output preserves the
node at that binding and emits direct indexed child paths.

## Whitespace

Canonical AEON uses normalized whitespace rules, including:

- consistent indentation
- one space around `=`
- LF line endings

The goal is not just prettier formatting. The goal is deterministic formatting.

## What Canonical Form Does Not Do

Canonical form does not:

- change the meaning of the document
- resolve or inline references
- invent new data
- reinterpret types

It normalizes representation, not semantics.

## Small Example

Non-canonical:

```aeon
b = 1
a = .5
```

Canonical:

```aeon
aeon:header = {
  encoding = "utf-8"
  mode = "transport"
  profile = "core"
  version = "1.0"
}
a = 0.5
b = 1
```

## Plain Rule to Remember

Canonical form is the stable, deterministic way AEON wants a document to be written when exact bytes matter.

If parsing answers “is this document valid?”, canonicalization answers “what is the one stable textual form of this document?”

For the full normalization rules, the authoritative source is the canonical form appendix in the spec set.
