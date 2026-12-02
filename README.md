# Length of Stay and Mental Health in International Students

**Summary:** Among international students with a stay of 1 to 4 years (the only groups with 14 or more students), average depression scores were higher at 2 to 4 years than at 1 year, and acculturative stress scores also rose. Social connectedness stayed roughly flat before dipping slightly at 4 years. Stays of 5+ years had only 1 to 3 students each, so no conclusions can be drawn about them.

## Question
Is length of stay associated with mental health outcomes in international students?

## Data
Student mental health dataset from a DataCamp project (`students` table, PostgreSQL).

## Approach
- Filtered to international students only
- Grouped students by length of stay (years)
- Calculated, for each group, the number of students and the average score on three measures:
  - `average_phq`: depression score (PHQ-9; higher = more depressive symptoms)
  - `average_scs`: social connectedness score (SCS; higher = more connected)
  - `average_as`: acculturative stress score (higher = more stress)

The query is in [`length_of_stay_analysis.sql`](length_of_stay_analysis.sql).

## Results
Full results table: [results_by_length_of_stay.csv](results_by_length_of_stay.csv)

Rows for stays of 5+ years are based on 1 to 3 students and should not be interpreted.

## Limitations
- Very small groups at longer stays make those averages unreliable.
- Results are descriptive averages only. No statistical test was run, so differences could be due to chance.
- Cross-sectional data shows association, not cause.
- Students with longer stays may differ in other ways (e.g. course level, age), which could affect the scores.

## Next steps
- Repeat the analysis excluding groups with fewer than 10 students (`HAVING COUNT(*) >= 10`)
- Test whether differences between groups are statistically significant (planned in R)
