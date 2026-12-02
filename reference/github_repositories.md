# github_repositories: Public GitHub repositories of Global Health Engineering

One row per public repository in the organisations whose repositories
are listed. Private repositories are not in this table. Public
repositories whose name contains the user name of a person are left out
as well, and so are repositories that carry a degree in their name
(student work) and all repositories of organisations that name exercises
after the people who work on them. The column `repos_listed` of
[github_organisations](https://global-health-engineering.github.io/ghedata/reference/github_organisations.md)
says how many repositories of an organisation are in this table.

## Usage

``` r
github_repositories
```

## Format

A tibble with 212 rows and 10 variables

- organisation:

  Login of the GitHub organisation that owns the repository.

- repository:

  Name of the public repository.

- created_date:

  Date the repository was created.

- pushed_date:

  Date of the last push to the repository before the snapshot date.

- is_archived:

  TRUE when the repository is archived.

- is_fork:

  TRUE when the repository is a fork of another repository.

- license:

  SPDX identifier of the licence that GitHub detects. NA when there is
  none or GitHub cannot name it.

- primary_language:

  Main language of the repository as detected by GitHub. NA when there
  is none.

- repository_type:

  Type of the repository, see
  [github_repository_types](https://global-health-engineering.github.io/ghedata/reference/github_repository_types.md)
  for the rules. Levels in this table: data package, student project,
  hardware, manuscript, organisation profile, proposal or report,
  research project, software, teaching and training, template, website
  and communication, group management.

- commits_total:

  Number of commits on the default branch up to the last complete month
  before the snapshot date, made by people, without merge commits,
  commits by bots and automated commits. NA for forks.

## Source

GitHub REST API, read with `data-raw/data_processing_github.R`.

## Details

The table has a total number of commits per repository and no monthly
series, because most repositories have one contributor.

## Examples

``` r
head(github_repositories)
#> # A tibble: 6 × 10
#>   organisation   repository created_date pushed_date is_archived is_fork license
#>   <chr>          <chr>      <date>       <date>      <lgl>       <lgl>   <chr>  
#> 1 Global-Health… qechairqu… 2021-10-19   2023-04-18  FALSE       FALSE   CC-BY-…
#> 2 Global-Health… data-publ… 2022-04-19   2023-08-02  FALSE       FALSE   CC-BY-…
#> 3 Global-Health… manuscrip… 2022-04-19   2023-04-25  TRUE        FALSE   NA     
#> 4 Global-Health… dmp-sor4d  2022-09-27   2023-06-07  TRUE        FALSE   CC-BY-…
#> 5 Global-Health… eth-data-… 2022-11-14   2023-05-22  TRUE        FALSE   NA     
#> 6 Global-Health… manuscrip… 2022-11-28   2022-11-30  TRUE        FALSE   NA     
#> # ℹ 3 more variables: primary_language <chr>, repository_type <chr>,
#> #   commits_total <int>
```
