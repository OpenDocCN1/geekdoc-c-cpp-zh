The recipes in this book are usually independent of each other, so you can pick up any one to read if you do not have a specific goal in mind.

# Software information and conventions

The basic R session information when compiling this book is as follows:

```
xfun::session_info (c (
  'bookdown', 'knitr', 'rmarkdown', 'xfun'
), dependencies = FALSE)
```

```
## R version 4.0.2 (2020-06-22)
## Platform: x86_64-apple-darwin17.0 (64-bit)
## Running under: macOS Catalina 10.15.5
## 
## Locale: en_US.UTF-8 / en_US.UTF-8 / en_US.UTF-8 / C / en_US.UTF-
## 8 / en_US.UTF-8
## 
## Package version:
## bookdown_0.20.2 knitr_1.29.4 rmarkdown_2.3.2
## xfun_0.16.1
## 
## Pandoc version: 2.10.1
```

We do not add prompts (>= and +) to R source code in this book, and we comment out the text output with two hashes ## by default, as you can see from the R session information above. This is for your convenience when you want to copy and run the code (the text output will be ignored since it is commented out). Package names are in bold text (e.g., **rmarkdown**), and inline code and filenames are formatted in a typewriter font (e.g., `knitr::knit('foo.Rmd')`). Function names are followed by parentheses (e.g., `blogdown::serve_site()`). The double-colon operator :: means accessing an object from a package.

“Rmd” is the filename extension of R Markdown files, and also an abbreviation of R Markdown in this book.

# Acknowledgments

As usual, first I want to thank my employer RStudio for giving me the freedom to work on