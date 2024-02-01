# R Packages
This is a starting point for R packages and how they are structured.
## File structure
This section describes the main files and repositories that are necessary to establish an R package. 
### DESCRIPTION
This provides the meta data about your package, which is every important detail that you would need to know to describe the package. Some of these include:
* Title: one line description of what the package does
* Description: more detailed description than the title
* Authors@R: the package authors or creators
* Imports: Packages that are needed by your users at runtime and will be installed when users install your package
* Suggests: Packages that are needed for development tasks or that might unlock optional functionality for users, but not absolutely required for the package to run. 
* Depends: Same as Imports, but allows you to state a minimum version for the packages to run at.
### NAMESPACE
This file imports packages that you need for the running of your package. It also exports the functions that the users of your package can use upon installation
### R Repository:
This is the repository where all your functions that define your package are kept. These can be helper functions are the standard function.
### man files:
These are R documentation files which are similar to LaTex. These files will be used to show the description of your defined functions. These descriptions are usually written in your R files as comments, so in order to update the man files directly from the R files, use:
```r
devtools::document("file path")
```
### tests:
This repository is for the unit tests and has 2 parts:
* testthat.R: which loads all the libraries that are needed to run the unit tests
* testthat repository: Has all the unit tests for the functions defined in your package.

### Vignettes:
Defines all the vignettes that are part of the package.
A vignette is a long-form guide to your package, to look at some vignettes use:
```r
browseVignettes("schex")
```
 