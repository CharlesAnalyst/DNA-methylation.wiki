###if (!requireNamespace("BiocManager", quietly=TRUE))
###  install.packages("BiocManager")
###BiocManager::install("ChAMP")

###library("doParallel")
###detectCores()

library(ChAMP)

##1.Loading Data
# data(EPICSimData)
testDir=system.file("extdata",package="ChAMPdata")
myLoad <- champ.load(testDir,arraytype="EPIC")
### check the pd file (Sample_Sheet.csv)
myLoad$pd ## Sample_Group contains phenotypes

##2.Filtering Data
myLoad <- champ.filter() ## 6 filtering steps

##3.Further quality control and exploratory analysis
champ.QC() ## QC.GUI(arraytype="EPIC")

##4.Normalization
myNorm <- champ.norm(arraytype="EPIC",PDFplot=TRUE,cores=5)
QC.GUI(beta=myNorm, arraytype="EPIC")

##5.SVD plot
champ.SVD(beta=myNorm,pd=myLoad$pd)

##6.Batch effect Correction
myCombat <- champ.runCombat(beta=myNorm,pd=myLoad$pd,batchname=c("Slide"))
champ.SVD(beta=myNorm,pd=myLoad$pd) ## check the corrected results.

##7.Differential Methylation Probes
myDMP <- champ.DMP(beta = myNorm,pheno=myLoad$pd$Sample_Group,arraytype="EPIC")
DMP.GUI()
head(myDMP[[1]])
DMP.GUI(DMP=myDMP[[1]],beta=myNorm,pheno=myLoad$pd$Sample_Group,arraytype="EPIC")
###7.1
myDMP <- champ.DMP(beta=myNorm, pheno=myLoad$pd$Sample_Group, compare.group=c("oxBS", "BS")) ##do DMP detection between hydroxymethylatio and normal methylation.
hmc <- myDMP[[1]][myDMP[[1]]$deltaBeta>0,] ##Then you can use above code to extract hydroxymethylation CpGs.

##8.Differential Methylation Regions
myDMR <- champ.DMR(beta=myNorm,pheno=myLoad$pd$Sample_Group,method="Bumphunter",arraytype="EPIC")
DMR.GUI(arraytype="EPIC")
head(myDMR$DMRcateDMR)
DMR.GUI(DMR=myDMR)

##9.Differential Methylation Blocks
myBlock <- champ.Block(beta=myNorm,pheno=myLoad$pd$Sample_Group,arraytype="EPIC")
head(myBlock$Block)
Block.GUI(Block=myBlock,beta=myNorm,pheno=myLoad$pd$Sample_Group,runDMP=TRUE,compare.group=NULL,arraytype="EPIC")

##10.Gene Set Enrichment Analysis
myGSEA <- champ.GSEA(beta=myNorm,DMP=myDMP[[1]], DMR=myDMR, arraytype="EPIC",adjPval=0.05, method="fisher")

