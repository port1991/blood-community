# blood-ansi

Color and style terminal text with ANSI escape codes: bold, dim, italic, underline, reverse, strikethrough, 16 colors, 256-color palette and 24-bit truecolor. Also strips codes and counts visible characters.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/ansi`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/ansi
```

This adds a dependency named `ansi`, so call it as `ansi.something(...)`.

## Example

```blood
ansi.red("error")                       // red text
ansi.strip(ansi.red("error"))           // "error"
ansi.paint("warn", ansi.Style { bold: true, fg: .Some(.Yellow) })
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `bold`, `dim`, `italic`, `underline`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`
- `rgb(text, r, g, b)`, `indexed(text, n)`
- `paint(text, Style { ... })`, `Style.start()`, `reset()`
- `strip(text)`, `visible_len(text)`

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Exact escape sequences for basic styles, combined styles, palette and truecolor, and stripping/visible length including Unicode and screen-control sequences.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
