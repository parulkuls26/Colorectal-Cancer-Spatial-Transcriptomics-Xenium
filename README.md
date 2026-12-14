# Colorectal cancer spatial transcriptomics Xenium

## Myeloid compartment clustering and cell-type annotation

**Author:** Dr. Parul Kulshreshtha, PMP

[**View the complete interactive R notebook — code, outputs and figures**](https://parulkuls26.github.io/Colorectal-Cancer-Spatial-Transcriptomics-Xenium/)

## About this project

This project represents an **independent computational re-analysis and cell-type annotation of publicly available Xenium spatial transcriptomics data** from primary colorectal cancer.

The dataset was originally generated and published by Oliveira et al. (2025) in *Nature Genetics* and is publicly available through the Gene Expression Omnibus (GEO), accession GSE280314.

The computational workflow, quality-control decisions, iterative clustering, marker-based cell-type annotations, visualizations and interpretations presented in this repository constitute an independent analysis, separate from the original publication.

Rather than transferring the cell-type labels assigned by the original investigators, this analysis independently re-clusters the dataset and annotates cellular populations using differential gene expression, literature-derived marker dictionaries and marker-expression cross-checks.

## Research objective

To characterize myeloid cellular heterogeneity within the colorectal cancer tumour microenvironment using Xenium imaging-based spatial transcriptomics, with particular emphasis on:

- Evaluating cell-type-specific biases introduced by quality-control thresholds.
- Identifying major cellular lineages through unsupervised clustering.
- Resolving transcriptionally distinct myeloid populations through iterative re-clustering.
- Annotating macrophage, monocyte and dendritic cell populations using literature-supported marker genes.
- Mapping annotated cellular populations within their original spatial tissue context.

## Dataset

**Data source:** [GSE280314 — NCBI Gene Expression Omnibus](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280314)

| Dataset characteristic | Value |
|---|---:|
| Disease | Colorectal cancer |
| Technology | 10x Genomics Xenium |
| Primary CRC tissue samples | 3 |
| Sample identifiers | P1CRC, P2CRC, P5CRC |
| Targeted gene panel | 422 genes |
| Initial number of cells | 924,597 |
| Cells retained after adaptive QC | 919,203 |
| Overall cell retention | 99.42% |
| Final myeloid compartment | 61,472 cells |
| Annotated myeloid populations | 7 |

## Computational workflow

1. **Data ingestion:** Import Xenium expression matrices and spatial coordinates into Seurat.

2. **Quality control:** Evaluate fixed transcript-count and detected-gene thresholds against sample-specific median absolute deviation (MAD)-based adaptive filtering.

3. **Data preprocessing:** Log-normalization, feature scaling and principal component analysis (PCA).

4. **Sample integration:** Harmony-based integration across the three colorectal cancer samples.

5. **Unsupervised clustering:** Shared nearest-neighbour graph construction, Louvain clustering and evaluation of multiple clustering resolutions.

6. **Dimensionality reduction and visualization:** Uniform Manifold Approximation and Projection (UMAP).

7. **Broad lineage annotation:** Differential gene expression and literature-informed marker dictionaries.

8. **Myeloid compartment refinement:** Subsetting, identification and exclusion of putative non-myeloid contaminants, followed by iterative re-clustering.

9. **Myeloid subtype annotation:** Evaluation of differentially expressed genes, marker-expression patterns and literature-derived cell-type signatures.

10. **Spatial mapping:** Mapping annotated epithelial and myeloid populations onto their original tissue coordinates.

## Methodological insight: Cell-type-specific quality-control bias

An important methodological component of this project was the empirical evaluation of fixed quality-control thresholds in targeted spatial transcriptomics.

Application of a fixed threshold of at least 100 transcripts and 50 detected genes retained only 302,111 of the original 924,597 cells (32.7%).

An earlier analysis of the P2CRC sample also demonstrated differential retention of epithelial and myeloid cells.

| Cell population | Retention under fixed QC thresholds |
|---|---:|
| Epithelial cells | 71.4% |
| Myeloid cells | 46.8% |
| Difference | 24.6 percentage points |

These observations suggested that fixed thresholds could preferentially exclude biologically relevant myeloid cells.

Thresholds developed for substantially larger gene panels may not be directly transferable to a 422-gene targeted Xenium panel, where differences in detected transcript abundance can reflect underlying biological variation as well as technical factors.

Consequently, a sample-specific adaptive quality-control strategy was implemented using five median absolute deviations (MADs) below the median of log-transformed transcript and detected-gene counts.

This approach retained 919,203 cells for downstream analysis.

High cell retention alone does not establish data quality. Subsequent lineage-specific marker assessment and iterative compartment refinement were therefore used to identify and exclude putative contaminants.

## Results

### 1. Broad cellular lineage annotation

![Broad lineage UMAP](01_broad_lineage_umap.png)

**Figure 1.** UMAP visualization of the integrated colorectal cancer Xenium dataset following Harmony integration and broad lineage annotation at a clustering resolution of 0.1.

### 2. Myeloid compartment clustering and annotation

![Final myeloid compartment UMAP](02_final_myeloid_umap.png)

**Figure 2.** Final annotated myeloid compartment following iterative unsupervised clustering, differential gene expression analysis and exclusion of putative non-myeloid contaminants.

The final analysis comprised 61,472 cells assigned to seven literature-supported myeloid populations.

| Cluster | Cell-type annotation |
|---|---|
| 0 | MMP12+/C1QB-C macrophage |
| 1 | Inflammatory myeloid population (IL1RN/ITGAX) |
| 2 | C1QC+ macrophage (stromal-adjacent) |
| 3 | PLTP LYVE1+ macrophage |
| 5 | FCN1+ monocyte |
| 6 | Conventional dendritic cell 1 — cDC1 (IDO1/IRF8/ID2) |
| 7 | SPP1+ tumour-associated macrophage (TAM) |

The annotations were informed by published marker dictionaries, differential gene expression and individual marker-expression assessments.

### 3. Marker gene expression

![IL1B expression](03_IL1B_final_myeloid_expression.png)

**Figure 3.** Expression of IL1B across the final myeloid UMAP, illustrating the localization of an inflammatory marker within the annotated myeloid compartment.

Individual marker-expression plots were examined alongside cluster-level expression profiles to assess the biological plausibility of candidate cell-type annotations.

### 4. Spatial distribution of epithelial and myeloid populations

![P2CRC spatial distribution](04_P2CRC_spatial_map.png)

**Figure 4.** Spatial distribution of annotated epithelial states and myeloid subtypes within the P2CRC tissue sample.

Spatial coordinates were recovered from the original Xenium fields of view and matched to computationally annotated cells using cell barcodes.

These spatial maps provide a foundation for subsequent investigation of tumour–immune spatial organization, cellular neighbourhoods and the localization of distinct myeloid populations within the colorectal cancer tumour microenvironment.

## Interpretation and limitations

- The analysis demonstrates the importance of evaluating quality-control thresholds in the context of targeted gene-panel composition and cellular heterogeneity.

- Iterative compartment-specific clustering can improve the resolution of transcriptionally heterogeneous cellular populations.

- The 422-gene Xenium panel limits the ability to distinguish transcriptionally similar cellular subtypes.

- Certain myeloid populations, including cDC2, could not be confidently resolved using the available marker genes. This does not establish their biological absence.

- Cell-type annotations represent literature-supported computational assignments and have not been independently validated experimentally.

- Spatial proximity does not, by itself, establish functional cell–cell communication.

- The analysis comprises three primary colorectal cancer tissue samples. Individual cells should not be treated as independent patient-level biological replicates.

## Computational tools and methodologies

- R and R Markdown
- Seurat
- Harmony
- ggplot2
- dplyr
- Xenium spatial transcriptomics
- Adaptive quality control
- Principal component analysis
- Graph-based unsupervised machine learning
- Louvain clustering
- UMAP
- Differential gene expression analysis
- Literature-derived marker dictionaries
- Marker-based cell-type annotation
- Spatial data visualization

## Complete computational analysis

The complete R notebook documents the computational code, intermediate results, exploratory analyses, scientific reasoning, literature-informed decisions and spatial visualizations.

[**Open the complete interactive Xenium R notebook**](https://parulkuls26.github.io/Colorectal-Cancer-Spatial-Transcriptomics-Xenium/)

The notebook preserves the original exploratory research workflow. Local data paths may require modification to reproduce the analysis in a different computational environment.

## References

### Original dataset and source publication

1. Oliveira, M. F. de, Romero, J. P., Chung, M., et al. (2025). **High-definition spatial transcriptomic profiling of immune cell populations in colorectal cancer.** *Nature Genetics*, 57, 1512–1523.  
   https://doi.org/10.1038/s41588-025-02193-3

   Original source of the publicly available Xenium dataset independently re-analysed in this repository.

   - Xenium dataset: [GSE280314](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280314)
   - Associated Visium HD dataset: [GSE280318](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280318)

### Cell-type annotation and tumour microenvironment biology

2. Ogden, S., Metic, N., Leylek, O., et al. (2025). **Phenotypic heterogeneity and plasticity in colorectal cancer metastasis.** *Cell Genomics*, 5, 100881.  
   https://doi.org/10.1016/j.xgen.2025.100881

3. Cheng, S., Li, Z., Gao, R., et al. (2021). **A pan-cancer single-cell transcriptional atlas of tumor infiltrating myeloid cells.** *Cell*, 184, 792–809.e23.  
   https://doi.org/10.1016/j.cell.2021.01.010

4. Molyneux, C., O'Sullivan, R., et al. (2026). **Stromal Prostaglandin is a Dominant Spatial Regulator of Cell-fate Plasticity in Colorectal Cancer.** *bioRxiv* (preprint).  
   https://doi.org/10.64898/2026.06.14.732116

5. Azizi, E., Carr, A. J., Plitas, G., et al. (2018). **Single-Cell Map of Diverse Immune Phenotypes in the Breast Tumor Microenvironment.** *Cell*, 174, 1293–1308.e36.  
   https://doi.org/10.1016/j.cell.2018.05.060

### Spatial transcriptomics quality control and methodological references

6. Bhuva, D. D., Tan, C. W., Salim, A., et al. (2024). **Library size confounds biology in spatial transcriptomics data.** *Genome Biology*, 25, 99.  
   https://doi.org/10.1186/s13059-024-03241-7

7. Atta, L., Clifton, K., Aihara, G., and Fan, J. (2024). **Gene count normalization in single-cell imaging-based spatially resolved transcriptomics.** *Genome Biology*, 25, 153.  
   https://doi.org/10.1186/s13059-024-03303-w

8. **From Transcripts to Cells: Dissecting Sensitivity, Signal Contamination, and Specificity in Xenium Spatial Transcriptomics.** (2025). *bioRxiv* (preprint).  
   https://doi.org/10.1101/2025.04.23.649965

### Technical documentation and computational workflows

9. 10x Genomics. **Annotating Cell Types in Xenium In Situ Data with Label Transfer.**  
   https://www.10xgenomics.com/analysis-guides/xenium-cell-type-annotation

10. Satija Lab. **Analysis of Image-based Spatial Data in Seurat.**  
    https://satijalab.org/seurat/articles/spatial_vignette_2

11. Bioconductor. **Orchestrating Spatial Transcriptomics Analysis (OSTA): Quality Control.**  
    https://bioconductor.org/books/release/OSTA/pages/img-quality-control.html

12. Bioconductor. **Orchestrating Spatial Transcriptomics Analysis (OSTA): Xenium Workflow.**  
    https://bioconductor.org/books/release/OSTA/pages/img-workflow-xenium.html
