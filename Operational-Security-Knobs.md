# Operational Security Knobs

AEON processors should be configured as fail-closed boundaries. The language
keeps parsing, validation, and materialization separate, but applications still
need explicit limits when they accept untrusted input.

This page collects the implementation-facing knobs that are meant to reduce
crash, denial-of-service, surprise materialization, and cross-platform drift
risk.

## Input Size

Use an input byte limit whenever source text comes from an untrusted boundary.

| Surface | Knob |
| --- | --- |
| TypeScript API | `maxInputBytes` |
| TypeScript CLI | `--max-input-bytes <n>` |
| Rust CLI | `--max-input-bytes <n>` |
| Python API | `CompileOptions(max_input_bytes=n)` |
| Python CLI | `--max-input-bytes <n>` |
| PHP API | `Compiler::compile($input, ['maxBytes' => $n])` |

Oversized input should produce an input-size diagnostic or exit code rather
than attempting to tokenize or parse the document.

## Parser Depth

Depth limits protect syntax surfaces that can otherwise create very large parse
work from compact input.

| Surface | Knob |
| --- | --- |
| Attribute nesting | `maxAttributeDepth` / `--max-attribute-depth <n>` |
| Separator nesting | `maxSeparatorDepth` / `--max-separator-depth <n>` |
| Generic datatype nesting | `maxGenericDepth` / `--max-generic-depth <n>` |
| Value/container nesting | `maxNestingDepth` / `--max-nesting-depth <n>` |

The default posture is intentionally conservative: raise limits only when the
document class actually needs deeper structures.

## Datatype Policy

Typed modes separate reserved core datatypes from custom datatype claims.

| Policy | Meaning |
| --- | --- |
| `reserved_only` | Only reserved/core datatype names are accepted |
| `allow_custom` | Custom datatype names are accepted as transport-level claims |

CLI surfaces expose this as `--datatype-policy <reserved_only|allow_custom>`.
Custom datatypes are not executable behavior; downstream consumers must still
validate what the datatype means.

## AEOS Pattern Profile

AEOS `pattern` and `reference_target_pattern` use the AEOS portable pattern
profile, not arbitrary host-language regular expressions.

The profile rejects host-specific or high-risk forms such as lookaround,
backreferences, named captures, inline flags, Unicode property escapes, and
nested quantified groups. Implementations may use a host regex engine only
after the pattern has been checked against the portable profile.

## Reference And Materialization Budgets

Reference preservation is the safest default. Any materializer that resolves or
copies reference targets should expose budgets.

| Surface | Knob |
| --- | --- |
| TypeScript finalizer | `maxMaterializedWeight`, `maxReferenceDepth` |
| TypeScript CLI | `--max-materialized-weight <n>`, `--max-reference-depth <n>` |
| Rust finalizer | `max_materialized_weight`, `max_reference_depth` |
| Rust CLI | `--max-materialized-weight <n>`, `--max-reference-depth <n>` |
| Python finalizer | `FinalizeOptions(max_materialized_weight=n, max_reference_depth=n)` |
| Python CLI | `--max-materialized-weight <n>`, `--max-reference-depth <n>` |

`maxReferenceDepth` limits reference-chain traversal. `maxMaterializedWeight`
limits clone expansion so repeated or transitive clones cannot amplify a small
source into an unexpectedly large materialized document.

PHP Tonic currently preserves references as reference nodes rather than
materializing clone graphs, so clone-expansion budgets are not part of that
surface.

## Projected Materialization

Use projected materialization when a consumer only needs specific paths.

| Surface | Knob |
| --- | --- |
| TypeScript CLI | `--projected --include-path <$.path>` |
| Rust CLI | `--projected --include-path <$.path>` |
| Python CLI | `--projected --include-path <$.path>` |

Projection narrows the amount of data that reaches the consumer. It should be
treated as a materialization policy, not as a substitute for AEOS validation.

## AEOS Policy Knobs

AEOS keeps validation non-mutating. Useful hardening knobs include:

| Knob | Purpose |
| --- | --- |
| `world: "closed"` | Reject bindings not covered by rules |
| `attribute_policy: "forbid"` | Reject attributes unless explicitly allowed |
| `trailingSeparatorDelimiterPolicy` | Warn or fail on ambiguous trailing separator payloads |
| `references: "forbid"` | Reject references at selected paths |
| `reference_kind` | Require clone or pointer references specifically |
| `reference_target_pattern` | Restrict declared target paths with a portable pattern |
| `resolve_reference_form` | Validate the terminal referenced value when policy allows it |

Closed-world validation is the strongest baseline for externally supplied
documents, but open-world schemas remain useful for gradual adoption.

## Recommended Boundary Profile

For untrusted input, start with:

- `--max-input-bytes`
- conservative parser depth limits
- `--datatype-policy reserved_only` unless custom datatypes are expected
- AEOS closed-world rules for the accepted payload shape
- explicit reference policy, preferably `references: "forbid"` unless needed
- materialization budgets when references are resolved
- projected materialization when only a subset is needed

The core rule is simple: parse deterministically, validate before
materializing, and give every expansive operation a budget.
