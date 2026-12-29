# blood-stats

Descriptive statistics for lists of `f64`: sum, mean, median, mode, min, max, variance, standard deviation, percentiles, quartiles, covariance and correlation.

Community-made by MadScientist (Zatoshi.dev). Not affiliated with or endorsed by Anomaly. Built and tested with Blood 0.0.26.

This library lives in the [blood-community](https://github.com/port1991/blood-community) monorepo, folder `libs/stats`.

## Install

```sh
blood pkg add github:port1991/blood-community@v0.1.0 --path libs/stats
```

This adds a dependency named `stats`, so call it as `stats.something(...)`.

## Example

```blood
let xs: Vec<f64> = [2.0, 4.0, 4.0, 4.0, 5.0, 5.0, 7.0, 9.0]
stats.median(xs)?   // 4.5
stats.mean(xs)?     // 5.0
stats.stddev_population(xs)? // 2.0
```

A runnable program that uses every library is in [`examples/demo`](../../examples/demo).

## API

- `sum`, `mean`, `median`, `mode`, `min`, `max`
- `variance_population`, `variance_sample`, `stddev_population`, `stddev_sample`
- `percentile(xs, p)` (linear interpolation, like NumPy's default), `quartiles`
- `covariance`, `correlation` (Pearson)

The package declares `caps: []`: it needs no host access.

## Tests

```sh
blood test
```

Reference values from Python's statistics module and NumPy, even/odd medians, mode ties, perfect positive and negative correlation, and error cases.

## License

MIT. Copyright (c) 2026 MadScientist (Zatoshi.dev).
