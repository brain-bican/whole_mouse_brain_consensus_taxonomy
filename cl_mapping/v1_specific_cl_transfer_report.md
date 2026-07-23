# v1 CL terms NOT transferred under F1 ≥ 0.8 (review)

12 Whole Mouse Brain v1 (CCN20230722) nodes carry a specific Cell Ontology term whose best v2 match falls **below F1 = 0.8** (transcriptomic cell-overlap; F1 = harmonic mean of recall and precision, both over shared cells). ⚑ marks terms whose v1 rationale is location/spatial — v2 has no registered CCF, so these can't be confirmed there regardless of overlap.

| v1 node | CL term | best v2 (same level) | F1 | recall | precision | ⚑ |
|---|---|---|---|---|---|---|
| `CS20230722_CLUS_5246` _cluster_ | CL:4042017 alpha1-tanycyte | `CS20251031_CLUS_6570` 6570 Tanycyte_NN 3 | 48% | 59% | 40% |  |
| `CS20230722_CLUS_5249` _cluster_ | CL:4042019 beta1-tanycyte | `CS20251031_CLUS_6575` 6575 Tanycyte_NN 4 | 76% | 62% | 98% |  |
| `CS20230722_NEUR_Chol` _neurotransmitter_ | CL:0000108 cholinergic neuron | `CS20251031_NEUR_0005` Glut-Chol | 54% | 38% | 97% |  |
| `CS20230722_NEUR_Dopa` _neurotransmitter_ | CL:0000700 dopaminergic neuron | `CS20251031_NEUR_0008` Dopa | 38% | 23% | 97% |  |
| `CS20230722_NEUR_Nora` _neurotransmitter_ | CL:0008025 noradrenergic neuron | `CS20251031_NEUR_0010` Glut-GABA-Dopa | 6% | 6% | 7% |  |
| `CS20230722_NEUR_Sero` _neurotransmitter_ | CL:0000850 serotonergic neuron | `CS20251031_NEUR_0018` Glut-Sero | 59% | 43% | 96% |  |
| `CS20230722_SUBC_003` _subclass_ | CL:4023008 intratelencephalic-projecting glutamatergic cortical neuron | `CS20251031_SUBC_0006` 006 L5/6-IT-TPE-ENT_Glut | 72% | 72% | 73% |  |
| `CS20230722_SUBC_005` _subclass_ | CL:4030064 L5 intratelencephalic projecting glutamatergic neuron | `CS20251031_SUBC_0004` 004 L5-IT-CTX_Glut | 64% | 72% | 57% |  |
| `CS20230722_SUBC_029` _subclass_ | CL:4023038 L6b glutamatergic cortical neuron | `CS20251031_SUBC_0034` 034 L6b-CTX_Glut | 78% | 73% | 85% |  |
| `CS20230722_SUBC_038` _subclass_ | CL:4042028 immature neuron | `CS20251031_SUBC_0044` 044 DG_Glut-IMN | 77% | 64% | 95% |  |
| `CS20230722_SUBC_336` _subclass_ | CL:0000576 monocyte | `CS20251031_SUBC_0411` 411 Neutrophils_NN | 77% | 88% | 68% |  |
| `CS20230722_SUPT_1183` _supertype_ | CL:4072002 myelin-forming oligodendrocyte | `CS20251031_SUPT_1345` 1345 Oligo_NN MFOL | 63% | 48% | 89% | ⚑ |