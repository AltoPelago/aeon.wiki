# Quick Start

Pick a language, install the published 0.19.0 library, and parse your first AEON
document. The language remains AEON v1.

## The AEON Document

Create a file called `hello.aeon`:

```aeon
aeon:header = {
  mode:string = "strict"
}

greeting:string = "Hello, World from AEON!"
```

## TypeScript

### Install

```bash
npm install --ignore-scripts --save-exact @altopelago/aeon-runtime@0.19.0 @altopelago/aeon-core@0.19.0 @altopelago/aeos-core@0.19.0
```

### Parse

```js
import fs from 'node:fs';
import { runRuntime } from '@altopelago/aeon-runtime';

const source = fs.readFileSync('./hello.aeon', 'utf8');

const result = runRuntime(source, { mode: 'strict', output: 'json' });

if (result.meta.errors.length > 0) {
  throw new Error(JSON.stringify(result.meta.errors));
}
console.log("Greeting:", result.document.greeting);
console.log("Diagnostics:", result.meta.errors);
```

### Add AEOS validation when you need a schema boundary

```js
import fs from 'node:fs';
import { compile } from '@altopelago/aeon-core';
import { runRuntime } from '@altopelago/aeon-runtime';
import { validate } from '@altopelago/aeos-core';

const source = fs.readFileSync('./hello.aeon', 'utf8');
const compiled = compile(source);
if (compiled.errors.length > 0) {
  console.error('Compile failed:', compiled.errors);
  process.exit(1);
}

const schema = {
  rules: [
    { path: '$.greeting', constraints: { required: true, type: 'StringLiteral' } }
  ]
};

const schemaResult = validate(compiled.events, schema);
if (!schemaResult.ok) {
  console.error('Schema validation failed:', schemaResult.errors);
  process.exit(1);
}

const loaded = runRuntime(source, { mode: 'strict', output: 'json' });
if (loaded.meta.errors.length > 0) {
  throw new Error(JSON.stringify(loaded.meta.errors));
}
console.log("Greeting:", loaded.document.greeting);
```

### Or use the runtime shorthand

```ts
import { runRuntime } from '@altopelago/aeon-runtime';

const result = runRuntime('greeting:string = "Hello"', { output: 'json' });
if (result.meta.errors.length > 0) {
  throw new Error(JSON.stringify(result.meta.errors));
}
console.log(result.document);
```

## Rust

### Install

Add to `Cargo.toml`:

```toml
[dependencies]
altopelago-aeon = "=0.19.0"
serde = { version = "1.0", features = ["derive"] }
```

### Parse into a typed struct

```rust
use altopelago_aeon::{LoadOptions, load_file};
use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct HelloDocument {
    greeting: String,
}

fn main() {
    let loaded = load_file::<HelloDocument, _>("hello.aeon", LoadOptions::default())
        .expect("failed to load AEON document");
    println!("Greeting: {}", loaded.document.greeting);
}
```

## Python

### Install

Use non-free-threaded CPython 3.12, 3.13 or 3.14 in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install altopelago-aeon==0.19.0
```

This installs the native Rust-backed package from PyPI. It does not silently
fall back to the repository's pure-Python reference implementation.

### Parse and print

```python
from altopelago.aeon import load_file
from pathlib import Path

loaded = load_file(Path("hello.aeon"))
loaded.require_ok()
print("Greeting:", loaded.document["greeting"])
```

Or access values by canonical path:

```python
print("Greeting:", loaded.require("$.greeting"))
```

`load_file` and `load_text` return JSON-profile application data. For schema
validation, pass a serialized schema contract via `schema=` or an artifact
path via `schema_file=`; native event records use properties such as
`event.path`, not dictionary access. The native loader does not take the old
reference implementation's `LoadOptions` object.

For metadata-preserving navigation without JSON materialization, opt into
Pytonic:

```python
from altopelago.aeon import pytonic

document = pytonic.loads('status = |approved|')
status = document["status"]
print(status.address)        # $.status
print(status.value.kind)     # SymbolicLiteral
print(status.value.decoded)  # approved
```

Pytonic views are immutable and support SANSA Query. Experimental mutation
planning and target validation are separate from schema approval; mutation
apply is not exposed. Strict JSON loading rejects symbols rather than silently
turning them into ordinary strings.

## Upgrading to 0.19.0

Native header paths start at `$.<"aeon">`. For a legacy clone that read
a header field, write the value explicitly or bind it earlier in the body
and clone that binding. To preserve pointer semantics, point to an earlier
body binding. Expand references inside the header into explicit header values.
If an application requires a header field, check it in the consumer's
admission rules.

[Addressing and References](./Addressing-and-References#header-address-space) ·
[0.19.0 migration guide](https://github.com/AltoPelago/aeon/blob/0e27a4ccf1d3373a6626d2e707ab7208649b0597/docs/migration-0.19.0.md)

## Upgrading to 0.18.1

`<"">` declares a node with an empty tag. In a named scope, the tag binds
the empty-string key. Upgrade every reader of a shared stream or store before
writers emit empty tags. The formatter's opt-in `--warn-newlines` option
reports advisories without changing canonical text.
[0.18.1 migration guide](https://github.com/AltoPelago/aeon/blob/c3c741145d4dc8df338f0150cc45b54ca24a4f44/docs/migration-0.18.1.md)

For AEOS rules that need at least one selector match, use `find_at_least: 1`.
Review overlapping value constraints and rerun schema validation when upgrading.
[AEOS selector rules](./AEOS-Schema-Validation#selectors)

## Upgrading to the 0.18.0 node model

Declare a node directly as `<tag("Hello", "World")>`. The tag carries its
identity and attributes. Within a named scope the tag supplies the key, and in
an indexed scope the position supplies the address. Existing direct AEON
references such as `~tag[0]` still select the first child after a same-name
migration. SANSA over portable AES now uses `$.tag[0]` for that child. The old
portable `$.tag[0][0]` path had an extra node-head level.

For a typed node, move the datatype onto the tag. For example,
`person:node = <person("Alice")>` becomes `<person:node("Alice")>`.
The first child is still `$.person[0]`. A custom datatype such as
`<person:Record("Alice")>` requires custom or transport mode.

For saved Telex, recover the source with the producing release and migrate it
before exporting new Telex. With the 0.18.0 Rust CLI, run
`aeon-rust inspect revised.aeon --telex`. Read the new stream with the revised
consumer and verify that `$.tag` carries tag `tag` and `$.tag[0]` contains
`"Hello"`. Keep the original bytes for signature verification and recovery.

Review names and metadata case by case where the old binding key and tag
differed. Re-encode saved node-containing carrier data and update stored paths
and selectors before cutover. Use `&tag("tag")` for intrinsic tags.
The `&headTag` selector was retired. See the
[0.18.0 migration guide](https://github.com/AltoPelago/aeon/blob/34b1464bd16ce48b8e71c6df8ac2bf2f2f46f63d/docs/migration-0.18.0.md).

## What Just Happened

In all three languages, the same pipeline ran:

1. **Lexing** — the AEON text was tokenized
2. **Parsing** — tokens became an Assignment Event Stream (AES)
3. **Validation** — the stream was checked for structural correctness
4. **Finalization** — the stream was materialized into a native data structure

This is the AEON processing model in action. Each phase has a strict, limited role — the parser never guesses types, the validator never coerces values, and the finalizer only materializes what the earlier phases approved.

## Next Steps

- [Introduction](./Introduction) — full syntax walkthrough
- [Value Types](./Value-Types) — all the type families AEON supports
- [Examples](./Examples) — real-world AEON documents
