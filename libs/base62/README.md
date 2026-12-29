# blood-base62

Compact base62 text for numbers and bytes (alphabet `0-9A-Za-z`). Useful for short ids, slugs and file names.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/base62`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/base62
```

This adds a dependency named `base62`, so call it as `base62.something(...)`.

## Example

```blood
let id = base62.encode_u64(123456789)      // "8M0kX"
let n = base62.decode_u64(id)?              // 123456789
let text = base62.encode_bytes("hello world") // "AAwf93rvy4aWQVw"
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `encode_u64(n) -> str`, `decode_u64(s) -> u64 fails { Error }`
- `encode_bytes(data) -> str`, `decode_bytes(s) -> Vec<u8> fails { Error }`
- Leading zero bytes are kept as leading `0` characters, so byte round trips are exact.

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Known values checked against an independent Python implementation, round trips on random numbers and bytes, and error cases (empty text, bad characters, overflow).

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
