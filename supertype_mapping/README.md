# Supertype-level v1→v2 mapping

Maps every Whole Mouse Brain taxonomy **v1** (CCN20230722) supertype to its best-matching
**v2** consensus supertype by shared-cell overlap (same ABC `cell_label`s; 96.7% of v1 cells
persist in v2). For each v1 supertype, overlap = the % of its shared cells falling in the single
best v2 supertype.

- **≥80%** → written to `../curation_tables/annotation_transfer.tsv` (751 supertypes).
- **60–80%** → `supertype_review_60-80.md` (231 supertypes) for manual review.
- **all 1,201** → `supertype_map_full.csv` (with band).
- `supertype_transfer_applied.csv` — the 751 transferred, for provenance.
