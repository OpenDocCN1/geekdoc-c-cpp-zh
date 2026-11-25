![](bbox=[0.136, 0.056, 0.943, 0.453])

FIGURE 11.2 : A plot rendered via the tikz device.

TeX installation, but this may not be too bad (see Section 1.2). You also need a few LaTeX packages, which can be easily installed if you are using TinyTeX:

```
tinytex::tlmgr_install(c("pgf", "preview", "xcolor"))
```

Second, it is often significantly slower to render the plots, because this device generates a LaTeX file and has to compile it to PDF. If you feel the code chunk is time-consuming, you may enable caching by the chunk option cache = TRUE (see Section 11.4).

For Figure 11.2, we also used the chunk option fig.process = pdf2png, where the function pdf2png is defined inSection 11.14 to convert the PDF plot to PNG when the output format is not LaTeX. Without the conversion, you may not be able to view the PDF plot in the online version of this book in the web browser.

# 11.16 Step-by-step plots with low-level plotting functions (*)