will evaluate the first, third, and fourth expressions, and eval = - (4:5) will evaluate all expressions except the fourth and fifth.

# A.1.2 Text output

+   • echo: (TRUE; logical or numeric) Whether to display the source code in the output document. Besides TRUE/FALSE, which shows/hides the source code, we can also use a numeric vector to choose which R expression(s) to echo in a chunk, e.g., echo = 2 : 3 means to echo only the 2nd and 3rd expressions, and echo = -4 means to exclude the 4th expression.

+   • results: ('markup'; character) Controls how to display the text results. Note that this option only applies to normal text output (not warnings, messages, or errors). The possible values are as follows:

+   – markup: Mark up text output with the appropriate environments depending on the output format. For example, for R Markdown, if the text output is a character string "[1] 1 2 3", the actual output that knitr produces will be:

```
---
[1] 1 2 3
---
```

In this case, results='markup' means to put the text output in fenced code blocks ('').

+   – asis: Write text output as-is, i.e., write the raw text results directly into the output document without any markups.

```
---
{r, results='asis'}
cat("I'm raw **Markdown** content.\n")
---
```

+   – hold: Hold all pieces of text output in a chunk and flush them to the end of the chunk.

+   – hide (or FALSE): Hide text output.

+   • collapse: (FALSE; logical) Whether to, if possible, collapse all the source and output blocks from one code chunk into a single block (by default, they are written to separate blocks). This option only applies to Markdown documents.

+   • warning: (TRUE; logical) Whether to preserve warnings (produced by warning ()) in the