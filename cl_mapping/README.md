# CL mapping transfer from WMB v1 (CCN20230722)

Cell Ontology (CL) terms transferred from Whole Mouse Brain taxonomy v1
(`brain-bican/whole_mouse_brain_taxonomy`) to this v2 consensus taxonomy by tracing
shared cells (same ABC `cell_label`s; 96.7% of v1 cells persist in v2).

**Criterion: F1 ≥ 0.8.** For each v1 node carrying a CL term, its cells are compared to
each same-level v2 node; F1 is the harmonic mean of recall (fraction of the v1 node's
shared cells in the v2 node) and precision (fraction of the v2 node's *v1-derived* cells
that come from this v1 node). The CL term transfers to the best-F1 v2 node when F1 ≥ 0.8.
This replaced the earlier recall-only ≥80% rule, which over-mapped small v1 types that
were absorbed into larger v2 nodes.

- `cl_transfer_applied.csv` — 108 CL terms written to `../curation_tables/annotation.tsv`
  (103 by F1 ≥ 0.8 + 5 manual `neuron` carry-overs, `basis` column). Includes F1, recall,
  precision and `pct_of_whole_v2` (share of the entire v2 node incl. new cells).
- `cl_transfer_review.csv` / `v1_specific_cl_transfer_report.md` — 12 v1 CL terms below the
  F1 threshold, for manual review (⚑ = spatially-defined term, unverifiable in v2).

Overlap measures transcriptomic co-membership only, not anatomy.
