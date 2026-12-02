# github_organisations: GitHub organisations of Global Health Engineering

The GitHub organisations the group works in, with the number of public
and private repositories on the snapshot date. Commits are counted in
[github_commits](https://global-health-engineering.github.io/ghedata/reference/github_commits.md)
for the organisations with `commits_counted == TRUE`. Teaching
organisations, which hold one repository per student, appear with their
repository counts only.

## Usage

``` r
github_organisations
```

## Format

A tibble with 13 rows and 9 variables

- organisation:

  Login of the GitHub organisation. An organisation account, not a
  person.

- purpose:

  What the organisation is used for. Levels: research, data publishing,
  development, events, training, teaching.

- commits_counted:

  TRUE when the commits of the organisation are counted in
  github_commits. FALSE for teaching organisations with one repository
  per student, which appear with repository counts only.

- created_date:

  Date the organisation was created on GitHub.

- repos_public:

  Number of public repositories on the snapshot date.

- repos_private:

  Number of private repositories on the snapshot date. A count only,
  private repositories are never named.

- repos_archived:

  Number of archived repositories on the snapshot date. NA for
  organisations whose commits are not counted.

- repos_listed:

  Number of public repositories of the organisation that are rows of
  github_repositories.

- snapshot_date:

  Date (UTC) on which the data was read from the GitHub API.

## Source

GitHub REST API, read with `data-raw/data_processing_github.R`. The list
of organisations is kept by hand in `data-raw/github_organisations.csv`.

## Examples

``` r
head(github_organisations)
#> # A tibble: 6 × 9
#>   organisation   purpose commits_counted created_date repos_public repos_private
#>   <chr>          <chr>   <lgl>           <date>              <int>         <int>
#> 1 Global-Health… resear… TRUE            2021-08-02             86            59
#> 2 openwashdata   data p… TRUE            2022-04-05             84            22
#> 3 openwashdata-… develo… TRUE            2023-09-25             10            11
#> 4 openwashdata-… events  TRUE            2025-07-10             10            11
#> 5 ecotrace-dmrv  resear… TRUE            2026-10-14              0            15
#> 6 ghe-learn      traini… TRUE            2021-10-21             35             7
#> # ℹ 3 more variables: repos_archived <int>, repos_listed <int>,
#> #   snapshot_date <date>
```
