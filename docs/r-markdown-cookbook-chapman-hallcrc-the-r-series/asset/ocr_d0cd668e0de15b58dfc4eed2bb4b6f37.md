# # Installation

To use R Markdown, you have to install R (R Core Team, 2020) and the R package **rmarkdown** (Allaire et al., 2020b).

```
# install the rmarkdown package from CRAN in R
install.packages("rmarkdown")
```

```
# or install from GitHub if you want to test the
# development version
if ( !requireNamespace("remotes")) install.packages("remotes")
remotes ::install_github ("rstudio/rmarkdown")
```

Unless you have a favorite editor or IDE (Integrated Development Environment), we recommend that you also install the RStudio IDE (https://www.rstudio.com). RStudio is not required, but it will make it easier for an average user to work with R Markdown because of the strong editor support. If you choose not to use the RStudio IDE, you will need to install Pandoc (see Section 1.1), which is the tool used by **rmarkdown** to convert Markdown to other document formats.

If you need to create PDF output, you may need to install LaTeX (Section 1.2) and certain LaTeX packages (Section 1.3).

# ## 1.1 Use a Pandoc version not bundled with the RStudio IDE

The RStudio IDE has bundled a version of Pandoc, so you do not need to install Pandoc by yourself if you are using the RStudio IDE. However, the bundled version is often not the latest, or may not be the exact version that you want. You can choose to install a separate