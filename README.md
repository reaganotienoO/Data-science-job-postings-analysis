# Data Science Job Postings: Data Foundation (Week 1)

Load, join, validate, clean and explore 12,217 LinkedIn data-science job postings (Kaggle), then chart what the data shows.

**Notebook:** [Open in Google Colab](https://colab.research.google.com/drive/1tusC7V19k9r5XO91dnn7jPDOt_acQA12?usp=sharing)

## Key findings

- **Only 58% of postings are core data roles.** The scraper searched 711 different job positions, so the data also contains database administrators, data-centre technicians and medical lab scientists.
- **Analysts and engineers outnumber data scientists:** 2,180 Data/BI analyst, 1,898 data engineer and 921 data scientist postings.
- **The sample is US-heavy:** 84.3% of postings are in the US. California (1,307), Texas (871) and Virginia (690) lead.
- **Hiring skews senior.** Only 2.7% of titles signal a junior or entry-level role, and about half are Senior or above.
- **Python (38.9%) and SQL (37.0%) are the most requested skills.** Spark and AWS point to engineering roles, and data visualisation points to analyst roles.

## Dataset

Kaggle: https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills

| File | Content | Rows | Join key |
|---|---|---|---|
| `job_postings.csv` | title, company, location, level, type, dates | 12,217 | `job_link` |
| `job_skills.csv` | comma-separated skills per posting | 12,217 | `job_link` |
| `job_summary.csv` | full job description text | 12,217 | `job_link` |

The files are not stored in this repo because of their size (`job_summary.csv` is very large). Download them from Kaggle.

The join is a left join from postings with `validate="1:1"`. All 12,217 postings matched a summary, and 12,212 matched a skills list.

## How to run

**In Google Colab (how this project was built)**
1. Open the notebook link above.
2. Upload `job_postings.csv`, `job_skills.csv` and `job_summary.csv` to the Colab `/content/` folder.
3. Run all cells.

**Locally**
```bash
pip install pandas numpy matplotlib seaborn jupyterlab
jupyter lab notebooks/01_data_foundation.ipynb
```
Update the file paths in the loading cell to point to where you saved the three CSVs.

## Repository contents

- `notebooks/01_data_foundation.ipynb`: load and join, validation, cleaning with a decision log, 7 exploration questions, charts and an insight paragraph
- `figures/`: exported charts (role families, geography, seniority by role, top skills)
- `working_note.md`: Week 1 working note
- `README.md`: this file

## Data-quality summary

| Check | Result |
|---|---|
| Missing values | 5 postings with no skills (0.04%) and 1 with no location (0.008%) |
| Exact duplicates | None. Every `job_link` is unique |
| Near-duplicates | 1,368 rows (11.2%) share title, company and location; 752 are flagged as reposts (`is_repost`), not deleted |
| Date range | 12 to 17 January 2024 (6 days), so this is a snapshot and not a time series |
| Constant columns | 4 scraper-status columns dropped (one value in every row) |
| Low-signal columns | `job_level` has 2 values (89% "Mid senior"); `job_type` is 99.8% "Onsite" |

## Key cleaning decisions

Raw columns are never overwritten. Each step adds a new column, and every decision is logged in the notebook.

- **Titles:** `title_clean` lower-cases, removes bracketed text, cuts suffixes after " - ", " | " or " @", and expands "Sr" and "Jr". Unique titles fell from 6,484 to 5,120.
- **Role family:** `role_family` uses ordered regex rules (specific roles such as MLOps and ML are tested before generic ones). Unmatched titles are "Other" (42.2%).
- **Seniority:** `seniority_title` is derived from title keywords because the source `job_level` column has only two values. "Associate" is not treated as junior because it is ambiguous.
- **Locations:** `country`, `city`, `region` and `loc_granularity` are parsed from `job_location`. Six cross-border results, such as "Buffalo, NY" returned by a Canadian search, were reassigned to the US.
- **Skills:** `skills_list` splits the comma string, lower-cases, trims and de-duplicates within each posting, and merges a small alias list. Unique skill strings fell from 74,973 to 64,918.
- **Reposts:** kept and flagged, not removed.

## Limitations

- Six days of data means no time trends.
- Role family and seniority come from title rules, so some roles are misclassified.
- Skills are extracted automatically, so they show what postings mention, not what employers truly require.
- Some near-duplicate skills (for example "communication" and "communication skills") are still counted separately.

## Next steps

- Filter to core data roles and rerun the skills and seniority analysis.
- Merge near-duplicate skills.
- Use the job summary text to validate extracted skills.
- Test whether Virginia's high ranking comes from government and security-cleared roles.

## Author

Reagan Odhiambo Otieno, Data Analyst, Nairobi, Kenya
[Portfolio](https://reaganotienoo.github.io) · [LinkedIn](https://linkedin.com/in/reagan-odhiambo-otieno1)
