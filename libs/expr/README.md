# blood-expr

Evaluate arithmetic expressions written as text, with variables and common math functions.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/expr`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/expr
```

This adds a dependency named `expr`, so call it as `expr.something(...)`.

## Example

```blood
expr.eval("2 + 3 * 4")?          // 14.0
let vars: Map<str, f64> = Map.new()
vars.insert("x", 4.0)
expr.eval_with("2 * x + sqrt(9)", vars)?  // 11.0
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `eval(source) -> f64 fails { Error }`
- `eval_with(source, vars) -> f64 fails { Error }`, where `vars` is `Map<str, f64>`
- Operators: `+ - * / % ^` (power is right-associative), unary minus, parentheses
- Functions: `sqrt abs sin cos tan floor ceil round min max pow`; constants `pi`, `e`

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Precedence, associativity, unary signs, decimals and exponents, every function and constant, variables, and syntax/division/arity errors.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
