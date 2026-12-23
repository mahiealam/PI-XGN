# PI-XGN: Pathway-Informed Explainable Graph Network

[![Python 3.11.15](https://img.shields.io/badge/Python-3.11.15-3776AB.svg)](https://www.python.org/)
[![PyTorch 2.12.0+cpu](https://img.shields.io/badge/PyTorch-2.12.0%2Bcpu-EE4C2C.svg)](https://pytorch.org/)
[![Dataset DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559168.svg)](https://doi.org/10.5281/zenodo.25559168)
[![Code License: MIT](https://img.shields.io/badge/Code%20License-MIT-blue.svg)](LICENSE)
[![Data License: CC BY 4.0](https://img.shields.io/badge/Data%20License-CC%20BY%204.0-green.svg)](https://creativecommons.org/licenses/by/4.0/)

Official repository for the manuscript **"Pathway-Informed Explainable Graph Learning for Robust Biomarker Discovery and Multi-Cohort Genomic Analysis"** (submitted to *Frontiers in Bioinformatics*, Genomic Analysis / Research Topic: *Volume II: Methods, Tools and Algorithms in Genomic Analysis*).

## Overview

**PI-XGN** is a compact, pure-PyTorch graph network (**30,843 trainable parameters**—13.8× smaller than a matched dense MLP) built to run on standard CPU hardware without external compiled graph extensions. It couples:

1. **Two-hop gated residual propagation** over a curated **STRING v12.0** protein–protein interaction (PPI) network (`6,606` genes, `59,266` experimental and database edges, score ≥ 0.700, zero text-mining channels to avoid literature leakage).
2. **Sparse segmented Reactome attention pooling** (`966` non-redundant human `R-HSA` pathways, `39,306` gene–pathway links).
3. **Exact additive pathway readout** (decomposition error `0.00`) paired with **12-step Riemann Integrated Gradients** (completeness MAE `3.16 × 10⁻³`).

All cohorts are harmonized via **leakage-free per-patient Rank-Gaussian normalization** (`15,787` shared HGNC genes sliced to `6,606` graph genes), evaluated strictly **zero-shot** across three external microarray platforms, and benchmarked against five baselines and four capacity-matched topological ablations.

![PI-XGN Conceptual Overview](figures/fig01_pixgn_overview.png)

## Cohorts (Total N = 1,248 Primary LUAD Patients)

| Cohort | Role | Platform / Site | Total N | OS Events (%) | 3-Yr Informative N |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **TCGA-LUAD** | Discovery (5-Fold CV) | Illumina HiSeq RNA-seq (`HiSeqV2`) | 497 | 180 (36.2%) | 266 |
| **GSE31210** | External Zero-Shot | Affymetrix GPL570 (MAS5, Japan) | 226 | 35 (15.5%) | 205 |
| **GSE50081** | External Zero-Shot | Affymetrix GPL570 (RMA, Canada, pure LUAD) | 127 | 51 (40.2%) | 113 |
| **GSE72094** | External Zero-Shot | Rosetta/Merck GPL15048 (USA) | 398 | 113 (28.4%) | 174 |
| **Combined** | 4 Sites / 3 Platforms | — | **1,248** | **379 (30.4%)** | **758** |

## Key Results Summary

| Evaluation Axis | Metric | PI-XGN Result | Comparator Context |
| :--- | :--- | :---: | :--- |
| Discovery CV (TCGA-LUAD) | AUROC [95% CI] | **0.681** [0.616–0.744] | #1 main benchmark; vs. L1-LogReg 0.617 (*p* = 0.027) |
| External Zero-Shot (3 GEO) | Mean AUROC / Mean C-Index | **0.6673 / 0.6535** | +0.0778 AUROC vs. Pathway-XGBoost (GSE50081 *p* = 0.049) |
| Cross-Fold Stability | Global Spearman ρ (Gene IG / PW) | **0.6564 / 0.4230** | #1 across all 10 profiles (vs. RandomMask-GNN 0.0933) |
| Cross-Cohort Stability | Top-30 Kuncheva (Gene IG) | **0.5033** | 2.14× Dense-MLP (0.2354) |
| Biological Coherence (Top-50) | STRING Subgraph Enrichment | **46.58×** (155 edges) | 49/50 LUAD hallmark hits (*p* = 1.16 × 10⁻²³) |
| Clinical Independence (MV Cox) | Adjusted HR (per 1 SD) | **1.38–1.63** | ΔC = +0.049 to +0.079; all LRT *p* ≤ 0.0026 |
| Survival Stratification (KM) | Unsupervised Cohort-Median Split | Log-rank *p* ≤ **0.0191** | Restores stratification across all 4 cohorts |

> **Accuracy–stability–coherence trade-off:** Capacity-matched `RandomMask-GNN` reached higher raw external mean AUROC (`0.7130`) by mitigating co-expression oversmoothing, but suffered a `4.5×` collapse in cross-fold rank stability (`0.0933` vs. `0.4230`) and lost biological pathway semantics.

## Repository Structure

```text
PI-XGN/
├── analysis/           # Statistical tables, summary CSVs, and downstream evaluation outputs
├── checkpoints/        # Intermediate pipeline tensors and fold checkpoints
├── figures/            # Conceptual schematic and 300 DPI manuscript figures
├── logs/               # Master execution logs and runtime diagnostics
├── models/             # Saved fold-level model weights and artifacts
├── dataset/               # Not stored in Git; download processed archive from Zenodo and extract here
├── .gitignore          # Excludes local raw datasets, temp files, and future binary commits
├── CITATION.cff        # Citation metadata for GitHub's "Cite this repository" panel
├── LICENSE             # MIT License (code only)
├── Pipeline.ipynb      # Deterministic 12-block training, ablation, evaluation, and plotting notebook
├── README.md
└── requirements.txt    # Pinned Python dependencies (Python 3.11.15, CPU-only PyTorch)
```

## Installation & Environment

Tested on Linux (kernel `6.8.0`, 4-core CPU) with **Python 3.11.15**. Pure-PyTorch sparse operations (`torch.sparse.mm`, `scatter_reduce_`, `scatter_add_`) eliminate the need for PyG/DGL or GPU drivers.

```bash
git clone [https://github.com/mahiealam/PI-XGN.git](https://github.com/mahiealam/PI-XGN.git)
cd PI-XGN
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Pinned core dependencies: `torch==2.12.0+cpu`, `numpy==2.4.4`, `pandas==2.3.3`, `scipy==1.17.1`, `scikit-learn==1.9.1`, `xgboost==2.1.4`, `lifelines==0.30.3`, `networkx==3.6.1`.

## Data Access (Zenodo)

Processed Rank-Gaussian expression matrices, harmonized clinical tables, canonical stratified 5-fold TCGA-LUAD splits (`SEED = 42`), the curated STRING v12.0 + Reactome prior graph, and both capacity-matched null topological controls (`A_rewired`, `M_random`) are archived on **Zenodo** under **CC BY 4.0**:

* **DOI:** [`10.5281/zenodo.25559168`](https://doi.org/10.5281/zenodo.25559168)

Download and extract the archive into `data/` before executing the pipeline.

### Upstream Public Data Sources
* **TCGA-LUAD & Pan-Cancer Atlas CDR:** The Cancer Genome Atlas Research Network (*Nature*, 2014, doi:10.1038/nature13385); Liu et al. (*Cell*, 2018, doi:10.1016/j.cell.2018.02.052).
* **GSE31210:** Okayama et al. (*Cancer Res.*, 2012, doi:10.1158/0008-5472.CAN-11-1403).
* **GSE50081:** Der et al. (*J. Thorac. Oncol.*, 2014, doi:10.1097/JTO.0000000000000042).
* **GSE72094:** Schabath et al. (*Oncogene*, 2016, doi:10.1038/onc.2015.375).
* **STRING v12.0 (CC BY 4.0):** Szklarczyk et al. (*Nucleic Acids Res.*, 2023, doi:10.1093/nar/gkac1000).
* **Reactome Pathway Knowledgebase (CC0 data):** Milacic et al. (*Nucleic Acids Res.*, 2024, doi:10.1093/nar/gkad1025).

## Reproducing Results & Figures

To prevent CPU thread contention from altering wall-clock benchmarks, cap thread counts before launching:

```bash
export PYTHONHASHSEED=42
export OMP_NUM_THREADS=4
export MKL_NUM_THREADS=4
export OPENBLAS_NUM_THREADS=4

# Run full deterministic 12-block pipeline (~1 h 13 min wall-clock on 4 CPU cores)
jupyter nbconvert --to notebook --execute --inplace Pipeline.ipynb
```

The deterministic reference run completed in **1 h 13 min 21 s** active CPU time (**1 h 13 min 25 s** wall-clock) across 4 cores with `SEED = 42`.

## Authors

1. **Mehtab Alam** — Department of Computer Science, Acharya Narendra Dev College, University of Delhi, Delhi, India | Email: `mehtabalam@andc.du.ac.in`, `mahiealam@gmail.com` | ORCID: [`0000-0001-7554-2160`](https://orcid.org/0000-0001-7554-2160)
2. **Rizwana Parveen** — Department of Clinical Research, Jamia Hamdard, New Delhi, India | Email: `rizwanaparveen@jamiahamdard.ac.in` | ORCID: [`0000-0002-3506-7497`](https://orcid.org/0000-0002-3506-7497)
3. **Shamsh Parveen** — Department of Mechanical Engineering, Mahamaya Polytechnic of Information Technology, Kushinagar, Uttar Pradesh, India | Email: `shamshparveen01@gmail.com` | ORCID: [`0000-0002-1537-8634`](https://orcid.org/0000-0002-1537-8634)

## License Notes

* **Source code:** Licensed under the **MIT License** (see `LICENSE`).
* **Processed datasets & derived prior graphs (Zenodo):** Licensed under **CC BY 4.0** ([`10.5281/zenodo.25559168`](https://doi.org/10.5281/zenodo.25559168)), preserving upstream attribution and modification notice requirements for STRING v12.0.

## Citation

If you use PI-XGN, the processed benchmark, or the code in your research, please cite the accompanying manuscript and Zenodo dataset deposit:

* **Manuscript:** Alam, M., Parveen, R., & Parveen, S. *Pathway-Informed Explainable Graph Learning for Robust Biomarker Discovery and Multi-Cohort Genomic Analysis.* Submitted to *Frontiers in Bioinformatics* (Research Topic: *Volume II: Methods, Tools and Algorithms in Genomic Analysis*), 2026.
* **Processed Dataset:** Alam, M., Parveen, R., & Parveen, S. (2026). *PI-XGN Processed Multi-Cohort LUAD Transcriptomic Benchmark and Curated STRING–Reactome Prior Graph (N = 1,248).* Zenodo. https://doi.org/10.5281/zenodo.25559168
* **Code Repository:** https://github.com/mahiealam/PI-XGN
