# AEOS Schema Validation

AEOS is AEON's schema validation layer. It validates the **form** of an Assignment Event Stream (AES) — checking that bindings exist, have the right literal types, and satisfy structural constraints.

AEOS does not interpret meaning, coerce values, or materialize documents. By default it does not resolve references. With explicit schema opt-in, it may follow a bounded reference chain structurally to validate the terminal literal form. It answers one question: *does this document match the expected shape?*

## Basic Usage

```ts
import { compile } from '@altopelago/aeon-core';
import { validate } from '@altopelago/aeos-core';

const compiled = compile('port:int32 = 8080');

const schema = {
  rules: [
    { path: '$.port', constraints: { required: true, type: 'IntegerLiteral' } }
  ]
};

const result = validate(compiled.events, schema);
console.log(result.ok);      // true
console.log(result.errors);   // []
```

## AEOS Schema Documents

The canonical authoring format for AEOS schemas is an AEON document with the `.aeos` extension.

Its required root form is:

```aeon
aeos:schema = {
  id:string = "altopelago.schema.example.v0.9"
  version:string = "1"
  world:string = "open"
  rules:list<object> = [
    {
      path:sansa = $.person.name
      constraints:object = {
        required:boolean = true
        type:string = "StringLiteral"
        datatype:string = "string"
      }
    }
  ]
}
```

In AEON terms:
- `aeos` is the key
- `schema` is the datatype/type annotation on that binding
- the canonical path of the schema document root is `$.aeos`

Internally, loaders should handle a `.aeos` file like this:

1. Parse the file as AEON.
2. Materialize the object at `$.aeos`.
3. Confirm the binding is typed `schema`.
4. Validate the schema-document contract.
5. Project it into the in-memory `SchemaV1` object.
6. Run AEOS validation against that projected schema.

So the distinction is:
- `.aeos` is the human-facing authoring format
- `SchemaV1` is the runtime validator format
- `aeos:schema` is parsed by AEON Core as a normal top-level binding with key `aeos` and custom datatype `schema`; the AEOS loader gives that binding its schema meaning
- the current authoring shape uses a `rules:list<object>` where each rule has either `path` or `selector`, plus a `constraints` object

## Declared Schema Contexts

An AEON document may also declare intended schema ids in `aeon:header`.

Recommended shape:

```aeon
aeon:header = {
  version = "1"
  profile = "core"
  schema = "altopelago.main_schema.v1"
  schemas = {
    authoring = "altopelago.authoring_schema.v1"
    validation = "altopelago.validation_schema.v1"
    vendor_acme = "acme.vendor_schema.v1"
  }
}
```

Interpretation:
- `schema` is the primary schema id declared by the document producer
- `schemas` is an optional map of additional named schema associations
- these header fields are declarative metadata; they do not tell consumers how the document must be processed
- a consumer may apply `schema`, may choose a named association such as `schemas.authoring` or `schemas.validation`, may ignore the declaration, or may enforce a local schema instead
- if a consumer does choose among declared schema ids, `schema` is the default fallback

Use `_` in context keys rather than `.` unless the key is quoted explicitly.

## Schema Shape

A schema has rules and optional top-level policies:

```ts
{
  rules: [
    { path: '$.name', constraints: { required: true, type: 'StringLiteral' } },
    { selector: '$.*.contact.name', constraints: { type: 'StringLiteral' } },
    { path: '$.port', constraints: { type: 'IntegerLiteral', min_value: '1', max_value: '65535' } }
  ],
  world: 'open',               // 'open' (default) or 'closed'
  reference_policy: 'allow',   // 'allow' (default) or 'forbid'
  attribute_policy: 'inherit_world', // 'inherit_world' (default) or 'forbid'
  datatype_allowlist: ['string', 'int32', 'boolean'], // optional
  datatype_rules: {
    int32: { type: 'IntegerLiteral', min_value: '-2147483648', max_value: '2147483647' }
  }
}
```

- **`rules`** — required. Array of rules. Each rule has exactly one of `path` or `selector`, plus `constraints`.
- **`world`** — `'open'` validates only declared rules. `'closed'` rejects any binding not covered by a rule.
- **`reference_policy`** — `'forbid'` rejects all references in the document.
- **`attribute_policy`** — `'inherit_world'` validates attribute coverage using the document world policy. In an open world, attributes are allowed unless a rule says otherwise; in a closed world, attributes must be covered by schema rules. `'forbid'` rejects all attributes.
- **`datatype_allowlist`** — restricts which datatype annotations are permitted.
- **`datatype_rules`** — applies constraints to every event carrying a matching datatype label, including attribute entries.

