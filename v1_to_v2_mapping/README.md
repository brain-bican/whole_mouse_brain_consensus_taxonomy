# v1 → v2 node mapping (all levels)

Maps every Whole Mouse Brain taxonomy **v1** (CCN20230722) node to its best-matching
**v2** consensus node *at the same level*, by shared-cell **F1** (v1 and v2 share ABC
`cell_label`s; 96.7% of v1 cells persist in v2). For a v1 node A and v2 node B:
recall = |A∩B|/|A|, precision = |A∩B|/|B| (both over shared cells), F1 = harmonic mean.

- **F1 ≥ 0.8** → written to `../curation_tables/annotation_transfer.tsv` (2,033 mappings),
  each with F1/recall/precision and `%whole v2` in the `comment`.
- **F1 0.6–0.8** → `{level}_review_60-80.md` (per level) for manual review.
- **all v1 nodes** → `{level}_map_full.csv` (F1, recall, precision, overlap, `pct_of_whole_v2`).

| level | v1 nodes | F1 ≥ 0.8 (transferred) | F1 0.6–0.8 (review) | F1 < 0.6 / none |
| --- | --- | --- | --- | --- |
| class | 34 | 29 | 4 | 1 |
| subclass | 338 | 268 | 41 | 29 |
| supertype | 1,201 | 596 | 298 | 307 |
| cluster | 5,322 | 1,140 | 1,788 | 2,394 |

`pct_of_whole_v2` = overlap ÷ the entire v2 node cell set (**including new, v2-only cells**);
it is a descriptive "how much of this v2 node is inherited from this v1 node" measure, not a
mapping-quality score. F1 changed the transfer semantics from "where did A's cells go"
(recall-only, many-to-one) to "which v1 and v2 nodes are the same" (near 1:1).
