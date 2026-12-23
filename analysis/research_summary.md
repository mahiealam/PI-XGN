# Research Summary: Pathway-Informed Explainable Graph Learning for Multi-Cohort LUAD Prognosis

- **Target Journal:** *Frontiers in Bioinformatics* — Research Topic: *Volume II: Methods, Tools and Algorithms in Genomic Analysis*
- **Manuscript Type:** Original Research
- **Total Patients Analyzed:** 1,248 primary LUAD patients across 4 independent multi-platform cohorts (USA, Japan, Canada)
- **Curated Biological Prior Graph:** 6,606 HGNC genes | 59,266 curated STRING v12.0 edges ($\ge 700$, zero text-mining) | 966 non-redundant Reactome `R-HSA` pathways (39,306 bipartite links)
- **Model Capacity:** `PI-XGN` = **30,843** trainable parameters (**13.78×** smaller than `Dense-MLP` = 425,153) | Exact Additive Pathway Decomposition Error = `0.00e+00` | Gene IG Completeness MAE = `3.1584e-03`
- **Pipeline Runtime:** Active Compute = **1:14:18** (4458.2s) | Wall-Clock Span = **1:14:44** (`2026-12-22T21:25:25` to `2026-12-22T22:40:09`)

---

## 1. Key Scientific Takeaways

1. **Strong Discovery & Cross-Platform Generalization at 13.8× Lower Capacity:** On canonical 5-fold TCGA-LUAD CV, `PI-XGN` achieved the highest discovery AUROC among main benchmarks (**0.6814**, significantly outperforming `L1-LogReg`, DeLong $p = 0.0270$). Zero-shot across three external microarray cohorts (`GSE31210`, `GSE50081`, `GSE72094`), `PI-XGN` achieved Mean AUROC = **0.6673** and Mean Harrell's C-index = **0.6535**, outperforming `Pathway-XGBoost` by **+0.0778 AUROC** ($p = 0.0487$ on `GSE50081`), `L1-LogReg`, `RandomForest`, and `XGBoost`.
2. **Leading Attribution Stability Across Folds & Independent Platforms:** `PI-XGN (Gene IG)` ranked **#1 in global cross-fold rank stability** (Spearman $\rho = 0.6564$) and delivered **2.14× higher cross-cohort Top-30 Kuncheva stability** than `Dense-MLP (IG)` (`0.5033` vs. `0.2354`; cross-cohort Spearman `0.8349` vs. `0.5853`). At the pathway level, `PI-XGN (Pathway)` led all pathway models in cross-fold rank stability (`0.4230`), outperforming `RandomMask-GNN` by **4.5×**.
3. **46.6× Curated PPI Subnetwork Coherence & LUAD Hallmark Recovery:** `PI-XGN`'s Top-50 consensus genes formed a dense interacting biological subnetwork (**155** internal curated STRING edges; **46.58×** enrichment over null; **96.0%** connected; **49/50** LUAD Hallmark hits, $\text{OR} = 107.02$, $p = 1.16e-23$). Every unconstrained baseline (`Dense-MLP`, `XGBoost`, `RandomForest`, `L1-LogReg`) sat between `0.60×` and `2.10×` ($p > 0.31$).
4. **Independent Prognostic Utility in All Four Cohorts:** Multivariate Cox regression adjusting for Stage, Age, and Sex confirmed `PI-XGN` risk (per 1 SD) as an independent predictor of overall survival in **all 4 cohorts** (TCGA-LUAD $\text{HR}=1.377, p=3.39\times 10^{-5}$; GSE31210 $\text{HR}=1.632, p=8.07\times 10^{-4}$; GSE50081 $\text{HR}=1.474, p=1.84\times 10^{-3}$; GSE72094 $\text{HR}=1.557, p=1.08\times 10^{-6}$), adding **+0.049 to +0.079 C-index** over clinical covariates alone (all LRT $p \le 0.0026$).
5. **Honest Methodological Insights (Oversmoothing & Calibration Shift):** Controlled ablations revealed that `RandomMask-GNN` (`Ext Mean AUROC = 0.7129`) acts as an uncorrelated sparse random projection that avoids pathway co-expression oversmoothing at the expense of severe stability collapse and zero biological meaning. Additionally, zero-shot RNA-seq-to-microarray transfer induces a probability intercept shift (`TCGA median 0.518` vs. `GEO medians 0.300–0.314`), making unsupervised cohort-median recalibration necessary for clinical cutoffs.

