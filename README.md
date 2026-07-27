# Whole Mouse Brain Consensus taxonomy (CCN20251031)

Consensus taxonomy of the whole adult mouse brain.

## Taxonomy

| Field | Value |
| --- | --- |
| Taxonomy name | `20251030_BICCN-Adult_Mouse_WholeBrain_consensus` |
| AIT number | 33.0 |
| CCN accession | CCN202510310 |
| Repository accession | CCN20251031 (accession prefix `CS20251031`) |
| Source | [Whole Mouse Brain Consensus, Allen Brain Map](https://brain-map.org/our-research/cell-type-taxonomies/whole-mouse-brain-consensus) |
| ABC Atlas metadata | `s3://allen-brain-cell-atlas/metadata/Consensus-WMB-integrated-taxonomy/20251031/` |

Built from the Allen Brain Cell (ABC) Atlas `cluster_annotation_term_set.csv` and
`cluster_annotation_term.csv` via `cas-tools` (`abc2cas`). The hierarchy comprises
9 neighborhoods, 43 classes, 414 subclasses, 1,386 supertypes and 6,721 clusters
(8,595 cell sets across 6 labelsets, plus 22 neurotransmitter terms).

## Carried over from v1 (CCN20230722)

Annotations have been transferred from the v1 [Whole Mouse Brain taxonomy](https://github.com/brain-bican/whole_mouse_brain_taxonomy)
(CCN20230722) by tracing shared cells: v1 and v2 use the same ABC `cell_label`
identifiers, and 96.7% of v1 cells (3,910,448) persist in v2. Each v1 node is matched
to its best same-level v2 node by **F1** — the harmonic mean of recall (fraction of the
v1 node's shared cells in the v2 node) and precision (fraction of the v2 node's
*v1-derived* cells that come from that v1 node). F1 ≥ 0.8 is required to transfer. (This
replaced an earlier recall-only ≥80% rule, which over-mapped small v1 types absorbed into
larger v2 nodes; F1 yields near 1:1 mappings.)

**Cell Ontology (CL) mappings** — 108 CL terms in `curation_tables/annotation.tsv`
(`cell_ontology_term_id`): 103 transferred at F1 ≥ 0.8, plus 5 generic `neuron`
(CL:0000540) class terms kept as a manual curator decision (valid on any neuronal node
regardless of F1). Each carries a `rationale` naming the v1 source and its F1/recall/precision.

| level | CL mappings |
| --- | --- |
| class | 31 |
| subclass | 62 |
| supertype | 6 |
| cluster | 6 |
| neurotransmitter | 3 |

12 v1 CL terms fall below F1 ≥ 0.8 and remain for manual curation — see
[`cl_mapping/`](cl_mapping/) (`cl_transfer_applied.csv`, `cl_transfer_review.csv`,
`v1_specific_cl_transfer_report.md`).

**Node provenance (all levels)** — `curation_tables/annotation_transfer.tsv` records, for
each v2 node, the best-F1 v1 node at the same level where **F1 ≥ 0.8** (each with an
explanatory `comment` giving F1/recall/precision and the share of the whole v2 node):
**2,033** transfers — 29 class, 268 subclass, 596 supertype, 1,140 cluster. Nodes in the
F1 0.6–0.8 band and the full mapping of every v1 node (per level) are in
[`v1_to_v2_mapping/`](v1_to_v2_mapping/) for review.

> Transfers reflect transcriptomic cell-overlap only, not anatomical/spatial evidence.
> Specific CL terms that don't map cleanly (incl. spatially-defined types) are catalogued
> in [`cl_mapping/v1_specific_cl_transfer_report.md`](cl_mapping/v1_specific_cl_transfer_report.md).

## Stability reports

[`stability/`](stability/) scores how reproducible each v2 node is across the **two
independent atlases the consensus was built from** — the AIBS scRNA taxonomy (= v1) and the
Broad / Macosko lab snRNA atlas ([Langlieb et al. 2023](https://pubmed.ncbi.nlm.nih.gov/38092915/)).
Because the consensus was clustered *de novo* (scVI integration, not label transfer), agreement
is genuine cross-lab, cross-assay, cross-pipeline reproduction. Each node carries:

- `v1_f1` — reproduction of the AIBS/v1 partition (v1 → v2 F1);
- `macosko_frac` — fraction of the node contributed by independent Broad snRNA cells (how much
  independent data is available to test it);
- `broad_recall_loose` / `broad_f1_strict` — reproduction in the Broad atlas (loose containment
  and strict symmetric F1);
- `composite` — an aggregate score, and a `tier` (`A_triangulated` … `E_weak_v1`).

Files: [`stability/cluster_stability.tsv`](stability/cluster_stability.tsv) (native level — the
Broad annotation is cluster-only), with [`subclass_stability.tsv`](stability/subclass_stability.tsv)
and [`supertype_stability.tsv`](stability/supertype_stability.tsv) roll-ups. Of 6,721 clusters,
473 are triangulated (reproduced in both atlases). See
[`stability/README.md`](stability/README.md) for the composite formula, tier definitions, and the
important caveats (Broad data is downsampled, Broad is coarser and cluster-only, and v1↔v2 is not
fully independent). The Broad signals derive from an external Macosko download and are not
redistributed here.

> These reports are decision-support for what might merit promotion to the Cell Ontology; they
> measure reproducibility, not biological definability, and are not themselves CL assertions.

## Stable release versions

The latest version of the taxonomy can always be found at:

https://purl.brain-bican.org/taxonomy/CCN20251031/CCN20251031.json

You can view the taxonomy details in the online documentation by visiting [https://purl.brain-bican.org/taxonomy/CCN20251031](https://purl.brain-bican.org/taxonomy/CCN20251031)

## Curate taxonomy

Set up and manage your taxonomy in just two easy steps:

1. [Explore Your Taxonomy](#explore-taxonomy)
1. [Load Your Data](#load-your-data)


###  Explore Taxonomy

First, clone this repository. Then, execute `bash ./run.sh make serve`  in the root directory of the project to launch the online data editor. Start browsing your data at [http://localhost:3000/annotation](http://localhost:3000/annotation).

For complete instructions, check out the [quick start quide](https://brain-bican.github.io/taxonomy-development-tools/QuickStart/)

###  Load your data

To upload your data into the editor, please refer to the [curation guide](https://brain-bican.github.io/taxonomy-development-tools/Curation/)

_This repository is powered by the Taxonomy Development Tools. For more information, see the [Taxonomy Development Tools Documentation](https://brain-bican.github.io/taxonomy-development-tools/)_