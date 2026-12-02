# Changelog

## ghedata (development version)

- The package names its four authors and its funder, and carries a
  citation file, discovery keywords, and the place and period the data
  covers. The description says what the data contains
  ([\#20](https://github.com/Global-Health-Engineering/ghedata/issues/20)).
- `people` no longer holds thesis titles or an identifier. The titles
  are in the new table `outputs`, one row per thesis or project of a
  student, with no key between the two tables. `computational` holds
  counts per question and answer in place of one row per respondent, and
  `separate_delimited_column()` is removed. Six files that were not
  package data are removed
  ([\#22](https://github.com/Global-Health-Engineering/ghedata/issues/22)).
- The README gives an overview of all 12 tables with their dimensions
  and the full dictionary, every table has a usage example, and the
  website groups the tables by topic. The website is built by a workflow
  on every change
  ([\#24](https://github.com/Global-Health-Engineering/ghedata/issues/24)).
- The package is checked with R CMD check on every change, on macOS,
  Windows and Linux
  ([\#26](https://github.com/Global-Health-Engineering/ghedata/issues/26)).
- The GitHub tables include the organisation `ecotrace-dmrv`, with
  counts only because all of its repositories are private. The snapshot
  is of 1 December 2026 and holds the commits up to November 2026.
