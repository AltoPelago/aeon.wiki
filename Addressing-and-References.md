# Addressing and References

AEON has a deterministic path model and explicit reference syntax.

This is one of the things that makes it feel different from simpler data notations: paths and references are part of the language, not an afterthought.

## Canonical Paths

AEON uses canonical paths to identify bindings and nested values.

Examples:

```aeon
$.user
$.user.name
$.items[0]
$.["a.b"]
```

These paths use:

- member segments
- index segments
- attribute selectors when explicitly addressing attribute metadata

That is the core identity model.

## Bare vs Quoted Segments

This distinction matters:

```aeon
$.a.b
$.["a.b"]
```

They are not the same.

- `$.a.b` means member `a`, then member `b`
- `$.["a.b"]` means a single key literally named `a.b`

This is why quoted keys are so important in AEON: they preserve data identity where dots and other punctuation would otherwise look structural.

## Index Segments

Lists, tuples, and node children use zero-based index paths.

```aeon
$.items[0]
$.items[1]
$.page[0]
$.page[0].title
```

Indexes are part of canonical path identity and are not just a display detail.

## Attribute Selectors

Attributes live in a separate namespace from ordinary data members.

Examples:

```aeon
$.user.@.role
$.user.@.["profile.name"]
~user@role
~user@meta.["x.y"]
```

That means:

- data members and attributes are distinct
- `user.name` and `user@name` are different things
- attribute selectors can be followed by ordinary member, quoted member, or index traversal

## Reference Forms

AEON supports two explicit reference forms.

Clone-style:

```aeon
b = ~a
```

Pointer-style:

```aeon
c = ~>a
```

They use the same path grammar after the introducer.

## Examples

```aeon
a:number = 1
b:number = ~a
c:number = ~>a
```

```aeon
"a.b":number = 2
d:number = ~"a.b"
e:number = ~["a.b"]
```

```aeon
page:node = <page(
  @{role:string = "title"}:string = "Hello",
  { title:string = "Nested" }
)>

titleCopy:string = ~page[0]
nestedTitle:string = ~page[1].title
```

```aeon
user@{role:string = "admin"}:object = {
  name:string = "Pat"
}

roleCopy:string = ~user@role
```

## Reference Legality

AEON references are fail-closed.

These are rejected:

- forward references
- missing targets
- illegal self-references

Examples:

```aeon
b = ~a
a = 1
```

```aeon
a = ~missing
```

```aeon
a = ~a
```

The goal is deterministic behavior, not best-effort guesswork.

## Why This Matters

In many formats, references are layered on later by tools or conventions.

In AEON, references are part of the structural model. That gives you:

- stable identity
- explicit intent
- better validation
- easier canonicalization

## Quick Example

```aeon
"a.b":number = 2
user@{role:string = "admin"}:object = {
  name:string = "Pat"
}

ref1:number = ~"a.b"
ref2:string = ~user@role
```

This example shows:

- quoted-key disambiguation
- attribute selectors
- indexed child addressing
- explicit references

For the full grammar and legality rules, the authoritative source is the addressing and references reference in the spec set.
