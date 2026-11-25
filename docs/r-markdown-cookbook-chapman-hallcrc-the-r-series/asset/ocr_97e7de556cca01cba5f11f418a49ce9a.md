You can use negative indices, too. For example, echo = -2 means to exclude the second expression of the source code in the output.

Similarly, you can choose which plots to show or hide by using indices for the fig.keep option. For example, fig.keep = 1:2 means to keep the first two plots. There are a few shortcuts for this option: fig.keep = "first" will only keep the first plot, fig.keep = "last" only keeps the last plot, and fig. keep = "none" discards all plots. Note that the two options fig.keep = "none" and fig.show = "hide" are different: the latter will generate plots but only hide them, and the former will not generate plot files at all.

For source code blocks in the html_document output, if you do not want to completely omit them (echo = FALSE), you may see Section 7.5 for how to fold them on the page, and allow users to unfold them by clicking the unfolding buttons.

# ## 11.8 Hide everything from a chunk

Sometimes we may want to execute a code chunk without showing any output at all. Instead of using separate options mentioned inSection 11.7, we can suppress the entire output of the code chunk using a single option include = FALSE, e.g.,

```
```{r, include=FALSE}
# any R code here
```
```

With include = FALSE, the code chunk will be evaluated (unless eval= FALSE), but the output will be completely suppressed—you will not see any code, text output, messages, or plots.

# ## 11.9 Collapse text output blocks into source blocks

If you feel there is too much spacing between text output blocks and source code blocks in the output, you may consider collapsing the text output into the source blocks with the chunk option collapse = TRUE. This is what the output looks like when collapse = TRUE:

```
1 + 1
```