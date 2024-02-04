# Instructions
This page contains the guide for how to load brain_data onto your machine so you can use schex to run tests on the data.<br>

**1.** Head towards to this link: https://cells.ucsc.edu/?ds=pre-postnatal-cortex+glia+rna<br>
**2.** You should see a plot in the centre, click "Info & Download" in the top left corner of the plot.<br>
**3.** This will open a pop-up box with three tabs, click on "Data Download".<br>
**4.** You will need to download, "matrix.mtx.gz", "features.tsv.gz", "barcodes.tsv.gz", "meta.tsv" and "UMAP.coords.tsv.gz", note they may take a long time to download.<br>
**5.** You don't need to unzip these files, simply put them all into a folder called **brain_data**.<br>
**6.** Now ensure you have DropletUtils installed, this can be done via `BiocManager::install("DropletUtils")`.<br>
**7.** Run the following script to load the data, make sure you use the correct location for where your brain_data folder is located.<br>
```
library(DropletUtils)

sce <- read10xCounts("~/brain_data/")
colnames(sce) <- sce$Barcode
meta <- read.table("brain_data/meta.tsv", sep="\t", header=TRUE)
rownames(meta) <- meta$cellId
umap <- read.table("brain_data/UMAP.coords.tsv.gz", sep="\t", header=FALSE)
rownames(umap) <- umap[,1]
umap <- umap[,-1]
colnames(umap) <- c("UMAP1", "UMAP2")

reducedDim(sce, "UMAP") <- umap
colData(sce) <- cbind(colData(sce), meta)

sce
```