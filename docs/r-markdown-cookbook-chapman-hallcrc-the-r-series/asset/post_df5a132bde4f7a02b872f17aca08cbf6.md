
Language engines do not really have to deal with computer languages, but can process any text in a code chunk. First, we show a simple example of an engine that converts the content of a code chunk to uppercase:

```
knitr::knit_engines$set(upper = function(options) {
code <- paste(options$code, collapse = "\n")
if (options$eval)
toupper(code) else code
})
```

The key is that we apply the function toupper to the “code,” and return the result as a single character string (by concatenating all lines of code by \n). Note that toupper() is applied only when the chunk option eval = TRUE, otherwise the original string is returned. This shows you how to make use of chunk options like eval inside the engine function. Similarly, you may consider adding if (options$results == 'hide') return() to the function body to hide the output when the chunk option results = 'hide'. Below is an example chunk that uses the upper engine, with its output:

```
```{upper}
Hello, **knitr** engines!
```
```

HELLO, KNITR ENGINES!

Next we show an example of an alternative Python engine² named py. This engine is implemented by simply calling the python command via the R function system2():

²In practice, you should use the built-in python engine instead, which is based on the reticulate package and supports Python code chunks much better (see Section 15.2).

```
knitr::knit_engines$set(py = function(options) {
code <- paste(options$code, collapse = '\n')
out <- system2(
'python', c('-c', shQuote(code)), stdout = TRUE
)
knitr::engine_output(options, code, out)
})
```

To fully understand the above engine function, you need to know the following:

- 1. Given Python code as a character string (code in the above function), we can execute the code via a command-line call python -c 'code'. That is what system2() does. We collect the (text) output by specifying stdout = TRUE in system2().

- 2. You can pass the chunk options, source code, and text output to the function knitr::engine_output() to generate the final output. This function deals with common chunk options like echo = FALSE and results = 'hide', so you do not need to take care of these cases.

A lot of language engines in knitr are defined in this way (i.e., using system2() to execute commands corresponding to languages). If you are curious about the technical details, you may check out the source code of most language engines in the R source code here: https://github.com/yihui/knitr/blob/master/R/engine.R.

Now we can use the new engine py, e.g.,

```
```{py}
print(1 + 1)
```
```

## 2

You can even override existing language engines in knitr via knitr::knit_engines$set(), if you are sure that your versions are necessary or better than the existing ones. Usually we do not recommend that you do this because it may surprise users who are familiar with existing engines, but we want to make you aware of this possibility anyway.

## 15.2 Run Python code and interact with Python

We know you love Python, so let's make it super clear: R Markdown and knitr do support Python.

To add a Python code chunk to an R Markdown document, you can use the chunk header ```{python}, e.g.,

```
```{python}
print("Hello Python!")
```
```

You can add chunk options to the chunk header as usual, such as echo = FALSE or eval = FALSE. Plots drawn with the matplotlib package in Python are also supported.

The Python support in R Markdown and knitr is based on the reticulate package (Ushey et al., 2020), and one important feature of this package is that it allows two-way communication between Python and R. For example, you may access or create Python variables from the R session via the object py in reticulate:

```
```{r, setup}
library(reticulate)
```
```

Create a variable 'x' in the Python session:

```
```{python}
x = [1, 2, 3]
```
```

Access the Python variable 'x' in an R code chunk:

```
```{r}
py$x
```
```

Create a new variable 'y' in the Python session using R, and pass a data frame to 'y':

```
```{r}
py$y <- head(cars)
```
```

Print the variable 'y' in Python:

```
```{python}
print(y)
```
```

For more information about the reticulate package, you may see its documentation at https://rstudio.github.io/reticulate/.

## 15.3 Execute content conditionally via the asis engine

As its name indicates, the asis engine writes out the chunk content as is. The advantage of using this engine is that you can include some content conditionally—the display of the chunk content is decided by the chunk option echo. When echo = FALSE, the chunk will be hidden. Below is a simple example:

```
```{r}
getRandomNumber <- function() {
sample(1:6, 1)
}
```

