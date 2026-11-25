
Next we add rules for a new class 'scroll-100' to limit the height to 100px, and add the class to the output of a code chunk via the chunk option 'class.output':

```
```{css, echo=FALSE}
.scroll-100 {
max-height: 100px;
overflow-y: auto;
background-color: inherit;
}
```
```

```
```{r, class.output="scroll-100"}
print(mtcars)
```
```

In the above example, we defined a global maximum height of 300px for all code blocks. Remember that code blocks are placed in <pre> tags in the HTML output. Then we limited the height of <pre> blocks to 100px with class attributes. That is what the CSS selector pre[class] means. By default, text output will be contained in <pre> </pre>, and R code blocks are contained in <pre class="r"> </pre> (note that the <pre> tag has a class attribute here).

The height of the text output from the second R code chunk is also 100px. That is because we assigned a custom class name scroll-100 to the output, and defined the maximum height to be 100px.

If you want to specify different maximum heights for individual code blocks, you may see the example in Section 12.3.

We have defined some CSS rules to limit the height of code blocks. Now we can test if these rules work on code blocks and text output:

```
# pretend that we have a lot of code in this chunk
if (1 + 1 == 2) {
  # of course that is true
  print(mtcars)
  # we just printed a lengthy data set
```

```
## mpg cyl disp hp drat wt qsec vs am gear carb
## Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
## Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
## Datsun 710 22.8 4 108.0 93 3.85 2.320 18.61 1 1 4 1
## Hornet 4 Drive 21.4 6 258.0 110 3.08 3.215 19.44 1 0 3 1
## Hornet Sportabout 18.7 8 360.0 175 3.15 3.440 17.02 0 0 3 2
## Valiant 18.1 6 225.0 105 2.76 3.460 20.22 1 0 3 1
## Duster 360 14.3 8 360.0 245 3.21 3.570 15.84 0 0 3 4
## Merc 240D 24.4 4 146.7 62 3.69 3.190 20.00 1 0 4 2
## Merc 230 22.8 4 140.8 95 3.92 3.150 22.90 1 0 4 2
## Merc 280 19.2 6 167.6 123 3.92 3.440 18.30 1 0 4 4
## Merc 280C 17.8 6 167.6 123 3.92 3.440 18.90 1 0 4 4
## Merc 450SE 16.4 8 275.8 180 3.07 4.070 17.40 0 0 3 3
## Merc 450SL 17.3 8 275.8 180 3.07 3.730 17.60 0 0 3 3
## Merc 450SLC 15.2 8 275.8 180 3.07 3.780 18.00 0 0 3 3
## Cadillac Fleetwood 10.4 8 472.0 205 2.93 5.250 17.98 0 0 3 4
```

Next we add rules for a new class `scroll-100` to limit the height to 100px, and add the class to the output of code chunk via the chunk option `class.output:`

```
print(mtcars)
```

```
## mpg cyl disp hp drat wt qsec vs am gear carb
## Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
## Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
## Datsun 710 22.8 4 108.0 93 3.85 2.320 18.61 1 1 4 1
## Hornet 4 Drive 21.4 6 258.0 110 3.08 3.215 19.44 1 0 3 1
```

FIGURE 7.3: Scrollable code blocks using custom CSS.

## 7.5 Fold all code blocks but show some initially

If code blocks in the output document are potentially distracting to readers, you may choose to fold them initially. Readers can then choose to display them by clicking the fold buttons:

```
output:
html_document:
code_fold: hide
```

You can also choose to unfold all code blocks initially (so readers can choose to fold them later):

```
output:
html_document:
code_fold: show
```

If you fold all code blocks initially, you can specify certain blocks to be unfolded initially with the chunk option class.source = "fold-show", e.g.,

```
---
title: Hide all code blocks and show some initially
output:
html_document:
code_folding: hide
---

```{r}
1 # code is hidden initially
```

```{r class.source = 'fold-show'}
2 # code is shown initially
```

```{r}
3 # also hidden
```
```

You can also do it the other way around, i.e., show all code blocks but hide some of them initially. For example:

```
---
output:
html_document:
code_folding: show
---

```{r}
1 # code is shown initially

:::{r class.source = 'fold-hide'}
2 # code is hidden initially
:::

