# Structure Syntax

AEON is built around bindings.

The canonical binding shape is:

```aeon
key@{attributes}:type = value
```

That means every binding can have four visible parts:

- a key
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
active:switch = on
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

Use quoted keys when the key contains spaces, punctuation-as-data, or other characters that are not safe in a bare key.

## Attributes

Attributes attach metadata to a binding head or node head.

```aeon
user@{role:string = "admin"}:object = {
  id:number = 1
}
```

The canonical order is:

```aeon
key@{...}:type = value
```

Not:

```aeon
key:type@{...} = value
```

Attributes themselves contain bindings, so they use the same key/value style as the rest of AEON.

## Datatype Annotations

Datatype annotations come after the key and attributes, and before `=`.

```aeon
name:string = "AEON"
count:number = 42
items:list = ["a", "b"]
```

Some datatypes may also carry separator specs:

```aeon
size:sep[x] = ^300x250
grid:set[x][y] = ^100x200y300
```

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

Tuples use `( ... )` and also preserve order, but are a distinct structural kind:

```aeon
point:tuple = (12, 42)
```

## Nodes

Nodes are tagged child-bearing values.

```aeon
content:node = <article(
  <h1("Hello")>,
  <p("World")>
)>
```

They are useful when you want named structural elements rather than only plain object/list containers.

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
  active:switch = on
  tags:list = ["demo", "wiki"]
}
```

This one example includes:

- a header binding
- a typed object
- nested typed bindings
- scalar and container values

For the full formal rules, see the structure syntax and value type references in the spec set.
