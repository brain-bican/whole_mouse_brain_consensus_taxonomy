# Cross-taxonomy stability report

How reproducible is each v2 consensus node across the **independent atlases it was built
from**? The consensus (CCN20251031) integrates two independently-constructed whole-mouse-brain
taxonomies:

- **AIBS** — Allen Institute, ~4M **scRNA**, 5,322 clusters. This is v1 (`whole_mouse_brain_taxonomy`, CCN20230722).
- **Macosko / Broad** — Broad Institute Macosko lab, ~4.4M **snRNA**, ~5,000 clusters ([Langlieb et al. 2023, *Nature*](https://pubmed.ncbi.nlm.nih.gov/38092915/)).

Because ~97% of AIBS cells and the Broad nuclei carry stable ABC `cell_label`s, we can trace
each consensus node back to both source taxonomies **at the cell level** and ask whether the
same partition re-emerges. The consensus clustering was **de novo** (scVI integration +
re-clustering), so agreement is genuine cross-pipeline reproduction, not label transfer.

## The signals (per consensus node)

All overlaps use shared cells; F1 = harmonic mean of recall and precision.

| signal | meaning |
| --- | --- |
| **`v1_f1`** | v1→v2 stability. F1 of the best-matching AIBS/v1 node (best reciprocal match). ≥0.8 = the AIBS partition re-formed in v2. |
| **`macosko_frac`** | fraction of the node's cells that are Broad snRNA (no v1 origin). High = the type was re-tested with independent-assay, independent-lab data — so a clean `v1_f1` here means more than for an all-scRNA node. |
| **`broad_recall_loose`** | Macosko→v2 stability, **loose**: fraction of the node's Broad cells that fall in a single Broad cluster (containment). |
| **`broad_f1_strict`** | Macosko→v2 stability, **strict / symmetric**: F1 against the best Broad cluster. |
| **`composite`** | aggregate score, see below. |
| **`tier`** | categorical summary, see below. |

## Composite score

```
w         = min(1, broad_tested_cells / 50)          # 0 if the node has too few Broad cells to test
broad_ev  = 0.7 * broad_recall_loose + 0.3 * broad_f1_strict
composite = (v1_f1 + w * broad_ev) / (1 + w)
```

- If a node has **no/too few Broad cells** (`w=0`) the composite falls back to `v1_f1` — it is
  judged on the AIBS evidence alone, **not penalised** for lacking snRNA coverage.
- If Broad-testable, the composite blends AIBS reproduction with independent Broad reproduction
  (loose weighted over strict, because the Broad download is downsampled — see caveats).

**Read `composite` together with `tier` and `broad_tested_cells`.** A high composite can mean
either "triangulated across both atlases" *or* "v1-clean but never tested against Broad" — the
`tier` column disambiguates.

## Tiers (clusters)

| tier | definition | n |
| --- | --- | --- |
| `A_triangulated` | v1_f1≥0.8 **and** Broad recall≥0.8 **and** Broad strict F1≥0.8 | 282 |
| `A_triangulated_loose` | v1_f1≥0.8 and Broad recall≥0.8 (strict <0.8) | 191 |
| `B_partial_broad` | v1_f1≥0.8, Broad recall 0.5–0.8 | 226 |
| `C_v1_only_untestable` | v1_f1≥0.8 but <20 Broad cells (can't test — usually scRNA-dominant types) | 362 |
| `D_broad_discordant` | v1_f1≥0.8 but Broad recall <0.5 — **flag**: AIBS-stable, Broad places it elsewhere | 79 |
| `E_weak_v1` | v1_f1<0.8 — no clean single-v1-cluster match (v2 refined/split most clusters beyond v1) | 5,581 |

Of the 1,140 clusters that cleanly reproduce a v1 cluster, **473 (41%) triangulate** (also
reproduced in Broad), 362 couldn't be tested (thin snRNA), 79 are discordant.

## Files

- `cluster_stability.tsv` — per consensus cluster, all signals + composite + tier (native level; Broad is cluster-only).
- `supertype_stability.tsv`, `subclass_stability.tsv` — roll-ups. `v1_f1` / `macosko_frac` are
  computed directly at that level; the Broad signal is aggregated from the node's clusters
  (`frac_clusters_broad_confirmed`, `frac_clusters_triangulated`), since Broad has no
  subclass/supertype hierarchy.

## Caveats (important)

1. **Broad data is downsampled.** The available Broad file (`downsampled_uniformly_2k_removed`)
   caps each Broad cluster at ~2,000 cells and covers ~1.06M of ~4.4M nuclei (873k joined to the
   consensus). This distorts **precision**, so `broad_f1_strict` is a conservative *floor*;
   `broad_recall_loose` (containment) is the more reliable Broad signal and is weighted higher.
2. **Granularity mismatch.** Broad (~5,000 clusters) is coarser than v2 (6,721), so a v2 cluster
   is often *contained in* a larger Broad cluster — symmetric F1 penalises this; containment does not.
3. **Cluster-level only for Broad.** The Broad release annotates clusters, no subclass/supertype.
   Subclass/supertype Broad support is therefore an aggregate of constituent clusters, not a
   native same-level match.
4. **v1↔v2 is not fully independent.** ~97% of v1 cells are literally reused in v2, and v2 kept
   the same AIBS clustering *strategy* (with original clusters used for subsampling during
   integration). So `v1_f1` reflects re-derivation under a larger, integrated context — real, but
   weaker than the Broad comparison, which is a different lab, assay, and clustering pipeline.
5. **Untestable ≠ unstable.** `C_v1_only_untestable` nodes lack snRNA coverage (e.g. types
   under-sampled by snRNA); absence of a Broad test is not evidence against them.
6. **Not reproducible from this repo alone.** The Broad signals require the external Macosko
   download (Broad Single Cell Portal, `downsampled_uniformly_2k_removed.METADATA.csv.gz`), which
   is not redistributed here. The v1 signals derive from the public ABC atlas + v1 repo.

*Provenance: v1↔v2 from ABC `cell_metadata` / consensus `cell_to_cluster_membership`; Broad from
the Macosko SCP metadata, joined on `cell_label` = `{BICCN_library}_{barcode}` (exact match).*
