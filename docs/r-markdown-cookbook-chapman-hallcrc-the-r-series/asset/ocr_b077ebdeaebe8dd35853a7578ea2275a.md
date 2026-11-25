We can use the chunk option fig.pos to control the float behavior. The option value ! H will prevent any floating within the document. We can set the default behavior for the document so that all chunks have this setting by including the following line in the first code chunk in your R Markdown document:

```
knitr::opts_chunk$set(fig.pos = "!H", out.extra = "")
```

In general, we do not recommend that users force LaTeX to stop floating figures. This solution was included in this book by popular demand,<sup>7</sup> but there could be some serious side effects when LaTeX is unable to float figures.

# ## 6.5.3 Force floats forward

An alternative to forcing all floats to be held is to force floating forward in the text. This can remove a common issue, where a figure is shown at the top of the page before the relevant text comes. This can break the reading flow of a report. We can force the figure to always appear after the text by using the **flafter** LaTeX package as follows:

```
output:
pdf_document:
extra_dependencies: ["flafter"]
```

# ## 6.5.4 Adjust LaTeX placement rules (*)

LaTeX's own float placement parameters could prevent placements that seem entirely “reasonable” to you—they are notoriously rather conservative. These defaults are displayed in Table 6.1.

To encourage LaTeX not to move your figures, we can alter these default settings. We could include the following in our LaTeX preamble file, reducing the minimum amount of text required on a page and allow more room for floats:

<sup>7</sup>The related Stack Overflow question has been viewed for over 45,000 times: https://stackoverflow.com/q/16626462/5-59676.

**TABLE 6.1:** Default LaTeX float settings.

| Command | Description | Default |
|---|---|---|
| topfraction | max fraction of page for floats at top | 0.7 |
| bottomfraction | max fraction of page for floats at bottom | 0.3 |