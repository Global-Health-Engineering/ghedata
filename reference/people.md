# people: engagements in the Global Health Engineering group

One row per engagement of a person in the group since 2021: theses and
semester projects of students, and the positions of staff. A person who
wrote a semester project and later a thesis has two rows. The table
holds no name, no title of a work and no identifier, and there is no key
to the table
[outputs](https://global-health-engineering.github.io/ghedata/reference/outputs.md).
The rows are sorted by start date.

## Usage

``` r
people
```

## Format

A tibble with 205 rows and 5 variables

- degree:

  Degree the person worked towards in this engagement, or staff: bsc,
  msc, phd, mob (mobility student) or staff.

- type:

  Kind of engagement: thesis, sem-proj (semester project), case-study,
  student, or for staff the role (chair, senior-scientist, post-doc,
  scientific-assistant, support, intern, hiwi).

- b_m_student:

  Whether the engagement is that of a BSc or MSc student: yes or no.

- start_date:

  Date on which the engagement started.

- year:

  Year in which the engagement started.

## Source

The supervision table of the group, kept by the data steward. It holds
names and stays outside the package; the table is built by
`data-raw/data_processing.R`.

## Examples

``` r
head(people)
#> # A tibble: 6 × 5
#>   degree type     b_m_student start_date  year
#>   <chr>  <chr>    <chr>       <date>     <dbl>
#> 1 bsc    thesis   yes         2021-02-01  2021
#> 2 staff  chair    no          2021-02-01  2021
#> 3 staff  support  no          2021-07-01  2021
#> 4 msc    thesis   yes         2021-09-19  2021
#> 5 phd    thesis   no          2022-01-25  2022
#> 6 msc    sem-proj yes         2022-02-07  2022
```
