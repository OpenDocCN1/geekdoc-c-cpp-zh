```
Conditionally include the appendix:

```{r, child=if (!BOSS_MODE) 'appendix.Rmd'```
```

Or if you are writing a news report on a football game that has not taken place yet, you may include different child documents depending on the outcome, e.g, child = if (winner == 'brazil') 'brazil.Rmd' else 'germany. . Rmd'. Then as soon as the game (between Germany and Brazil) is finished, you can publish your report.

Another way to compile child documents is the function knitr:: : knit_child (). You can call this function in an R code chunk or an inline R expression, e.g.,

```
``` ir, echo=FALSE, results='asis'
res <- knitr::knit_child('child.Rmd', quiet = TRUE)
cat(res, sep = '\n')
```
```

The function knit_child() returns a character vector of the knitted output, which we can write back to the main document with cat() and the chunk option results = 'as-is'.

You can even use a child document as a template, and call knit_child () on it repeatedly with different parameters. In the example below, we run a regression using mpg as the response variable and each of the rest of variables in the mtcars data as the explanatory variable.

```
``` fr, echo=FALSE, results='asis'
res <- lapply(setdiff(names(mtcars), 'mpg'), function(x) {
knitr::knit_child(text = c(
'## Regression on "' x '"'
'',
'```{r}',
"'lm(mpg ~ ., data = mtcars[, c("mpg", x))]',
'```'
''),
envir = environment(), quiet = TRUE)
})
cat(unlist(res), sep = '\n')
```
```

To make the above example self-contained, we used the text argument of knit_child()