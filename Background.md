Illumina HumanMethylation450 BeadChip (450K) has been commonly used to investigate DNA methylation in human tissues. Recently, it has been replaced by Illumina HumanMethylationEPIC BeadChip (EPIC) covering over **850,000** CpGs distributed genome-wide.

# 1. [BMC Research Notes](https://bmcresnotes.biomedcentral.com/articles/10.1186/s13104-021-05741-2#Fig1)
### 1.1 Normalization and probe QC. 2. Batch effect adjustment. 3. Extra probe filtering. 4. Genomic inflation adjustment.
![image](https://user-images.githubusercontent.com/28387630/205411552-2f79a09b-6a79-4d70-bab0-ce6da32b4127.png)

# 2. [The ENmix DNA methylation analysis pipeline for Illumina BeadChip](https://clinicalepigeneticsjournal.biomedcentral.com/articles/10.1186/s13148-021-01207-1#MOESM1)
### 2.1 Comparisons with seven other preprocessing pipelines. Of the eight pipelines we evaluated, ENmix and Noob performed the best, with higher methylation correlation, lower absolute difference, higher ICC and smaller deviations from true methylation levels.
![image](https://user-images.githubusercontent.com/28387630/205413014-7971f574-4473-439b-aed5-e31fba723b9e.png)

# 3.[The Chip Analysis Methylation Pipeline (ChAMP R package)](https://www.bioconductor.org/packages/devel/bioc/vignettes/ChAMP/inst/doc/ChAMP.html#section-epic-pipeline)
### 3.1 Comparison
While a number of other pipelines and packages for 450k or EPIC array analysis are available (including IMA,17 minfi,5 methylumi,18 RnBeads19 and wateRmelon20 ), ChAMP provides a more comprehensive and complete analysis pipeline from reading original data files to final tertiary analysis results, such as GSEA, which streamlines methylation array analysis for researchers.
### 3.2 EPIC pipeline
ChAMP provides a friendly user interface for EPIC array analysis. Most functions are the same for both 450K array and EPIC array, the only difference lies in a parameter ‘arraytype’, used for some functions which require annotation files: you simply need to set this parameter to “EPIC”. In the ChAMP package, we created a simulation EPIC dataset (beta value only). The pipeline to analyse EPIC array is below: