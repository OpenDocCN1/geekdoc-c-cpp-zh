To fully understand the above engine function, you need to know the following:

+   1. Given Python code as a character string (code in the above function), we can execute the code via a command-line call python -c 'code'. That is what system2() does. We collect the (text) output by specifying stdout = TRUE in system2().

+   2. You can pass the chunk options, source code, and text output to the function knitr::engine_output() to generate the final output. This function deals with common chunk options like echo = FALSE and results = 'hide', so you do not need to take care of these cases.

A lot of language engines in knitr are defined in this way (i.e., using system2() to execute commands corresponding to languages). If you are curious about the technical details, you may check out the source code of most language engines in the R source code here: https://github.com/yihui/knitr/blob/master/R/engine.R.

Now we can use the new engine py, e.g.,

```
```{py}
print(1 + 1)
```
```

## 2

You can even override existing language engines in knitr via knitr::knit_engines$set(), if you are sure that your versions are necessary or better than the existing ones. Usually we do not recommend that you do this because it may surprise users who are familiar with existing engines, but we want to make you aware of this possibility anyway.

# 15.2 Run Python code and interact with Python

We know you love Python, so let's make it super clear: R Markdown and knitr do support Python.

To add a Python code chunk to an R Markdown document, you can use the chunk header ```{python}, e.g.,