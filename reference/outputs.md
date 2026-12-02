# outputs: theses and projects of students in the Global Health Engineering group

One row per thesis, semester project or case study of a student in the
group since 2021, finished or running, with its title. Work that was not
finished is left out. The table holds no name of a person. It is sorted
by year, type and title, and there is no key to the table
[people](https://global-health-engineering.github.io/ghedata/reference/people.md).

## Usage

``` r
outputs
```

## Format

A tibble with 169 rows and 4 variables

- title:

  Title of the thesis or project.

- output_type:

  Kind of work: bsc thesis, msc thesis, msc semester project, msc case
  study or phd thesis.

- year:

  Year in which the work started.

- research_collection_link:

  Address of the work in the ETH Research Collection, where it is
  deposited; empty otherwise.

## Source

The supervision table of the group, kept by the data steward. It holds
names and stays outside the package; the table is built by
`data-raw/data_processing.R`.

## Examples

``` r
head(outputs)
#> # A tibble: 6 × 4
#>   title                                 output_type  year research_collection_…¹
#>   <chr>                                 <chr>       <int> <chr>                 
#> 1 Self-cleaning Preliminary Screening … bsc thesis   2021 https://www.research-…
#> 2 Barriers to successful data manageme… msc thesis   2021 NA                    
#> 3 Feasibility of waste maize husk valo… bsc thesis   2022 https://www.research-…
#> 4 Improving market wash stations throu… bsc thesis   2022 https://www.research-…
#> 5 Low-cost compost screening technolog… bsc thesis   2022 https://www.research-…
#> 6 The development of a recycled plasti… bsc thesis   2022 https://www.research-…
#> # ℹ abbreviated name: ¹​research_collection_link
```
