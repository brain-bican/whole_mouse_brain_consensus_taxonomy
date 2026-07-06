# CL mapping transfer from WMB v1 (CCN20230722)

Cell Ontology (CL) terms were transferred from the Whole Mouse Brain taxonomy v1
(`brain-bican/whole_mouse_brain_taxonomy`, CCN20230722) to this v2 consensus taxonomy
by tracing shared cells. v1 and v2 use the same ABC `cell_label` identifiers; 96.7%
of v1 cells (3,910,448) persist in v2.

**Method:** a v1-cluster × v2-cluster co-occurrence matrix was built over the shared
cells. For each v1 node carrying a CL term, its cells' distribution over v2 nodes at
the same level was computed. A CL term was auto-transferred when **≥80%** of the v1
node's shared cells fall in a single v2 node at the same level (with **≥100** shared
cells; conflicts on a v2 node resolved in favour of the higher-support v1 term).

- `cl_transfer_applied.csv` — the 94 transfers written into `curation_tables/annotation.tsv`.
- `cl_transfer_review.csv` — 26 v1 CL nodes NOT auto-transferred (below 80% at same level,
  low support, or conflict-loser), with best-fit-across-levels diagnostics for manual curation.
