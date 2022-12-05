# 1. Loading Data
## 1.1 the current working directory should have all .idat files and a sample sheet (a .csv file).
## 1.2 automatically filters out the SNPs.
## 1.3 before filtering for low quality probes, EPIC will include 867,531 probes.
## 1.4 in the pd file (Sample_Sheet.csv), Sample_Group means groups of phenotype want to be researched.

# 2. Filtering Data
## 2.1 ChAMP take any data matrix as input and do filtering on it.
## 2.2 parameter "autoimpute" can conduct imputation on remain probes and remove NA.
## 2.3 you can provide multiple types of data frames (beta matrix, M matrix, intensity matrix...) to filter on them at the same time, which will keep their compliance in future analysis.
### 2.1.1 First filter is for probes with detection p-value (default > 0.01).
### 2.1.2 Second, ChAMP will filter out probes with <3 beads in at least 5% of samples per probe.
### 2.1.3 Third, ChAMP will by default filter out all non-CpG probes contained in your dataset.
### 2.1.4 Fourth, by default ChAMP will filter all SNP-related probes.
### 2.1.5 Fifth, by default setting, ChAMP will filter all multi-hit probes.
### 2.1.6 Sixth, ChAMP will filter out all probes located in chromosome X and Y.

# 3. Further quality control and exploratory analysis
## 3.1 mdsPlot (Multidimensional Scaling Plot):allows a visualization of the similarity of samples based on the top 1000 most variables probes amongst all samples.
## 3.2 density plot: the beta distributions for each sample. Users may use this figure to find samples which deviate significantly from others and which may not be of good quality.
## 3.3 dendrogram: the clustering plot for all samples.
## 3.4 5 interactive plot: mdsPlot, type-I&II densityPlot, sample beta distribution plot, dendrogram plot and top 1000 most variable CpG's heatmap.

# 4. Normalization
## 4.1 On Illumina beadarrays, probes come in two different designs (called type-I and type-II), with different hybridization chemistries, which means that probes from these two different designs will exhibit different distributions. This is a technical effect. In supervised analyses, this could cause a bias in the selection of type-I over type-II probes.
## 4.2 ChAMP provides 4 methods to do type-II probe normalization: BMIQ, SWAN, PBC and FunctionalNormliazation. 

# 5. SVD plot
## 5.1 The singular value decomposition method (SVD) implemented by Teschendorff for mathylation data is a powerful tool for assessing the number and nature of the significant components of variation in a dataset.
## 5.2 Use Random Matrix Theory from isva package to detect numbers of latent variables. 

# 6. Batch Effect Correction
## 6.1 ComBat contained in the sva R package specifically defined in the ChAMP package to correct for batch effects.
## 6.2 ComBat algorithm uses an empirical Bayes method to correct for technical variation.

# 7. Differential Methylation Probes
## 7.1 champ.DMP() function implements the limma package to calculate the p-value for differential methylation using a linear model.
## 7.1 DMPLGUI performance on numeric variable
## 7.2 Hydroxymethylation Analysis


# 8. Differential Methylation Regions
## 8.1 Differentially Methylated Regions (DMRs) are extended segments of the genome that show a quantitative alteration in DNA methylation levels between two groups.
## 8.2 There are three DMR algorithms implemented within ChAMP: Bumphunter, ProbeLasso and DMRcate.

# 9. Differential Methylation Blocks
## 9.1 There may also be potential interest to identify Differentially Methylated Blocks (DMBs) 19. Here we provide a function to infer DMBs. In our Block-finder function, champ.Block() would firstly calculate small clusters (regions) on whole genome based on their locations on genome. Then for each cluster (region), its mean value and mean position would be calculated, thus you can assume that each region would be collapsed into a single unit. When we finding DMB, only single unit from open sea would be used to do clustering.

# 10. Gene Set Enrichment Analysis
## 10.1  After previous steps, you may already get some significant DMPs or DMRs, thus you may want to know if genes involved in these significant DMPs or DMRs are enriched for specific biological terms or pathways. To achieve this analysis, you can use champ.GSEA() to do GSEA analysis.
## 10.2 Empirical Bayes GSEA method

# 11. Copy Number Variation
# 12. Cell Type Heterogeneity
