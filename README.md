# Sparse Tensor Decomposition and Elastic Net Regression for Multi-Species Gene Expression Analysis

**Presented at the [eScience Institute](https://escience.washington.edu/), University of Washington — March 2026**

Steven Roberts and Kathleen Durkin
*School of Aquatic and Fishery Sciences, University of Washington*

With contributions from Ariana Huffmyer, Sam White, and Vaughn Iverson

Website: [robertslab.info](https://robertslab.info)

---

## Overview

This talk presents computational approaches developed through the [eScience Incubator Program](https://escience.washington.edu/) for analyzing multi-species gene expression data in reef-building corals. The work is part of the [E5 Coral Project](https://urol-e5.github.io/MOSAiC/), which investigates how environmental change drives epigenetic modifications that shape organism traits and may be inherited across generations.

Two primary analytical methods are presented:

1. **Sparse Tensor Decomposition** via [Barnacle](https://barnacle-py.readthedocs.io/en/latest/) — for discovering co-expression programs across genes, taxa, and samples simultaneously
2. **Elastic Net Regression** — for predicting gene expression from multi-omics epigenetic features (DNA methylation, lncRNA, miRNA)

## The Problem

Classical differential expression tools (DESeq2, edgeR) perform pairwise comparisons and cannot natively capture the multi-dimensional structure present in multi-species coral timeseries data. We needed methods that could:

- Handle high-dimensional predictor data where features far outnumber samples (p >> n)
- Address multicollinearity among epigenetic predictors
- Produce reduced, interpretable outputs
- Work across species and environmental contexts

## Methods

### Sparse Tensor Decomposition (Barnacle)

[Barnacle](https://barnacle-py.readthedocs.io/en/latest/) models gene expression data as a 3D tensor (Gene x Taxon x Sample) and decomposes it into sparse components, where each component represents a distinct biological pattern.

Key steps:
- **Rank selection** — Cross-validation ("study half, test half") to determine how many co-expression programs exist without overfitting
- **Sparsity tuning** — Split-half reproducibility testing to identify which genes truly belong to each component
- **Annotation & visualization** — Mapping components to known gene sets (e.g., calcification genes)

### Elastic Net Regression

Elastic Net combines the strengths of Lasso regression (sparsity / feature removal) and Ridge regression (handling multicollinearity) to predict gene expression from upstream epigenetic regulators:

| Feature Type | Approximate Count |
|---|---|
| miRNA | ~50 |
| lncRNA | ~10,000 |
| Gene body methylation (WGBS) | ~20,000 |
| Samples per species | ~40 |

The pipeline uses 80/20 train/test splits across 50 replicates, noise-injection validation, and stability selection ([Faletto and Bien 2022](https://doi.org/10.1111/rssb.12498)) to identify robust regulatory features.

## Key Results

- Identified per-gene regulatory profiles linking epigenetic features to expression
- Characterized high-level regulatory type compositions across genes
- Mapped a high-level regulatory network of epigenetic interactions
- **First integrated understanding of how epigenetic features (DNA methylation, lncRNA, miRNA) work in concert to regulate gene expression and phenotype in a marine invertebrate system**

## Resources

- [E5 Coral Project (MOSAiC)](https://urol-e5.github.io/MOSAiC/)
- [Barnacle documentation](https://barnacle-py.readthedocs.io/en/latest/)
- [Roberts Lab](https://robertslab.info)

## Repository Contents

```
.
├── README.md
├── blog-post.md              # Blog post summarizing the talk
├── 2026-escience-Roberts.key # Keynote slide deck
└── 2026-escience-Roberts.pdf # PDF slide deck
```

## Acknowledgments

This work was supported by the eScience Institute Incubator Program at the University of Washington. Special thanks to Vaughn Iverson and the eScience data science team for their collaboration and insights.
