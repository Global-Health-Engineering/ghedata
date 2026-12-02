# computational: computational competencies in the Global Health Engineering group

Counts of the answers to a survey on computational competencies among
the members of the group in June 2025: experience with programming, Git
and GitHub, development tools, the command line and AI tools. One row
per question and answer. The table holds no row per respondent, so
answers to two questions cannot be combined. Three questions allowed
several picks (`other_languages`, `ides_used`, `llm_tools_used`); their
rows count the respondents per pick and do not add up to the number of
respondents.

## Usage

``` r
computational
```

## Format

A tibble with 93 rows and 4 variables

- question:

  Short name of the survey question, for example experience_git or
  ides_used.

- answer:

  Answer option as worded in the survey; for the three questions that
  allowed several picks (other_languages, ides_used, llm_tools_used),
  one pick.

- n:

  Number of respondents who gave this answer or picked this option.

- respondents:

  Number of respondents of the survey, the same in every row.

## Source

A survey among the members of the group, June 2025. The answers per
respondent stay outside the package; the table is built by
`data-raw/data_processing.R`.

## Examples

``` r
head(computational)
#> # A tibble: 6 × 4
#>   question                       answer                            n respondents
#>   <chr>                          <chr>                         <int>       <int>
#> 1 experience_programming_general I have written programs for …     7          16
#> 2 experience_programming_general I have written and maintaine…     6          16
#> 3 experience_programming_general I have written a few lines n…     3          16
#> 4 experience_programming_r       I have none.                      5          16
#> 5 experience_programming_r       I have written a few lines n…     4          16
#> 6 experience_programming_r       I have written programs for …     4          16
```
