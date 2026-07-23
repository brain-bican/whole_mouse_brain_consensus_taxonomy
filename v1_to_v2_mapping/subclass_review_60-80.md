# v1→v2 subclass mapping — F1 0.6–0.8 band (review)

41 v1 subclasss whose best-F1 v2 match is 0.6–0.8 (below the F1≥0.8 transfer threshold; F1 shown to 1 decimal so boundary values near 80% are unambiguous). 268 at F1≥0.8 are in `../curation_tables/annotation_transfer.tsv`; all 338 v1 subclasss in `subclass_map_full.csv`. `%whole v2` = overlap / entire v2 node incl. new (v2-only) cells.

| v1 subclass | → best v2 subclass | F1 | recall | precision | %whole v2 | shared |
|---|---|---|---|---|---|---|
| `CS20230722_SUBC_202` 202 PRT Tcf7l2 Gaba | `CS20251031_SUBC_0223` 223 PRT_Tcf7l2:Nr4a2_Gaba | 79.7% | 78.0% | 81.5% | 38.3% | 4,325 |
| `CS20230722_SUBC_124` 124 MPN-MPO-PVpo Hmx2 Glut | `CS20251031_SUBC_0126` 126 MPN-MPO-PVpo_Hmx2:Lhx9_Glut | 79.5% | 66.4% | 99.0% | 99.0% | 3,023 |
| `CS20230722_SUBC_251` 251 NTS Dbh Glut | `CS20251031_SUBC_0277` 277 NTS_Dbh:Etv1_Glut-NE | 79.1% | 65.9% | 98.8% | 50.6% | 1,121 |
| `CS20230722_SUBC_122` 122 LHA-MEA Otp Glut | `CS20251031_SUBC_0139` 139 LHA-MEA_Otp:Sim1:Lhx2_Glut | 78.4% | 76.7% | 80.2% | 41.0% | 725 |
| `CS20230722_SUBC_104` 104 TU-ARH Otp Six6 Gaba | `CS20251031_SUBC_0119` 119 TU-ARH_Otp:Bsx_Gaba | 78.3% | 64.8% | 99.0% | 79.5% | 4,069 |
| `CS20230722_SUBC_029` 029 L6b CTX Glut | `CS20251031_SUBC_0034` 034 L6b-CTX_Glut | 78.2% | 72.6% | 84.6% | 64.8% | 14,067 |
| `CS20230722_SUBC_195` 195 SNr-VTA Pax5 Npas1 Gaba | `CS20251031_SUBC_0235` 235 SNr-VTA_Pax5:Npas1_Gaba | 77.7% | 97.0% | 64.8% | 16.1% | 710 |
| `CS20230722_SUBC_038` 038 DG-PIR Ex IMN | `CS20251031_SUBC_0044` 044 DG_Glut-IMN | 76.7% | 64.2% | 95.2% | 33.9% | 1,283 |
| `CS20230722_SUBC_336` 336 Monocytes NN | `CS20251031_SUBC_0411` 411 Neutrophils_NN | 76.7% | 88.5% | 67.7% | 17.7% | 23 |
| `CS20230722_SUBC_152` 152 RE-Xi Nox4 Glut | `CS20251031_SUBC_0183` 183 RE-Xi_Nox4_Glut | 76.0% | 63.7% | 94.3% | 36.2% | 3,638 |
| `CS20230722_SUBC_245` 245 SPVI-SPVC Tlx3 Ebf3 Glut | `CS20251031_SUBC_0284` 284 SPVI-SPVC_Tlx3:Bnc2_Glut | 72.8% | 58.5% | 96.6% | 36.9% | 1,711 |
| `CS20230722_SUBC_003` 003 L5/6 IT TPE-ENT Glut | `CS20251031_SUBC_0006` 006 L5/6-IT-TPE-ENT_Glut | 72.4% | 72.1% | 72.6% | 45.2% | 8,260 |
| `CS20230722_SUBC_089` 089 PVR Six3 Sox3 Gaba | `CS20251031_SUBC_0101` 101 PVR_Six3:Sox3_Gaba | 72.3% | 58.8% | 93.9% | 72.4% | 2,328 |
| `CS20230722_SUBC_072` 072 LSX Sall3 Lmo1 Gaba | `CS20251031_SUBC_0085` 085 LSX_Sall3:Lmo1_Gaba | 71.9% | 93.1% | 58.6% | 24.7% | 2,244 |
| `CS20230722_SUBC_096` 096 PVHd Gsc Gaba | `CS20251031_SUBC_0110` 110 PVHd_Gsc_Gaba | 71.7% | 91.7% | 58.9% | 46.8% | 199 |
| `CS20230722_SUBC_321` 321 Astroependymal NN | `CS20251031_SUBC_0395` 395 Astroependymal_NN | 71.5% | 64.0% | 80.9% | 48.7% | 776 |
| `CS20230722_SUBC_139` 139 PH-LHA Foxb1 Glut | `CS20251031_SUBC_0156` 156 PH-LHA_Foxb1:Onecut2_Glut | 71.0% | 57.9% | 91.8% | 74.3% | 1,998 |
| `CS20230722_SUBC_200` 200 PAG-ND-PCG Onecut1 Gaba | `CS20251031_SUBC_0241` 241 PAG-ND-PCG_Onecut1_Gaba | 69.6% | 59.2% | 84.5% | 37.2% | 983 |
| `CS20230722_SUBC_210` 210 PRT Mecom Gaba | `CS20251031_SUBC_0218` 218 PRT_Mecom_Gaba | 69.3% | 66.8% | 72.0% | 44.4% | 1,640 |
| `CS20230722_SUBC_150` 150 CM-IAD-CL-PCN Sema5b Glut | `CS20251031_SUBC_0180` 180 CM-IAD-CL-PCN_Sema5b_Glut | 69.1% | 78.3% | 61.9% | 28.4% | 10,491 |
| `CS20230722_SUBC_169` 169 PAG-SC Pou4f1 Zic1 Glut | `CS20251031_SUBC_0197` 197 SCm-MRN_Pou4f1:Meis2_Glut | 68.6% | 57.7% | 84.6% | 42.2% | 2,670 |
| `CS20230722_SUBC_156` 156 MB-ant-ve Dmrta2 Glut | `CS20251031_SUBC_0163` 163 MB-ant-ve_Dmrta2:Emx2_Glut | 68.3% | 64.6% | 72.5% | 13.0% | 359 |
| `CS20230722_SUBC_248` 248 MV-SPIV Zic4 Neurod2 Glut | `CS20251031_SUBC_0294` 294 MV-SPIV_Bnc2:Hoxc4_Glut | 68.1% | 53.3% | 94.1% | 42.9% | 1,035 |
| `CS20230722_SUBC_193` 193 MRN-PPN-CUN Pax8 Gaba | `CS20251031_SUBC_0325` 325 MRN-PPN-CUN_Otp:Pax8_Gaba | 68.1% | 88.0% | 55.5% | 46.5% | 790 |
| `CS20230722_SUBC_204` 204 SC Otx2 Gcnt4 Gaba | `CS20251031_SUBC_0234` 234 SCs_Otx2:Maf_Gaba | 68.0% | 99.1% | 51.8% | 32.6% | 1,012 |
| `CS20230722_SUBC_071` 071 LSX Prdm12 Zeb2 Gaba | `CS20251031_SUBC_0083` 083 LSX_Prdm12:Zeb2_Gaba | 67.8% | 61.0% | 76.3% | 33.2% | 3,783 |
| `CS20230722_SUBC_068` 068 LSX Otx2 Gaba | `CS20251031_SUBC_0087` 087 LSX_Otx2_Gaba | 67.7% | 58.5% | 80.2% | 52.1% | 2,434 |
| `CS20230722_SUBC_175` 175 SC Bnc2 Glut | `CS20251031_SUBC_0209` 209 SC_Bnc2:Zeb2_Glut | 67.1% | 80.3% | 57.7% | 19.6% | 1,173 |
| `CS20230722_SUBC_233` 233 NLL-SOC Spp1 Glut | `CS20251031_SUBC_0266` 266 SOC_Mafb:Irx2_Glut | 66.7% | 60.0% | 75.0% | 1.1% | 9 |
| `CS20230722_SUBC_196` 196 PAG-PPN Pax5 Sox21 Gaba | `CS20251031_SUBC_0236` 236 PAG-PPN_Pax5:Sox21_Gaba | 65.7% | 49.1% | 99.1% | 76.2% | 985 |
| `CS20230722_SUBC_159` 159 IF-RL-CLI-PAG Foxa1 Glut | `CS20251031_SUBC_0246` 246 SNc-VTA-RAmb_Foxa1_Gaba | 64.9% | 55.2% | 78.6% | 31.4% | 1,033 |
| `CS20230722_SUBC_005` 005 L5 IT CTX Glut | `CS20251031_SUBC_0004` 004 L5-IT-CTX_Glut | 64.1% | 72.4% | 57.4% | 35.9% | 45,950 |
| `CS20230722_SUBC_221` 221 LDT-PCG Vsx2 Lhx4 Glut | `CS20251031_SUBC_0258` 258 LDT-PCG_Vsx2:Sox1:Gpr101_Glut | 63.9% | 47.2% | 99.3% | 70.7% | 2,439 |
| `CS20230722_SUBC_269` 269 LDT Fgf7 Gaba | `CS20251031_SUBC_0238` 238 LDT_Pax5:Fgf7_Gaba | 63.9% | 98.8% | 47.2% | 46.0% | 505 |
| `CS20230722_SUBC_167` 167 PRC-PAG Tcf7l2 Irx2 Glut | `CS20251031_SUBC_0190` 190 APN-MRN_Tfap2d:Irx2_Glut | 63.7% | 88.2% | 49.9% | 26.5% | 4,249 |
| `CS20230722_SUBC_273` 273 PDTg-PCG Pax6 Gaba | `CS20251031_SUBC_0244` 244 PCG_Pax6:Nfix_Gaba | 63.1% | 54.5% | 75.1% | 57.6% | 1,664 |
| `CS20230722_SUBC_192` 192 PPN-CUN-PCG Otp En1 Gaba | `CS20251031_SUBC_0324` 324 PPN-CUN-PCG_Otp:Pax7:En1_Gaba | 62.1% | 51.3% | 78.7% | 26.6% | 656 |
| `CS20230722_SUBC_218` 218 PSV Lmx1a Trpv6 Glut | `CS20251031_SUBC_0268` 268 PSV_Neurod2:Pou3f1:Trpv6_Glut | 62.1% | 45.2% | 98.9% | 95.7% | 90 |
| `CS20230722_SUBC_078` 078 SI-MA-ACB Ebf1 Bnc2 Gaba | `CS20251031_SUBC_0081` 081 NDB-SI-ant_Pax6_Gaba | 61.4% | 95.2% | 45.3% | 38.2% | 1,489 |
| `CS20230722_SUBC_069` 069 LSX Nkx2-1 Gaba | `CS20251031_SUBC_0089` 089 LSX_Nkx2-1_Gaba | 60.9% | 54.1% | 69.7% | 42.9% | 4,078 |
| `CS20230722_SUBC_207` 207 SCs Dmbx1 Gaba | `CS20251031_SUBC_0233` 233 SCs_Dmbx1:Pax7_Gaba | 60.5% | 43.6% | 98.8% | 31.3% | 2,383 |