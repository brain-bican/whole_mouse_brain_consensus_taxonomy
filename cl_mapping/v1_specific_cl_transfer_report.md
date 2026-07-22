# v1 specific CL mappings (subclass, supertype, cluster) and their v1→v2 transfer

The 82 Whole Mouse Brain v1 (CCN20230722) subclass/supertype/cluster nodes carrying a *specific* Cell Ontology term, and how their cells map to v2 by **shared-cell overlap** (same ABC `cell_label`s). `same-level` = % of the v1 node's shared cells in the single best v2 node at the same level.

> **Caveat on interpretation.** Overlap establishes *transcriptomic co-membership only* — which v2 cell set the same cells fall into. It says nothing about anatomy. v2 carries **no registered-spatial/CCF mapping** beyond what v1 provides, so CL terms defined on **location** (flagged **⚑ spatial** below) cannot be confirmed or refuted in v2 by this method, and v2 cluster *names* (e.g. `ZI_`, `GPi_`) are not location evidence.


## ⚠ Specific CL terms that do NOT map cleanly to v2 (<80% same-level) — flag for review (14)

### `CS20230722_SUPT_1182` 1182 NFOL NN_2 — CL:4072001 newly formed oligodendrocyte  _(supertype)_ **⚑ spatial**
- **same-level:** 74% → `CS20251031_SUPT_1347` 1347 Oligo_NN NFOL  ·  shared cells: 3119
- **best alt:** 100% → 039 OPC-Oligo _(class)_
- **v1 rationale:** Mapping of this cell set to a newly formed oligodendrocyte is supported by spatial transcriptomic evidence and specific expression of Tcf7l2, Klk6, Cemip2, Casr in the context of oligodendrocyte lineage cells.
- **DOIs:** https://doi.org/10.1126/science.aaf6463

### `CS20230722_SUPT_1183` 1183 MFOL NN_3 — CL:4072002 myelin-forming oligodendrocyte  _(supertype)_ **⚑ spatial**
- **same-level:** 50% → `CS20251031_SUPT_1346` 1346 Oligo_NN MOL  ·  shared cells: 7314
- **best alt:** 100% → 039 OPC-Oligo _(class)_
- **v1 rationale:** Mapping of this cell set to a myelin-forming oligodendrocyte is supported by spatial transcriptomic evidence and specific expression of Ctps, Cldn11 in the context of oligodendrocyte lineage cells.
- **DOIs:** https://doi.org/10.1126/science.aaf6463

### `CS20230722_SUBC_003` 003 L5/6 IT TPE-ENT Glut — CL:4023008 intratelencephalic-projecting glutamatergic cortical neuron  _(subclass)_
- **same-level:** 72% → `CS20251031_SUBC_0006` 006 L5/6-IT-TPE-ENT_Glut  ·  shared cells: 11455
- **best alt:** 100% → 001 IT-ET Glut _(class)_

### `CS20230722_SUBC_005` 005 L5 IT CTX Glut — CL:4030064 L5 intratelencephalic projecting glutamatergic neuron  _(subclass)_
- **same-level:** 72% → `CS20251031_SUBC_0004` 004 L5-IT-CTX_Glut  ·  shared cells: 63453
- **best alt:** 100% → Glut _(neurotransmitter)_

### `CS20230722_SUBC_019` 019 L2/3 IT PPP Glut — CL:4030059 L2/3 intratelencephalic projecting glutamatergic neuron  _(subclass)_
- **same-level:** 72% → `CS20251031_SUBC_0020` 020 L2/3-IT-PPP-an_Glut  ·  shared cells: 28002
- **best alt:** 100% → 001 IT-ET Glut _(class)_

### `CS20230722_SUBC_029` 029 L6b CTX Glut — CL:4023038 L6b glutamatergic cortical neuron  _(subclass)_
- **same-level:** 73% → `CS20251031_SUBC_0034` 034 L6b-CTX_Glut  ·  shared cells: 19371
- **best alt:** 100% → Glut _(neurotransmitter)_

### `CS20230722_SUBC_038` 038 DG-PIR Ex IMN — CL:4042028 immature neuron  _(subclass)_
- **same-level:** 64% → `CS20251031_SUBC_0044` 044 DG_Glut-IMN  ·  shared cells: 1997
- **best alt:** 100% → 004 DG-IMN Glut _(class)_

### `CS20230722_SUBC_332` 332 SMC NN — CL:0000359 vascular associated smooth muscle cell  _(subclass)_
- **same-level:** 80% → `CS20251031_SUBC_0406` 406 SMC_NN  ·  shared cells: 14227
- **best alt:** 100% → 041 Vascular _(class)_

