# Comments and Annotations

AEON has ordinary comments, but it also has structured annotation channels.

That means comments can be used in two different ways:

- as plain human notes
- as structured nearby metadata

## Plain Comments

AEON supports line and block comments.

Line comments:

```aeon
// plain note
```

Block comments:

```aeon
/* plain note */
```

These are just comments. They do not change the meaning of the document.

## Structured Comment Channels

AEON also recognizes structured comment prefixes.

Examples:

```aeon
//# docs
//@ env(selected=true)
//? threshold hint
```

Block forms also exist:

```aeon
/# docs #/
/@ env(selected=true) @/
/? threshold hint ?/
```

These channels are intended for annotation-like metadata, not just free-form commentary.

## Main Channel Ideas

The most useful beginner-level distinction is:

- `//#` for documentation-like notes
- `//@` for machine-readable annotation-like metadata
- `//?` for hints and guidance

AEON also reserves other structured channels for ecosystem use.

## Comments Do Not Change Core Meaning

A very important rule:

comments and annotations do not change parsing, path identity, or reference legality.

They must not:

- create bindings
- remove bindings
- change path identity
- change reference validity
- act as structural separators

This keeps comments useful without making them dangerous.

## Attachment Behavior

Structured annotations can attach to nearby document targets.

For example:

```aeon
a:number = 1 //? required
```

The hint attaches to `a`.

And:

```aeon
//# docs
a:number = 1
```

The documentation comment attaches forward to the next target.

## Why This Is Useful

This gives AEON a way to carry human and machine guidance alongside the document without mixing that guidance into the core data model itself.

That is especially useful for:

- editor tooling
- schema hints
- nearby documentation
- structured metadata for processors

## File-Header Notes

AEON also recognizes special file-header cases such as:

- shebang on the first line
- host-style header directives in the allowed file-header slot

Those are still tightly controlled and do not turn the whole comment system into executable behavior.

## Quick Example

```aeon
//# Primary application config
app:object = {
  //? Human-readable application name
  name:string = "Hello World"

  //@ ui(section="meta")
  version:number = 1
}
```

This example shows:

- plain explanatory comments
- documentation channel
- hint channel
- annotation channel

## Plain Rule to Remember

If you are new to AEON, the safest mental model is:

- plain comments are for humans
- structured comments are for attachable annotations
- neither one changes the document’s structural meaning

For the full attachment and channel rules, the authoritative source is the comments and annotations reference in the spec set.
