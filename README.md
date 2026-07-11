# scRNA-seq Analysis Guides (Seurat)

A collection of guides and case-based notes for single-cell RNA-seq analysis using Seurat, developed during my bioinformatics internship and University experience.

The goal of this repository is to maintain a personal, growing reference for the Seurat workflow, along with real troubleshooting situations encountered while annotating patient scRNA-seq datasets, so that the reasoning behind each decision is documented, not just the final code.

## Contents

seurat_basic_guide.Rmd / seurat_basic_guide.pdf: step-by-step walkthrough of the standard Seurat pipeline, from loading the counts matrix to a fully annotated object. Covers QC filtering, normalization, variable feature selection, scaling, PCA, clustering, UMAP, doublet detection with scDblFinder, cluster marker identification, and annotation validation.


## How to use this guide

The Rmd file is meant to be used as a reference template, not run top to bottom as is. Code chunks are set to eval = FALSE by default, since several of them use placeholder paths and gene names (for example "path/to/filtered_feature_bc_matrix/" or MARKER_1) that need to be replaced with real values before running.

To knit the PDF version locally:

rrmarkdown::render("seurat_basic_guide.Rmd")

Requires a working LaTeX installation. If you do not have one, tinytex is the simplest option:

rinstall.packages("tinytex")
tinytex::install_tinytex()

## Key points covered

Standard QC thresholds and why they matter (nFeature_RNA, nCount_RNA, percent.mt)
Why scaling should be restricted to variable features, not the full gene set
How to validate a cluster annotation beyond the automatic marker list: checking UMAP spatial position and targeted marker expression
How to distinguish a genuine transitional cell state from two populations merged due to insufficient clustering resolution
Doublet detection with scDblFinder, and how to interpret per-cluster doublet rates before excluding a cluster

# Reference

The general structure of the pipeline follows the workflow described in the official Seurat tutorial:

Satija Lab. Seurat: PBMC3k Guided Clustering Tutorial. https://satijalab.org/seurat/articles/pbmc3k_tutorial

Hao Y, Hao S, Andersen-Nissen E, et al. Integrated analysis of multimodal single-cell data. Cell. 2021;184(13):3573-3587.

Germain PL, Lun A, Garcia Meixide C, Macnair W, Robinson MD. Doublet identification in single-cell sequencing data using scDblFinder. F1000Research. 2021.

Author

Alma de Maria López Sebastià
