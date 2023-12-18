# Onboarding for WEHI Interns

## Basic reading material:
* Bioconductor about: https://www.bioconductor.org/about/
* Bioconductor contribution: https://contributions.bioconductor.org/index.html and Use devel Bioconductor - https://contributions.bioconductor.org/use-devel.html
* Bioconductor paper: https://www.nature.com/articles/nmeth.3252
* R packages might be useful - https://r-pkgs.org/
* Bioconductor on Milton, the WEHI HPC (WEHI staff only link): https://wehieduau.sharepoint.com/sites/rc2/SitePages/Installing-software.aspx#bioconductor

## For schex Bioconductor

* schex paper - https://academic.oup.com/bioinformatics/article/36/7/2291/5651017?login=false
* schex Bioconductor package - https://bioconductor.org/packages/release/bioc/html/schex.html
* GitHub repo to fork - https://github.com/SaskiaFreytag/schex
* Seurat is important - https://satijalab.org/seurat/
* Osca is important - https://bioconductor.org/books/release/OSCA/ and https://bioconductor.org/books/3.17/OSCA.intro/analysis-overview.html#outline
* Shiny features can be dropped if too difficult
* Fixing secondary issues optional
* Improve unit tests optional
* Data available includes PBMC_small in seurat tutorial and TenxPBMC data from OSCA tutorial\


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
**4. Seurat package is also important for analysis, install using:**
```
install.packages('Seurat')
```
**5. Quick test using the code:**
```
library(schex)
library(Seurat)
data("pbmc_small")
pbmc_small <- make_hexbin(pbmc_small, 10, dimension_reduction = "PCA")
plot_hexbin_density(pbmc_small)
```
**6. Tips**<br>
After you have cloned the repository and you want to test the changes you've made, instead of pushing the changes first then reinstalling the package, you can use the following to test the changes first.
```
library(devtools)
load_all("path of your cloned schex folder")
```
It is suggested to put these in a script, and also add the libraries you use often to the script as well, this way you can load everything easily when you start RStudio.