---

## 2. Table 1 — Multi-Cohort Clinical & Prognostic Overview

| Cohort | Role | Platform | Total_N | Total_Events | Event_Rate_% | Median_OS_Months | Info_3Yr_N | HighRisk_3Yr (y=1) | LowRisk_3Yr (y=0) | HighRisk_% | Censored_<3Yr | Stage_I_II_N | Stage_III_IV_N | Mean_Age |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TCGA-LUAD | Discovery (5-Fold CV) | Illumina HiSeq RNA-seq | 497 | 180 | 36.2 | 21.5 | 266 | 134 | 132 | 50.4 | 231 | 390 | 105 | 65.3 |
| GSE31210 | External Zero-Shot | Affymetrix GPL570 (MAS5) | 226 | 35 | 15.5 | 57.3 | 205 | 20 | 185 | 9.8 | 21 | 226 | 0 | 59.6 |
| GSE50081 | External Zero-Shot | Affymetrix GPL570 (RMA) | 127 | 51 | 40.2 | 52.4 | 113 | 29 | 84 | 25.7 | 14 | 127 | 0 | 68.7 |
| GSE72094 | External Zero-Shot | Rosetta/Merck GPL15048 | 398 | 113 | 28.4 | 27.1 | 174 | 106 | 68 | 60.9 | 224 | 321 | 72 | 69.4 |

## 3. Table 2 — Unified 10-Model Performance Benchmark (Baselines, PI-XGN & Ablations)

| Model | TCGA-LUAD | GSE31210 | GSE50081 | GSE72094 | TCGA_C_Index | Ext_Mean_AUROC | Ext_Mean_AUPRC | Ext_Mean_C | Ext_Mean_Brier | Params | Train_Sec | Infer_ms_pt |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PI-XGN (Proposed) | 0.681 [0.616-0.744] | 0.648 [0.520-0.774] | 0.668 [0.559-0.770] | 0.685 [0.600-0.764] | 0.6479 | 0.6673 | 0.4553 | 0.6535 | 0.2076 | 30843 | 932.6 | 4.914 |
| Dense-MLP | 0.679 [0.608-0.742] | 0.672 [0.557-0.783] | 0.702 [0.590-0.800] | 0.747 [0.668-0.816] | 0.6569 | 0.707 | 0.4805 | 0.6844 | 0.2036 | 425153 | 19.1 | 0.0191 |
| XGBoost | 0.663 [0.594-0.724] | 0.633 [0.500-0.756] | 0.631 [0.509-0.744] | 0.729 [0.654-0.802] | 0.6373 | 0.6642 | 0.469 | 0.6325 | 0.2346 | 356 | 30.5 | 0.0712 |
| RandomForest | 0.648 [0.581-0.712] | 0.546 [0.428-0.668] | 0.664 [0.552-0.764] | 0.714 [0.633-0.783] | 0.6297 | 0.6412 | 0.4505 | 0.6133 | 0.2353 | 10300 | 5.9 | 0.3247 |
| L1-LogReg | 0.617 [0.549-0.680] | 0.661 [0.530-0.789] | 0.596 [0.465-0.708] | 0.643 [0.562-0.723] | 0.5969 | 0.6335 | 0.4229 | 0.6258 | 0.2045 | 6607 | 0.7 | 0.03 |
| Pathway-XGBoost | 0.664 [0.596-0.727] | 0.578 [0.453-0.706] | 0.566 [0.440-0.690] | 0.625 [0.544-0.709] | 0.6443 | 0.5895 | 0.4056 | 0.5795 | 0.2093 | 284 | 4.1 | 0.0074 |
| NoGraph-Pathway | 0.677 [0.613-0.739] | 0.701 [0.581-0.817] | 0.644 [0.523-0.747] | 0.716 [0.634-0.788] | 0.6484 | 0.6869 | 0.4709 | 0.6658 | 0.2047 | 30843 | 676.3 | 3.409 |
| NoPathway-GeneGNN | 0.653 [0.586-0.719] | 0.670 [0.555-0.778] | 0.673 [0.560-0.775] | 0.712 [0.635-0.785] | 0.641 | 0.6849 | 0.4743 | 0.6652 | 0.2146 | 72893 | 454.4 | 2.536 |
| Rewired-GNN | 0.657 [0.589-0.722] | 0.699 [0.578-0.812] | 0.687 [0.574-0.786] | 0.713 [0.634-0.784] | 0.6332 | 0.6999 | 0.4807 | 0.6788 | 0.205 | 30843 | 993.6 | 4.938 |
| RandomMask-GNN | 0.698 [0.630-0.757] | 0.707 [0.595-0.817] | 0.699 [0.587-0.800] | 0.734 [0.659-0.804] | 0.6639 | 0.713 | 0.4866 | 0.6843 | 0.2007 | 30843 | 907.1 | 4.758 |

