# 9.4 Multiple figures side by side

You can place multiple figures side by side using the fig. show.” hold” along with the out.width option. In the example below, we have set out.width=“50%” (see Figure 9.2 for the output):

```
```{r figures-side, fig.show="hold", out.width="50%"}
par(mar = c(4, 4, .1, .1))
plot(cars)
plot(mpg ~ hp, data = mtcars, pch = 19)
```
```

![](bbox=[0.05, 0.33, 0.95, 0.6])

FIGURE 9.2: Side-by-side figures.

This simple approach works for both PDF and HTML output.

If you want to use sub-figures when there are multiple plots in a figure, you may see Section 6.6, but please note that sub-figures are only supported in LaTeX output.

# 9.5 Write raw content (*)

The technique introduced in Section 6.11 is actually a general technique. You can protect any complex raw content in Markdown by specifying the content as “raw.” For example, if you want to write raw HTML content, you can use the attribute =html: