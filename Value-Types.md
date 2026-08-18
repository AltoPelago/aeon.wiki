# Value Types

AEON has a small set of reusable value families.

Some are scalar literals, some are containers, and some describe structure or references.

## The Big Picture

Common scalar value families:

- strings
- trimticks and prose
- numbers
- nan
- infinity
- booleans
- switches
- null
- hex
- radix
- encoding
- sansa address literals
- date, time, datetime, and WTC
- separator literals

Structural value families:

- objects
- lists
- tuples
- nodes
- references

## Strings

Strings can be written with single quotes or double quotes.

```aeon
title:string = "Hello"
label:string = 'World'
```

AEON also supports backtick-based multiline string forms, but most documents start with ordinary quoted strings.

## Trimticks and Prose

Trimticks are multiline string values introduced by a contiguous `>` through `>>>>` marker before a backtick string opener.

```aeon
note:trimtick = >`
  This text keeps useful indentation
  without making the indentation part of the value.
`
```

`prose` is a reserved compatibility label for formatted trimtick text, such as Markdown. Core treats `prose` as the same literal family as `trimtick`; richer format semantics belong to profiles or application contracts.

```aeon
body:prose = >`
  # Hello

  A profile or application may interpret this as Markdown.
`
```

## Numbers

Numbers support integers, decimals, signed values, underscores, and exponents.

```aeon
count:number = 42
ratio:number = 0.5
delta:number = -.25
big:number = 1_000_000
exp:number = 1e6
```

AEON also accepts leading-dot decimals such as `.5` and canonicalizes them to `0.5`.

## NaN

NaN is its own literal family, separate from numbers.

```aeon
error:nan = NaN
negError:nan = -NaN
```

This keeps pure numbers safe for numeric operations while making IEEE 754 edge cases explicit and visible.

## Infinity

Infinity is its own literal family.

```aeon
limit:infinity = Infinity
floor:infinity = -Infinity
```

## Booleans and Toggles

AEON distinguishes between booleans and switches.

Booleans:

```aeon
enabled:boolean = true
disabled:boolean = false
```

Toggles:

```aeon
feature:toggle = on
feature:toggle = off
```

This separation exists because `true/false` and `yes/no/on/off` often carry slightly different intent in real documents.

## Null

AEON has a typed null family with semantic reasons.

Built-in null reasons:

```aeon
a:null = !none
b:null = !notSet
c:null = !notApplicable
d:null = !tombstone
```

Custom null reasons:

```aeon
e:null = !"custom reason"
```

This lets AEON distinguish between different kinds of absence rather than collapsing them all into a single `null` value.

## Hex, Radix, and Encoding

Hex:

```aeon
color:hex = #FF00AA
```

Radix:

```aeon
bits:radix = %1011
bits2:radix[2] = %1011
price:decimal = %19.9900
```

`decimal` is the reserved alias for radix-10 digit forms.

Encoding:

```aeon
blob:encoding = &QmFzZTY0IQ==
```

These literal families are useful because they are recognized directly, rather than being hidden inside strings.

## Temporal Values

AEON has dedicated syntax for several time-related value families.

Date:

```aeon
day:date = 2025-01-01
```

Time:

```aeon
clock:time = 09:30Z
```

Datetime:

```aeon
stamp:datetime = 2025-01-01T09:30:00Z
```

WTC:

```aeon
meeting:wtc = 2025-01-01T09:30:00Z&Australia/Melbourne
```

WTC means With Temporal Context. It carries a temporal value plus a temporal reference after `&`, such as a named timezone, resolver-local context, or geographic position.

## Separator Literals

Separator literals are compact text-like values introduced by `^`.

```aeon
size:sep["x"] = ^300x250
path:sep = ^"root/main/file.aeon"
```

They are useful when a value is naturally structured by separators, but should still remain a single literal.

## SANSA Address Literals

SANSA means **Semantic Address NameSpace Abstraction**.

AEON reserves the `sansa` datatype for address literals. In strict mode, SANSA address literal values use the reserved `:sansa` annotation.

```aeon
path:sansa = $.contact.name
contextual:sansa = ?.name
selector:sansa = $.inventory.items.*.sku
deep:sansa = $.inventory.**
attribute:sansa = $.reading.@.unit
```

A `sansa` value carries a path or selector as data. AEON Core validates and preserves the accepted literal form, but it does not resolve the address, expand selectors, interpret qualifiers, or authorize access to the target.

That makes `sansa` different from references:

```aeon
target:sansa = $.contact.name
copy = ~contact.name
pointer = ~>contact
```

The first line stores an address. The second and third lines create AEON reference values.

## Objects

Objects contain bindings.

```aeon
user:object = {
  name:string = "Pat"
  age:number = 49
}
```

Objects are the main nested key/value structure in AEON.

## Lists

Lists preserve order and hold repeated values.

```aeon
items:list = ["a", "b", "c"]
```

Individual anonymous elements may carry a local datatype or attribute head:

```aeon
values:list = [:number = 3, @{unit:string = "cm"}:number = 4]
```

## Tuples

Tuples also preserve order, but are a distinct value family from lists.

```aeon
point:tuple = (12, 42)
```

Tuples are useful when position matters more than key names.

`triple` is a reserved tuple alias for three-position values:

```aeon
rgb:triple<number, number, number> = (255, 128, 0)
```

Tuple elements may also carry anonymous heads:

```aeon
point:tuple = (:number = 12, :number = 42)
```

## Nodes

Nodes are tagged values with children.

```aeon
content:node = <article(
  <h1("Hello")>,
  <p("World")>
)>
```

They are especially useful when structure is more tree-like than object-like.

Node children can carry anonymous heads too:

```aeon
content:node = <article(
  @{role:string = "title"}:string = "Hello",
  <p("World")>
)>
```

## References

AEON references are explicit values.

```aeon
copy = ~a
alias = ~>a
```

- `~a` preserves clone/value-copy intent
- `~>a` preserves pointer/alias intent

## Typed and Untyped Use

In `strict` and `custom` modes, non-header bindings are expected to be typed:

```aeon
name:string = "AEON"
```

In `transport` mode, untyped values are allowed:

```aeon
name = "AEON"
```

This lets AEON work both as a transport-friendly notation and as a strongly structured one.

Typed modes require datatypes on non-header bindings. They do not require datatypes on anonymous list elements, tuple elements, or node children unless a profile or schema asks for that.

## Quick Example

```aeon
title:string = "Hello"
count:number = 42
active:toggle = on
created:date = 2025-01-01
bits:radix = %1011
price:decimal = %19.9900
tags:list = ["demo", "wiki"]
rgb:triple<number, number, number> = (255, 128, 0)
```

For the full literal rules, reserved datatype names, and exact edge cases, the formal source is the value types reference in the spec set.