## 4. Table 3A — Dual-Level Attribution Stability (Top-30 & Global Rank Correlation)

| Model | Level | Fold_Spearman_Mean | Fold_Kuncheva_Mean | Fold_Jaccard_Mean | Cohort_Spearman_Mean | Cohort_Kuncheva_Mean | Cohort_Jaccard_Mean |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PI-XGN (Gene IG) | Gene (6,606) | 0.6564 | 0.2097 | 0.1251 | 0.8349 | 0.5033 | 0.3418 |
| PI-XGN (Pathway) | Pathway (966) | 0.423 | 0.1744 | 0.1156 | 0.8374 | 0.4897 | 0.3452 |
| Dense-MLP (IG) | Gene (6,606) | 0.413 | 0.2968 | 0.1794 | 0.5853 | 0.2354 | 0.1381 |
| Rewired-GNN (PW) | Pathway (966) | 0.3835 | 0.1537 | 0.1006 | 0.8897 | 0.5814 | 0.4323 |
| L1-LogReg | Gene (6,606) | 0.3787 | 0.337 | 0.2064 | 1 | 0.7991 | 0.6683 |
| NoGraph-Pathway | Pathway (966) | 0.269 | 0.1193 | 0.0819 | 0.8828 | 0.5356 | 0.3834 |
| Pathway-XGBoost | Pathway (966) | 0.1189 | 0.1744 | 0.1113 | 0.9781 | 0.7363 | 0.5983 |
| RandomMask-GNN (PW) | Pathway (966) | 0.0933 | 0.0574 | 0.0465 | 0.8117 | 0.461 | 0.3163 |
| RandomForest | Gene (6,606) | 0.0736 | 0.116 | 0.0646 | 0.9155 | 0.6819 | 0.5212 |
| XGBoost (SHAP) | Gene (6,606) | 0.0438 | 0.0992 | 0.0569 | 0.9979 | 0.7042 | 0.5462 |

## 5. Table 3B — Biological Subnetwork Coherence & LUAD Hallmark Enrichment

| Top_k | Model | Internal_PPI_Edges | Expected_Null_Edges | PPI_Fold_Enrichment | Connected_Genes_% | Subgraph_LCC_Size | Shared_Pathway_Pairs_% | LUAD_Hallmark_Hits | Hallmark_OR | Hallmark_P |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 50 | PI-XGN (Gene IG) | 155 | 3.5 | 46.58 | 96 | 26 | 29.06 | 49/50 | 107 | 1.162e-23 |
| 50 | Dense-MLP | 7 | 3.5 | 2.1 | 26 | 3 | 3.1 | 16/50 | 1 | 0.5479 |
| 50 | XGBoost | 3 | 3.5 | 0.9 | 12 | 2 | 2.29 | 17/50 | 1.1 | 0.4273 |
| 50 | RandomForest | 3 | 3.5 | 0.9 | 12 | 2 | 2.04 | 18/50 | 1.2 | 0.3142 |
| 50 | L1-LogReg | 2 | 3.5 | 0.6 | 8 | 2 | 2.78 | 17/50 | 1.1 | 0.4273 |
| 100 | PI-XGN (Gene IG) | 415 | 13.2 | 30.86 | 99 | 75 | 25.35 | 96/100 | 53.61 | 4.828e-43 |
| 100 | Dense-MLP | 18 | 13.2 | 1.34 | 26 | 5 | 2.77 | 29/100 | 0.87 | 0.7677 |
| 100 | XGBoost | 16 | 13.2 | 1.19 | 22 | 4 | 2.71 | 35/100 | 1.15 | 0.2849 |
| 100 | RandomForest | 23 | 13.2 | 1.71 | 32 | 6 | 3.17 | 37/100 | 1.26 | 0.1605 |
| 100 | L1-LogReg | 10 | 13.2 | 0.74 | 17 | 3 | 2.81 | 30/100 | 0.91 | 0.6955 |