```{asis, echo = getRandomNumber() == 4}
According to https://xkcd.com/221/, we just generated a **true** random number!
```
```

The text in the asis chunk will be displayed only if the condition getRandomNumber() == 4 is (randomly) true.

## 15.4 Execute Shell scripts

You can run Shell scripts via the bash or sh or zsh engine, depending on which shell you prefer. Below is a bash example, with the chunk header ````{bash}````:

```
```bash
ls *.Rmd | head -n 5
```
```

```
```
## 00-authors.Rmd
## 01-installation.Rmd
## 02-overview.Rmd
## 03-basics.Rmd
## 04-content.Rmd
```
```

Please note that bash is invoked with the R function system2(). It will ignore profile files like ~/.bash_profile and ~/.bash_login, in which you may have defined command aliases or modified environment variables like the PATH variable. If you want these profile files to be executed just like when you use the terminal, you may pass the argument -l to bash via engine.opts, e.g.,

```
```{bash, engine.opts='-l'}
echo $PATH
```
```

If you want to enable the -l argument globally for all bash chunks, you may set it in the global chunk option in the beginning of your document:

```
knitr::opts_chunk$set(engine.opts = list(bash = "-l"))
```

You can also pass other arguments to bash by providing them as a character vector to the chunk option engine.opts.

## 15.5 Visualization with D3

The R package r2d3 (Luraschi and Allaire, 2018) is an interface to D3 visualizations. This package can be used in R Markdown documents as well as other applications (e.g., Shiny). To use it in R Markdown, you can either call its function r2d3() in a code chunk, or use its d3 engine. The latter requires you to understand the D3 library and JavaScript, which are beyond the scope of this book, and we will leave it to readers to learn them. Below is an example of using the d3 engine to draw a bar chart:

```
```
title: Generate a chart with D3
output: html_document
```
```

First, load the package **r2d3** to set up the 'd3' engine for **knitr** automatically:

```
```{r setup}
library(r2d3)
```
```

Now we can generate data in R, pass it to D3, and draw the chart:

```
```{d3, data=runif(30), options=list(color='steelblue')}
svg.selectAll('rect')
  .data(data)
  .enter()
  .append('rect')
  .attr('width', function(d) {return d * 672; })
  .attr('height', '10px')
  .attr('y', function(d, i) {return i * 16; })
  .attr('fill', options.color);
...
```
```

## 15.6 Write the chunk content to a file via the cat engine

Sometimes it could be useful to write the content of a code chunk to an external file, and use this file later in other code chunks. Of course, you may do this via the R functions like writeLines(), but the problem is that when the content is relatively long, or contains special characters, the character string that you would pass to writeLines() may look awkward. Below is an example of writing a long character string to a file my-file.txt:

```
writeLines("This is a long character string.
It has multiple lines. Remember to escape double quotes \"\", but 'single
quotes' are OK.
I hope you not to lose your sanity when thinking about how many
backslashes you need, e.g., is it
'\\t' or '\\\\t' or '\\\\\\\\t'?",
con = "my-file.txt")
```

This problem has been greatly alleviated since R 4.0.0, because R started to support raw strings in r"( )" (see the help page ?quotes), and you do not need to remember all the rules about special characters. Even with raw strings, it can still be a little distracting for readers to see a long string written to a file explicitly in a code chunk.

The cat engine in knitr has provided a way for you to present text content in a code chunk and/or write it to an external file, without thinking about all the rules about R's character strings (e.g., you need double backslashes when you need a literal backslash).

To write the chunk content to a file, specify the file path in the chunk option engine.opts, e.g. engine.opts = list(file = 'path/to/file'). Under the hood, the list of values specified in engine.opts will be passed to the function base::cat(), and file is one of the arguments of base::cat(). Next we will present three examples to illustrate the use of the cat engine.

### 15.6.1 Write to a CSS file

As shown in Section 7.3, you can embed a css code chunk in an Rmd document to style elements with CSS. An alternative way is to provide a custom CSS file to Pandoc via the css
