# Onboarding Material for WEHI Interns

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
devtools::install_github("SaskiaFreytag/schex")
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

# Github Basics
This tutorial is for students who need to modify code base on Github, but have no experience with Git before.<br>  
Git is a type of *version control system*. When developing in a team setting, version control allows developers to write code locally, before pushing to the remote code base and making the change visible to everyone. It also allows you to save previous versions, so you can revert back to previous versions if errors occur.<br>  
**Step 1: Install Git on the local machine**<br>
Follow instructions at : https://git-scm.com/book/en/v2/Getting-Started-Installing-Git<br>  
**Step 2: Get the remote repository URL**<br>
To edit code safely, you may need to ask your supervisor for an invitation to the remote repository. Then to clone the code base onto your local machine, first copy the repository URL as shown in the following example<br>
![git_example](https://github.com/WEHI-ResearchComputing/bioconductor_maintenance/assets/140672028/1bb27cbd-5144-4bed-b04e-a6bb89ca169b)<br>  
**Step 3: Make a local copy of the repository**<br>
Open a command window (E.g. PowerShell on Windows)  on your local machine, change directory to where you want to create the local copy, then clone using
```
git clone [clone URL]
```
**Step 4: Using git to stage changes**<br>
After making changes to files on your local machine, open command window again to stage the changes. Change directory to where the code is and use command:
```
git add . 
```
To stage only specific files:
```
git add [filename]
```
**Step 5: Commit changes to local repository**<br>
Add the files to local repository using command:
```
git commit -m "message"
```
Note: Ensure that the "message" is meaningful to descirbe the changes made in this commit<br>  
**Step 6: Push changes to remote repository**<br>
At this step, if you want to make your change visible to everyone, use the following command to push changes to the remote repository. 
``` 
git push origin [branch name]
```
After pushing changes once, git will remember your remote branch and further pushs can be made with simply
```
git push
```
**Step 7: Last thing to remember - git pull**<br>
Remember if you are not the only one working on the project, use git pull each time before you start working on the code. This ensures your local code is up to date with the remote repository, so you are not missing out on changes made by others
```
git pull
```