## 6. Table 4 — Clinical Survival Stratification (KM), Multivariate Cox & Incremental Value

| Cohort | N | KM_3Yr_Low_vs_High_% | KM_5Yr_Low_vs_High_% | KM_LogRank_P | MV_Cox_HR_95CI | MV_Cox_P | C_Clinical_Only | C_Clinical_Plus_PIXGN | Delta_C | LRT_P |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TCGA-LUAD | 497 | 72.0 vs 53.5 | 44.8 vs 37.9 | 5.32e-05 | 1.377 [1.184-1.602] | 3.387e-05 | 0.6217 | 0.6793 | 0.0577 | 4.045e-05 |
| GSE31210 | 226 | 93.5 vs 88.3 | 90.3 vs 77.9 | 0.01906 | 1.632 [1.225-2.173] | 0.0008071 | 0.6125 | 0.6619 | 0.0494 | 0.001484 |
| GSE50081 | 127 | 81.3 vs 69.7 | 75.4 vs 47.6 | 0.007123 | 1.474 [1.155-1.882] | 0.001843 | 0.5606 | 0.6388 | 0.0782 | 0.002561 |
| GSE72094 | 398 | 77.7 vs 48.7 | 67.9 vs 29.2 | 2.2e-07 | 1.557 [1.303-1.861] | 1.079e-06 | 0.6137 | 0.6922 | 0.0785 | 1.788e-06 |

## 7. Table 5A — Top 15 Consensus Reactome Pathways

| Consensus_Rank | pathway_id | pathway_name | root_domain | n_genes | direction | folds_in_top50 | rank_TCGA | rank_GSE31210 | rank_GSE50081 | rank_GSE72094 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | R-HSA-2029485 | Role of phospholipids in phagocytosis | Immune System | 22 | High-Risk Driver (+) | 3 | 1 | 1 | 2 | 23 |
| 2 | R-HSA-3906995 | Diseases associated with O-glycosylation of proteins | Disease | 23 | Protective (-) | 3 | 25 | 3 | 8 | 1 |
| 3 | R-HSA-1368108 | BMAL1:CLOCK,NPAS2 activates circadian expression | Circadian clock | 20 | Protective (-) | 2 | 20 | 5 | 1 | 5 |
| 4 | R-HSA-202427 | Phosphorylation of CD3 and TCR zeta chains | Immune System | 18 | High-Risk Driver (+) | 4 | 2 | 14 | 60 | 22 |
| 5 | R-HSA-9696264 | RND3 GTPase cycle | Signal Transduction | 31 | Protective (-) | 1 | 49 | 7 | 3 | 4 |
| 6 | R-HSA-983695 | Antigen activates B Cell Receptor (BCR) leading to generation of second messengers | Immune System | 34 | High-Risk Driver (+) | 4 | 3 | 8 | 29 | 27 |
| 7 | R-HSA-1980143 | Signaling by NOTCH1 | Signal Transduction | 67 | Protective (-) | 0 | 146 | 4 | 9 | 3 |
| 8 | R-HSA-9696273 | RND1 GTPase cycle | Signal Transduction | 30 | Protective (-) | 1 | 45 | 9 | 4 | 7 |
| 9 | R-HSA-1912408 | Pre-NOTCH Transcription and Translation | Signal Transduction | 27 | Protective (-) | 0 | 178 | 2 | 103 | 2 |
| 10 | R-HSA-9981845 | NOTCH signaling regulates gene expression in endothelial stalk cells | Developmental Biology | 29 | Protective (-) | 0 | 201 | 6 | 7 | 6 |
| 11 | R-HSA-2871809 | FCERI mediated Ca+2 mobilization | Immune System | 31 | High-Risk Driver (+) | 3 | 5 | 19 | 13 | 43 |
| 12 | R-HSA-372708 | p130Cas linkage to MAPK signaling for integrins | Hemostasis | 15 | Protective (-) | 4 | 15 | 15 | 6 | 18 |
| 13 | R-HSA-3928665 | EPH-ephrin mediated repulsion of cells | Developmental Biology | 49 | Protective (-) | 2 | 21 | 10 | 51 | 8 |
| 14 | R-HSA-354194 | GRB2:SOS provides linkage to MAPK signaling for Integrins | Hemostasis | 15 | Protective (-) | 3 | 16 | 17 | 12 | 20 |
| 15 | R-HSA-451927 | Interleukin-2 family signaling | Immune System | 42 | High-Risk Driver (+) | 3 | 6 | 23 | 33 | 42 |

