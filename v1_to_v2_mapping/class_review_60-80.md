# v1→v2 class mapping — F1 0.6–0.8 band (review)

4 v1 classs whose best-F1 v2 match is 0.6–0.8 (below the F1≥0.8 transfer threshold; F1 shown to 1 decimal so boundary values near 80% are unambiguous). 29 at F1≥0.8 are in `../curation_tables/annotation_transfer.tsv`; all 34 v1 classs in `class_map_full.csv`. `%whole v2` = overlap / entire v2 node incl. new (v2-only) cells.

| v1 class | → best v2 class | F1 | recall | precision | %whole v2 | shared |
|---|---|---|---|---|---|---|
| `CS20230722_CLAS_11` 11 CNU-HYa GABA | `CS20251031_CLAS_0011` 011 CNU-HYa GABA | 76.0% | 62.3% | 97.4% | 64.3% | 48,179 |
| `CS20230722_CLAS_12` 12 HY GABA | `CS20251031_CLAS_0012` 012 HY GABA | 75.6% | 61.0% | 99.5% | 63.4% | 53,594 |
| `CS20230722_CLAS_23` 23 P Glut | `CS20251031_CLAS_0024` 024 P-MB Glut | 75.5% | 69.3% | 82.9% | 53.1% | 17,233 |
| `CS20230722_CLAS_14` 14 HY Glut | `CS20251031_CLAS_0015` 015 HYp-MBav Glut | 63.1% | 49.9% | 85.8% | 44.0% | 32,805 |