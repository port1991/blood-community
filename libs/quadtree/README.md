# blood-quadtree

A point quadtree for 2D space: store points with an id, then find points inside a rectangle, within a radius, or nearest to a location.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/quadtree`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/quadtree
```

This adds a dependency named `quadtree`, so call it as `quadtree.something(...)`.

## Example

```blood
let tree = quadtree.Tree.new(quadtree.Rect { x: 0.0, y: 0.0, w: 100.0, h: 100.0 }, 4, 8)
let _ = tree.insert(quadtree.Point { x: 10.0, y: 10.0, id: 1 })
let _ = tree.insert(quadtree.Point { x: 80.0, y: 80.0, id: 2 })
let near = tree.nearest(12.0, 9.0)   // Some point with id 1
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `Tree.new(bounds, capacity, max_depth)`, `insert(point) -> bool`, `len()`
- `query_rect(area) -> Vec<Point>`, `query_radius(x, y, r) -> Vec<Point>`
- `nearest(x, y) -> Option<Point>`, `all()`
- `Rect { x, y, w, h }`, `Point { x, y, id }`

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Bounds checks, 500 inserts across splits, rectangle/radius/nearest queries compared with brute force on random data, duplicate positions, and an empty tree.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
