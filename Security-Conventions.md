# Security Conventions

AEON defines four general-purpose (GP) security conventions for integrity, signatures, encryption, and an umbrella security convention.

## The Four Conventions

| Convention | Purpose |
|---|---|
| `aeon.gp.security.v1` | Umbrella: declares that this document uses GP security conventions |
| `aeon.gp.integrity.v1` | Canonical hash of the document content |
| `aeon.gp.signature.v1` | Cryptographic signatures over the integrity hash |
| `aeon.gp.encryption.v1` | Encryption metadata for the document payload |

Conventions are declared in the header:

```aeon
aeon:header = {
  encoding:string = "utf-8"
  mode:string = "strict"
  conventions:conventionSet = [
    "aeon.gp.security.v1"
    "aeon.gp.integrity.v1"
    "aeon.gp.signature.v1"
    "aeon.gp.encryption.v1"
  ]
}
```

## Full Envelope Example

A document with all four conventions applied:

```aeon
aeon:header = {
  encoding:string = "utf-8"
  mode:string = "strict"
  conventions:conventionSet = [
    "aeon.gp.security.v1"
    "aeon.gp.integrity.v1"
    "aeon.gp.signature.v1"
    "aeon.gp.encryption.v1"
  ]
}

message:object = {
  from:string = "Alice"
  to:string = "Bob"
  body:string = "Meet at the lighthouse"
}

close:envelope = {
  integrity:integrityBlock = {
    alg:string = "sha-256"
    hash:string = "7a91e4c8..."
  }
  signatures:signatureSet = [
    {
      alg:string = "ed25519"
      kid:string = "alice"
      sig:string = "BASE64_SIGNATURE..."
    }
  ]
  encryption:encryptionBlock = {
    alg:string = "xchacha20-poly1305"
    kid:string = "bob"
    ciphertext:string = "CIPHERTEXT..."
  }
}
```

## Integrity

An integrity convention must specify exactly which bytes it hashes; canonical
source text, portable AES logical bytes and an integrity event projection are
not interchangeable. An illustrative integrity block is:

```aeon
integrity:integrityBlock = {
  alg:string = "sha-256"
  hash:string = "7a91e4c8f0f15f4a0ec0c9dfb45535b6270d4d2a51688aa62e0cd31d81234567"
}
```

Determinism applies within a named byte contract. AEON 0.16.0 introduced the
default source [canonical ordering](./Canonical-Form) retained by the RC.
Integrity event hashing and receipt verification have a separate byte contract.
The [node migration](https://github.com/AltoPelago/aeon/blob/de691abe8c1f16493f45720fd753547cf126f62f/docs/migration-0.18.0.md) changes node-containing source and carriers.
Do not recanonicalize signed payloads with a new default and assume existing
hashes or signatures remain valid.

## Signatures

Signatures are computed over the integrity hash, not over raw text:

```aeon
signatures:signatureSet = [
  {
    alg:string = "ed25519"
    kid:string = "alice"
    sig:string = "BASE64_SIGNATURE..."
  }
]
```

Multiple signatures are supported (e.g., multi-party signing).

## Encryption

Encryption metadata identifies the algorithm and key used:

```aeon
encryption:encryptionBlock = {
  alg:string = "xchacha20-poly1305"
  kid:string = "bob"
  ciphertext:string = "CIPHERTEXT..."
}
```

## CLI Support

The Rust and TypeScript CLIs support integrity and signature operations directly:

```bash
# Verify integrity hash
aeon integrity verify document.aeon

# Sign a document
aeon integrity sign document.aeon --private-key key.pem --write

# Verify signature
aeon integrity verify document.aeon --public-key alice.pub
```

## Trust Model

Security conventions follow the same zero-trust principle as the rest of AEON:

- The document **declares** its conventions — it doesn't prove them
- The consumer **verifies** integrity, signatures, and encryption independently
- Convention declarations in the header are routing hints for the consumer, not self-authenticating claims
- Signatures establish integrity and provenance, not truth or authority

See [Security Model](./Security-Model) for the full trust architecture.

## Next Steps

- [Canonical Form](./Canonical-Form) — why deterministic rendering makes integrity hashing work
- [Contracts & Profiles](./Contracts-and-Profiles) — contract declarations and trusted registries
- [Security Model](./Security-Model) — the zero-trust processing model
