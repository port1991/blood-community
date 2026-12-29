# blood-fenwick

A Fenwick tree (binary indexed tree) of `i64` values: point updates and prefix/range sums in O(log n).

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/fenwick`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/fenwick
```

This adds a dependency named `fenwick`, so call it as `fenwick.something(...)`.

## Example

```blood
let fw = fenwick.Tree.from_values([3, 1, 4, 1, 5])
fw.range_sum(1, 4)   // 6
fw.add(2, 10)
fw.total()           // 24
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `Tree.new(n)`, `Tree.from_values(values)`, `len()`
- `add(index, delta)`, `set(index, value)`, `get(index)`
- `prefix(count)`, `range_sum(from, to)` (from inclusive, to exclusive), `total()`

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Empty and zero trees, updates and negative values, and 600 random updates compared against a plain array.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
