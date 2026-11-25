```
knitr::kable(head(mtcars[, 1:4]), "rst")
```

| \\ | mpg | cyl | disp | hp |
| --- | --- | --- | --- | --- |
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |
| Datsun 710 | 22.8 | 4 | 108 | 93 |
| Hornet 4 Drive | 21.4 | 6 | 258 | 110 |
| Hornet Sportabout | 18.7 | 8 | 360 | 175 |
| Valiant | 18.1 | 6 | 225 | 105 |

Please note that only the formats pipe and simple are portable, i.e., they work for any output document format. Other table formats only work for specific output formats, e.g., format = 'latex' only works for LaTeX output documents. Using a specific table format will give you more control, at the price of sacrificing portability.

If you only need one table format that is not the default format for a document, you can set the global R option knitr.table.format, e.g.,

```
options(knitr.table.format = "latex")
```

This option can also be a function that returns the format string or NULL. In the case of NULL, **knitr** will try to automatically decide the appropriate format. For example,we can use thelatex format only when the output format is LaTeX:

```
options(knitr.table.format = function() {
  if (knitr:::is_latex_output())
    "latex" else "pipe"
})
```

# 10.1.2 Change column names

The namesof columnsinadata frame may notbethe sameaswhatwewant to display to readers. InR, the column names of data often do not use spaces to separate words but dots or