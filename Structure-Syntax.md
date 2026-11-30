# Structure Syntax

AEON is built around bindings.

An ordinary named binding has this shape:

```aeon
key\identity\@{attributes}:type = value
```

An ordinary binding can have these visible parts:

- a key
- an optional structural identity
- optional attributes
- an optional datatype annotation
- a value

In transport-style documents, the shorter form is also allowed:

```aeon
key = value
```

## Bindings

A document is a sequence of bindings.

```aeon
name:string = "AEON"
build:number = 1
active:toggle = on
```

At the top level, bindings are normally separated by newlines.

Inside objects, bindings may be separated by newlines or commas depending on layout:

```aeon
app:object = {
  name:string = "AEON"
  build:number = 1
}
```

```aeon
app:object = { name:string = "AEON", build:number = 1 }
```

## Keys

Keys may be bare or quoted.

Bare keys:

```aeon
user = 1
build42 = 2
_internal = 3
```

Quoted keys:

```aeon
"user name" = 1
"a.b" = 2
'display label' = 3
```

Use quoted keys when the key contains spaces, punctuation-as-data, or other characters that are not safe in a bare key. Non-ASCII names such as `"é"` are quoted.

AEON accepts ordinary empty-string object and attribute keys:

```aeon
"" = "value"
reading@{"" = "unit"} = 42
```

Duplicate decoded keys are still rejected, including duplicate empty names. Empty
identities, node tags, datatypes and local-space names are not introduced. The
empty-member address `$.[""]` is distinct from root `$`.

## Attributes

Attributes attach metadata to a binding, an intrinsic node declaration, or an indexed item.

```aeon
user@{role:string = "admin"}:object = {
  id:number = 1
}
```

The canonical order is:

```aeon
key\id\@{...}:type = value
```

Not:

```aeon
key:type@{...} = value
```

Attributes themselves contain bindings, so they use the same key/value style as the rest of AEON.

An attribute block may appear only once in a binding, node, or anonymous child head. Put multiple metadata entries inside the one block:

```aeon
temperature@{unit:string = "celsius", source:string = "sensor"}:number = 21.5
```

## Structural Identities

Structural identities label bindings or anonymous child values for name-based selection and ordering metadata without turning the label into ordinary data. Reusing a label after replacement does not prove occurrence continuity.

```aeon
person\person-1\:object = {
  name\name-1\:string = "Ada"
}

items:list = [
  \item-1\:string = "red",
  \item-2\@{source:string = "user"}:string = "green"
]
```

The syntax is `\id\`. It appears after a key or tag, or on an anonymous child head, and before attributes and datatype:

```aeon
field\field-1\@{source:string = "user"}:string = "value"
```

Structural identities are preserved in parser, AES, and canonical output metadata. They do not change the canonical path of the binding. Within one document, structural identity values must be unique.

These are invalid:

```aeon
field@{source:string = "user"}\field-1\:string = "value" // identity after attributes
id = \field-1\                                              // identity as value
```

## Datatype Annotations

On ordinary bindings a datatype follows the key and attributes, before `=`. On a node it follows the tag, identity and attributes, before any children.

```aeon
name:string = "AEON"
count:number = 42
items:list = ["a", "b"]
```

Generic arguments must be datatype descriptors, for example `list<string>`
or `list<custom[1.0]>`. Bare numeric or string arguments such as `custom<1.0>`
or `custom<"name">` are invalid in AEON, accepted AES, Telex and validated Film.

Some datatypes may also carry datatype clarifiers:

```aeon
size:sep["x"] = ^300x250
grid:set["x", "y"] = ^100x200y300
```

Numeric clarifiers follow value-number normalization and remain exact:
`1.00` becomes `1.0`, while `9007199254740993` is not rounded. Since 0.16.0,
TypeScript and pure-Python parser ASTs retain numeric clarifiers as
`NumberLiteral` nodes; quoted clarifiers remain strings. Core preserves the
claim, while GP and datatype consumers check its meaning. For example,
`radix[2.00]` and `radix[2e0]` denote integral base 2, but
`radix[2.0000000000000001]` must not be rounded to base 2.

## Values

Values can be:

- scalar literals
- objects
- lists
- tuples
- nodes
- references

Examples:

```aeon
title:string = "Hello"
settings:object = { theme:string = "dark" }
items:list = ["a", "b", "c"]
point:tuple = (1, 2)
copy:number = ~source
```

## Objects, Lists, and Tuples

Objects use `{ ... }` and contain bindings:

```aeon
user:object = {
  name:string = "Pat"
  age:number = 49
}
```

Lists use `[ ... ]` and preserve order:

```aeon
items:list = ["a", "b", "c"]
```

List elements can also carry anonymous datatype and attribute heads:

```aeon
measurements:list = [@{unit:string = "cm"}:number = 3, :string = "unknown"]
```

Tuples use `( ... )` and also preserve order, but are a distinct structural kind:

```aeon
point:tuple = (12, 42)
rgb:triple<number, number, number> = (255, 128, 0)
```

`triple` is a reserved tuple alias for three-position values.

Tuple elements use the same anonymous child-head forms:

```aeon
point:tuple = (:number = 12, :number = 42)
```

## Nodes

A node declaration carries its own tag, optional identity and attributes,
and ordered children. In root, object and attribute scopes the tag supplies
the binding key. Indexed list, tuple and node children use their positions,
so indexed siblings can repeat a tag.

```aeon
<article(
  <h1("Hello")>,
  <p("World")>
)>
```

`<ready>` is an empty node and is valid in strict mode without an explicit
datatype. Put a custom datatype on the declaration itself, such as
`<page:Article>` in custom or transport mode.

Standalone nodes can also appear inside objects and attribute blocks:

```aeon
document:object = {
  <page("Hello")>
}
reading@{<marker>}:number = 3
```

The node paths are `$.document.page` and `$.reading.@.marker`.

Node children may also be anonymously typed or attributed:

```aeon
<article(
  @{role:string = "title"}:string = "Hello",
  <p("World")>
)>
```

Anonymous child heads are valid only inside lists, tuples, and node children. They are not root bindings or object members:

```aeon
:number = 3                  // invalid
obj:object = { :number = 3 } // invalid
```

## References

AEON has explicit reference syntax:

```aeon
copy = ~a
alias = ~>a
```

- `~a` is a clone-style reference
- `~>a` is a pointer-style reference

## Separators and Layout

AEON uses a small number of separators consistently:

- `=` assigns values
- `:` introduces datatypes
- `@{...}` introduces attributes
- `,` separates entries in inline structures
- newline separates bindings in multiline structures

This small surface is part of what makes AEON readable. The same visual pieces repeat across the language instead of each value family inventing its own grammar.

## Quick Example

```aeon
aeon:mode = "strict"

app:object = {
  name:string = "Hello World"
  version:number = 1
  active:toggle = on
  tags:list = ["demo", "wiki"]
}
```

This one example includes:

- a header binding
- a typed object
- nested typed bindings
- scalar and container values

For the full formal rules, see the structure syntax and value type references in the spec set.