### `CS20230722_SUBC_336` 336 Monocytes NN — CL:0000576 monocyte  _(subclass)_
- **same-level:** 88% → `CS20251031_SUBC_0411` 411 Neutrophils_NN  ·  shared cells: 26
- **best alt:** 100% → 042 Immune _(class)_

### `CS20230722_CLUS_1731` 1731 ZI Pax6 Gaba_3 — CL:0020003 internal globus pallidus core projecting neuron  _(cluster)_ **⚑ spatial**
- **same-level:** 69% → `CS20251031_CLUS_1952` 1952 ZI_Pax6:Pou6f2:Dlk1_Gaba 7  ·  shared cells: 35
- **best alt:** 94% → GABA _(neurotransmitter)_
- **v1 rationale:** Mapping to the general type GPi core (internal globus pallidus core projecting neuron) is based on location (soma in GPi, nested inside GPi shell neurons), prediced GABA neurotransmitter, Pvalb expression, and MapMyCells hierarchical annotation transfer mapping to primate GPi core (CS20250428_GROUP_…
- **DOIs:** https://doi.org/10.1016/j.neuron.2017.03.017

### `CS20230722_CLUS_5178` 5178 CB PLI Gly-Gaba_1 — CL:4042030 candelabrum cell  _(cluster)_ **⚑ spatial**
- **same-level:** 71% → `CS20251031_CLUS_6454` 6454 CB_PLI_Gly-Gaba 1  ·  shared cells: 3023
- **best alt:** 100% → 034 CB-DCO GABA _(class)_
- **v1 rationale:** Mapping of this cell type is supported by high group purity (94%), high target purity (95%), and consistent GABA neurotransmitter predictions and neurotransmitter agreement. Mapping of this cell type is corroborated by MAPMYCELLS-based bioinformatic analysis of Osorno et al., 2022 and its spatial lo…
- **DOIs:** https://10.5281/zenodo.17543831,https://doi.org/10.1038/s41593-022-01057-x,https://doi.org/10.1038/s41586-021-03220-z.

### `CS20230722_CLUS_5246` 5246 Tanycyte NN_2 — CL:4042017 alpha1-tanycyte  _(cluster)_
- **same-level:** 59% → `CS20251031_CLUS_6570` 6570 Tanycyte_NN 3  ·  shared cells: 93
- **best alt:** 100% → 037 Astro-Epen _(class)_

### `CS20230722_CLUS_5249` 5249 Tanycyte NN_2 — CL:4042019 beta1-tanycyte  _(cluster)_
- **same-level:** 62% → `CS20251031_CLUS_6575` 6575 Tanycyte_NN 4  ·  shared cells: 235
- **best alt:** 100% → NN _(neurotransmitter)_

### `CS20230722_CLUS_5250` 5250 Tanycyte NN_3 — CL:4042020 beta2-tanycyte  _(cluster)_
- **same-level:** 73% → `CS20251031_CLUS_6582` 6582 Tanycyte_NN 5  ·  shared cells: 41
- **best alt:** 100% → NN _(neurotransmitter)_


## Transferred cleanly — specific CL term written to v2 `annotation.tsv` (≥80%) (68)

| level | v1 node | CL term | → v2 node | overlap | ⚑ |
|---|---|---|---|---|---|
| supertype | `CS20230722_SUPT_1184` 1184 MOL NN_4 | CL:4072003 mature myelinating oligodendrocyte | `CS20251031_SUPT_1346` 1346 Oligo_NN MOL | 100% | ⚑ |
| supertype | `CS20230722_SUPT_1181` 1181 COP NN_1 | CL:4023059 committed oligodendrocyte precursor | `CS20251031_SUPT_1344` 1344 Oligo_NN COP | 99% | ⚑ |
| supertype | `CS20230722_SUPT_0504` 0504 GPi Tbr1 Cngb3 Gaba-Glut_1 | CL:0020004 internal globus pallidus shell projection neuron | `CS20251031_SUPT_0574` 0574 GPi_Tbr1:Cngb3_Gaba-Glut 1 | 98% | ⚑ |
| supertype | `CS20230722_SUPT_0259` 0259 PAL-STR Gaba-Chol_1 | CL:0008061 GABA-Chol neuron | `CS20251031_SUPT_0265` 0265 PAL-STR_Lhx8_Gaba-Chol 1 | 97% | ⚑ |
| supertype | `CS20230722_SUPT_1145` 1145 CB PLI Gly-Gaba_2 | CL:0011006 Lugaro cell | `CS20251031_SUPT_1285` 1285 CB_PLI_Gly-Gaba 2 | 95% | ⚑ |
| subclass | `CS20230722_SUBC_313` 313 CBX Purkinje Gaba | CL:0000121 Purkinje cell | `CS20251031_SUBC_0386` 386 CBX_Purkinje_Gaba | 100% |  |
| subclass | `CS20230722_SUBC_327` 327 Oligo NN | CL:0000128 oligodendrocyte | `CS20251031_SUBC_0401` 401 Oligo_NN | 100% |  |
| subclass | `CS20230722_SUBC_314` 314 CB Granule Glut | CL:0001031 cerebellar granule cell | `CS20251031_SUBC_0387` 387 CB_Granule_Glut | 100% | ⚑ |
| subclass | `CS20230722_SUBC_333` 333 Endo NN | CL:0000115 endothelial cell | `CS20251031_SUBC_0407` 407 Endo_NN | 100% |  |
| subclass | `CS20230722_SUBC_037` 037 DG Glut | CL:2000089 dentate gyrus granule cell | `CS20251031_SUBC_0043` 043 DG_Glut | 100% |  |
| subclass | `CS20230722_SUBC_328` 328 OEC NN | CL:0011028 olfactory ensheathing cell | `CS20251031_SUBC_0402` 402 OEC_NN | 100% |  |
| subclass | `CS20230722_SUBC_334` 334 Microglia NN | CL:0000129 microglial cell | `CS20251031_SUBC_0408` 408 Microglia_NN | 100% |  |
| subclass | `CS20230722_SUBC_025` 025 CA2-FC-IG Glut | CL:4023060 hippocampal CA1-3 neuron | `CS20251031_SUBC_0028` 028 CA2-FC-IG_Glut | 100% |  |
| subclass | `CS20230722_SUBC_036` 036 HPF CR Glut | CL:0000695 Cajal-Retzius cell | `CS20251031_SUBC_0042` 042 HPF_CR_Glut | 100% |  |
| subclass | `CS20230722_SUBC_317` 317 Astro-CB NN | CL:0002603 astrocyte of the cerebellum | `CS20251031_SUBC_0391` 391 Astro-CB_NN | 100% |  |
| subclass | `CS20230722_SUBC_330` 330 VLMC NN | CL:4023051 vascular leptomeningeal cell | `CS20251031_SUBC_0404` 404 VLMC_NN | 100% |  |
| subclass | `CS20230722_SUBC_335` 335 BAM NN | CL:4042003 border associated macrophage | `CS20251031_SUBC_0409` 409 BAM_NN | 100% |  |
| subclass | `CS20230722_SUBC_331` 331 Peri NN | CL:2000043 brain pericyte | `CS20251031_SUBC_0405` 405 Peri_NN | 99% |  |
| subclass | `CS20230722_SUBC_319` 319 Astro-TE NN | CL:0000127 astrocyte | `CS20251031_SUBC_0393` 393 Astro-TE_NN | 99% |  |
| subclass | `CS20230722_SUBC_018` 018 L2 IT PPP-APr Glut | CL:4030060 L2 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0019` 019 L2-IT-PPP-APr_Glut | 99% |  |
| subclass | `CS20230722_SUBC_316` 316 Bergmann NN | CL:0000644 Bergmann glial cell | `CS20251031_SUBC_0390` 390 Bergmann_NN | 99% |  |
| subclass | `CS20230722_SUBC_329` 329 ABC NN | CL:4023097 arachnoid barrier cell | `CS20251031_SUBC_0403` 403 ABC_NN | 99% |  |
| subclass | `CS20230722_SUBC_326` 326 OPC NN | CL:0002453 oligodendrocyte precursor cell | `CS20251031_SUBC_0400` 400 OPC_NN | 99% |  |
| subclass | `CS20230722_SUBC_312` 312 CBX MLI Cdh22 Gaba | CL:4042035 molecular layer interneuron | `CS20251031_SUBC_0383` 383 CBX_MLI:Cdh22_Gaba | 99% |  |
| subclass | `CS20230722_SUBC_322` 322 Tanycyte NN | CL:0002085 tanycyte | `CS20251031_SUBC_0396` 396 Tanycyte_NN | 99% |  |
| subclass | `CS20230722_SUBC_315` 315 DCO UBC Glut | CL:4023161 unipolar brush cell | `CS20251031_SUBC_0388` 388 DCO_UBC_Glut | 99% |  |
| subclass | `CS20230722_SUBC_311` 311 CBX MLI Megf11 Gaba | CL:4042035 molecular layer interneuron | `CS20251031_SUBC_0384` 384 CBX_MLI:Megf11_Gaba | 99% |  |
| subclass | `CS20230722_SUBC_060` 060 OT D3 Folh1 Gaba | CL:4030053 Islands of Calleja granule cell | `CS20251031_SUBC_0075` 075 OT_D3:Folh1_Gaba | 98% | ⚑ |
| subclass | `CS20230722_SUBC_016` 016 CA1-ProS Glut | CL:4023060 hippocampal CA1-3 neuron | `CS20251031_SUBC_0027` 027 CA1-ProS_Glut | 98% |  |
| subclass | `CS20230722_SUBC_049` 049 Lamp5 Gaba | CL:4023011 lamp5 GABAergic interneuron | `CS20251031_SUBC_0057` 057 Lamp5_Gaba | 98% |  |
| subclass | `CS20230722_SUBC_032` 032 L5 NP CTX Glut | CL:4030067 L5/6 near-projecting glutamatergic neuron | `CS20251031_SUBC_0037` 037 L5-NP-CTX_Glut | 98% |  |
| subclass | `CS20230722_SUBC_323` 323 Ependymal NN | CL:0000065 ependymal cell | `CS20251031_SUBC_0397` 397 Ependymal_NN | 98% |  |
| subclass | `CS20230722_SUBC_324` 324 Hypendymal NN | CL:4023181 hypendymal cell | `CS20251031_SUBC_0398` 398 Hypendymal_NN | 98% |  |
| subclass | `CS20230722_SUBC_061` 061 STR D1 Gaba | CL:4023026 direct pathway medium spiny neuron | `CS20251031_SUBC_0074` 074 STR_D1_Gaba | 98% |  |
| subclass | `CS20230722_SUBC_030` 030 L6 CT CTX Glut | CL:4023038 L6b glutamatergic cortical neuron | `CS20251031_SUBC_0035` 035 L6-CT-CTX_Glut | 98% |  |
| subclass | `CS20230722_SUBC_046` 046 Vip Gaba | CL:4023016 vip GABAergic interneuron | `CS20251031_SUBC_0054` 054 Vip_Gaba | 97% |  |
| subclass | `CS20230722_SUBC_325` 325 CHOR NN | CL:0000706 choroid plexus epithelial cell | `CS20251031_SUBC_0399` 399 CHOR_NN | 97% |  |
| subclass | `CS20230722_SUBC_338` 338 Lymphoid NN | CL:0000542 lymphocyte | `CS20251031_SUBC_0412` 412 Lymphoid_NN | 97% |  |
| subclass | `CS20230722_SUBC_094` 094 SCH Six6 Cdc14a Gaba | CL:4072019 SCN pacemaker neuron | `CS20251031_SUBC_0103` 103 SCH_Six6:Cdc14a_Gaba | 97% | ⚑ |
| subclass | `CS20230722_SUBC_045` 045 OB-STR-CTX Inh IMN | CL:4042028 immature neuron | `CS20251031_SUBC_0053` 053 OB-STR-CTX_Mex3a_Gaba-IMN | 97% |  |
| subclass | `CS20230722_SUBC_062` 062 STR D2 Gaba | CL:4023029 indirect pathway medium spiny neuron | `CS20251031_SUBC_0073` 073 STR_D2_Gaba | 97% |  |
| subclass | `CS20230722_SUBC_052` 052 Pvalb Gaba | CL:4023018 pvalb GABAergic interneuron | `CS20251031_SUBC_0060` 060 Pvalb_Gaba | 97% |  |
| subclass | `CS20230722_SUBC_051` 051 Pvalb chandelier Gaba | CL:4023036 chandelier pvalb GABAergic interneuron | `CS20251031_SUBC_0059` 059 Pvalb-chandelier_Gaba | 96% |  |
| subclass | `CS20230722_SUBC_337` 337 DC NN | CL:0000451 dendritic cell | `CS20251031_SUBC_0410` 410 DC_NN | 96% |  |
| subclass | `CS20230722_SUBC_053` 053 Sst Gaba | CL:4023017 sst GABAergic interneuron | `CS20251031_SUBC_0061` 061 Sst_Gaba | 96% |  |
| subclass | `CS20230722_SUBC_028` 028 L6b/CT ENT Glut | CL:4023038 L6b glutamatergic cortical neuron | `CS20251031_SUBC_0033` 033 L6b/CT-ENT_Glut | 96% |  |
| subclass | `CS20230722_SUBC_008` 008 L2/3 IT ENT Glut | CL:4030059 L2/3 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0014` 014 L3-IT-ENT_Glut | 95% |  |
| subclass | `CS20230722_SUBC_056` 056 Sst Chodl Gaba | CL:4023121 sst chodl GABAergic interneuron | `CS20251031_SUBC_0062` 062 Sst:Chodl_Gaba | 95% |  |
| subclass | `CS20230722_SUBC_050` 050 Lamp5 Lhx6 Gaba | CL:4042013 Lamp5 Lhx6 neuron | `CS20251031_SUBC_0058` 058 Lamp5-Lhx6_Gaba | 95% |  |
| subclass | `CS20230722_SUBC_009` 009 L2/3 IT PIR-ENTl Glut | CL:4030059 L2/3 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0011` 011 L2-IT-PIR-ENTl_Glut | 94% |  |
| subclass | `CS20230722_SUBC_020` 020 L2/3 IT RSP Glut | CL:4030059 L2/3 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0001` 001 L2/3-IT-RSP_Glut | 94% |  |
| subclass | `CS20230722_SUBC_309` 309 CB PLI Gly-Gaba | CL:4072102 Purkinje layer interneuron | `CS20251031_SUBC_0382` 382 CB_PLI_Gly-Gaba | 94% | ⚑ |
| subclass | `CS20230722_SUBC_320` 320 Astro-OLF NN | CL:0000127 astrocyte | `CS20251031_SUBC_0394` 394 Astro-OLF_NN | 94% |  |
| subclass | `CS20230722_SUBC_318` 318 Astro-NT NN | CL:0000127 astrocyte | `CS20251031_SUBC_0392` 392 Astro-NT_NN | 93% |  |
| subclass | `CS20230722_SUBC_004` 004 L6 IT CTX Glut | CL:4030065 L6 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0005` 005 L6-IT-CTX_Glut | 93% |  |
| subclass | `CS20230722_SUBC_010` 010 IT AON-TT-DP Glut | CL:4023008 intratelencephalic-projecting glutamatergic cortical neuron | `CS20251031_SUBC_0009` 009 IT-AON-TT-DP_Glut | 92% |  |
| subclass | `CS20230722_SUBC_017` 017 CA3 Glut | CL:4023060 hippocampal CA1-3 neuron | `CS20251031_SUBC_0029` 029 CA3_Glut | 92% |  |
| subclass | `CS20230722_SUBC_027` 027 L6b EPd Glut | CL:4023038 L6b glutamatergic cortical neuron | `CS20251031_SUBC_0032` 032 L6b-EPd_Glut | 91% |  |
| subclass | `CS20230722_SUBC_063` 063 STR D1 Sema5a Gaba | CL:4023026 direct pathway medium spiny neuron | `CS20251031_SUBC_0077` 077 STR_D1:Sema5a_Gaba | 89% |  |
| subclass | `CS20230722_SUBC_006` 006 L4/5 IT CTX Glut | CL:4030062 L4/5 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0003` 003 L4/5-IT-CTX_Glut | 89% |  |
| subclass | `CS20230722_SUBC_007` 007 L2/3 IT CTX Glut | CL:4030059 L2/3 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0002` 002 L2/3-IT-CTX_Glut | 89% |  |
| subclass | `CS20230722_SUBC_022` 022 L5 ET CTX Glut | CL:4023041 L5 extratelencephalic projecting glutamatergic cortical neuron | `CS20251031_SUBC_0023` 023 L5-ET-CTX_Glut | 89% |  |
| subclass | `CS20230722_SUBC_011` 011 L2 IT ENT-po Glut | CL:4030060 L2 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0012` 012 L2-IT-ENT-po_Glut | 87% |  |
| subclass | `CS20230722_SUBC_047` 047 Sncg Gaba | CL:4023015 sncg GABAergic interneuron | `CS20251031_SUBC_0055` 055 Sncg_Gaba | 86% |  |
| subclass | `CS20230722_SUBC_310` 310 CBX Golgi Gly-Gaba | CL:0000119 cerebellar Golgi cell | `CS20251031_SUBC_0385` 385 CBX_Golgi_Gly-Gaba | 84% |  |
| cluster | `CS20230722_CLUS_5243` 5243 Tanycyte NN_1 | CL:0008042 tanycyte of subfornical organ | `CS20251031_CLUS_6564` 6564 Tanycyte_NN 1 | 97% | ⚑ |
| cluster | `CS20230722_CLUS_5247` 5247 Tanycyte NN_2 | CL:4042018 alpha2-tanycyte | `CS20251031_CLUS_6571` 6571 Tanycyte_NN 3 | 91% |  |
| cluster | `CS20230722_CLUS_5245` 5245 Tanycyte NN_2 | CL:4042017 alpha1-tanycyte | `CS20251031_CLUS_6572` 6572 Tanycyte_NN 3 | 90% |  |