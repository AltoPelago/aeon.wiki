# Introduction

AEON is a human-readable, typed, semantics-first data notation.

At its core, an AEON document is a sequence of bindings:

```aeon
key@{attributes}:type = value
```

That one line captures most of the language:

- `key` names the binding
- `@{attributes}` attaches optional metadata
- `:type` declares the intended datatype
- `value` holds the assigned value

In transport-oriented documents, AEON can also use a looser form:

```aeon
key = value
```

## Why AEON Exists

AEON is designed for documents that need more structure and meaning than plain JSON or YAML, while still staying readable and writable by people.

AEON focuses on:

- explicit datatypes
- deterministic interpretation
- stable addressing and references
- clear structural syntax
- canonical rendering

It is meant to be a language for structured data, not a programming language. You can think of it as sitting somewhere between JSON and XML: it keeps structured data front and center, while borrowing some of the clearer separation of concerns that made HTML-style systems durable and easy to reason about.

## The Basic Mental Model

An AEON document is made of bindings. Each binding assigns a value to a key.

```aeon
name:string = "AEON"
build:number = 1
active:switch = on
```

This example shows three common ideas:

- bindings are written one per line
- datatypes are explicit in typed modes
- values use dedicated literal families such as strings, numbers, and switches

## Core Syntax

The canonical binding surface is:

```aeon
key@{attributes}:type = value
```

Common pieces of syntax:

- `=` assigns a value
- `:` introduces a datatype annotation
- `@{...}` adds attributes
- `,` and newline act as structural separators depending on context
- `~name` and `~>name` express explicit references

## Keys

Keys may be bare or quoted.

Bare keys are useful when they are identifier-safe:

```aeon
user = 1
_internal = 2
build42 = 3
```

Quoted keys are used when the key contains spaces, dots as data, or other non-bare characters:

```aeon
"user name" = 1
"a.b" = 2
'display label' = 3
```

## Attributes

Attributes attach metadata to a binding head or node head.

```aeon
user@{role:string = "admin", level:number = 5}:object = {
  id:number = 1
}
```

Attributes come before the datatype annotation:

```aeon
key@{meta = "x"}:type = value
```

Not:

```aeon
key:type@{meta = "x"} = value
```

## Values

AEON supports a small reusable set of value families.

Scalars:

```aeon
title:string = "Hello"
count:number = 42
enabled:boolean = true
feature:switch = on
color:hex = #FF00AA
bits:radix = %1011
blob:base64 = $QmFzZTY0IQ==
```

Temporal values:

```aeon
day:date = 2025-01-01
time:time = 09:30Z
stamp:datetime = 2025-01-01T09:30:00Z
meeting:zrut = 2025-01-01T09:30:00Z&Australia/Melbourne
```

Containers:

```aeon
settings:object = {
  theme:string = "dark"
  retries:number = 3
}

items:list = ["a", "b", "c"]
point:tuple = (1, 2)
```

Separator literals:

```aeon
size:sep[x] = ^300x250
ip:sep[.] = ^198.0.2.234
path:sep = ^"root"|"main"|"the file.aeon"
```

## References

AEON has explicit reference syntax.

Clone-like references preserve value-copy intent:

```aeon
origin:number = 1
copy:number = ~origin
```

Pointer-like references preserve pointer intent:

```aeon
origin:number = 1
alias:number = ~>origin
```

References are deterministic and fail closed when invalid. Forward references, missing targets, and illegal self-references are rejected.

## Nodes

AEON also supports tagged node values:

```aeon
content:node = <article@{class="intro"} (
  <h1("Hello")>,
  <p("World")>
)>
```

Nodes are useful when document structure needs tagged child-bearing values rather than only plain object/list containers.

## Modes

AEON Core v1 defines three behavior modes:

- `transport`
- `strict`
- `custom`

In practice:

- `transport` allows untyped non-header bindings and allows custom datatype labels
- `strict` requires datatype annotations and defaults to the reserved core datatype surface
- `custom` also requires datatype annotations, but allows custom datatype labels

Examples:

```aeon
// transport-style
name = "AEON"

// strict-style
name:string = "AEON"

// custom-style
name:label = "AEON"
```

## A Small Example

```aeon
aeon:mode = "strict"

app:object = {
  name:string = "Hello World"
  version:number = 1
  active:switch = on
  tags:list = ["demo", "wiki"]
}
```

This document shows:

- a header binding
- an object value
- typed child bindings
- multiple literal families

## Where To Go Next

If you are new to AEON, the most useful next topics are:

1. structure syntax
2. value types
3. addressing and references
4. comments and annotations
5. canonical form

For the authoritative v1 rules, see the spec set at [aeonite-org/aeonite-specs](https://github.com/aeonite-org/:

- `AEON-spec-v1.md`
- `structure-syntax-v1.md`
- `value-types-v1.md`
- `addressing-references-v1.md`
- `comments-annotations-v1.md`

This page is intentionally a compact introduction. The detailed edge cases and behavioral guarantees live in the formal specifications.
