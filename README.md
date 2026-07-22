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
identifiers, and 96.7% of v1 cells (3,910,448) persist in v2. For each v1 node the
overlap is the percentage of its shared cells that fall in a single v2 node at the
same level.

**Cell Ontology (CL) mappings** — 102 CL terms in `curation_tables/annotation.tsv`
(`cell_ontology_term_id`), transferred where ≥80% of a v1 node's shared cells map to
one same-level v2 node (≥100 shared cells; conflicts resolved by cell support). Every
transferred term carries a `rationale` naming the v1 source node and the overlap %.

| level | CL mappings |
| --- | --- |
| class | 31 |
| subclass | 60 |
| supertype | 5 |
| cluster | 3 |
| neurotransmitter | 3 |

Two low-support terms (Purkinje cell, subfornical-organ tanycyte) and six generic
`neuron` (CL:0000540) class terms were added after manual review. 18 v1 CL terms
remain for manual curation — see [`cl_mapping/`](cl_mapping/) (`cl_transfer_applied.csv`,
`cl_transfer_review.csv`).

**Node provenance (all levels)** — `curation_tables/annotation_transfer.tsv` records, for
each v2 node, the best-matching v1 node at the same level where **≥80%** of the v1 node's
shared cells map across (each with an explanatory `comment`): **3,105** transfers —
28 class, 274 subclass, 751 supertype, 2,052 cluster — onto 2,817 distinct v2 nodes.
Nodes in the 60–80% band and the full mapping of every v1 node (per level) are in
[`v1_to_v2_mapping/`](v1_to_v2_mapping/) for review.

> Transfers reflect transcriptomic cell-overlap only, not anatomical/spatial evidence.
> Specific CL terms that don't map cleanly (incl. spatially-defined types) are catalogued
> in [`cl_mapping/v1_specific_cl_transfer_report.md`](cl_mapping/v1_specific_cl_transfer_report.md).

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