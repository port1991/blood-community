# blood-lru

A least-recently-used cache with a fixed capacity. String keys, values of any type `V`. When full, inserting a new key drops the least recently used entry.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/lru`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/lru
```

This adds a dependency named `lru`, so call it as `lru.something(...)`.

## Example

```blood
let cache: lru.Cache<str> = lru.Cache.new(2)
let _ = cache.put("a", "apple")
let _ = cache.put("b", "banana")
let _ = cache.get("a")
let evicted = cache.put("c", "cherry")  // Some "b"
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `Cache.new(capacity)`, `capacity()`, `len()`, `is_empty()`
- `get(key) -> Option<V>` (counts as a use), `peek(key)`, `contains(key)`
- `put(key, value) -> Option<str>` (returns the evicted key), `remove(key)`, `clear()`
- `keys_mru()`, `hits()`, `misses()`

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Eviction order, updates, peek, remove and slot reuse, capacity one, and 2,000 random operations compared against a simple ordered model.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