## Constraints Reference

Each rule binds a canonical path to a set of constraints:

### Presence

| Constraint | Type | Effect |
|---|---|---|
| `required` | `boolean` | Path must exist in AES |

### Type

| Constraint | Type | Effect |
|---|---|---|
| `type` | `string` | Required literal kind |
| `type_is` | `'list' \| 'tuple'` | Container kind check |
| `length_exact` | `number` | Exact container arity |
| `min_children` | `number` | Minimum immediate child count |
| `max_children` | `number` | Maximum immediate child count |
| `datatype` | `string` | Datatype label must match |
| `any_of` | `ConstraintsV1[]` | Alternative acceptable constraint cases for the same path or selector |
| `nullable` | `boolean` | Allow `NullLiteral` as an alternative to the expected type |
| `null_value` | `string` | Require one specific null reason |
| `null_values` | `string[]` | Restrict accepted null reasons, such as `none`, `notSet`, `notApplicable`, `tombstone`, or custom reason strings |
| `allow_nan` | `boolean` | Allow `NaNLiteral` where a numeric type is otherwise expected |
| `allow_infinity` | `boolean` | Allow `InfinityLiteral` where a numeric type is otherwise expected |
| `toggle_pair` | `'any' \| 'yes_no' \| 'on_off'` | Restrict toggle spelling family |
| `attributes` | object | Constraints for named attribute entries |
| `closed_attributes` | `boolean` | Reject unknown attribute entries at this attribute-object level |

Common `type` values include `StringLiteral`, `IntegerLiteral`, `FloatLiteral`, `NumberLiteral`, `BooleanLiteral`, `ToggleLiteral`, `NullLiteral`, `NaNLiteral`, `InfinityLiteral`, `DateLiteral`, `TimeLiteral`, `DateTimeLiteral`, `WTCDateTimeLiteral`, `ObjectNode`, `ListNode`, `TupleLiteral`, `NodeLiteral`, `CloneReference`, and `PointerReference`.

### Indexed Children

AEOS validates AES paths. Core emits indexed child events for list elements, tuple elements, and node children, so schemas can target those paths directly:

```ts
const schema = {
  rules: [
    { path: '$.values[0]', constraints: { type: 'NumberLiteral' } },
    { path: '$.pair[1]', constraints: { type: 'StringLiteral' } },
    { path: '$.page[0]', constraints: { type: 'StringLiteral' } }
  ]
};
```

For example:

```aeon
<page(:string = "Hello")>
```

produces the tagged node at `$.page` and its string child at `$.page[0]`
in native events and portable AES. There is no separate head record.

Use a SANSA `selector` when one rule should apply to every child:

```ts
const schema = {
  rules: [
    { path: '$.measurements', constraints: { type: 'ListNode', datatype: 'list<number>' } },
    { selector: '$.measurements.*', constraints: { type: 'NumberLiteral', datatype: 'number' } }
  ]
};
```

The selector rule validates matching children. In AEON 0.18.1,
`find_at_least: 1` requires at least one matching AES event path.
`find_at_most` sets an inclusive upper bound. On a supported selector such as
`$.contacts.*.email`, `required: true` requires the exact child path on each
eligible parent.

### Selectors

Exact `path` rules target one SANSA path. `selector` rules target matching paths by SANSA selector shape.

```ts
const schema = {
  rules: [
    { selector: '$.*.contact.name', constraints: { find_at_least: 1, type: 'StringLiteral' } },
    { selector: '$.**.id', constraints: { type: 'StringLiteral' } }
  ]
};
```

Selector segments:

| Segment | Meaning |
|---|---|
| `.*` | One structural segment at this position |
| `.**` | Zero or more descendant segments |

Examples:

- `$.*.contact.name` matches one member segment before `contact.name`, such as `$.primary.contact.name`.
- `$.**.contact.name` matches `contact.name` at any descendant depth.
- `$.*.**.contact.name` starts matching after one required member segment.
- `$.measurements.*` matches indexed children such as `$.measurements[0]`.

