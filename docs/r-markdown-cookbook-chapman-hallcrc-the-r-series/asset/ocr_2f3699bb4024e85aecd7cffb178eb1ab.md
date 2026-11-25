For example, the template for the output format MonashEBSTemplates:memo allows you to use a variable branding in the YAML metadata to control whether to include the brand logo of Monash University. This is achieved by an if statement in the template that looks like this:

```
```
$1f(branding)$96
\includegraphics[height=1.5cm]{monash2}
\vspace*{-0.6cm}
$else$
\vspace*{-1cm}
$endif$
```
```

# ## 6.11 Write raw LaTeX code

By default, Pandoc will preserve raw LaTeX code in Markdown documents when converting the document to LaTeX, so you can use LaTeX commands or environments in Markdown. However, sometimes your LaTeX code might be too complex for Pandoc to parse, in which case Pandoc will treat the content as normal Markdown. The consequence is that special LaTeX characters maybe escaped, e.g., Pandoc may convert a backslash \\ to \\textbackslash{}}.

To make sure that Pandoc does not touch the raw LaTeX code in your Markdown document, you may wrap the code in a fenced code block with the attribute =latex, e.g.,

```
```
::: {=latex}
\begin{tabular}{l1}
A & B \\
A & B \\
\end{tabular}
:::
```
```

Do not forget the equal sign before latex, i.e., it is =latex instead of latex. This feature requires a Pandoc version higher than 2.0 (check rmarkdown::pandoc_version()).

# ## 6.12 For hardcore LaTeX users (*)

R Markdown is certainly not the best possible document format for authoring or typesetting documents. Simplicity is both its advantage and disadvantage. LaTeX is much more powerful