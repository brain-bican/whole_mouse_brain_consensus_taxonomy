# v1 → v2 node mapping (all levels)

Maps every Whole Mouse Brain taxonomy **v1** (CCN20230722) node to its best-matching
**v2** consensus node *at the same level*, by shared-cell overlap (v1 and v2 share ABC
`cell_label`s; 96.7% of v1 cells persist in v2). For each v1 node, overlap = the % of
its shared cells falling in the single best v2 node at that level.

- **≥80%** → written to `../curation_tables/annotation_transfer.tsv` (3,105 mappings),
  each with an explanatory `comment`.
- **60–80%** → `{level}_review_60-80.md` (per level) for manual review.
- **all v1 nodes** → `{level}_map_full.csv` (with overlap and best v2 target).

| level | v1 nodes | ≥80% (transferred) | 60–80% (review) | <60% |
| --- | --- | --- | --- | --- |
| class | 34 | 28 | 4 | 2 |
| subclass | 338 | 274 | 33 | 31 |
| supertype | 1,201 | 751 | 231 | 219 |
| cluster | 5,322 | 2,052 | 1,533 | 1,737 |

Overlap reflects transcriptomic co-membership only; it is not anatomical/spatial evidence.
Lower clean-transfer rates at finer levels (cluster) reflect v2 splitting/reorganising v1
types, and platform differences (v1 scRNA vs v2 snRNA) for some cell classes.