SANSA deliberately does not define `[*]` as a selector form. Schemas that need list/item expansion use `selector` with `.*`.

A rule must use either `path` or `selector`, not both.

### Alternative Cases

Use `any_of` when one path may accept more than one value family:

```ts
const schema = {
  rules: [
    {
      path: '$.contact.name',
      constraints: {
        any_of: [
          { type: 'StringLiteral', min_length: 1 },
          { type: 'NullLiteral', null_values: ['notApplicable'] }
        ]
      }
    }
  ]
};
```

This is useful for document models where the same canonical path may legally carry one of several forms. Branches use the same constraint vocabulary as ordinary rules.

### Attribute Constraints

AEOS can validate attribute payloads carried on AES events.

```ts
const schema = {
  rules: [
    {
      path: '$.values[0]',
      constraints: {
        type: 'NumberLiteral',
        attributes: {
          unit: {
            required: true,
            type: 'StringLiteral',
            datatype: 'string'
          },
          precision: {
            type: 'NumberLiteral',
            datatype: 'number'
          }
        },
        closed_attributes: true
      }
    }
  ]
};
```

This validates source such as:

```aeon
values:list = [@{unit:string = "cm", precision:number = 2}:number = 3]
```

Attribute constraints recurse using the same core constraint vocabulary. `closed_attributes` is local to the current attribute object; it does not close the whole document.

### References

| Constraint | Type | Effect |
|---|---|---|
| `reference` | `'allow' \| 'forbid' \| 'require'` | Reference policy for this path |
| `reference_kind` | `'clone' \| 'pointer' \| 'either'` | Required reference kind (only when `reference: 'require'`) |
| `reference_target_path` | `string` | Preferred `.aeos` path selector for allowed target domains |
| `reference_target_pattern` | `string` | AEOS portable pattern against the canonical declared reference target path |
| `resolve_reference_form` | `boolean` | Opt in to bounded terminal-literal validation through a reference chain |

Reference notes:
- `reference_target_path` is the preferred authoring surface in `.aeos` documents.
- `reference_target_pattern` checks the canonical target path string only. It does not resolve the value.
- A loader may project `reference_target_path` into an equivalent internal target-matching pattern before validation.
- `resolve_reference_form` keeps `reference` and `reference_kind` checks on the original reference event, then applies literal-form checks to the resolved terminal literal.
- Missing targets, forward references, self-references, and cyclic chains remain Core-owned and do not become new AEOS schema errors just because `resolve_reference_form` is enabled.
- `reference_target_pattern` and `resolve_reference_form` are invalid with `reference: 'forbid'`.
- `resolve_reference_form` is also invalid if the rule still expects a reference type such as `CloneReference` or `PointerReference`.

### Numeric Form

| Constraint | Type | Effect |
|---|---|---|
| `sign` | `'signed' \| 'unsigned'` | Sign constraint on numeric values |
| `min_digits` | `number` | Minimum integer digit count (excludes sign) |
| `max_digits` | `number` | Maximum integer digit count (excludes sign) |
| `radix` | `number` | Required radix/base for `RadixLiteral` digit forms |
| `min_value` | `string` | Minimum numeric value (exact comparison) |
| `max_value` | `string` | Maximum numeric value (exact comparison) |

Numeric constraints apply to `IntegerLiteral`, `FloatLiteral`, and `NumberLiteral` events. Values are compared exactly — no floating-point approximation.

`allow_nan` and `allow_infinity` are explicit opt-ins for numeric edge literal families. They allow `NaN`/`-NaN` and `Infinity`/`-Infinity` to satisfy an otherwise numeric expectation, but only when the schema chooses to accept those forms.

### String Form

| Constraint | Type | Effect |
|---|---|---|
| `min_length` | `number` | Minimum string length (UTF-16 code units) |
| `max_length` | `number` | Maximum string length (UTF-16 code units) |
| `pattern` | `string` | AEOS portable pattern (full-string match; `^` and `$` added if absent) |

The shipped AEOS validator applies `pattern` to `StringLiteral` values. `pattern` and `reference_target_pattern` use the AEOS portable pattern profile rather than host-specific regular expressions. Profiles or future validator surfaces may define pattern checks for other string-shaped literal families, but that behavior should be treated as profile-specific unless documented by the validator in use.

### Null Values

