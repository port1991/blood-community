# blood-unionfind

Disjoint-set union (union-find) over items numbered `0..n`, with path compression and union by size.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/unionfind`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/unionfind
```

This adds a dependency named `unionfind`, so call it as `unionfind.something(...)`.

## Example

```blood
let sets = unionfind.Sets.new(5)
let _ = sets.union(0, 1)
let _ = sets.union(1, 2)
sets.set_count()        // 3
sets.connected(0, 2)    // true
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `Sets.new(n)`, `len()`, `set_count()`
- `find(x)`, `union(a, b) -> bool`, `connected(a, b) -> bool`
- `set_size(x)`, `members(x) -> Vec<u64>`

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Basic joins, empty and single-item sets, 400 random unions compared against a naive label model, and a 5,000-item chain.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
