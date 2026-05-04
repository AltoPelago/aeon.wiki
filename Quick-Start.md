# Quick Start

Pick a language, install the library, and parse your first AEON document.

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
npm install @aeon/sdk @aeos/core
```

### Parse

```js
import fs from 'node:fs';
import { readAeonChecked } from '@aeon/sdk';

const source = fs.readFileSync('./hello.aeon', 'utf8');

const { finalized, eventsByPath } = readAeonChecked(source, {
  finalize: { mode: 'strict' }
});

console.log("Greeting:", finalized.document.greeting);
console.log("Event:", eventsByPath.get('$.greeting'));
```

### Add AEOS validation when you need a schema boundary

```js
import fs from 'node:fs';
import { readAeonChecked } from '@aeon/sdk';
import { validate } from '@aeos/core';

const source = fs.readFileSync('./hello.aeon', 'utf8');
const loaded = readAeonChecked(source, { finalize: { mode: 'strict' } });

const schema = {
  rules: [
    { path: '$.greeting', constraints: { required: true, type: 'StringLiteral' } }
  ]
};

const schemaResult = validate(loaded.compile.events, schema);
if (!schemaResult.ok) {
  console.error('Schema validation failed:', schemaResult.errors);
  process.exit(1);
}

console.log("Greeting:", loaded.finalized.document.greeting);
```

### Or use the runtime shorthand

```ts
import { runRuntime } from '@aeon/runtime';

const result = runRuntime('greeting:string = "Hello"', { output: 'json' });
console.log(result.document);
```

## Rust

### Install

Add to `Cargo.toml`:

```toml
[dependencies]
aeon-core = "0.9"
aeon-finalize = "0.9"
serde = { version = "1.0", features = ["derive"] }
```

### Parse into a typed struct

```rust
use aeon_core::CompileOptions;
use aeon_finalize::{from_aeon_str, FinalizeOptions};
use serde::Deserialize;

#[derive(Debug, Deserialize)]
struct HelloDocument {
    greeting: String,
}

fn main() {
    let source = std::fs::read_to_string("hello.aeon")
        .expect("failed to read hello.aeon");

    let document: HelloDocument = from_aeon_str(
        &source,
        CompileOptions::default(),
        FinalizeOptions::default(),
    )
    .expect("failed to load AEON document");

    println!("Greeting: {}", document.greeting);
}
```

## Python

### Install

The Python implementation is currently dependency-free and imported from source.

### Parse and print

```python
from aeon import load_file
from pathlib import Path

loaded = load_file(Path("hello.aeon"))
loaded.require_ok()
print("Greeting:", loaded.document["greeting"])
```

Or access values by canonical path:

```python
print("Greeting:", loaded.require("$.greeting"))
```

## What Just Happened

In all three languages, the same pipeline ran:

1. **Lexing** — the AEON text was tokenised
2. **Parsing** — tokens became an Assignment Event Stream (AES)
3. **Validation** — the stream was checked for structural correctness
4. **Finalization** — the stream was materialised into a native data structure

This is the AEON processing model in action. Each phase has a strict, limited role — the parser never guesses types, the validator never coerces values, and the finaliser only materialises what the earlier phases approved.

## Next Steps

- [Introduction](./Introduction) — full syntax walkthrough
- [Value Types](./Value-Types) — all the type families AEON supports
- [Examples](./Examples) — real-world AEON documents
