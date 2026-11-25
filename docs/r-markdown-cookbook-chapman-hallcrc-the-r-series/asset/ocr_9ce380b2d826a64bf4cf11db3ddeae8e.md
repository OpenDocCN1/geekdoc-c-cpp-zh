```
---
```

Alternatively, ifwe wish each entry to be on its own line, we can provide a list of entries to the YAML field. This can be useful if you wish to include further information about each author such as an email address or institution, e.g.,

```
author:
- John Doe, Institution One
- Jane Doe, Institution Two
```

We can make use of the Markdown syntax[ ] to add additional information as a footnote to the document. This may be more useful if you have extended information that you wish to include for each author, such as providing a contact Email and address. The exact behavior will depend on the output format:

```
author:
- John Doe"[Institution One, john@example.org]
- Jane Doe"[Institution Two, jane@example.org]
```

Certain R Markdown templates will allow you to specify additional parameters directly within the YAML L. For example, the Distill⁶ output format allows url1, affiliation, and affiliation_url to be specified. After you install the **distill** package (Allaire et al., 2020a):

6 https://rstudio.github.io/distill/

```
install.packages ("distill")
```

you can use the Distill format with detailed author information, e.g.,

```
title: "Distill for R Markdown"
author:
```