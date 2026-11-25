# SANSA Paths and Selectors

SANSA means **Semantic Address NameSpace Abstraction**.

SANSA is the portable address language used to identify or select locations in a semantic address namespace. AEON implements SANSA address literals through the `sansa` datatype, AEOS uses SANSA paths and selectors in schema rules, and tools can use SANSA to inspect or extract document structure.

## Exact Paths

An exact path identifies one location.

```aeon
path:sansa = $.contact.name
item:sansa = $.inventory.items[0].sku
quoted:sansa = $.inventory.["items.with.dots"][2]
attribute:sansa = $.contact.name.@.unit
```

Common segment forms:

- `$` starts at the absolute root.
- `?` starts at a contextual root supplied by the consumer.
- `.name` selects a bare member.
- `.["name.with.punctuation"]` selects a quoted member.
- `[0]` selects a zero-based position.
- `.@.name` enters the attribute address space and selects an attribute.

## Selectors

A selector can match more than one location.

```aeon
allItems:sansa = $.inventory.items.*
allSkus:sansa = $.inventory.items.*.sku
allDescendants:sansa = $.inventory.**
pattern:sansa = $.items.("item?*").sku
literalStar:sansa = $.items.("item\\*").sku
literalQuestion:sansa = $.items.("item\\?").sku
```

Selector forms:

- `*` selects direct children.
- `**` selects descendants.
- `("item?*")` selects member names by pattern, where `?` matches one character and `*` matches zero or more characters.
- Inside a decoded name pattern, `\?` and `\*` match literal wildcard characters.

SANSA deliberately uses `.*` for list/member expansion. It does not use JSONPath-style `[*]`.

## Child identity selectors in 0.17.0

A structural identity is an alias for selecting a direct child, not a new canonical
address or a document-wide search. With an authoritative AEON SDK namespace:

```aeon
inventory = {
  items = [
    \item1\ = { name\name1\ = "Widget" }
    \item2\ = { name\name2\ = "Bracket" }
  ]
}
selected:sansa = $.inventory.items.\item1\.\name1\
```

The selected result keeps its structural address, `$.inventory.items[0].name`.
Each identity segment traverses one child relationship. A scoped root's incoming
identity is outside child selection; a missing match produces an empty Binding Set.
Two matching direct children are ambiguous in a generic namespace. Valid AEON also
requires document-wide unique identities. Neither an identity string nor its reuse
proves that an occurrence survived deletion/replacement.

Identity/property evaluation requires a capable namespace. Plain data fields named
`identity`, `key` or `tag` do not grant authority. Parsing a stored literal is inert.

## Member, node and head properties

```aeon
entry:node = <book()>
member:sansa = $.*&key("entry")
container:sansa = $.**&tag("book")
head:sansa = $.**&headTag("book")
```

`key` tests an exposed member or attribute key, including empty and quoted Unicode
keys; positional indexes and node heads are not member keys. `tag` selects the
node container (`$.entry` here). `headTag` selects the direct head
(`$.entry[0]`); text equal to `book` does not thereby become a tagged node.

Read-only SDK Resolve/direct Query and selected portable AEOS consumers are
supported as documented in the [support matrix](https://github.com/AltoPelago/aeon/blob/main/docs/property-selector-support.md).
Pure Python is Resolve-only; native Pytonic Query is a separate API. Core literals,
legacy incapable adapters, references and mutation callers do not automatically
acquire these capabilities. Identity/property inspection allowances are logical
limits, not bounds on every adapter construction, allocation or projection cost.

## Attribute Address Space

Attributes are addressed through `.@.`.

```aeon
unit:sansa = $.reading.@.unit
allAttributes:sansa = $.reading.@.*
deepAttributes:sansa = $.record.**.@.*
```

Compact spellings such as `$.reading@unit` are not valid SANSA v1 addresses. Attribute traversal uses `.@.`.

## Filters

SANSA selectors can include filters.

```aeon
strings:sansa = $.inventory.items.*%string
objects:sansa = $.inventory.items.*%object
semanticStrings:sansa = $.inventory.items.*#string
```

The current AEON tooling distinguishes:

- `%kind` filters by representation kind, such as string, number, object, list, or boolean.
- `#type` filters by declared semantic datatype where the source exposes one.

The parser can understand the filter syntax independently of whether a particular consumer evaluates that filter.

## Qualified Address Literals

SANSA address literals may carry a qualifier expression after `:`.

```aeon
numberOrNan:sansa = $.result:number|nan
tupleAddress:sansa = $.point:tuple<x><y>
csvAddress:sansa = $.inventory:csv[","]
dotSeparated:sansa = $.version:sep["."]
```

The qualifier is structured syntax. SANSA itself does not assign the final meaning. AEON validates and preserves the accepted syntax, while consumers decide whether to interpret, ignore, or reject a qualifier.

Qualifier datatype clarifiers use the same syntax as AEON datatype annotations: one optional bracketed list containing string or numeric values. Separator values are strings, so `$.version:sep["."]` is valid, while old spellings such as `$.version:sep[.]` or repeated lists such as `$.grid:sep["|"][">"]` are not valid SANSA v1 address literals.

## SANSA Values in AEON

Use the `sansa` datatype when an AEON document needs to carry an address as data.

```aeon
requiredField:sansa = $.contact.name
lineItems:sansa = $.invoice.lines.*
externalSelector:sansa = $.inventory:csv[","]
```

A `sansa` value is not automatically resolved by AEON Core. It is a preserved address literal for a consumer, schema, tool, or resolver.

## Not the Same as References

AEON references use `~` and `~>`.

```aeon
copy = ~contact.name
pointer = ~>contact
```

In 0.17.0, references share constrained SANSA structural-path parsing and must target an already-bound exact structural location. Identity/property/recursive selectors, wildcards, filters and patterns are not admitted as references, even when one happens to match only one binding. See [Addressing and References](./Addressing-and-References).

## Practical Examples

```aeon
inventory:object = {
  items:list<object> = [
    {
      sku:string = "A-100"
      qty:int = 12
    }
    {
      sku:string = "B-200"
      qty:int = 5
    }
  ]
}

firstSku:sansa = $.inventory.items[0].sku
allSkus:sansa = $.inventory.items.*.sku
allInventory:sansa = $.inventory.**
```

Use the SANSA playground on the website when you want to load AEON source and see which paths or values a SANSA address selects.
