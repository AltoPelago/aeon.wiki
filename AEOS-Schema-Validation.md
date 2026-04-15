# AEOS Schema Validation

AEOS is AEON's schema validation layer. It validates the **form** of an Assignment Event Stream (AES) — checking that bindings exist, have the right literal types, and satisfy structural constraints.

AEOS does not interpret meaning, coerce values, or resolve references. It answers one question: *does this document match the expected shape?*

## Basic Usage

```ts
import { compile } from '@aeon/core';
import { validate } from '@aeos/core';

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

## Schema Shape

A schema has rules and optional top-level policies:

```ts
{
  rules: [
    { path: '$.name', constraints: { required: true, type: 'StringLiteral' } },
    { path: '$.port', constraints: { type: 'IntegerLiteral', min_value: '1', max_value: '65535' } }
  ],
  world: 'open',               // 'open' (default) or 'closed'
  reference_policy: 'allow',   // 'allow' (default) or 'forbid'
  datatype_allowlist: ['string', 'int32', 'boolean']  // optional
}
```

- **`rules`** — required. Array of path/constraint pairs.
- **`world`** — `'open'` validates only declared rules. `'closed'` rejects any binding not covered by a rule.
- **`reference_policy`** — `'forbid'` rejects all references in the document.
- **`datatype_allowlist`** — restricts which datatype annotations are permitted.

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
| `datatype` | `string` | Datatype label must match |

Valid `type` values: `StringLiteral`, `IntegerLiteral`, `FloatLiteral`, `NumberLiteral`, `BooleanLiteral`, `NullLiteral`, `ObjectNode`, `ListNode`, `TupleLiteral`, `CloneReference`, `PointerReference`

### References

| Constraint | Type | Effect |
|---|---|---|
| `reference` | `'allow' \| 'forbid' \| 'require'` | Reference policy for this path |
| `reference_kind` | `'clone' \| 'pointer' \| 'either'` | Required reference kind (only when `reference: 'require'`) |

### Numeric Form

| Constraint | Type | Effect |
|---|---|---|
| `sign` | `'signed' \| 'unsigned'` | Sign constraint on numeric values |
| `min_digits` | `number` | Minimum integer digit count (excludes sign) |
| `max_digits` | `number` | Maximum integer digit count (excludes sign) |
| `min_value` | `string` | Minimum numeric value (exact comparison) |
| `max_value` | `string` | Maximum numeric value (exact comparison) |

Numeric constraints apply to `IntegerLiteral`, `FloatLiteral`, and `NumberLiteral` events. Values are compared exactly — no floating-point approximation.

### String Form

| Constraint | Type | Effect |
|---|---|---|
| `min_length` | `number` | Minimum string length (UTF-16 code units) |
| `max_length` | `number` | Maximum string length (UTF-16 code units) |
| `pattern` | `string` | ECMAScript regex (full-string match; `^` and `$` added if absent) |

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

## Diagnostic Codes

| Code | Phase | Meaning |
|---|---|---|
| `missing_required_field` | Presence | Required path missing from AES |
| `type_mismatch` | Type | Literal kind doesn't match constraint |
| `wrong_container_kind` | Type | Expected list but got tuple, or vice versa |
| `tuple_arity_mismatch` | Type | Container size doesn't match `length_exact` |
| `reference_forbidden` | Type | Reference found where forbidden |
| `reference_required` | Type | Literal found where reference required |
| `reference_kind_mismatch` | Type | Clone/pointer mismatch |
| `numeric_form_violation` | Numeric | Sign, digit count, or range violation |
| `string_length_violation` | String | Length outside min/max bounds |
| `pattern_mismatch` | String | Value doesn't match regex |
| `datatype_allowlist_reject` | Datatype | Datatype annotation not in allowlist |
| `unexpected_binding` | Policy | Closed-world schema rejects unrecognised path |

## Practical Example

Validating an application config with port range constraints:

```ts
import { compile } from '@aeon/core';
import { validate } from '@aeos/core';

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
3. Type and container-kind checks
4. Reference form checks
5. Numeric form checks
6. String form and pattern checks
7. Datatype and world-policy enforcement
8. Guarantees emission

This means a `type_mismatch` will prevent numeric or string checks from running on that path — you won't get cascading noise from downstream phases.

## What AEOS Does Not Do

AEOS has strict authority boundaries. It must NOT:

- **Coerce values** — `"42"` stays a string, never becomes a number
- **Resolve references** — clone and pointer references stay symbolic
- **Inject defaults** — missing optional paths stay missing
- **Compare numeric magnitudes** unless `min_value`/`max_value` are explicitly declared
- **Interpret meaning** — AEOS validates representations, not domain semantics
- **Mutate AES** — the assignment stream is immutable

These are left to the [Tonic layer](./Processing-Model) which has the authority to interpret meaning.

## Next Steps

- [Processing Model](./Processing-Model) — where AEOS fits in the pipeline
- [Contracts & Profiles](./Contracts-and-Profiles) — declaring schema contracts in document headers
- [Conformance & CTS](./Conformance-and-CTS) — testing AEOS implementations against the CTS