`nullable: true` allows a `NullLiteral` to satisfy another expected type. Use `null_values` to restrict which null reasons are acceptable:

```ts
const schema = {
  rules: [
    {
      path: '$.middleName',
      constraints: {
        type: 'StringLiteral',
        nullable: true,
        null_values: ['notApplicable', 'notSet', 'awaiting manual review']
      }
    }
  ]
};
```

Reserved null reasons are represented without the leading `!`: `none`, `notSet`, `notApplicable`, and `tombstone`. Custom quoted null reasons are represented by their decoded string value.

## Result Envelope

Every validation returns a result envelope:

```ts
{
  ok: true,                    // true only when errors is empty
  errors: [],                  // diagnostic objects
  warnings: [],                // non-fatal diagnostics
  guarantees: {                // proofs about validated paths
    'present': ['$.name', '$.port'],
    'integer-representable': ['$.port']
  }
}
```

Each diagnostic has:

```ts
{
  path: '$.port',              // canonical path
  span: [12, 16],             // source byte offsets (or null)
  message: 'expected IntegerLiteral, got StringLiteral',
  phase: 'schema_validation',
  code: 'type_mismatch'
}
```

### Guarantees

When validation passes, the envelope carries positive proofs:

| Guarantee | Meaning |
|---|---|
| `present` | Path exists in AES |
| `integer-representable` | Value is a valid integer literal |
| `float-representable` | Value is a valid float literal |
| `boolean-representable` | Value is a valid boolean literal |
| `non-empty-string` | String has length > 0 |

These let downstream consumers skip redundant checks.

## Tooling Provenance

The core AEOS validator envelope stays focused on validation state:
- `ok`
- `errors`
- `warnings`
- `guarantees`

Consumer tools may wrap that envelope with extra provenance metadata. The important distinction is:
- **declared contracts** come from the document header
- **applied contracts** come from the consumer’s actual runtime choice

Typical CLI/tooling shape:

```json
{
  "meta": {
    "errors": [],
    "warnings": [],
    "contracts": {
      "declared": {
        "profile": "core",
        "schema": "altopelago.main_schema.v1",
        "schemas": {
          "authoring": "altopelago.authoring_schema.v1",
          "validation": "altopelago.validation_schema.v1"
        }
      },
      "applied": {
        "profile": "core",
        "schema": "altopelago.main_schema.v1"
      }
    }
  }
}
```

Practical interpretation:
- `inspect` may show only `contracts.declared`
- `bind` may show both `contracts.declared` and `contracts.applied`
- a mismatch between them is consumer provenance, not an AEOS schema error by itself

## Diagnostic Codes

| Code | Phase | Meaning |
|---|---|---|
| `missing_required_field` | Presence | Required path missing from AES |
| `type_mismatch` | Type | Literal kind doesn't match constraint |
| `wrong_container_kind` | Type | Expected list but got tuple, or vice versa |
| `tuple_arity_mismatch` | Type | Container size doesn't match `length_exact` |
| `container_cardinality_mismatch` | Type | Container size outside `min_children`/`max_children` |
| `null_value_mismatch` | Type | Null reason not accepted by `null_value`/`null_values` |
| `toggle_pair_mismatch` | Type | Toggle spelling does not match `toggle_pair` |
| `reference_forbidden` | Type | Reference found where forbidden |
| `reference_required` | Type | Literal found where reference required |
| `reference_kind_mismatch` | Type | Clone/pointer mismatch |
| `reference_target_mismatch` | Type | Declared reference target path falls outside the allowed domain |
| `invalid_reference_constraint` | Type | Invalid or contradictory reference-related schema constraint |
| `invalid_schema_policy` | Schema | Invalid top-level schema policy value |
| `unknown_constraint_key` | Schema | Unknown or malformed constraint key |
| `numeric_form_violation` | Numeric | Sign, digit count, or range violation |
| `string_length_violation` | String | Length outside min/max bounds |
| `pattern_mismatch` | String | Value doesn't match pattern |
| `datatype_allowlist_reject` | Datatype | Datatype annotation not in allowlist |
| `unexpected_binding` | Policy | Closed-world schema rejects unrecognised path |
| `unexpected_attribute_entry` | Policy | `closed_attributes` rejects an unknown attribute key |

## Reference Example

Constraining both where a reference may point and what literal it ultimately represents:

