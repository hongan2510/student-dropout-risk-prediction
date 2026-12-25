# Research Decision Log

All decisions below were made before any model results were seen.

| # | Decision | Reason |
|---|---|---|
| 1 | Use the UCI version (36 features) | Official source with DOI, license and data descriptor |
| 2 | Dropout = 1; Graduate and Enrolled = 0 | Matches the research goal of detecting recorded dropout |
| 3 | Exclude Debtor, Tuition fees and Scholarship | Recording time is not documented; temporal leakage risk |
| 4 | Exclude macroeconomic variables | Recording time is not documented; only 10 distinct combinations |
| 5 | Exclude second-semester variables | Outside the study scope |
| 6 | Keep outliers and zero values | Plausible values; no evidence of data errors |
| 7 | 80/20 split, stratified, seed 42 | Independent final test set with stable class ratios |
| 8 | Treat a semester grade of 0 as "no approved unit" | All 718 zero grades belong to students without approved units |
| 9 | Use Mann-Whitney U and chi-square tests with Holm correction | Skewed or discrete variables; 16 tests are run together |
| 10 | Merge categories with fewer than 30 students before testing | Avoids very small expected counts; rule does not use the target |