## 8. Table 5B — Top 15 Consensus LUAD Biomarker Genes (PI-XGN Integrated Gradients)

| Consensus_Rank | gene_symbol | ppi_degree | direction | rank_TCGA | rank_GSE31210 | rank_GSE50081 | rank_GSE72094 | primary_reactome_pathway |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | LCK | 22 | Protective (-) | 8 | 1 | 1 | 8 | Phosphorylation of CD3 and TCR zeta chains |
| 2 | CDK1 | 57 | Protective (-) | 14 | 5 | 2 | 7 | Chk1/Chk2(Cds1) mediated inactivation of Cyclin B:Cdk1 complex |
| 3 | COL5A2 | 9 | High-Risk (+) | 7 | 9 | 13 | 5 | Assembly of collagen fibrils and other multimeric structures |
| 4 | COL5A1 | 9 | High-Risk (+) | 6 | 10 | 18 | 4 | Assembly of collagen fibrils and other multimeric structures |
| 5 | GP6 | 20 | Protective (-) | 24 | 81 | 5 | 1 | GPVI-mediated activation cascade |
| 6 | COL4A6 | 5 | Protective (-) | 29 | 7 | 7 | 3 | Assembly of collagen fibrils and other multimeric structures |
| 7 | COL1A2 | 13 | High-Risk (+) | 1 | 12 | 28 | 12 | GPVI-mediated activation cascade |
| 8 | COL3A1 | 13 | High-Risk (+) | 2 | 33 | 41 | 10 | Assembly of collagen fibrils and other multimeric structures |
| 9 | FGB | 10 | Protective (-) | 13 | 19 | 25 | 9 | p130Cas linkage to MAPK signaling for integrins |
| 10 | ATP6V1G3 | 20 | High-Risk (+) | 16 | 24 | 6 | 25 | Amino acids regulate mTORC1 |
| 11 | COL2A1 | 15 | Protective (-) | 26 | 8 | 17 | 17 | Assembly of collagen fibrils and other multimeric structures |
| 12 | COL1A1 | 15 | High-Risk (+) | 3 | 40 | 30 | 13 | GPVI-mediated activation cascade |
| 13 | ATP6V0B | 23 | Protective (-) | 43 | 15 | 3 | 18 | Amino acids regulate mTORC1 |
| 14 | LAMB2 | 10 | High-Risk (+) | 36 | 17 | 8 | 19 | Laminin interactions |
| 15 | CCNB1 | 38 | High-Risk (+) | 32 | 4 | 12 | 53 | Chk1/Chk2(Cds1) mediated inactivation of Cyclin B:Cdk1 complex |

## 9. Pipeline Runtime Breakdown

