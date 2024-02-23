# Onboarding for WEHI Interns

## Basic reading material for Bioconductor and Schex:
* 2024-02 [schex final presentation from Matthew, Wancheng, and Zimo](https://wehieduau.sharepoint.com/:v:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/schex%20Bioconductor/2024-02%20Schex%20final%20presentation%20Summer%202324%20-%20Matthew,%20Wancheng,%20Zimo.mp4?csf=1&web=1&e=EP9cgg&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D) and their corresponding [2024-02 summary report](https://wehieduau.sharepoint.com/:w:/r/sites/StudentInternGroupatWEHI/Shared%20Documents/schex%20Bioconductor/Summer%202023%20-%202024%20Technical%20notes/schex%20RCP%230013%20RCP%20Student%20Internship%20Program%20Summary%20-%20Summer%2023_24.docx?d=w71771ae846b140db88b8abc50c24934b&csf=1&web=1&e=ZXWogt)
* Bioconductor about: https://www.bioconductor.org/about/
* Bioconductor contribution: https://contributions.bioconductor.org/index.html and Use devel Bioconductor - https://contributions.bioconductor.org/use-devel.html
* Bioconductor paper: https://www.nature.com/articles/nmeth.3252
* R packages might be useful - https://r-pkgs.org/
* Bioconductor on Milton, the WEHI HPC (WEHI staff only link): https://wehieduau.sharepoint.com/sites/rc2/SitePages/Installing-software.aspx#bioconductor
* OSCA: Orchestrating Single-Cell Analysis: https://bioconductor.org/books/release/OSCA/
* Schex Bioconductor Paper: https://academic.oup.com/bioinformatics/article/36/7/2291/5651017?login=false
* Schex R package information: https://bioconductor.org/packages/release/bioc/html/schex.html
* Github Repository for R package: https://github.com/SaskiaFreytag/schex

# Package set up 
**1. R version to download** - https://cran.r-project.org/bin/windows/base/rdevel.html<br>
&nbsp;&nbsp;&nbsp;(Recommended to download R studio as well)<br>
**2. Install development version of Bioconductor using code**
```
if (!requireNamespace("BiocManager", quietly=TRUE))
    install.packages("BiocManager")
BiocManager::install(version="devel")
BiocManager::valid()
```
**3. Install development version of schex**
```
install.packages("devtools")
devtools::install_github("SaskiaFreytag/schex@devel")
```
**4. Packages you may need to install to use Schex:**
* SingleCellExperiment:
```
install.packages('SingleCellExperiment')
```
* TENXPBMCData (The dataset):
```
if (!require("BiocManager", quietly = TRUE)) 
    install.packages("BiocManager") 
BiocManager::install("TENxPBMCData") 
```
* Scater:
```
if (!require("BiocManager", quietly = TRUE)) 
    install.packages("BiocManager") 
BiocManager::install("scater") 
```
* Scran: 
```
if (!require("BiocManager", quietly = TRUE)) 
    install.packages("BiocManager") 
BiocManager::install("scran") 
```
* Seurat (only used to show conversion from Seurat to SingleCellExperiment):
```
install.packages('Seurat')
```
**5. Quick test using the code:**
```
library(TENxPBMCData)
library(scater)
tenx_pbmc3k <- TENxPBMCData(dataset = "pbmc3k")
rm_ind <- calculateAverage(tenx_pbmc3k) < 0.1
tenx_pbmc3k <- tenx_pbmc3k[!rm_ind, ]
tenx_pbmc3k <- logNormCounts(tenx_pbmc3k)
tenx_pbmc3k <- runPCA(tenx_pbmc3k)
tenx_pbmc3k <- make_hexbin(tenx_pbmc3k, 10, dimension_reduction = "PCA")
plot_hexbin_density(tenx_pbmc3k)
```
**6. Tips**<br>
When working on the package, it is suggested to set your working directory to where the cloned repository is located, then use devtools to load the schex package from there instead of installing it. This way, when you want to test your code, you don't have to push the changes, then having to reinstall the package. You can simply use the following to load the cloned repository as if it was installed as a package with all your edits:
```
devtools::load_all("schex")
```
It is suggested to put these in a script, and also add the libraries/examples you often use to the script as well, this way you can load everything easily when you start RStudio.<br>

If you want to test the changes to a single file, you can tick the "source on save" checkbox instead of having to reload the entire package.

To update the documentation such as DESCRIPTION, NAMESPACE, files in the man folder etc. you can use this command:
```
devtools::document("schex")
```

Initially when you want to view the vignettes using browseVignettes("schex"), it may return as no vignettes found, this is because you need to build it locally first, you can do so by using this command:
```
devtools::build_vignettes("schex")
```