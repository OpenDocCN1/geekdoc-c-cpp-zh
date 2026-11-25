in the output. The inline expression is gone because it is substituted by an empty string. However, that is only the first step. To show something verbatim in the output, the syntax in Markdown is to wrap it in a code block (indent by four spaces or use backtick fences). This will be the actual source if you want to see the output above:

```
...
```{r, eval=TRUE}' r "
1 + 1
...
```

Why four backticks? That is because you have to use at least N+i backticks to wrap up N backticks.

# 5.6.1 Show a verbatim inline expression

There are multiple ways to show a verbatim inline expression. The first way is to break the inline expression after ‘ r, e.g.,

```
This will show a verbatim inline R expression r
1+1`` in the output.
```

In the output document, you should see:

> This will show a verbatim inline R expression ‘ r 1+1’in the output.

The trick works for two reasons: (i) a single line break is often the same as a space to Markdown parsers (by comparison, two consecutive line breaks means starting a new paragraph); (z) knitr requires a space after ‘ r to parse it; if the space is missing, it will not be treated as an inline expression.

Another way to show a verbatim inline R expression is to wrap the R code in knitr::inline_expr(), e.g.,

```
This will show a verbatim inline R expression
`` `r knitr::inline_expr("1+1")` `` in the output.
```

I'd recommend the second way, because the first way is more or less a hack taking advantage of the Markdown syntax and knitr's parser.