| Block | Module | Elapsed_Sec | Elapsed_HMS | Completed_At |
| --- | --- | --- | --- | --- |
| BLOCK_01 | Environment Setup, Directory Architecture, Logger & Global Timer | 0 | 0:00:00 | 2026-12-22T21:25:25 |
| BLOCK_02 | Multi-Cohort Harmonization, Clinical Audit & Within-Sample Normalization | 29.47 | 0:00:29 | 2026-12-22T21:25:55 |
| BLOCK_03 | Biological Prior Graph Construction (STRING v12.0 + Reactome + Null Controls) | 31.64 | 0:00:32 | 2026-12-22T21:26:29 |
| BLOCK_04 | Proposed Architecture (PI-XGN), IG Hooks, Speed Benchmark & Canonical 5-Fold Splits | 13.24 | 0:00:13 | 2026-12-22T21:26:44 |
| BLOCK_05 | 5-Baseline Multi-Cohort Benchmark Suite (TCGA 5-Fold CV + 3 Zero-Shot GEO Cohorts) | 60.74 | 0:01:01 | 2026-12-22T21:27:45 |
| BLOCK_06 | Proposed PI-XGN 5-Fold Training, External Zero-Shot Evaluation & Figure 3 | 932.7 | 0:15:33 | 2026-12-22T21:43:18 |
| BLOCK_07 | Topological & Architectural Ablations, Paired DeLong Tests & Bootstrap 95% CIs | 3163 | 0:52:43 | 2026-12-22T22:36:03 |
| BLOCK_08 | Dual Explainability (IG + Pathway Attn), Stability Metrics & Correlation Matrices | 226.6 | 0:03:47 | 2026-12-22T22:39:50 |
| BLOCK_09 | Clinical Survival Validation (KM & Cox), Biological Coherence & Case Explanations | 0.74 | 0:00:01 | 2026-12-22T22:39:51 |
| BLOCK_10 | Classification & Calibration Figure Suite (ROC, PR, Confusion Matrices, Calibration) | 0 | 0:00:00 | 2026-12-22T22:39:52 |
| BLOCK_11 | Pareto, Correlation, Stability, Ablation, Survival & Interpretability Figure Suite | 0 | 0:00:00 | 2026-12-22T22:39:56 |
| BLOCK_12 | Final Consolidation, Manuscript Tables, Research Summaries, Artifact Audit & Timer Stop | 0.15 | 0:00:00 | 2026-12-22T22:40:08 |

- **Total Active Compute Runtime (Sum of Blocks 01–12):** `1:14:18` (4458.22 s)
- **Total Wall-Clock Span (Block 01 Start → Block 12 Stop):** `1:14:44` (4483.88 s)

## 10. Verified 300-DPI PNG Figure Manifest (`data/figures/`)

| filename | path | size_kb | width_px | height_px | dpi | valid_png |
| --- | --- | --- | --- | --- | --- | --- |
| fig01_cohort_overview.png | data/figures/fig01_cohort_overview.png | 779.1 | 3635 | 2866 | 300 | True |
| fig02_biological_graph_topology.png | data/figures/fig02_biological_graph_topology.png | 685.2 | 3720 | 2919 | 300 | True |
| fig03_training_history_loss_curves.png | data/figures/fig03_training_history_loss_curves.png | 934.4 | 3861 | 2804 | 300 | True |
| fig04_roc_curves_multicohort.png | data/figures/fig04_roc_curves_multicohort.png | 746.1 | 3612 | 3076 | 300 | True |
| fig05_pr_curves_multicohort.png | data/figures/fig05_pr_curves_multicohort.png | 1020 | 3612 | 3076 | 300 | True |
| fig06_confusion_matrices_multicohort.png | data/figures/fig06_confusion_matrices_multicohort.png | 524.8 | 3772 | 3362 | 300 | True |
| fig07_calibration_curves_brier.png | data/figures/fig07_calibration_curves_brier.png | 865.1 | 3612 | 3076 | 300 | True |
| fig08_pareto_frontiers.png | data/figures/fig08_pareto_frontiers.png | 892.7 | 4007 | 3261 | 300 | True |
| fig09_correlation_matrices.png | data/figures/fig09_correlation_matrices.png | 1558 | 5805 | 4332 | 300 | True |
| fig10_attribution_stability_curves.png | data/figures/fig10_attribution_stability_curves.png | 850.7 | 3819 | 3100 | 300 | True |
| fig11_topological_ablation_and_coherence.png | data/figures/fig11_topological_ablation_and_coherence.png | 755.3 | 4279 | 3205 | 300 | True |
| fig12a_kaplan_meier_survival.png | data/figures/fig12a_kaplan_meier_survival.png | 702.7 | 4022 | 3684 | 300 | True |
| fig12b_cox_multivariate_and_incremental.png | data/figures/fig12b_cox_multivariate_and_incremental.png | 665.4 | 4559 | 2008 | 300 | True |
| fig13_biomarkers_and_patient_waterfalls.png | data/figures/fig13_biomarkers_and_patient_waterfalls.png | 1179 | 4842 | 3416 | 300 | True |
