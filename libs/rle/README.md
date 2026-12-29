# blood-rle

Run-length encoding for bytes. Shrinks data with repeated bytes, such as simple images, masks and padding.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/rle`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/rle
```

This adds a dependency named `rle`, so call it as `rle.something(...)`.

## Example

```blood
let raw: Vec<u8> = Vec.filled(100, 65)
let packed = rle.encode(raw)          // 2 bytes
let back = rle.decode(packed, 1000)? // the original 100 bytes
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `encode(data) -> Vec<u8>`
- `decode(data, max_output) -> Vec<u8> fails { Error }` (`max_output` caps decoded size)
- `decode_default(data)` uses a 256 MiB cap
- Format: control byte `0x80..0xFF` starts a run of 3..130 equal bytes; `0x00..0x7F` starts 1..128 literal bytes.

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Empty and short inputs, run sizes and splitting, long literal blocks, 300 random inputs with runs, and truncated or oversized decode errors.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
