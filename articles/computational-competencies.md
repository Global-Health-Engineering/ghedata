# Computational competencies

``` r

library(ghedata)
library(dplyr)
library(ggplot2)
```

In June 2025 the members of the group answered a survey on their
computational competencies. The table `computational` holds the answers
as counts: one row per question and answer, with the number of
respondents who gave it. It holds no row per respondent, so the answers
to two questions cannot be combined.

16 people answered the survey.

## Experience with Git and GitHub

``` r

computational |>
  filter(question %in% c("experience_git", "experience_github")) |>
  select(question, answer, n) |>
  knitr::kable()
```

| question | answer | n |
|:---|:---|---:|
| experience_git | I have used Git occasionally for basic tasks (e.g., cloning a repository, making commits). | 8 |
| experience_git | I have used Git extensively for collaborative development, including advanced workflows (e.g., pull requests, rebasing, resolving complex merge conflicts). | 4 |
| experience_git | I have used Git regularly for my own projects, including branching and resolving conflicts. | 3 |
| experience_git | I have never used Git. | 1 |
| experience_github | I have used GitHub occasionally to view or download code repositories. | 7 |
| experience_github | I have used GitHub extensively for collaborative development, including advanced features (e.g., pull requests, code reviews, managing projects, GitHub Actions). | 5 |
| experience_github | I have used GitHub regularly to manage my own repositories (e.g., pushing code, managing issues, using README files). | 4 |

## Tools used

Three questions allowed several picks. Their rows count the respondents
per pick and do not add up to the number of respondents.

``` r

computational |>
  filter(question == "ides_used") |>
  ggplot(aes(x = n, y = reorder(answer, n))) +
  geom_col() +
  labs(x = "Respondents", y = NULL, title = "Development environments used") +
  theme_minimal()
```

![Bar chart of the development environments the respondents have used,
by number of
respondents.](computational-competencies_files/figure-html/unnamed-chunk-3-1.png)

``` r

computational |>
  filter(question == "llm_tools_used") |>
  ggplot(aes(x = n, y = reorder(answer, n))) +
  geom_col() +
  labs(x = "Respondents", y = NULL, title = "AI tools used") +
  theme_minimal()
```

![Bar chart of the AI tools the respondents have used, by number of
respondents.](computational-competencies_files/figure-html/unnamed-chunk-4-1.png)

``` r

computational |>
  filter(question == "other_languages") |>
  select(language = answer, respondents = n) |>
  knitr::kable()
```

| language          | respondents |
|:------------------|------------:|
| C++               |           5 |
| C                 |           4 |
| Matlab            |           4 |
| STATA             |           4 |
| CSS               |           3 |
| Java              |           3 |
| JavaScript        |           3 |
| Bash              |           2 |
| None of the above |           2 |
| C#                |           1 |
| Dart (Flutter)    |           1 |
| Go (Golang)       |           1 |
| Haskell           |           1 |
| Julia             |           1 |
| MAXQDA            |           1 |
| NVivo             |           1 |
| Python            |           1 |
| R                 |           1 |
| Ruby              |           1 |
| SAS               |           1 |
| SPSS              |           1 |
| SQL               |           1 |
