```
a = round(rnorm(1), 4)
)
## [1] "The value of `a` is -0.1636, so `a + 1` is 0.8364."
```

This means that if you have an Rmd document that contains some dynamic parts in {{ }}, you may apply knit_expand() on the document, and then call knit() to compile it. For example, here is a template document named template.Rmd:

```
# Regression on {{i}}
...
{r lm-{{i}}
lm(mpg ~ {{i}}, data = mtcars)
...
```

We can build linear regression models using mpg against all other variables one by one in the mtcars dataset:

```
---{r, echo=FALSE, results='asis'}
src = lapply(setdiff(names(mtcars), 'mpg'), function(i) {
knitr::knit_expand('template.Rmd')
})
res = knitr::knit_child(text = unlist(src), quiet = TRUE)
cat(res, sep = '\n')
---
```

If you find it difficult to understand this example, please see Section 11.11 for the meaning of the chunk option results = 'asis', and Section 16.4 for the usage of knitr::knit_child().

# 14.8 Allow duplicate labels in code chunks (*)

By default, knitr does not allow duplicate code chunk labels in the document. Duplicate labels will result in an error when the document is knitted. This occurs most frequently when a code chunk is copied and pasted within a document. You may have seen an error message like this:

```
processing file: myfile.Rmd
Error in parse_block(g[-1], g[1], params.src, markdown_mode):
Duplicate chunk label 'cars'
Calls: <Anonymous> ... process_file -> split_file -> lapply ->
```