```aeon
aeos:schema = {
  id:string = "altopelago.schema.people.v0.9"
  version:string = "1"
  world:string = "open"

  rules:list<object> = [
    {
      selector:sansa = $.people.*.postcode
      constraints:object = {
        reference:string = "require"
        reference_kind:string = "clone"
        reference_target_path:sansa = $.postcodes.*
        type:string = "IntegerLiteral"
        min_value:number = 1000
        max_value:number = 9999
        resolve_reference_form:boolean = true
      }
    }
  ]
}
```

Native `.aeos` source authors numeric bounds as AEON numbers. Runtime
`SchemaV1` and portable JSON retain the exact canonical lexemes as strings so
large integers and precise decimals remain lossless.

The same idea in runtime `SchemaV1` form:

```ts
const schema = {
  rules: [
    {
      selector: '$.people.*.postcode',
      constraints: {
        reference: 'require',
        reference_kind: 'clone',
        reference_target_path: '$.postcodes.*',
        type: 'IntegerLiteral',
        min_value: '1000',
        max_value: '9999',
        resolve_reference_form: true
      }
    }
  ]
};
```

In that combination:
- `reference_kind` checks that the path still holds a clone reference
- `reference_target_path` constrains the declared target to `$.postcodes[...]`
- `resolve_reference_form` lets numeric constraints validate the terminal literal reached by that chain

## Practical Example

Validating an application config with port range constraints:

```ts
import { compile } from '@altopelago/aeon-core';
import { validate } from '@altopelago/aeos-core';

const source = `
  app:object = {
    name:string = "My Service"
    port:int32 = 8080
    debug:boolean = false
  }
`;

const compiled = compile(source);

const schema = {
  rules: [
    { path: '$.app.name',  constraints: { required: true, type: 'StringLiteral', min_length: 1 } },
    { path: '$.app.port',  constraints: { required: true, type: 'IntegerLiteral', min_value: '1', max_value: '65535' } },
    { path: '$.app.debug', constraints: { type: 'BooleanLiteral' } }
  ],
  world: 'closed'
};

const result = validate(compiled.events, schema);

if (!result.ok) {
  for (const err of result.errors) {
    console.error(`${err.code} at ${err.path}: ${err.message}`);
  }
} else {
  console.log('Valid. Guarantees:', result.guarantees);
}
```

## Validation Order

AEOS validates in a strict phase order. Later phases run only if earlier ones pass:

1. Schema shape validation (rules have paths, no unknown keys)
2. Presence checks (`required` constraints)
3. Path, selector, and wildcard rule expansion
4. `any_of` branch selection when alternatives are declared
5. Type, container-kind, and container-cardinality checks
6. Reference form and target checks
7. Attribute payload checks
8. Numeric form checks
9. String form and pattern checks
10. Datatype and world-policy enforcement
11. Guarantees emission

This means a `type_mismatch` will prevent numeric or string checks from running on that path — you won't get cascading noise from downstream phases.

## What AEOS Does Not Do

AEOS has strict authority boundaries. It must NOT:

- **Coerce values** — `"42"` stays a string, never becomes a number
- **Resolve or materialize references by default** — clone and pointer references stay symbolic unless `resolve_reference_form: true` is explicitly enabled for bounded terminal-form validation
- **Take over Core legality** — missing targets, forward references, self-references, and cycles remain Core-owned
- **Project attributes into ordinary data** — attribute entries remain metadata unless a finalizer or profile explicitly projects them
- **Inject defaults** — missing optional paths stay missing
- **Compare numeric magnitudes** unless `min_value`/`max_value` are explicitly declared
- **Interpret meaning** — AEOS validates representations, not domain semantics
- **Mutate AES** — the assignment stream is immutable

One narrow opt-in exists:
- with `resolve_reference_form: true`, AEOS may follow a bounded reference chain structurally so it can validate the terminal literal form against the referencing path. That does not rewrite AES or materialize the document.

These are left to a trusted, consumer-selected [Tonic or materializer](./Processing-Model), which has the authority to interpret meaning.

## Next Steps

- [Processing Model](./Processing-Model) — where AEOS fits in the pipeline
- [Contracts & Profiles](./Contracts-and-Profiles) — declaring schema contracts in document headers
- [Conformance & CTS](./Conformance-and-CTS) — testing AEOS implementations against the CTS
