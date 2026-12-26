# Spatial transcriptomic analysis of intratumoural heterogeneity in a human breast cancer section
 
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![R](https://img.shields.io/badge/R-Bioconductor-276DC3?logo=r&logoColor=white)
![Status](https://img.shields.io/badge/status-course%20project-lightgrey)
 
Group project for the course **[Course name]**, MSc Quantitative and Computational Biosciences, University of Padova ([academic year]). We analysed one part of a 10x Genomics Visium FFPE human breast tumour section and asked whether the tumour compartment is transcriptionally uniform or divided into regions with distinct expression programmes.
 
**Full report:** [`report.pdf`](report.pdf) &nbsp;|&nbsp; **Code and text (R Markdown):** [`report.Rmd`](report.Rmd)
 
---

## Summary
 
- **Question.** Are spatially distinct tumour regions in one breast cancer section in different cell states, and do these states point to differences in their local microenvironment? (An exploratory hypothesis that arose from our first look at the data.)
- **Data.** 397 Visium spots × 17,943 genes (one of nine subsets of the public 10x dataset), with a pathologist annotation (tumour, stroma, CAF, necrosis, blood vessel). 395 spots remained after quality control.
- **Approach.** Standard spatial workflow (QC, normalisation, 2,000 highly variable genes, PCA/UMAP) followed by spatial clustering with BayesSpace, marker-gene scoring, gene set enrichment (GO) and functional association networks (STRING).
- **Main finding (exploratory).** Four clusters held 83% of the tumour-annotated spots (91 of 109) and showed at least three different programmes: a plasma-protein/fibrinogen-rich one (clusters 1 and 3), a secretory, interferon-associated one (cluster 5) and a proliferative, lipid-synthesising one (cluster 9).
- **Main caveat.** One section, one patient, a hand-chosen number of clusters and spots that mix several cell types. The results generate hypotheses and do not prove them.
 
## Workflow
 
```mermaid
flowchart LR
  A["10x Visium FFPE breast cancer<br/>397 spots x 17,943 genes"] --> B["Quality control<br/>395 spots kept"]
  B --> C["Normalisation +<br/>2,000 HVGs"]
  C --> D["PCA / UMAP"]
  D --> E["BayesSpace<br/>q = 10 spatial clusters"]
  E --> F["Marker genes<br/>all clusters + tumour-only"]
  F --> G["GSEA<br/>GO biological process"]
  F --> H["STRING networks<br/>clusters 9 and 5"]
```

## Key figures
 
<!-- Replace the file names below with your exported figures (see "Figures" in the repository guide). -->
 
<p align="center">
  <img src="figures/Data Exploration-1.png" alt="Visium spots on the H&E image, coloured by pathologist annotation" width="48%">
  <img src="figures/Clustering Plots-1.png" alt="Pathologist annotation next to BayesSpace clusters in tissue coordinates" width="48%">
</p>
 
*Left: pathologist annotation. Right: BayesSpace clusters (q = 10). Cluster 10 is almost purely blood vessel, and four clusters (1, 3, 5, 9) hold most tumour spots.*
 
<p align="center">
  <img src="figures/Gene Enrichment-1.png" alt="GO enrichment of the four tumour clusters" width="48%">
  <img src="figures/Gene Enrichment-2.png" alt="GO enrichment of the four tumour clusters" width="48%">
  <img src="figures/Protein Network-1.png" alt="STRING networks of the top markers of tumour clusters 9 and 5" width="48%">
</p>
 
*Left: GO terms activated or suppressed in each tumour cluster relative to the other three. Right: STRING networks of the top 50 markers of clusters 9 and 5.*
 
## Results at a glance
 
| Tumour cluster | Spots (tumour) | Top markers (vs the other tumour clusters) | Enrichment | Reading (exploratory) |
|---|---|---|---|---|
| 1 | 34 (26) | *FGG*, *FGA*, *FGB*, *VIM*, *CD74* | Coagulation, hemostasis, zymogen activation | Plasma-protein-rich, mixed local composition |
| 3 | 31 (30) | *FGG*, *LBP*, *FGB*, *AGT*, *ORM1* | Chromatin and cell-division terms suppressed | Plasma-protein-rich, less proliferative |
| 5 | 19 (19) | *IFI27*, *ISG15*, *SCGB1D2*, *SCGB2A2*, *IGLC1* | Response to virus, antigen processing | Secretory, interferon-associated |
| 9 | 22 (16) | *PEG10*, *FADS2*, *TOP2A*, *PPP1R1A*, *ADAMTS1* | Nucleosome and protein–DNA complex assembly | Proliferative, lipid-synthesising |
 
STRING networks of the top 50 markers: cluster 5 had 160 interactions against 12 expected (one dense interferon-response core), cluster 9 had 49 against 26 (a small cell-cycle/histone module and a lipid-synthesis module).
 
Fibrinogen, acute-phase and immunoglobulin genes in tumour clusters may come from plasma leakage or neighbouring cells within the same spots. We did not test this.
 
## Methods
 
| Step | Tool |
|---|---|
| Quality control | `quickRnaQc.se` (scrapper); permissive thresholds (1,000 UMIs, 500 genes) |
| Normalisation, HVGs | `computeLibraryFactors`, `logNormCounts` (scuttle); `modelGeneVar`, `getTopHVGs` (scran), 2,000 genes |
| Dimensionality reduction | `runPca.se`, `runUmap.se` (scrapper); 5 PCs chosen from the scree plot |
| Spatial clustering | BayesSpace, q = 10, 50,000 iterations, burn-in 1,000 |
| Marker genes | `scoreMarkers.se` (scrapper), ranked by mean Cohen's d; all-cluster and tumour-only comparisons |
| Enrichment | GSEA with `gseGO` (clusterProfiler), tumour-only ranking |
| Networks | STRINGdb (v12.0, combined score ≥ 0.4) |
 
All choices and their limits are described in the [report](report.pdf).
 
## Limitations
 
- A single tissue section from one patient, and a 1-in-9 subset of the full dataset.
- The number of clusters (q = 10) was chosen by comparing runs with the pathologist annotation, so the number and composition of tumour sub-clusters are exploratory.
- Enrichment uses the same effect sizes as the marker tables, so it is not independent validation.
- Visium spots contain several cells, so immune and stromal signals in tumour clusters may not be tumour-intrinsic.
- The microenvironment half of the hypothesis was addressed only indirectly. We did not analyse which clusters neighbour which.
 
## Repository structure
 
```
.
├── README.md
├── LICENSE
├── report.Rmd          # analysis code and text (knit to PDF)
├── report.pdf          # the submitted report
├── data/README.md      # how to obtain the data (no data are stored here)
├── figures/            # figures shown in this README
└── results/            # cluster labels and marker tables (CSV)
```
 
## Reproducing the analysis
 
**Requirements:** R (4.6.2) with Bioconductor and a LaTeX installation for PDF output (for example `tinytex::install_tinytex()`).
 
```r
install.packages(c("BiocManager", "rmarkdown", "knitr", "ggplot2", "patchwork", "igraph"))
BiocManager::install(c("SpatialExperiment", "BayesSpace", "scrapper", "scuttle", "scater",
                       "scran", "ggspavis", "clusterProfiler", "org.Hs.eg.db", "enrichplot",
                       "STRINGdb", "ComplexHeatmap"))
```
 
1. Get the data as described in [`data/README.md`](data/README.md) and place it at `data/Breast_ST3.RData`.
2. Knit the report: `rmarkdown::render("report.Rmd")`.
 
Notes: the BayesSpace step (50,000 iterations) takes a while, the first STRING and GO runs need an internet connection, and the global random seed is 42. The package versions we used are in `session_info.txt`.
 
## Authors
 
| Name | Contribution |
|---|---|
| Cengiz Can Güner | data exploration, QC, normalisation, dimensionality reduction, clustering, marker genes, enrichment analysis, report writing |
| Omid Asghari Azhiri | data exploration, QC, dimensionality reduction, STRING network analysis, report writing, presentation |
 
## Licence and data
 
- **Code and text in this repository:** [MIT License](LICENSE).
- **Data:** the 10x Genomics *Visium FFPE Human Breast Cancer* dataset is released by 10x Genomics under CC BY 4.0. The exact subset we analysed was provided by the course and is not redistributed here. See [`data/README.md`](data/README.md).
 
## References
 
Key references (full list in the report): Ståhl et al., 2016, *Science*; Zhao et al., 2021, *Nature Biotechnology* (BayesSpace); Lun et al., 2016, *F1000Research* (scran); Subramanian et al., 2005, *PNAS* (GSEA); Wu et al., 2021, *The Innovation* (clusterProfiler); Szklarczyk et al., 2023, *Nucleic Acids Research* (STRING).
 
## Acknowledgements
 
Integrative Biology, University of Padova, and Prof. Enrica Calaura for the course material and the data subsets.