# Code complexity

Test coverage shows which lines run during the tests. It doesn’t show
where the code is hardest to read and change.
[`glockr::glockr_report()`](https://mjfrigaard.github.io/glockr/) fills
that gap: it counts the lines, comments, and cyclomatic complexity of
each source file with [scc](https://github.com/boyter/scc), then checks
which functions are named in `tests/`.

``` r

report <- glockr::glockr_report(rprojroot::find_package_root_file())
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

The table below lists the ten source files with the highest cyclomatic
complexity (the number of independent paths through the code). A short
file near the top is dense; a long one is a candidate to split.

| File                 | Code | Comments | Complexity | DRYness |
|:---------------------|-----:|---------:|-----------:|--------:|
| is_r_package.R       |   31 |       30 |         16 |    0.78 |
| is_pkg_description.R |   33 |       29 |          8 |    0.75 |
| check_text_field.R   |   20 |       15 |          8 |    0.86 |
| deprecated.R         |   20 |        1 |          8 |    1.00 |
| launch.R             |   36 |       22 |          6 |    0.92 |
| list_apps.R          |   41 |       49 |          5 |    0.81 |
| get_app.R            |   54 |       46 |          4 |    0.76 |
| is_pkg_rproj.R       |   18 |       21 |          4 |    0.77 |
| sep_cols.R           |   11 |       25 |          3 |    0.82 |
| nin.R                |    3 |       14 |          1 |    0.76 |

## Untested functions

Any function or R6 class whose name never appears in a file under
`tests/` is listed below.

- `check_txt_field`

This list comes from a name match, not line coverage. A function called
only through another function is listed, and so is a Shiny module tested
with `testServer()` under a different name. Use
`covr::package_coverage()` to measure line coverage.

## Reproducing the report

To run the report yourself, install glockr from GitHub and point it at
the package root:

``` r

# install.packages("pak")
pak::pak("mjfrigaard/glockr")
glockr::glockr_report(".")
```

glockr needs `scc` on the `PATH`. If `scc` lives somewhere else, set
`options(glockr.scc_path = "/path/to/scc")`.
