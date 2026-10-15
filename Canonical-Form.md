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

The header comes first.

## Ordering

Canonical form sorts:

- top-level bindings after the header
- object keys
- attribute keys

List and tuple element order is preserved. They are not reordered.

### Implementation Note: 0.15.0 Reference Round Trips

The current writers can sort a clone or pointer before its target. For example,
`source = { value = 7 }` followed by `copy = ~source` is accepted, but canonical
key ordering emits `copy` first; reparsing then reports `FORWARD_REFERENCE`.
The examples alignment playground retains executed TODO regressions for this
issue. The canonical-ordering contract needs clarification; Core still forbids
forward references. Sorting can also make an originally invalid forward
reference appear valid, so canonicalization success is not input validation.
Validate the original source before rewriting it, then recompile and check
diagnostics before replacing an accepted source document with canonical text.
No dependency-aware ordering fix is included in 0.15.0.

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

Node heads also follow a canonical ordering pattern, similar to bindings:

```aeon
tag@{...}:datatype
```

This keeps node rendering stable in the same way key bindings are stable.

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
