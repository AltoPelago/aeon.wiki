# Addressing and References

AEON uses SANSA address syntax for portable paths, and AEON reference forms for explicit relationships inside one document.

SANSA means **Semantic Address NameSpace Abstraction**. It describes paths and selectors over a semantic address namespace. AEON adopts SANSA for address literals and schema/tooling paths, but AEON references remain their own language feature with strict legality rules.

Use these pages together:

- [SANSA Paths and Selectors](./SANSA-Paths-and-Selectors) explains address syntax such as `$.contact.name`, `$.items.*.sku`, `$.items.**`, quoted segments, attribute address space, and filters.
- This page explains how AEON uses exact target paths for `~` and `~>` references.

## Shared paths for references and SANSA

Clone and pointer references share constrained SANSA structural-path parsing while
retaining AEON's reference legality rules. This does not admit arbitrary selectors.
For example, use `[1]`, not the legacy noncompliant spelling `[01]`. Child identity
and property selectors remain read-only selection features of admitted consumers,
not reference aliases, even when their result cardinality is one.

Empty ordinary member names can be addressed with `$.[""]`; they are distinct
from root. Metadata identity labels do not replace canonical structural paths.
See the [0.17.0 migration guide](https://github.com/AltoPelago/aeon/blob/main/docs/migration-0.17.0.md).

For `<tag("Hello", "World")>`, SANSA `$.tag[0]`, clone reference
`~tag[0]` and pointer reference `~>tag[0]` all target `"Hello"`. A SANSA
selector such as `$.tag.*` may select multiple children and cannot be used as
a reference. Under the older portable layout, `$.tag[0]` named the head and
`$.tag[0][0]` named the first child. Same-name AEON references already used
the direct child index. See the [0.18.0 migration guide](https://github.com/AltoPelago/aeon/blob/34b1464bd16ce48b8e71c6df8ac2bf2f2f46f63d/docs/migration-0.18.0.md).

## The Boundary

These forms are related, but they do different jobs:

```aeon
path:sansa = $.contact.name
selector:sansa = $.inventory.items.*.sku

copy:string = ~contact.name
pointer:object = ~>contact
```

- `:sansa` stores an address or selector as a value.
- `~path` creates a clone-style reference to an existing target.
- `~>path` creates a pointer-style reference to an existing target.
- SANSA selectors such as `*` and `**` are not evaluated inside AEON `~` or `~>` references.

## Exact Paths

Exact paths identify one target.

```aeon
$.user
$.user.name
$.items[0]
$.["a.b"]
$.page[0].title
```

These paths use member segments and zero-based index segments.

The quoted form matters:

```aeon
$.a.b
$.["a.b"]
```

- `$.a.b` means member `a`, then member `b`
- `$.["a.b"]` means one key literally named `a.b`

## Header Address Space

From AEON 0.19.0, native header paths start at `$.<"aeon">`. Shorthand
and structured headers assign the same paths. Descendants use ordinary member,
index and attribute segments.

| Authored binding | Native address |
| --- | --- |
| `aeon:version = 2` or `aeon:header = { version = 2 }` | `$.<"aeon">.version` |
| `"aeon:version" = 4` | `$.["aeon:version"]` |
| `aeon = { version = 6 }` | `$.aeon.version` |

Clone and pointer references occur in the body and target earlier body
bindings. The spellings `~aeon.version`, `~["aeon:header"].version`, and
`~["aeon:version"]` each require their own body binding. A missing body
binding reports `MISSING_REFERENCE_TARGET` even when the corresponding
header field exists. A later body target reports `FORWARD_REFERENCE`.
References authored inside the header also report `MISSING_REFERENCE_TARGET`.
An explicit namespace transition such as `~<"aeon">.version` is invalid
reference syntax. SANSA can carry the native header address as a value for
a consumer. A consumer that requires a header field checks it directly.

The AES document projection carries the header field as
`header=$.["aeon:version"]` and the corresponding body key as
`path=$.["aeon:version"]`. The AES body projection includes only the
body record. [0.19.0 migration guide](https://github.com/AltoPelago/aeon/blob/0e27a4ccf1d3373a6626d2e707ab7208649b0597/docs/migration-0.19.0.md)

## Attribute Address Space

Attributes live in a separate namespace from ordinary data members.

```aeon
$.user.@.role
$.user.@.["profile.name"]
```

That means:

- data members and attributes are distinct
- `$.user.name` and `$.user.@.name` are different targets
- after entering the attribute address space, normal member, quoted member, and index traversal can continue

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

They use the same exact target path grammar after the introducer.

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
<page(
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

roleCopy:string = ~user.@.role
```

## Reference Legality

AEON references are fail-closed.

These are rejected:

- forward references
- missing targets
- illegal self-references
- identity/property/recursive selectors, wildcards, filters and patterns, even if a particular namespace would yield one target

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

```aeon
names = ~items.*.name
```

The goal is deterministic behavior, not best-effort lookup.

## Why This Matters

SANSA gives AEON a portable address language for paths, selectors, schemas, tools, and consumers.

AEON references give AEON documents explicit relationships between already-bound values.

Keeping those layers separate means:

- schemas and tools can use rich SANSA selectors;
- ordinary data can carry external addresses as `sansa` values;
- references stay deterministic and legally checkable by Core;
- consumers remain responsible for selector evaluation and authorization.

For the full grammar and legality rules, the authoritative sources are the SANSA addressing proposal and the AEON addressing and references reference in the spec set.
