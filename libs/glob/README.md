# blood-glob

Match text against shell-style wildcard patterns: `*`, `?`, `[abc]`, `[a-z]`, `[!abc]`, and `\` escapes. Matching is by Unicode character.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/glob`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/glob
```

This adds a dependency named `glob`, so call it as `glob.something(...)`.

## Example

```blood
glob.matches("*.blood", "main.blood")?   // true
glob.matches("file[0-9].txt", "file7.txt")? // true
glob.matches_ignore_case("*.TXT", "readme.txt")? // true
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `matches(pattern, text) -> bool fails { Error }`
- `matches_ignore_case(pattern, text) -> bool fails { Error }`
- `Pattern.compile(pattern)` / `Pattern.compile_ignore_case(pattern)` then `p.matches(text)`
- `is_literal(pattern) -> bool`
- A `[` with no closing `]` is a literal `[`. `*` also matches `/`.

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Literals, `*`, `?`, classes, escapes, case-insensitive matching, errors, Unicode, a pathological pattern, and 3,000 random patterns compared against a dynamic-programming reference matcher.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
