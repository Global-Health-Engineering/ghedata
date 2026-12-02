# github_commits_by_person: Commits per person over twelve months

The number of commits each group member made in the last twelve full
months of
[github_commits](https://global-health-engineering.github.io/ghedata/reference/github_commits.md),
and how many of them carry an agent trailer. Only people who were part
of the group in these months are counted, with all their identities
merged. Commits in the training organisations (workshop exercises) are
not counted; the column workshop says who took part in a workshop. A
person with 0 commits took part in a workshop and has no commit outside
it. A person is a rank; no login, name or email address is part of the
data. In a small group a rank can still point to a person for someone
who knows the group.

## Usage

``` r
github_commits_by_person
```

## Format

A tibble with 34 rows and 7 variables

- person_rank:

  Rank of the person by number of commits, 1 for the most commits.
  Stands in for the person; no login or name is kept.

- commits:

  Commits by the person in the twelve months from first_month to
  last_month, counted as in github_commits (no bots, no automated
  pushes, no merge commits) and without commits in the training
  organisations.

- commits_assisted:

  Number of these commits that carry an agent trailer.

- share_assisted:

  commits_assisted divided by commits. Empty for a person with 0
  commits.

- workshop:

  Part in the workshops of the group in the twelve months: participant
  (has commits in a training organisation), trainer (ran the workshops)
  or none.

- first_month:

  First month of the twelve months counted.

- last_month:

  Last month of the twelve months counted.

## Source

GitHub REST API, read with `data-raw/data_processing_github_people.R`.

## Examples

``` r
head(github_commits_by_person)
#> # A tibble: 6 × 7
#>   person_rank commits commits_assisted share_assisted workshop    first_month
#>         <int>   <int>            <int>          <dbl> <chr>       <date>     
#> 1           1    1538             1317           0.86 trainer     2025-12-01 
#> 2           2     424              293           0.69 participant 2025-12-01 
#> 3           3     328              222           0.68 participant 2025-12-01 
#> 4           4     211               96           0.45 participant 2025-12-01 
#> 5           5     180               91           0.51 none        2025-12-01 
#> 6           6     165              143           0.87 participant 2025-12-01 
#> # ℹ 1 more variable: last_month <date>
```
