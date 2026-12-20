# Bioconductor package submissions and review activity

Two Quarto documents that analyze package submissions to Bioconductor from GitHub issues. No data is stored in this repository. Running the documents downloads the data from the public GitHub API.

## Documents

| File | Question | Period |
|---|---|---|
| `submissions_analysis.qmd` | How do submissions, time in review, rounds and reviewer workload change over time? Covers the old repository `Bioconductor/Contributions` and the new one, `Bioconductor/BiocContributions`. | Last `YEARS_BACK` years (default 3) |
| `bioc_review_activity.qmd` | What does each reviewer do in a set period, and how often do review comments mention AI tools? | `start_date` to `end_date`, set in Settings |
| `codebook.csv` | What do reviews tell us about the experience of reviewers using AI tools | NA |

**Terms.** The *maintainer* is the person who submitted the package, which is the author of the GitHub issue. In `submissions_analysis.qmd`, a *reviewer* is a person assigned to the issue. In `bioc_review_activity.qmd`, a *reviewer* is anyone who comments on an issue and is not its maintainer or a bot, and the column `is_assigned` shows whether that person is an assignee of the issue. Reviews by people who are not assigned are informal reviews and are reported separately. Only the assignees at the time of the download are known, so someone unassigned later counts as not assigned.

## Requirements

- R 4.6 or later.
- `submissions_analysis.qmd`: dplyr, tidyr, purrr, stringr, lubridate, ggplot2, readr, tibble, gh.
- `bioc_review_activity.qmd`: httr2, dplyr, stringr, purrr, tibble, readr, knitr.
- A GitHub token in the environment variable `GITHUB_PAT` (no scopes needed for public repositories). Without a token GitHub allows only 60 requests per hour.

## How to run

Open a document in RStudio and run it chunk by chunk, or render it with Quarto. The first run downloads the data into `cache/`. Later runs reuse it.

`bioc_review_activity.qmd` has three stages:

1. **Build.** Downloads comments and labels them with rules in the code. Writes `output/reviews.csv`.
2. **Human review.** A person checks the labels in `ai_cues`, `comment_kind`, `round` and `round_label` and saves the corrected copy as `output/all_v1.csv`. This step is manual.
3. **Analysis.** Reads only the checked file and stops with a message if it is missing or has invalid values.

## Privacy

- Usernames are replaced by codes (`U001`, ...) in `submissions_analysis.qmd` and by pseudonyms (`R01`, ...) in `bioc_review_activity.qmd`. The files that link codes to usernames stay in `cache/` and `output/` and are not committed.
- `.gitignore` excludes `cache/`, `output/`, rendered HTML and spreadsheets, so downloaded data and comment text are not committed by accident.
- Names written inside comment text are not changed, so check any file before you share it.

## Limits

- An AI keyword in a comment (`ai_cues`) shows that the comment mentions AI, usually it is disclosure but it can also be the commenter discussing AI in general. It does not show that the reviewer used AI.
- Review rounds are not recorded by GitHub. They are inferred from the comment order, and the human review step exists to correct them.

## AI Acknowledgment

Code is agentically developed using Claude Sonnet 5.5.