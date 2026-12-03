# AI safety fellowship research themes

Data and notebook for my LessWrong post, [AI Safety Research Landscape Through the Lens of Fellowships](https://www.lesswrong.com/posts/yyW9rifbXMe6BgkPi/ai-safety-research-landscape-through-the-lens-of-fellowships), on what AI safety fellowships offer their fellows. The public project and mentor-stream listings from four programs, **MATS, SPAR, Pivotal and AI Safety Camp** across cohorts 2021–2027, were collected and tagged with technical research themes by Claude Opus 5.5. The notebook looks at how those themes are spread across programs, mentors and years.

## Files

| File | What it is |
|---|---|
| `ai_safety_projects_claude_generated.csv` | Main dataset. Each row annotated by Claude Opus 5.5 with one or more of 28 technical themes plus a primary theme. |
| `ai_safety_projects_codex_generated.csv` | The same rows annotated independently by a second model (GPT 6.2 Sol), used to check agreement. |
| `fellowship_landscape_analysis.ipynb` | Produces every figure and number in the post. |

## Columns

| Column | Meaning |
|---|---|
| `row_id` | Row identifier, shared across both CSVs |
| `program`, `cohort`, `year` | Fellowship, cohort name and start year |
| `project_title` | Project or stream title |
| `title_is_inferred` | Whether the title was inferred rather than listed by the program |
| `mentors`, `mentor_affiliation` | Mentor names and affiliations as listed |
| `field_as_listed` | The program's own category, if it gave one |
| `description` | Project description from the listing |
| `source_url`, `accessed_date` | Where and when the listing was read |
| `themes` | All themes assigned to the row |
| `primary_theme` | Single best-fitting theme (Claude file only) |
| `theme_basis` | Short note on why the themes were assigned |
| `theme_source_url`, `theme_note` | Extra annotation notes (second-model file only) |

## Things to know before using the data

- **Rows aren't the same unit across programs.** A MATS row is a whole mentor stream; a SPAR row is one project, so SPAR makes up about half the rows. Section 3 of the notebook checks how much results depend on SPAR.
- **Filtering.** Governance and policy, biology, non-AI catastrophic risk and unclassifiable rows are dropped in the analysis, leaving 925 rows both models could classify.
- **Fractional counting.** A project with several themes has its weight of 1 split equally between them, so theme totals add up to the number of projects.
- **Agreement between annotators.** The two models shared at least one theme on 97.3% of rows (Cohen's κ = 0.77 pooled over row–theme decisions; mean Jaccard overlap 73.1%).
- **Thin early years.** 2021 and 2022 each have fewer than 40 classified rows, and some older cohorts only list mentor names.
- **Offers, not outcomes.** These are the projects programs advertised, not what fellows went on to produce.

## Running the notebook

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook fellowship_landscape_analysis.ipynb
```

The notebook covers coverage, theme prevalence, robustness to SPAR, theme mix by program, change over time, theme co-occurrence, cohort breadth, mentor affiliations, returning mentors, keyword trends, mentor depth per theme, and Claude–GPT agreement.

## Corrections

If I've missed or misread a cohort (especially if you run one of these programs), please open an issue or a pull request.
