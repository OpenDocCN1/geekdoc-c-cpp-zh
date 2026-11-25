```
#' title: Use 'purl()' to extract R code
#' ---
#'
#' The function 'knitr::purl()' extracts R code chunks from
#' a ****knitr**** document and save the code to an R script.
#'
#' Below is a simple chunk:
#'
## ---- simple, echo=TRUE------------------------------------------------
1 + 1
#'
#'
#' Inline R expressions like 'r 2 * pi' are ignored by default.
#'
#' If you do not want certain code chunks to be extracted,
#' you can set the chunk option 'purl = FALSE', e.g.,
#'
```

Note that code chunks with the option purl = FALSE will be excluded in the R script.

Inline R expressions are ignored by default. If you want to include them in the R script, you need to set the global R option options(knitr.purl.inline = True) before calling knitr::purl().

# 3.5 R Markdown Notebooks

As mentioned in Section 2.22² of the R Markdown Definitive Guide (Xie et al., 2018), there are several ways to compile an Rmd document. One of them is to use R Markdown Notebooks, with the output format html_notebook, e.g.,

```
---
title: An R Markdown Notebook
output: html_notebook
---
```

When you use this output format in RStudio, the Knit button on the toolbar will become the Preview button.

The main advantage of using notebooks is that you can work on an Rmd document iteratively in the same R session. You can run one code chunk at a time by clicking the green arrow button on each chunk, and you will see the text or plot output in the editor. When you click