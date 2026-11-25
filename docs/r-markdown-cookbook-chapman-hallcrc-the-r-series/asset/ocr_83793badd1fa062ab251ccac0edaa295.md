In contrast, the output field is used by **rmarkdown** to apply the output format function rmarkdown : : html_document () in the rendering process. We can further influence the rendering process by passing arguments to the output format that we are specifying in output. For example, writing:

```
output:
html_document:
  toc: true
  toc_float: true
```

is the equivalent of telling rmarkdown : : render() to apply the output format rmarkdown::html_document(toc = TRUE, toc_float = TRUE). To find out what these options do, and to learn about other possible options, you may run ?rmarkdown::html_document in your R console and read the help page. Note that output: html_document is equivalent to output: rmarkdown::html_document. When an output format does not have a qualifier like rmarkdown::, it is assumed that it is from the **rmarkdown** package, otherwise it must be prefixed with the R package name, e.g., bookdown::html_document2.

The YAML header can also influence our content and code if we choose to use parameters in YAML, as described in Section 17.4. In short, we can include variables and R expressions in this header that can be referenced throughout our R Markdown document. For example, the following header defines start_date and end_date parameters, which will be reflected in a list called params later in the R Markdown document. Thus, if we want to use these values in our R code, we can access them via params$start_date and params$end_date.

```
---
title: My RMarkdown
author: Yihui Xie
output: html_document
params:
  start date: '2020-01-01'
  end date: '2020-06-01'
---
```

# 2.2.2 Narrative