# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [`scc`](https://github.com/boyter/scc), then
checks which functions are named in `tests/`.

``` r

report <- glockr::glockr_report("..")
report
#> <glockr_report> shinypak (R app-pkg)
#> Source:     11 files, 269 SLOC, 105% comments
#> Tests:      test:code 2.33, 1/10 functions never named in tests
#> Complexity: 23.4 per 100 SLOC; top 20% of files hold 51%
#> Hotspot:    is_r_package.R (16)
#> DRYness:    0.8
#> Untested:   check_txt_field
#> Flags:      none
```

## Metrics and thresholds

The table below compares each metric to the threshold that raises a
flag.

| Metric                   | Value                 | Flag when        |
|:-------------------------|:----------------------|:-----------------|
| Source files             | 11                    |                  |
| Source lines of code     | 269                   |                  |
| Comment %                | 105                   | \< 15            |
| Test:Code                | 2.33                  | \< 0.5           |
| Untested functions       | 1/10                  | \> 30%           |
| Complexity per 100 SLOC  | 23.4                  |                  |
| Top 20% complexity share | 51%                   |                  |
| Most complex file        | `is_r_package.R` (16) | complexity \> 60 |
| Files over 300 SLOC      | 0                     | \> 0             |
| DRYness                  | 0.8                   | \< 0.6           |

Flags: none.

## Most complex files

The table below lists the source files from the highest cyclomatic
complexity (the number of independent paths through the code) to the
lowest. `is_r_package.R` sits near the top because it holds
[`is_r_package()`](https://mjfrigaard.github.io/shinypak/reference/is_r_package.md),
which reports a different message for each combination of a missing or
invalid DESCRIPTION file and a missing or valid .Rproj file.

| File | Code | Comments | Complexity | Complexity per 100 lines | DRYness |
|:---|---:|---:|---:|---:|---:|
| is_r_package.R | 31 | 30 | 16 | 51.6 | 0.78 |
| is_pkg_description.R | 33 | 29 | 8 | 24.2 | 0.75 |
| check_text_field.R | 20 | 15 | 8 | 40.0 | 0.86 |
| deprecated.R | 20 | 1 | 8 | 40.0 | 1.00 |
| launch.R | 36 | 22 | 6 | 16.7 | 0.92 |
| list_apps.R | 41 | 49 | 5 | 12.2 | 0.81 |
| get_app.R | 54 | 46 | 4 | 7.4 | 0.76 |
| is_pkg_rproj.R | 18 | 21 | 4 | 22.2 | 0.77 |
| sep_cols.R | 11 | 25 | 3 | 27.3 | 0.82 |
| nin.R | 3 | 14 | 1 | 33.3 | 0.76 |
| data.R | 2 | 30 | 0 | 0.0 | 0.65 |

## Untested functions

Any function whose name never appears in a file under `tests/` is listed
below.

- `check_txt_field`

This list comes from a name match, not line coverage. See
[`vignette("code-health")`](https://mjfrigaard.github.io/shinypak/articles/code-health.md)
for line coverage with `covr`.

## Reproducing the report

To run the report yourself, install `glockr` from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

`glockr` needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
