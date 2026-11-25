
since she has only ever lived in the United States, she has been told that she does not really know what that actually means.

## Installation

To use R Markdown, you have to install R (R Core Team, 2020) and the R package **rmarkdown** (Allaire et al., 2020b).

```
# install the rmarkdown package from CRAN in R
install.packages("rmarkdown")
```

```
# or install from GitHub if you want to test the
# development version
if (!requireNamespace("remotes")) install.packages("remotes")
remotes::install_github("rstudio/rmarkdown")
```

Unless you have a favorite editor or IDE (Integrated Development Environment), we recommend that you also install the RStudio IDE (https://www.rstudio.com). RStudio is not required, but it will make it easier for an average user to work with R Markdown because of the strong editor support. If you choose not to use the RStudio IDE, you will need to install Pandoc (see Section 1.1), which is the tool used by **rmarkdown** to convert Markdown to other document formats.

If you need to create PDF output, you may need to install LaTeX (Section 1.2) and certain LaTeX packages (Section 1.3).

### 1.1 Use a Pandoc version not bundled with the RStudio IDE

The RStudio IDE has bundled a version of Pandoc, so you do not need to install Pandoc by yourself if you are using the RStudio IDE. However, the bundled version is often not the latest, or may not be the exact version that you want. You can choose to install a separate copy of Pandoc by yourself. Please keep in mind that the bundled version may be more thoroughly tested with R Markdown, because most RStudio users may just use the bundled version. If you want to go with a different version (especially a higher version), you might run into problems that have not been discovered by other R Markdown users or developers.

There are detailed instructions on how to install Pandoc on different platforms on the Pandoc website at https://pandoc.org/installing.html. If you have installed Pandoc by yourself and want to use that specific version, you may inform the **rmarkdown** package by calling the function `rmarkdown::find_pandoc()`, e.g.,

```
# to find a specific version
rmarkdown::find_pandoc(version = "2.9.1")

# to find Pandoc under a specific directory
rmarkdown::find_pandoc(dir = "~/Downloads/Pandoc")

# ignore the previously found Pandoc and search again
rmarkdown::find_pandoc(cache = FALSE)
```

As you can see in the above code chunk, there are several ways to find a version of Pandoc. By default, `rmarkdown::find_pandoc()` tries to find the highest version of Pandoc in your system. Once found, the version information is cached, and you can invalidate the cache with `cache = FALSE`. Please see the help page `?rmarkdown::find_pandoc` for the potential directories under which the pandoc executable may be found.

This function can be called either inside or outside an Rmd document. If you want an Rmd document to be compiled by a specific version of Pandoc installed on your computer, you may call this function in any code chunk in the document, e.g., in a setup chunk:

```
```{r, setup, include=FALSE}
rmarkdown::find_pandoc(version = '2.9.1')
```
```

### 1.2 Install LaTeX (TinyTeX) for PDF reports

If you would like to create PDF documents from R Markdown, you will need to have a LaTeX distribution installed. Although there are several traditional options including MiKTeX, MacTeX, and TeX Live, we recommend that R Markdown users install TinyTeX.

TinyTeX is a custom LaTeX distribution based on TeX Live that is relatively small in size, but functions well in most cases, especially for R users. Installing or running TinyTeX does not require sysadmin privileges. You can install TinyTeX with the R package **tinytex** (Xie, 2020e):

```
tinytex::install_tinytex()
# to uninstall TinyTeX, run tinytex::uninstall_tinytex()
```

Please note that “tinytex” refers to the R package, and “TinyTeX” refers to the LaTeX distribution. There are two advantages of using TinyTeX:

- 1. TinyTeX is lightweight (compared to other LaTeX distributions), cross-platform, and portable. For example, you can store a copy of TinyTeX on your USB drive or other portable devices, and use it on other computers with the same operating system.
- 2. When R Markdown is converted to PDF, Pandoc converts Markdown to an intermediate LaTeX document first. The R package **tinytex** has provided helper functions to compile LaTeX documents to PDF (the main function is `tinytex::latexmk()`). If you use TinyTeX and certain LaTeX packages are required but not installed, **tinytex** will try to automatically install them for you. It will also try to compile the LaTeX file for a sufficient number of times to make sure all cross-references are resolved.

If you are interested in the technical details, you may check out the article Xie (2019b) and the FAQ page at https://yihui.org/tinytex/faq/.

1 https://yihui.org/tinytex/

2 Actually, we recommend that you **do not** use your root privilege (i.e., sudo) to install TinyTeX on Linux or macOS, if you are the only user of your system.

### 1.3 Install missing LaTeX packages

When you compile a document to PDF through LaTeX, you may run into errors like these:

```
! LaTeX Error: File 'ocgbase.sty' not found.
```

```
!pdfTeX error: pdflatex (file 8r.enc):
cannot open encoding file for reading

!pdfTeX error: /usr/local/bin/pdflatex (file tcrn0700):
Font tcrn0700 at 600 not found
```

If you are using TinyTeX as introduced in Section 1.2, usually you do not need to deal with such errors, since **tinytex** (Xie, 2020e) will automatically deal with them, but if you run into such errors anyway, it is still easy to install the missing LaTeX package(s) via `tinytex::parse_install()`. This function takes the path of the LaTeX log file as the input, tries to figure out the missing packages automatically, and installs them if they are found on CTAN (the Comprehensive TEX Archive Network, https://ctan.org). The LaTeX log file typically has the same base name as your input document, and has an extension `.log`. If you cannot find this log file, you can pass the error message to the text argument of this function. Both ways should work:

```
# if the log file is filename.log
tinytex::parse_install("filename.log")

# or use the 'text' argument
tinytex::parse_install(
  text = "! LaTeX Error: File 'ocgbase.sty' not found."
)
# it will install the "ocgx2" package
```

If you do not use TinyTeX, the R package **tinytex** can still help you figure out the LaTeX package names from the error log—use the function `tinytex::parse_packages()`, e.g.,

```
# if the log file is filename.log
tinytex::parse_packages("filename.log")

# or use the 'text' argument
tinytex::parse_packages(
  text = "! LaTeX Error: File 'ocgbase.sty' not found."
)
# it should return "ocgx2"
```

Once you know the package names, you can install them with the package manager of your LaTeX distribution.

If you are using MiKTeX instead, it can also install missing packages automatically. During the installation of MiKTeX, be sure to check the setting “Always install missing packages on-the-fly.” If you have already installed it without this setting, you can still change it in the MiKTeX Console.³

³ https://github.com/rstudio/rmarkdown/issues/1285#issuecomment-374340175

## Conceptual Overview

The goal of this text is to showcase many tips and tricks for getting the most value from R Markdown. The following chapters demonstrate techniques to write more efficient and succinct code and to customize your output. Before we begin, it may be helpful to learn just a bit more about how R Markdown works, to help us to understand, remember, apply, and “remix” these tricks. In this section, we provide a brief overview of the process of knitting a document and the “key levers to pull” to change the output. This material is not necessary to understand the subsequent chapters (so feel free to skip ahead!), but it may help you to build a richer mental model for how all the pieces fit together.

### 2.1 What happens when we render?

R Markdown combines several different processes together to create documents, and one of the main sources of confusion from R Markdown is how all the components work together.¹ Fortunately, as a user, it is not essential to understand all the inner workings of these processes to be able to create documents. However, as a user who may be seeking to alter the behavior of a document, it is important to understand which component is responsible for what. This makes it a lot easier to seek help as you can target your searches on the correct area.

The basic workflow structure for an R Markdown document is shown in Figure 2.1, highlighting the steps (arrows) and the intermediate files that are created before producing the output. The whole process is implemented via the function `rmarkdown::render()`. Each stage is explained in further detail below.

¹ Allison Horst has created an amusing artwork that describes the R Markdown process as wizardry: https://github.com/allisonhorst/stats-illustrations/raw/master/rstats-artwork/rmarkdown_wizards.png. As a matter of fact, the cover image of this book was adapted from this artwork.