```

## 7.6 Put content in tabs

One natural way of organizing parallel sections in an HTML report is to use tabsets. This allows readers to view the content of different sections by clicking the tab titles instead of scrolling back and forth on the page.

To turn sections into tabs, you can add a class attribute .tabset to the section header that is one level higher than the headers to be converted to tabs, e.g., adding the .tabset attribute to a level-2 header will convert all subsequent level-3 headers to tabs. Below is a full example:

```
---
title: Use tabs to organize content
output: html_document
---

You can turn parallel sections to tabs in 'html_document' output.

## Results {.tabset}

### Plots

We show a scatter plot in this section.

```{r, fig.dim=c(5, 3)}
par(mar = c(4, 4, .5, .1))
plot(mpg ~ hp, data = mtcars, pch = 19)
```

### Tables

We show the data in this tab.

```{r}
head(mtcars)
```
```

The output is shown in Figure 7.4. Note that you can only see one tab at a time in reality. In this figure, we actually concatenated two screenshots for you to see both tabs.

You can add another attribute `.tabset-pills` to the upper-level section header to add a “pill” effect to the tab, and the tab will have a dark blue background.

```
## Results {.tabset .tabset-pills}
```

By default, the first tab is active (i.e., displayed). If you want a different tab to be displayed initially, you may add the attribute `.active` to it.

To end the tabset, you need to start a new section header of the upper level. The new section header can be empty, e.g.,

```
## Results {.tabset}

### Tab One

### Tab Two

## {-}
```

With the above unnumbered (`{-}`) and empty section header, we can end the tabset and continue to write more paragraphs.

We show a scatter plot in this section.

```
par(mar = c(4, 4, 0.5, 0.1))
plot(mpg ~ hp, data = mtcars, pch = 19)
```

![](img/50df2e4cd922aed887181e4d3351916e_128_0.png)

We show the data in this tab.

```
head(mtcars)
```

| | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.620 | 16.46 | 0 | 1 | 4 | 4 |
| Mazda RX4 Wag | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.875 | 17.02 | 0 | 1 | 4 | 4 |
| Datsun 710 | 22.8 | 4 | 108.0 | 93 | 3.85 | 2.320 | 18.61 | 1 | 1 | 4 | 1 |
| Hornet 4 Drive | 21.4 | 6 | 258.0 | 110 | 3.08 | 3.215 | 19.44 | 1 | 0 | 3 | 1 |
| Hornet Sportabout | 18.7 | 8 | 360.0 | 175 | 3.15 | 3.440 | 17.02 | 0 | 0 | 3 | 2 |
| Valiant | 18.1 | 6 | 225.0 | 105 | 2.76 | 3.460 | 20.22 | 1 | 0 | 3 | 1 |

FIGURE 7.4: Turn sections into tabs.

## 7.7 Embed the Rmd source file in the HTML output file

When you share an HTML output page with others, they may want the Rmd source file, too. For example, they may want to change the Rmd source and compile the report by themselves. You can use the option code_download to embed a copy of the Rmd source file in the HTML output file:

```
output:
  html_document:
    code_download: true
```

After the option is turned on, the HTML output page will contain a download button, and readers of the page can hit the button to download the Rmd source file.

## 7.8 Embed arbitrary files in the HTML output file

As mentioned in Section 7.7, we can embed a copy of the Rmd source document in the HTML output file. Sometimes the Rmd source file alone may not be enough to reproduce the report. For example, the report may need an external data file. There is a series of functions in the xfun package (Xie, aoaog) that enable you to embed arbitrary files in the HTML output file. To use these functions, make sure you have the following R packages available:

```
xfun::pkg_load2(c("htmltools", "mime"))
```

Then you can use one of the functions xfun::embed_file(), xfun::embed_files(), or xfun::embed_dir() in an R code chunk to embed one or multiple files or an entire directory in the HTML output, e.g.,

```
```{r echo=FALSE}
# a single file
xfun::embed_file('source.Rmd')

# multiple files
xfun::embed_files(c('source.Rmd', 'data.csv'))

# a directory
xfun::embed_dir('data/', text = 'Download full data')
```
```

You can also provide the list of files programmatically, e.g.,
