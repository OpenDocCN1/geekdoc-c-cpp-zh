The AST gives you the structured data, so you know for sure that you are modifying the expected elements.

Pandoc has extensive documentation on Lua filters at https://pandoc.org/lua-filters.html, where you can find a large number of examples. You can also find some filters written by the community in the GitHub repository at https://github.com/pandoc/tua-filters.

In the R Markdown world, below is an incomplete list of packages that have made use of Lua filters (usually they are in the inst/directory):

+   The rmarkdown package(https://github.com/rstudio/rmarkdown)contains filters that insert page breaks (see Section 4.1) and generate custom blocks (see Section 9.6).

+   The pagedown package (Xie et al., zozob) contains filters that help implement footnotes and the list of figures on HTML pages.

+   The govdown package (Garmonsway, zozo) contains filters to convert Pan-doc's fenced Divs to appropriate HTML tags.

You can also find an example in Section 5.1.2 in this book, which shows you how to change the text color with a Lua filter.

For R Markdown users who do not want to create R packages to ship the Lua filters (like the above packages), you may store these Lua scripts anywhere on your computer, and apply them through the pandoc_args option of an R Markdown output format, e.g.,

```
output:
html_document:
  pandoc_args:
    - --lua-filter=raise-header.lua
```