# Data
 
No data files are stored in this repository.
 
## Source
 
The analysis uses the **Visium FFPE Human Breast Cancer** dataset released by 10x Genomics under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence.
 
- Dataset page: [https://www.10xgenomics.com/datasets/visium-hd-cytassist-gene-expression-libraries-human-breast-cancer-ffpe-if]
- Tissue: FFPE human breast tumour (block 738811QB, section 1), grade II, annotated as ductal carcinoma in situ and invasive carcinoma
- Pathologist annotations: provided by the data release (Agoko NV, Belgium)
 
## The subset we analysed
 
For the course, the full dataset (2,518 spots under tissue) was divided into nine subsets, one per group. Our subset (`Breast_ST3`) is a `SpatialExperiment` object with 17,943 genes (Ensembl identifiers with gene symbols) and 397 spots and the columns `in_tissue`, `array_row`, `array_col`, `sample_id` and `annotation`. It was provided by the course and is not redistributed here.
 
## To reproduce
 
- **With the course file:** save it as `data/Breast_ST3.RData`, which is the path that `report.Rmd` loads.
- **Without it:** download the full dataset from 10x Genomics, build a `SpatialExperiment` object (for example with `SpatialExperiment::read10xVisium`), and add the pathologist annotation as a column called `annotation`. The cluster labels and numbers will then differ from ours, because our subset covers only part of the section.
 
## Derived results
 
`results/` contains the BayesSpace cluster label of each spot and the marker tables from our run, which can be inspected without the raw data.
 