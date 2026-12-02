# ghedata

[![R-CMD-check](https://github.com/Global-Health-Engineering/ghedata/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/Global-Health-Engineering/ghedata/actions/workflows/R-CMD-check.yaml)

The goal of ghedata is to share data that documents the work of the
Global Health Engineering group at ETH Zurich. The package holds 12
tables on the people and their theses and projects, the computational
competencies of the group, its repositories and commits on GitHub, its
funding proposals, and its records on Zenodo. The tables hold counts,
dates and titles of work, and no name of a person. They can be used for
research on how a research group works, for teaching and for learning.

The data steward of the group keeps the source tables. The tables on
people, outputs and proposals come from the group’s own records since
2021, the competencies from a survey among the group members in June
2025, and the GitHub and Zenodo tables are read from the public
interfaces of the two services on the snapshot date given in each table.
All of it concerns the group in Zurich, Switzerland, and is published
under CC BY 4.0.

## Installation

You can install the development version of ghedata from
[GitHub](https://github.com/) with:

``` r

# install.packages("devtools")
devtools::install_github("global-health-engineering/ghedata")
```

``` r

## Run the following code in console if you don't have the packages
## install.packages(c("dplyr", "knitr", "readr", "stringr", "gt", "kableExtra"))
library(dplyr)
library(knitr)
library(readr)
library(stringr)
library(gt)
library(kableExtra)
library(ggthemes)
library(ggplot2)
```

Alternatively, you can download the individual datasets as a CSV or XLSX
file from the table below.

1.  Click Download CSV. A window opens that displays the CSV in your
    browser.
2.  Right-click anywhere inside the window and select “Save Page As…”.
3.  Save the file in a folder of your choice.

| dataset | CSV | XLSX |
|:---|:---|:---|
| people | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/people.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/people.xlsx) |
| outputs | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/outputs.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/outputs.xlsx) |
| computational | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/computational.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/computational.xlsx) |
| github_organisations | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_organisations.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_organisations.xlsx) |
| github_repositories | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_repositories.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_repositories.xlsx) |
| github_repository_types | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_repository_types.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_repository_types.xlsx) |
| github_commits | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits.xlsx) |
| github_commits_by_type | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits_by_type.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits_by_type.xlsx) |
| proposals | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/proposals.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/proposals.xlsx) |
| github_commits_by_person | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits_by_person.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits_by_person.xlsx) |
| github_commits_by_members | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits_by_members.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/github_commits_by_members.xlsx) |
| zenodo_records | [Download CSV](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/zenodo_records.csv) | [Download XLSX](https://github.com/global-health-engineering/ghedata/raw/main/inst/extdata/zenodo_records.xlsx) |

## Data

The package provides access to 12 tables, described below by topic.

``` r

library(ghedata)
```

| table | rows | columns | holds |
|:---|---:|---:|:---|
| `people` | 205 | 5 | Engagements in the group: theses, semester projects and staff positions |
| `outputs` | 169 | 4 | Theses and projects of students with their titles |
| `computational` | 93 | 4 | Answers to a survey on computational competencies, as counts |
| `github_organisations` | 13 | 9 | GitHub organisations of the group |
| `github_repositories` | 212 | 10 | Public repositories |
| `github_repository_types` | 137 | 5 | Number of repositories by type and year |
| `github_commits` | 504 | 9 | Commits per organisation and month |
| `github_commits_by_type` | 511 | 9 | Commits per repository type and month |
| `github_commits_by_person` | 34 | 7 | Commits per group member over twelve months, by rank |
| `github_commits_by_members` | 64 | 4 | Commits of all group members per month |
| `proposals` | 81 | 16 | Funding proposals with status, funder and budget |
| `zenodo_records` | 66 | 11 | Records on Zenodo with views and downloads |

### people

The dataset `people` has one row per engagement of a person in the group
since 2021: theses and semester projects of students, and the positions
of staff. It holds no name, no title of a work and no identifier.

It has 205 observations and 5 variables.

``` r

people |> 
  head(3) |> 
  gt::gt() |>
  gt::as_raw_html()
```

| degree | type    | b_m_student | start_date | year |
|:-------|:--------|:------------|-----------:|-----:|
| bsc    | thesis  | yes         | 2021-02-01 | 2021 |
| staff  | chair   | no          | 2021-02-01 | 2021 |
| staff  | support | no          | 2021-07-01 | 2021 |

### outputs

The dataset `outputs` has 169 rows, one per thesis or project of a
student, finished or running, with its title, its type, the year it
started and the link to the ETH Research Collection where the work is
deposited. No key links it to `people`.

``` r

outputs |> 
  dplyr::count(output_type, name = "works") |> 
  knitr::kable()
```

| output_type          | works |
|:---------------------|------:|
| bsc thesis           |    43 |
| msc case study       |     2 |
| msc semester project |    50 |
| msc thesis           |    68 |
| phd thesis           |     6 |

### computational

The dataset `computational` holds the answers to a survey on
computational competencies among 16 members of the group in June 2025,
as counts per question and answer. It has 93 rows and no row per
respondent.

``` r

computational |> 
  dplyr::filter(question == "experience_git") |> 
  dplyr::select(answer, n) |> 
  knitr::kable()
```

| answer | n |
|:---|---:|
| I have used Git occasionally for basic tasks (e.g., cloning a repository, making commits). | 8 |
| I have used Git extensively for collaborative development, including advanced workflows (e.g., pull requests, rebasing, resolving complex merge conflicts). | 4 |
| I have used Git regularly for my own projects, including branching and resolving conflicts. | 3 |
| I have never used Git. | 1 |

### GitHub tables

Seven tables describe the work of the group on GitHub. They hold counts
only and no name, login or email address of the person who made a
commit.

- `github_organisations` has 13 rows, one per organisation, with the
  number of public and private repositories.
- `github_repositories` has 212 rows, one per public repository.
- `github_repository_types` has 137 rows with the number of repositories
  per organisation, visibility, type and year of creation. It counts all
  3,165 repositories, private ones and student work included, and names
  none.
- `github_commits` has 504 rows, one per organisation, visibility and
  month, with the number of commits on the default branches. Commits by
  people, by bots, automated pushes and merge commits each have their
  own column. Private repositories are counted and never named.
- `github_commits_by_type` has 511 rows with the same commits per
  organisation, visibility, repository type and month.
- `github_commits_by_person` has 34 rows, one per group member, with the
  number of commits over the last twelve full months. A person is a
  rank, never a name. In a small group a rank can still point to a
  person for someone who knows the group.
- `github_commits_by_members` has 64 rows, one per month, with the
  number of commits by all group members together.

The data was read from GitHub on 2026-12-01.

The number of repositories by type, without the 2,796 repositories of
learners in courses and workshops:

``` r

github_repository_types |>
  dplyr::filter(repository_type != "learner repository") |>
  dplyr::count(repository_type, visibility, wt = repos) |>
  tidyr::pivot_wider(names_from = visibility, values_from = n, values_fill = 0) |>
  dplyr::mutate(total = public + private) |>
  dplyr::arrange(dplyr::desc(total)) |>
  knitr::kable()
```

| repository_type           | private | public | total |
|:--------------------------|--------:|-------:|------:|
| data package              |      22 |     76 |    98 |
| teaching and training     |      25 |     60 |    85 |
| research project          |      44 |     36 |    80 |
| proposal or report        |      14 |      8 |    22 |
| hardware                  |       4 |     14 |    18 |
| software                  |       3 |     13 |    16 |
| manuscript                |       7 |      5 |    12 |
| website and communication |       2 |     10 |    12 |
| student project           |       6 |      4 |    10 |
| group management          |       4 |      3 |     7 |
| organisation profile      |       0 |      7 |     7 |
| template                  |       0 |      2 |     2 |

The commits made by people, by repository type and year. The year 2026
runs up to November.

``` r

github_commits_by_type |>
  dplyr::mutate(year = format(month, "%Y")) |>
  dplyr::count(repository_type, year, wt = commits) |>
  tidyr::pivot_wider(names_from = year, values_from = n, values_fill = 0, names_sort = TRUE) |>
  dplyr::mutate(total = rowSums(dplyr::across(-repository_type))) |>
  dplyr::arrange(dplyr::desc(total)) |>
  knitr::kable()
```

| repository_type           | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | total |
|:--------------------------|-----:|-----:|-----:|-----:|-----:|-----:|------:|
| data package              |   42 |   57 |  582 |  453 |  407 | 1043 |  2584 |
| research project          |    0 |    5 |   56 |  295 |  420 |  977 |  1753 |
| software                  |    0 |    0 |    1 |  162 |  530 |  322 |  1015 |
| website and communication |    0 |   16 |  250 |  323 |  130 |  207 |   926 |
| teaching and training     |   38 |  176 |   79 |   22 |  137 |  439 |   891 |
| hardware                  |    0 |    0 |   11 |  301 |  105 |  467 |   884 |
| student project           |    0 |   86 |   72 |   23 |   51 |  170 |   402 |
| manuscript                |    0 |   23 |  171 |   28 |    9 |   24 |   255 |
| proposal or report        |    0 |    0 |   34 |   23 |   53 |   76 |   186 |
| group management          |    0 |    3 |   56 |   10 |   22 |   18 |   109 |
| learner repository        |    7 |    0 |   26 |    0 |    0 |   64 |    97 |
| organisation profile      |    0 |    4 |    6 |    0 |   11 |   11 |    32 |
| template                  |    0 |    0 |    0 |    9 |    5 |   16 |    30 |

Commits by bots and automated pushes are counted apart. An automated
push is a commit that a device or a script makes under the account of a
person, for example a sensor that uploads its readings every hour.

``` r

github_commits |>
  dplyr::mutate(year = format(month, "%Y")) |>
  dplyr::summarise(
    people = sum(commits),
    bots = sum(commits_bot),
    automated = sum(commits_automated),
    merge = sum(commits_merge),
    .by = year
  ) |>
  knitr::kable()
```

| year | people | bots | automated | merge |
|:-----|-------:|-----:|----------:|------:|
| 2021 |     87 |    0 |         0 |    12 |
| 2022 |    370 |    0 |         0 |     5 |
| 2023 |   1344 |    0 |         0 |    85 |
| 2024 |   1649 |   31 |         0 |   137 |
| 2025 |   1880 |  119 |         0 |   223 |
| 2026 |   3834 |   57 |      1436 |   680 |

[`github_commit_change()`](https://global-health-engineering.github.io/ghedata/reference/github_commit_change.md)
compares the commits of the last 12 complete months with the 12 months
before.

``` r

github_commit_change() |> 
  knitr::kable(digits = 1)
```

| organisation | visibility | current_start | current_end | previous_start | previous_end | commits_current | commits_previous | factor |
|:---|:---|:---|:---|:---|:---|---:|---:|---:|
| all | all | 2025-12-01 | 2026-11-01 | 2024-12-01 | 2025-11-01 | 3904 | 2010 | 1.9 |

### Proposals table

One table holds the funding proposals of the group. It holds no name of
a person.

- `proposals` has 81 rows, one per proposal since 2021, with the status,
  the funder, the dates of submission and answer, and the budget in its
  currency and in Swiss francs. 23 proposals were accepted. The
  requested budgets add up to CHF 34,010,433, of which CHF 2,986,253
  were accepted. 2 proposals have no budget on record, so the sums are
  lower bounds.

### Reach table

One table holds what was published on Zenodo and how often it was viewed
and downloaded. It holds no name of an author.

- `zenodo_records` has 66 rows, one per record on Zenodo by a creator
  from the group or in the openwashdata community, with 13,347 views and
  3,706 downloads in total. The counts were read on 2026-11-18.

## Variables

The dictionary describes every variable of every table.

| table | variable_name | variable_type | description |
|:---|:---|:---|:---|
| people | degree | character | Degree the person worked towards in this engagement, or staff: bsc, msc, phd, mob (mobility student) or staff. |
| people | type | character | Kind of engagement: thesis, sem-proj (semester project), case-study, student, or for staff the role (chair, senior-scientist, post-doc, scientific-assistant, support, intern, hiwi). |
| people | b_m_student | character | Whether the engagement is that of a BSc or MSc student: yes or no. |
| people | start_date | Date | Date on which the engagement started. |
| people | year | numeric | Year in which the engagement started. |
| outputs | title | character | Title of the thesis or project. |
| outputs | output_type | character | Kind of work: bsc thesis, msc thesis, msc semester project, msc case study or phd thesis. |
| outputs | year | integer | Year in which the work started. |
| outputs | research_collection_link | character | Address of the work in the ETH Research Collection, where it is deposited; empty otherwise. |
| computational | question | character | Short name of the survey question, for example experience_git or ides_used. |
| computational | answer | character | Answer option as worded in the survey; for the three questions that allowed several picks (other_languages, ides_used, llm_tools_used), one pick. |
| computational | n | integer | Number of respondents who gave this answer or picked this option. |
| computational | respondents | integer | Number of respondents of the survey, the same in every row. |
| github_organisations | organisation | character | Login of the GitHub organisation. An organisation account, not a person. |
| github_organisations | purpose | character | What the organisation is used for. Levels: research, data publishing, development, events, training, teaching. |
| github_organisations | commits_counted | logical | TRUE when the commits of the organisation are counted in github_commits. FALSE for teaching organisations with one repository per student, which appear with repository counts only. |
| github_organisations | created_date | Date | Date the organisation was created on GitHub. |
| github_organisations | repos_public | integer | Number of public repositories on the snapshot date. |
| github_organisations | repos_private | integer | Number of private repositories on the snapshot date. A count only, private repositories are never named. |
| github_organisations | repos_archived | integer | Number of archived repositories on the snapshot date. NA for organisations whose commits are not counted. |
| github_organisations | repos_listed | integer | Number of public repositories of the organisation that are rows of github_repositories. |
| github_organisations | snapshot_date | Date | Date (UTC) on which the data was read from the GitHub API. |
| github_repositories | organisation | character | Login of the GitHub organisation that owns the repository. |
| github_repositories | repository | character | Name of the public repository. |
| github_repositories | created_date | Date | Date the repository was created. |
| github_repositories | pushed_date | Date | Date of the last push to the repository before the snapshot date. |
| github_repositories | is_archived | logical | TRUE when the repository is archived. |
| github_repositories | is_fork | logical | TRUE when the repository is a fork of another repository. |
| github_repositories | license | character | SPDX identifier of the licence that GitHub detects. NA when there is none or GitHub cannot name it. |
| github_repositories | primary_language | character | Main language of the repository as detected by GitHub. NA when there is none. |
| github_repositories | repository_type | character | Type of the repository, see github_repository_types for the rules. Levels in this table: data package, student project, hardware, manuscript, organisation profile, proposal or report, research project, software, teaching and training, template, website and communication, group management. |
| github_repositories | commits_total | integer | Number of commits on the default branch up to the last complete month before the snapshot date, made by people, without merge commits, commits by bots and automated commits. NA for forks. |
| github_repository_types | organisation | character | Login of the GitHub organisation. |
| github_repository_types | visibility | character | Visibility of the repositories on the snapshot date. Levels: public, private. |
| github_repository_types | repository_type | character | Type of the repositories, from rules on the name, the top level files, the topics, the main language and the purpose of the organisation. Levels: learner repository, organisation profile, data package, student project, manuscript, proposal or report, teaching and training, website and communication, template, group management, software, hardware, research project. |
| github_repository_types | created_year | integer | Year the repositories were created. |
| github_repository_types | repos | integer | Number of repositories. A count only, no repository is named. |
| github_commits | organisation | character | Login of the GitHub organisation. |
| github_commits | visibility | character | Visibility of the repositories on the snapshot date. Levels: public, private. |
| github_commits | month | Date | First day of the month (UTC) in which the commits were authored. |
| github_commits | commits | integer | Number of commits made by people on the default branches, without merge commits, commits by bots and automated commits. Forks are not counted. |
| github_commits | commits_bot | integer | Number of commits authored by bot accounts and by GitHub Actions. Not part of commits. |
| github_commits | commits_automated | integer | Number of commits pushed by a device or a script under the account of a person, such as sensor data on a schedule. Recognised by the first line of the message with the patterns in data-raw/github_automated_commits.csv. Not part of commits. |
| github_commits | commits_merge | integer | Number of merge commits (more than one parent) that are neither by bots nor automated. Not part of commits. |
| github_commits | commits_assisted | integer | Number of commits counted in commits whose message carries a trailer of a coding agent (Co-Authored-By for Claude or Copilot, Assisted-by, or the Claude Code line). A lower bound, since the trailer is optional. |
| github_commits | repos_active | integer | Number of repositories with at least one commit counted in commits in that month. |
| github_commits_by_type | organisation | character | Login of the GitHub organisation. |
| github_commits_by_type | visibility | character | Visibility of the repositories on the snapshot date. Levels: public, private. |
| github_commits_by_type | repository_type | character | Type of the repositories, see github_repository_types for the levels and the rules. |
| github_commits_by_type | month | Date | First day of the month (UTC) in which the commits were authored. |
| github_commits_by_type | commits | integer | Number of commits made by people on the default branches, without merge commits, commits by bots and automated commits. Forks are not counted. Adds up to commits in github_commits. |
| github_commits_by_type | commits_bot | integer | Number of commits authored by bot accounts and by GitHub Actions. Not part of commits. |
| github_commits_by_type | commits_automated | integer | Number of commits pushed by a device or a script under the account of a person. Not part of commits. |
| github_commits_by_type | commits_assisted | integer | Number of commits counted in commits whose message carries a trailer of a coding agent. A lower bound, since the trailer is optional. |
| github_commits_by_type | repos_active | integer | Number of repositories of that type with at least one commit by a person in that month. |
| proposals | proposal_id | character | Identifier of the proposal, numbered in the order of submission. Carries no name of a project or a person. |
| proposals | project_id | character | Identifier of the project. Proposals with the same project_id are requests for the same project to different funders or in different years. |
| proposals | status | character | Status of the proposal. Levels: accepted, rejected, submitted (no answer yet), withdrawn. |
| proposals | submitted_date | date | Date the proposal was submitted. Where only the month is known, the first day of the month. |
| proposals | submitted_year | integer | Year the proposal was submitted. |
| proposals | answer_date | date | Date of the answer of the funder. Where only the month is known, the first day of the month. NA when no answer was recorded. |
| proposals | days_to_answer | integer | Days between submission and answer. NA when no answer was recorded or when the recorded answer lies before the submission. |
| proposals | funder | character | Funder or funding programme the proposal was submitted to, with one spelling per funder. |
| proposals | snsf | logical | TRUE when the proposal went to a programme of the Swiss National Science Foundation. |
| proposals | budget | double | Requested budget in the currency of the proposal. |
| proposals | currency | character | Currency of the requested budget (ISO 4217 code). |
| proposals | rate_date | date | Date of the exchange rate used for budget_chf: 1 July of the year of submission, or the last banking day before it. NA for budgets in CHF. |
| proposals | budget_chf | double | Requested budget in Swiss francs, rounded to the franc. Converted with the reference rate of the European Central Bank on rate_date. NA when the budget or the currency is missing. |
| proposals | lead_data_steward | logical | TRUE when the data steward of the group led the proposal. The only information on a lead in the data. |
| proposals | co_lead_external | logical | TRUE when the proposal had a co-lead outside the group. |
| proposals | partner_organisation | logical | TRUE when the proposal named a partner organisation. |
| github_commits_by_person | person_rank | integer | Rank of the person by number of commits, 1 for the most commits. Stands in for the person; no login or name is kept. |
| github_commits_by_person | commits | integer | Commits by the person in the twelve months from first_month to last_month, counted as in github_commits (no bots, no automated pushes, no merge commits) and without commits in the training organisations. |
| github_commits_by_person | commits_assisted | integer | Number of these commits that carry an agent trailer. |
| github_commits_by_person | share_assisted | double | commits_assisted divided by commits. Empty for a person with 0 commits. |
| github_commits_by_person | workshop | character | Part in the workshops of the group in the twelve months: participant (has commits in a training organisation), trainer (ran the workshops) or none. |
| github_commits_by_person | first_month | date | First month of the twelve months counted. |
| github_commits_by_person | last_month | date | Last month of the twelve months counted. |
| github_commits_by_members | month | date | First day of the month. |
| github_commits_by_members | commits | integer | Commits by group members in the month, without commits in the training organisations. |
| github_commits_by_members | commits_assisted | integer | Number of these commits that carry an agent trailer. |
| github_commits_by_members | lookup_complete | logical | TRUE for the months in which every person was checked against the lookup of group members. |
| zenodo_records | record_id | character | Identifier of the record on Zenodo (latest version). |
| zenodo_records | doi | character | DOI of the latest version. |
| zenodo_records | title | character | Title of the record. |
| zenodo_records | publication_date | Date | Publication date of the latest version. |
| zenodo_records | resource_type | character | Type of the record on Zenodo, for example dataset, software, publication. |
| zenodo_records | openwashdata_community | logical | TRUE if the record is part of the openwashdata community on Zenodo. |
| zenodo_records | views | integer | Views of the record page, all versions. |
| zenodo_records | unique_views | integer | Unique views, all versions, as counted by Zenodo. |
| zenodo_records | downloads | integer | Downloads of files, all versions. |
| zenodo_records | unique_downloads | integer | Unique downloads, all versions, as counted by Zenodo. |
| zenodo_records | snapshot_date | Date | Date on which the counts were read. |

## Example

``` r

library(ghedata)

undergrad_students <- people |> 
  filter(b_m_student == "yes")
```

So far, GHE has supervised 167 projects of which 44 were done by BSc and
123 by MSc students.

``` r

undergrad_students |> 
  count(degree, year) |> 
  ggplot(aes(x = year, y = n, label = n, fill = degree, color = degree)) +
  geom_col(position = "dodge") +
  geom_text(position=position_dodge(width=0.9), 
            vjust=-0.5,
            show.legend = FALSE) +
  labs(x = "Year the work started",
       y = "Theses and projects",
       fill = "Degree",
       color = "Degree") +
  scale_fill_colorblind() +
  scale_color_colorblind() +
  theme_minimal() +
  theme(panel.grid = element_blank(),
        axis.text.y = element_blank())
```

![Bar chart of the number of theses and projects of BSc and MSc students
per year.](reference/figures/README-students-by-year-1.png)

## License

Data are available as
[CC-BY-4.0](https://github.com/Global-Health-Engineering/ghedata/blob/main/LICENSE.md).

## Citation

Please cite this package using:

``` r

citation("ghedata")
#> To cite package 'ghedata' in publications use:
#> 
#>   Schöbitz L, Walder C, Clavijo Daza A, Tilley E (2026). "ghedata: Data
#>   on the Work of the Global Health Engineering Group."
#>   <https://global-health-engineering.github.io/ghedata/>.
#> 
#> A BibTeX entry for LaTeX users is
#> 
#>   @Misc{schobitz_etall:2026,
#>     title = {ghedata: Data on the Work of the Global Health Engineering Group},
#>     author = {Lars Schöbitz and Colin Walder and Adriana {Clavijo Daza} and Elizabeth Tilley},
#>     year = {2026},
#>     url = {https://global-health-engineering.github.io/ghedata/},
#>     abstract = {Data that documents the work of the Global Health Engineering group at ETH Zurich since 2021: theses, projects and staff, computational competencies of the group, repositories and commits on GitHub, funding proposals, and records on Zenodo with their views and downloads.},
#>     keywords = {open data,global health,research group,research data management,data stewardship,GitHub,funding proposals,Switzerland},
#>     version = {0.0.0.9000},
#>   }
```

The website of the package is
<https://global-health-engineering.github.io/ghedata/>. A DOI follows
with the first release.
