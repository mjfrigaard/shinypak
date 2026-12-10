# Code health

## Tests

The unit tests (`testthat`) are in `tests/testthat/`, one test file for
each file in `R/`. The tests cover the package checks
([`is_r_package()`](https://mjfrigaard.github.io/shinypak/reference/is_r_package.md),
[`is_pkg_description()`](https://mjfrigaard.github.io/shinypak/reference/is_pkg_description.md),
[`is_pkg_rproj()`](https://mjfrigaard.github.io/shinypak/reference/is_pkg_rproj.md)),
the text and data helpers,
[`list_apps()`](https://mjfrigaard.github.io/shinypak/reference/list_apps.md),
[`get_app()`](https://mjfrigaard.github.io/shinypak/reference/get_app.md),
and
[`launch()`](https://mjfrigaard.github.io/shinypak/reference/launch.md).
Fixture files stand in for DESCRIPTION and .Rproj files, temporary
directories hold the cloned apps, and
[`gert::git_clone()`](https://docs.ropensci.org/gert/reference/git_fetch.html)
and the internet check are mocked so no test touches the network.

Run the tests, then measure line coverage with `covr`:

``` r
testthat::test_local("..", reporter = "summary", stop_on_failure = FALSE)
#> check_text_field:
#> checking 'Version: 1.0' field
#> i 'Version: 1.0' field found
#> v 'Version: 1.0' field found [12ms]
#> 
#> ....
#> checking 'BuildType' field
#> i 'BuildType' field found
#> v 'BuildType' field found [9ms]
#> 
#> ..
#> checking 'PackageCheckArgs' field
#> i 'PackageCheckArgs' field not found
#> v 'PackageCheckArgs' field not found [4ms]
#> 
#> .
#> data: ....................
#> get_app:
#> getting 'test-app'
#> i downloading 'test-app'
#> v downloading 'test-app' [4ms]
#> 
#> i got 'test-app'
#> v got 'test-app' [11ms]
#> 
#> ..
#> getting 'test-app'
#> i downloading 'test-app'
#> v downloading 'test-app' [6ms]
#> 
#> i got 'test-app'
#> v got 'test-app' [8ms]
#> 
#> ...
#> getting 'test-app'
#> i downloading 'test-app'
#> v downloading 'test-app' [6ms]
#> 
#> i opening 'test-app' in new session
#> v opening 'test-app' in new session [8ms]
#> 
#> i got 'test-app'
#> v got 'test-app' [8ms]
#> 
#> ..
#> getting 'test-app'
#> i downloading 'test-app'
#> v downloading 'test-app' [4ms]
#> 
#> i opening 'test-app' in new session
#> v opening 'test-app' in new session [8ms]
#> 
#> i got 'test-app'
#> v got 'test-app' [10ms]
#> 
#> .
#> getting 'test-app'
#> i downloading 'test-app'
#> x downloading 'test-app' [68ms]
#> 
#> ...
#> getting 'test-app'
#> i downloading 'test-app'
#> v downloading 'test-app' [4ms]
#> 
#> i got 'test-app'
#> v got 'test-app' [11ms]
#> 
#> .
#> getting 'test-app'
#> i downloading 'test-app'
#> v downloading 'test-app' [4ms]
#> 
#> i updating 'test-app'
#> v updating 'test-app' [11ms]
#> 
#> i got 'test-app'
#> v got 'test-app' [8ms]
#> 
#> ..
#> getting 'test-app'
#> i downloading 'test-app'
#> v downloading 'test-app' [4ms]
#> 
#> i got 'test-app'
#> v got 'test-app' [8ms]
#> 
#> ..
#> is_pkg_description: .
#> v Package found!
#> v Version found!
#> v License found!
#> v Description found!
#> v Title found!
#> v Authors@R or Author/Maintainer found!
#> .....
#> v Package found!
#> x License not in DESCRIPTION!
#> x Description not in DESCRIPTION!
#> v Title found!
#> x Authors@R or Author/Maintainer not in DESCRIPTION!
#> .
#> v Package found!
#> x Version not in DESCRIPTION!
#> x License not in DESCRIPTION!
#> x Description not in DESCRIPTION!
#> v Title found!
#> .
#> is_pkg_rproj: .
#> v BuildType found!
#> v PackageUseDevtools found!
#> v PackageInstallArgs found!
#> ...
#> x PackageUseDevtools not in .Rproj!
#> x PackageInstallArgs not in .Rproj!
#> .
#> is_r_package: .
#> v Package found!
#> v Version found!
#> v License found!
#> v Description found!
#> v Title found!
#> v Authors@R or Author/Maintainer found!
#> v BuildType found!
#> v PackageUseDevtools found!
#> v PackageInstallArgs found!
#> v '/home/runner/work/shinypak/shinypak/inst/pkg' is an R package (RS build tools configured)
#> .
#> x '/tmp/Rtmp6JlQCx/file23785c249e1f' is not an R package (no DESCRIPTION file found)
#> .
#> x '/tmp/Rtmp6JlQCx/file23785c249e1f' is not an R package (no DESCRIPTION file found)
#> .
#> v '/tmp/Rtmp6JlQCx/file2378253a457a' is an R package (DESCRIPTION found, no .Rproj)
#> .
#> x '/tmp/Rtmp6JlQCx/file237817a015c1' is not an R package (invalid DESCRIPTION, no .Rproj)
#> ...
#> v Package found!
#> v Version found!
#> v License found!
#> v Description found!
#> v Title found!
#> v Authors@R or Author/Maintainer found!
#> v BuildType found!
#> v PackageUseDevtools found!
#> v PackageInstallArgs found!
#> ..
#> v Package found!
#> v Version found!
#> v License found!
#> v Description found!
#> v Title found!
#> v Authors@R or Author/Maintainer found!
#> x BuildType not in .Rproj!
#> x PackageUseDevtools not in .Rproj!
#> x PackageInstallArgs not in .Rproj!
#> ..
#> v Package found!
#> x Version not in DESCRIPTION!
#> x License not in DESCRIPTION!
#> x Description not in DESCRIPTION!
#> x Title not in DESCRIPTION!
#> x Authors@R or Author/Maintainer not in DESCRIPTION!
#> v BuildType found!
#> v PackageUseDevtools found!
#> v PackageInstallArgs found!
#> ..
#> v Package found!
#> x Version not in DESCRIPTION!
#> x License not in DESCRIPTION!
#> x Description not in DESCRIPTION!
#> x Title not in DESCRIPTION!
#> x Authors@R or Author/Maintainer not in DESCRIPTION!
#> x BuildType not in .Rproj!
#> x PackageUseDevtools not in .Rproj!
#> x PackageInstallArgs not in .Rproj!
#> ..
#> launch:
#> v Launching app with shiny::runApp('pkg-with-rproj')
#> .
#> v 'pkg-no-rproj' is an R package (DESCRIPTION found, no .Rproj)
#> v Launching app with shiny::runApp('pkg-no-rproj')
#> .
#> x 'plain-app' is not an R package (no DESCRIPTION file found)
#> x 'plain-app' is not an R package (no DESCRIPTION file found)
#> v Launching app with: shiny::shinyAppDir('plain-app/app.R')
#> .
#> cloning new-app from 'sap'
#> cloning new-app from 'sap'
x 'new-app' is not an R package (no DESCRIPTION file found)
#> cloning new-app from 'sap'
x 'new-app' is not an R package (no DESCRIPTION file found)
#> cloning new-app from 'sap'
v Launching app with: shiny::shinyAppDir('new-app/app.R')
#> cloning new-app from 'sap'
#> .
#> cloning new-app from 'sap'
#> .
#> x 'no-app' is not an R package (no DESCRIPTION file found)
#> x 'no-app' is not an R package (no DESCRIPTION file found)
#> .
#> list_apps: ...........
#> nin: .....
#> sep_cols: .
#> 
#> ══ DONE ════════════════════════════════════════════════════════════════════════
```

``` r

cov <- covr::package_coverage("..")
cov
#> shinypak Coverage: 93.01%
#> R/deprecated.R: 0.00%
#> R/get_app.R: 97.56%
#> R/check_text_field.R: 100.00%
#> R/is_pkg_description.R: 100.00%
#> R/is_pkg_rproj.R: 100.00%
#> R/is_r_package.R: 100.00%
#> R/launch.R: 100.00%
#> R/list_apps.R: 100.00%
#> R/nin.R: 100.00%
#> R/sep_cols.R: 100.00%
```

``` r

covr::zero_coverage(cov)
#>          filename       functions line value
#> 13 R/deprecated.R check_txt_field    3     0
#> 14 R/deprecated.R check_txt_field    4     0
#> 15 R/deprecated.R check_txt_field    5     0
#> 16 R/deprecated.R check_txt_field    6     0
#> 17 R/deprecated.R check_txt_field    7     0
#> 18 R/deprecated.R check_txt_field    8     0
#> 19 R/deprecated.R check_txt_field    9     0
#> 20 R/deprecated.R check_txt_field   11     0
#> 21 R/deprecated.R check_txt_field   12     0
#> 22 R/deprecated.R check_txt_field   15     0
#> 23 R/deprecated.R check_txt_field   16     0
#> 24 R/deprecated.R check_txt_field   18     0
#> 42    R/get_app.R         get_app   68     0
```

Write the coverage as a markdown table:

``` r

cat(covr::coverage_to_markdown(cov), sep = "\n")
```

| File                   | Coverage |
|:-----------------------|---------:|
| Total                  |   93.01% |
| R/check_text_field.R   |  100.00% |
| R/deprecated.R         |    0.00% |
| R/get_app.R            |   97.56% |
| R/is_pkg_description.R |  100.00% |
| R/is_pkg_rproj.R       |  100.00% |
| R/is_r_package.R       |  100.00% |
| R/launch.R             |  100.00% |
| R/list_apps.R          |  100.00% |
| R/nin.R                |  100.00% |
| R/sep_cols.R           |  100.00% |

Add branch coverage to see which branches of each `if` and
[`switch()`](https://rdrr.io/r/base/switch.html) the tests take:

``` r

options(covr.branch_coverage = TRUE)
cov <- covr::package_coverage("..")
```

``` r

knitr::kable(covr::tally_coverage(cov, by = "branch"), row.names = FALSE)
```

| filename               | functions          | line | column | branch | label | value |
|:-----------------------|:-------------------|-----:|-------:|-------:|:------|------:|
| R/check_text_field.R   | check_text_field   |   19 |      3 |      1 | TRUE  |     3 |
| R/check_text_field.R   | check_text_field   |   19 |      3 |      2 | FALSE |   181 |
| R/check_text_field.R   | check_text_field   |   21 |      7 |      1 | TRUE  |     1 |
| R/check_text_field.R   | check_text_field   |   21 |      7 |      2 | FALSE |     2 |
| R/check_text_field.R   | check_text_field   |   29 |      5 |      1 | TRUE  |    66 |
| R/check_text_field.R   | check_text_field   |   29 |      5 |      2 | FALSE |   115 |
| R/deprecated.R         | check_txt_field    |    5 |      3 |      1 | TRUE  |     0 |
| R/deprecated.R         | check_txt_field    |    5 |      3 |      2 | FALSE |     0 |
| R/deprecated.R         | check_txt_field    |    7 |      7 |      1 | TRUE  |     0 |
| R/deprecated.R         | check_txt_field    |    7 |      7 |      2 | FALSE |     0 |
| R/deprecated.R         | check_txt_field    |   15 |      5 |      1 | TRUE  |     0 |
| R/deprecated.R         | check_txt_field    |   15 |      5 |      2 | FALSE |     0 |
| R/get_app.R            | get_app            |   63 |      3 |      1 | TRUE  |     1 |
| R/get_app.R            | get_app            |   63 |      3 |      2 | FALSE |     6 |
| R/get_app.R            | get_app            |   67 |      3 |      1 | TRUE  |     0 |
| R/get_app.R            | get_app            |   67 |      3 |      2 | FALSE |     7 |
| R/get_app.R            | get_app            |   97 |      3 |      1 | TRUE  |     1 |
| R/get_app.R            | get_app            |   97 |      3 |      2 | FALSE |     6 |
| R/get_app.R            | get_app            |  103 |      3 |      1 | TRUE  |     2 |
| R/get_app.R            | get_app            |  103 |      3 |      2 | FALSE |     5 |
| R/is_pkg_description.R | is_pkg_description |   30 |      3 |      1 | TRUE  |     1 |
| R/is_pkg_description.R | is_pkg_description |   30 |      3 |      2 | FALSE |    19 |
| R/is_pkg_description.R | is_pkg_description |   42 |      5 |      1 | TRUE  |    40 |
| R/is_pkg_description.R | is_pkg_description |   42 |      5 |      2 | FALSE |    55 |
| R/is_pkg_description.R | is_pkg_description |   43 |      7 |      1 | TRUE  |    26 |
| R/is_pkg_description.R | is_pkg_description |   43 |      7 |      2 | FALSE |    14 |
| R/is_pkg_description.R | is_pkg_description |   59 |      3 |      1 | TRUE  |     8 |
| R/is_pkg_description.R | is_pkg_description |   59 |      3 |      2 | FALSE |    11 |
| R/is_pkg_description.R | is_pkg_description |   60 |      5 |      1 | TRUE  |     4 |
| R/is_pkg_description.R | is_pkg_description |   60 |      5 |      2 | FALSE |     4 |
| R/is_pkg_rproj.R       | is_pkg_rproj       |   23 |      3 |      1 | TRUE  |     1 |
| R/is_pkg_rproj.R       | is_pkg_rproj       |   23 |      3 |      2 | FALSE |    11 |
| R/is_pkg_rproj.R       | is_pkg_rproj       |   32 |      5 |      1 | TRUE  |    21 |
| R/is_pkg_rproj.R       | is_pkg_rproj       |   32 |      5 |      2 | FALSE |    12 |
| R/is_pkg_rproj.R       | is_pkg_rproj       |   33 |      7 |      1 | TRUE  |    12 |
| R/is_pkg_rproj.R       | is_pkg_rproj       |   33 |      7 |      2 | FALSE |     9 |
| R/is_r_package.R       | is_r_package       |   35 |      3 |      1 | TRUE  |     8 |
| R/is_r_package.R       | is_r_package       |   35 |      3 |      2 | FALSE |    12 |
| R/is_r_package.R       | is_r_package       |   42 |      3 |      1 | TRUE  |     5 |
| R/is_r_package.R       | is_r_package       |   42 |      3 |      2 | FALSE |     7 |
| R/is_r_package.R       | is_r_package       |   43 |      5 |      1 | TRUE  |     2 |
| R/is_r_package.R       | is_r_package       |   43 |      5 |      2 | FALSE |     3 |
| R/is_r_package.R       | is_r_package       |   54 |      3 |      1 | TRUE  |     5 |
| R/is_r_package.R       | is_r_package       |   54 |      3 |      2 | FALSE |     2 |
| R/is_r_package.R       | is_r_package       |   55 |      5 |      1 | TRUE  |     2 |
| R/is_r_package.R       | is_r_package       |   55 |      5 |      2 | FALSE |     3 |
| R/is_r_package.R       | is_r_package       |   57 |     12 |      1 | TRUE  |     1 |
| R/is_r_package.R       | is_r_package       |   57 |     12 |      2 | FALSE |     2 |
| R/is_r_package.R       | is_r_package       |   59 |     12 |      1 | TRUE  |     1 |
| R/is_r_package.R       | is_r_package       |   59 |     12 |      2 | FALSE |     1 |
| R/launch.R             | launch             |   23 |      3 |      1 | TRUE  |     2 |
| R/launch.R             | launch             |   23 |      3 |      2 | FALSE |     4 |
| R/launch.R             | launch             |   26 |      5 |      1 | TRUE  |     1 |
| R/launch.R             | launch             |   26 |      5 |      2 | FALSE |     1 |
| R/launch.R             | launch             |   44 |      3 |      1 | TRUE  |     2 |
| R/launch.R             | launch             |   44 |      3 |      2 | FALSE |     3 |
| R/launch.R             | launch             |   53 |     10 |      1 | TRUE  |     2 |
| R/launch.R             | launch             |   53 |     10 |      2 | FALSE |     1 |
| R/list_apps.R          | list_apps          |   58 |      3 |      1 | TRUE  |     1 |
| R/list_apps.R          | list_apps          |   58 |      3 |      2 | FALSE |     2 |
| R/list_apps.R          | git_clone_bare     |   85 |      3 |      1 | TRUE  |     1 |
| R/list_apps.R          | git_clone_bare     |   85 |      3 |      2 | FALSE |     2 |
| R/list_apps.R          | git_clone_bare     |   94 |      3 |      1 | TRUE  |     1 |
| R/list_apps.R          | git_clone_bare     |   94 |      3 |      2 | FALSE |     1 |
| R/sep_cols.R           | sep_cols           |   30 |      5 |      1 | TRUE  |    15 |
| R/sep_cols.R           | sep_cols           |   30 |      5 |      2 | FALSE |     3 |

[`vignette("code-complexity")`](https://mjfrigaard.github.io/shinypak/articles/code-complexity.md)
covers the size and complexity of the code.
