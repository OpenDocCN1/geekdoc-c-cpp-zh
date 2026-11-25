
else
  -- for other format return unchanged
  return el
end
end
...

Now we can test the filter with some text in brackets with the ‘color’ attribute, e.g.,
> Roses are [red and **bold**]{color="red"} and
> violets are [blue]{color="blue"}.

In this example, we implicitly used a Pandoc Markdown extension named bracketed_spans, which allows us to write text with attributes, e.g., [text] {.class attribute="value"}. The Lua filter defined in the cat code chunk² puts text in <span style="color: ... ">...</span> if the output format is HTML, and in \textcolor{ ... }{ } if the output format is LaTeX. The Lua filter is written to a file color-text.lua, and enabled through the command-line option --lua-filter passed to Pandoc via the pandoc_args option of the output formats.

²If you are not familiar with cat code chunks, please see Section 15.6. We used this engine here to conveniently write out a chunk to a .lua file, so we do not have to manage the Lua script in a separate file color-text.lua. If you do not want to use the cat engine, you can definitely copy the Lua code and save it to a separate file, instead of embedding the Lua code in a code chunk.

Compared to the previous method, the advantage of using the Lua filter is that you can still use Markdown syntax inside the brackets, whereas using the R function colorize() in the previous section does not allow Markdown syntax (e.g., colorize(' **bold**') will not be bold).

## 5.2 Indent text

As mentioned in Section 4.12, whitespaces are often meaningless in Markdown. Markdown will also ignore spaces used for indentation by default. However, we may want to keep the indentation in certain cases, e.g., in verses and addresses. In these situations, we can use line blocks by starting the line with a vertical bar (|). The line breaks and any leading spaces will be preserved in the output. For example:³

```
| When dollars appear it's a sign
| that your code does not quite align
| Ensure that your math
| in xaringan hath
| been placed on a single long line
```

The output is:

> When dollars appear it's a sign
> that your code does not quite align
> Ensure that your math
> in xaringan hath
> been placed on a single long line

³This is a limerick written by Claus Ekstrøm https://yihui.org/en/2018/06/xaringan-math-limerick/.

The lines can be hard-wrapped in the Markdown source. If the continuation line begins with a space, the previous line break and the leading spaces on this line will be ignored as usual. For example:

```
| Hiring Manager
| School of Ninja,
Hacker's University
| 404 Not Found Road,
Undefined 0x1234, NA
```

The output is:

Hiring Manager
School of Ninja, Hacker's University
404 Not Found Road, Undefined 0x1234, NA

You can see that the line break after “School of Ninja” was ignored.

## 5.3 Control the width of text output

Sometimes the text output printed from R code may be too wide. If the output document has a fixed page width (e.g., PDF documents), the text output may exceed the page margins. See Figure 5.1 for an example.

The R global option width can be used to control the width of printed text output from some R functions, and you may try a smaller value if the default is too large. This option typically indicates a rough number of characters per line (except for East Asian languages). For example:

```
The output is too wide in this chunk:
```{r}
options(width = 300)
matrix(runif(100), ncol = 20)
```
The output of this chunk looks better:
```{r}
options(width = 60)
matrix(runif(100), ncol = 20)
```
```

Not all R functions respect the width option. If this option does not work, your only choice may be to wrap the long lines of text. This is actually the default behavior of the html_document output format. If the HTML output format that you are using does not wrap the long lines, you may apply the CSS code below (see Section 7.1 for instructions):

```
pre code {
  white-space: pre-wrap;
}
```

For PDF output, it is trickier to wrap the lines. One solution is to use the LaTeX package listings, which can be enabled via the Pandoc argument --listings. Then you have to set an option for this package, and the setup code can be included from an external LaTeX file (see Section 6.1 for how), e.g.,

```
---
output:
  pdf_document:
    pandoc_args: --listings
    includes:
      in_header: preamble.tex
---
```

In preamble.tex, we set an option of the listings package:

```
\lstset{
  breaklines=true
}
```

If you do not like the appearance of code blocks with listings, you can set up other listings options in \lstset{}, e.g., you may change the font family with basicstyle=\ttfamily. You can find more information about this package in its documentation: https://ctan.org/pkg/listings.

Figure 5.1 shows the default pdf_document output that contains wide text, which exceeds the page margin. Figure 5.2 shows the PDF output when we use the listings package to wrap the text.

![](img/50df2e4cd922aed887181e4d3351916e_90_0.png)

FIGURE 5.1: Normal text output that is too wide.

## 5.4 Control the size of plots/images

The size of plots made in R can be controlled by the chunk option fig.width and fig.height (in inches). Equivalently, you can use the fig.dim option to specify the width and height in a numeric vector of length 2, e.g., fig.dim = c(8, 6) means fig.width = 8 and fig.height = 6. These options set the physical size of plots, and you can choose to display a different size in the output using chunk options out.width and out.height, e.g., out.width = 50%

You can use the listings package to wrap very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very very long text.

Wrap source code:

```
x <- 'This_is_a_very_very_very_very_very_very_very_very_very_very_very_very_very_very_very_very_very_long_string.'
```

Wrap text output:

```
options(width = 200)
```

```
1:100
```

```
## [1] 1 2 3 4 5 6 7 8
9 10 11 12 13 14 15 16 17 18 19
20 21 22 23 24 25 26 27 28 29
30 31 32 33 34 35 36 37 38 39
40 41 42 43 44 45 46 47 48
## [49] 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66
67 68 69 70 71 72 73 74 75 76
77 78 79 80 81 82 83 84 85 86
87 88 89 90 91 92 93 94 95 96
## [97] 97 98 99 100
```

FIGURE 5.2: Text output wrapped with the listings package.

If a plot or an image is not generated from an R code chunk, you can include it in two ways:

- Use the Markdown syntax ![caption](path/to/image). In this case, you can set the size of the image using the width and/or height attributes, e.g.,

```
We include an image in the next paragraph:
![A nice image.](foo/bar.png){width=50%}
```

- Use the knitr function knitr::include_graphics() in a code chunk. You can use chunk options such as out.width and out.height for this chunk, e.g.,

```
We include an external image with the R function:
```

```
```{r, echo=FALSE, out.width="50%", fig.cap="A nice image."}
knitr::include_graphics("foo/bar.png")
```
```

We used the width 50% in the above examples, which means half of the width of the image container (if the image is directly contained by a page instead of a child element of the page, that means half of the page width). If you know that you only want to generate the image for a specific output format, you can use a specific unit. For example, you may use 300px if the output format is HTML.

## 5.5 Figure alignment

The chunk option `fig.align` specifies the alignment of figures. For example, you can center images with `fig.align = 'center'`, or right-align images with `fig.align = 'right'`. This option works for both HTML and LaTeX output, but may not work for other output formats (such as Word, unfortunately). It works for both plots drawn from R code chunks and external images included via `knitr::include_graphics()`.

## 5.6 Verbatim code chunks

Typically we write code chunks and inline expressions that we want to be parsed and evaluated by **knitr**. However, if you are trying to write a tutorial on using **knitr**, you may need to generate a verbatim code chunk or inline expression that is _not_ parsed by **knitr**, and we want to display the content of the chunk header.

Unfortunately, we cannot wrap the code chunk in another layer of backticks, but instead we must make the code chunk invalid within the source code by inserting `` `r ` `` `` ` `` in the chunk header. This will be evaluated as an inline expression to _an empty string_ by **knitr**. For this example, the following “code chunk” in the source document:

```
```{r, eval=TRUE}`r `
1 + 1
```
```

will be rendered as:

```
```{r, eval=TRUE}
1 + 1
```
```
