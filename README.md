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

> **Phase 1:** no Cell Ontology (CL) mappings — every `cell_ontology_term_id` is
> intentionally empty. CL terms will be pulled across from the v1 whole mouse brain
> taxonomy in a later phase.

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