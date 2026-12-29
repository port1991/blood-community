# blood-community

Free, small libraries for the [Blood programming language](https://github.com/anomalyco/blood).

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

## Libraries

| Library | What it does | Install |
|---|---|---|
| [base62](libs/base62) | Compact base62 text for numbers and bytes (alphabet `0-9A-Za-z`). Useful for short ids, slugs and file names. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/base62` |
| [unionfind](libs/unionfind) | Disjoint-set union (union-find) over items numbered `0..n`, with path compression and union by size. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/unionfind` |
| [glob](libs/glob) | Match text against shell-style wildcard patterns: `*`, `?`, `[abc]`, `[a-z]`, `[!abc]`, and `\` escapes. Matching is by Unicode character. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/glob` |
| [rle](libs/rle) | Run-length encoding for bytes. Shrinks data with repeated bytes, such as simple images, masks and padding. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/rle` |
| [quadtree](libs/quadtree) | A point quadtree for 2D space: store points with an id, then find points inside a rectangle, within a radius, or nearest to a location. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/quadtree` |
| [expr](libs/expr) | Evaluate arithmetic expressions written as text, with variables and common math functions. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/expr` |
| [fenwick](libs/fenwick) | A Fenwick tree (binary indexed tree) of `i64` values: point updates and prefix/range sums in O(log n). | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/fenwick` |
| [stats](libs/stats) | Descriptive statistics for lists of `f64`: sum, mean, median, mode, min, max, variance, standard deviation, percentiles, quartiles, covariance and correlation. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/stats` |
| [ansi](libs/ansi) | Color and style terminal text with ANSI escape codes: bold, dim, italic, underline, reverse, strikethrough, 16 colors, 256-color palette and 24-bit truecolor. Also strips codes and counts visible characters. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/ansi` |
| [lru](libs/lru) | A least-recently-used cache with a fixed capacity. String keys, values of any type `V`. When full, inserting a new key drops the least recently used entry. | `blood pkg add github:port1991/blood-community@v0.1.0 --path libs/lru` |

All ten live in this one repository. `blood pkg add` supports `--path` for a subfolder, so each library installs straight from here. Each library declares `caps: []` (no host access).

## Why these ten

Checked against Blood's standard library, Blood's first-party packages, and community listings (the HOL / awesome-blood catalog and GitHub searches) on Dec 28, 2026. Candidates that already exist elsewhere were skipped: semver, UUID, dotenv, CLI argument parsing, A* pathfinding, noise, ECS, QR codes, PNG, color utilities and humanize.

## Development

```sh
blood check
blood test
blood run demo.main
```

CI installs Blood 0.0.26 from the official [anomalyco/blood releases](https://github.com/anomalyco/blood/releases) and checks the published SHA-256 before running the tests.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
