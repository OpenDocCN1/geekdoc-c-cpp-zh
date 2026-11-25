
![](img/50df2e4cd922aed887181e4d3351916e_34_0.png)

FIGURE 2.1: A diagram illustrating how an R Markdown document is converted to the final output document.

The .Rmd document is the original format of the document. It contains a combination of YAML (metadata), text (narratives), and code chunks.

First, the knit() function in knitr (Xie, zozod) is used to execute all code embedded within the .Rmd file, and prepare the code output to be displayed within the output document. All these results are converted into the correct markup language to be contained within the temporary .md file.

Then the .md file is processed by Pandoc, a multipurpose tool designed to convert files from one markup language to another. It takes any parameters specified within the YAML frontmatter of the document (e.g., title file, author, and date) to convert the document to the output format specified in the output parameter (such as html_document for HTML output).

If the output format is PDF, there is an additional layer of processing, as Pandoc will convert the intermediate .md file into an intermediate .tex file. This file is then processed by LaTeX to form the final PDF document. As we mentioned in Section 1.2, the rmarkdown package calls the latexmk() function in the tinytex package (Xie, zooe), which in turn calls LaTeX to compile .tex to .pdf.

In short, rmarkdown::render() = knitr::knit() + Pandoc (+ LaTeX for PDF output only).

Robin Linacre has written a nice summary of the relationship between R Markdown, knitr, and Pandoc at https://stackoverflow.com/q/40563479/559676, which contains more technical details than the above overview.

Note that not all R Markdown documents are eventually compiled through Pandoc. The intermediate .md file could be compiled by other Markdown renderers. Below are two examples:

- The xaringan package (Xie, zozof) passes the .md output to a JavaScript library, which renders the Markdown content in the web browser.
- The blogdown package (Xie, zozob) supports the .Rmarkdown document format, which is knitted to .markdown, and this Markdown document is usually rendered to HTML by an external site generator.

## 2.2 R Markdown anatomy

We can dig one level deeper by considering the different components of an R Markdown. Specifically, let's look at when and how these are altered during the rendering workflow.

### 2.2.1 YAML metadata

The YAML metadata (also called the YAML header) is processed in many stages of the rendering process and can influence the final document in many different ways. It is read by each of Pandoc, rmarkdown, and knitr. Along the way, the information that it contains can affect the code, content, and the rendering process.

A typical YAML header looks like this, and contains basic metadata about the document and rendering instructions:

```
---
title: My R Markdown Report
author: Yihui Xie
output: html_document
---
```

In this case, the title and author fields are processed by Pandoc to set the values of template variables. With the default template, the title and author information will appear at the beginning of the resulting document. More details on how Pandoc uses information from the YAML header are included in the Pandoc manual's section on the YAML metadata block.²

In contrast, the output field is used by **rmarkdown** to apply the output format function rmarkdown::html_document() in the rendering process. We can further influence the rendering process by passing arguments to the output format that we are specifying in output. For example, writing:

```
output:
html_document:
  toc: true
  toc_float: true
```

is the equivalent of telling rmarkdown::render() to apply the output format rmarkdown::html_document(toc = TRUE, toc_float = TRUE). To find out what these options do, and to learn about other possible options, you may run ?rmarkdown::html_document in your R console and read the help page. Note that output: html_document is equivalent to output: rmarkdown::html_document. When an output format does not have a qualifier like rmarkdown::, it is assumed that it is from the **rmarkdown** package, otherwise it must be prefixed with the R package name, e.g., bookdown::html_document2.

The YAML header can also influence our content and code if we choose to use parameters in YAML, as described in Section 17.4. In short, we can include variables and R expressions in this header that can be referenced throughout our R Markdown document. For example, the following header defines start_date and end_date parameters, which will be reflected in a list called params later in the R Markdown document. Thus, if we want to use these values in our R code, we can access them via params$start_date and params$end_date.

```
---
title: My RMarkdown
author: Yihui Xie
output: html_document
params:
  start_date: '2020-01-01'
  end_date: '2020-06-01'
---
```

### 2.2.2 Narrative

The narrative textual elements of R Markdown may be simpler to understand than the YAML metadata and code chunks. Typically, this will feel quite a bit like writing in a text editor. However, this Markdown content can be more powerful and interesting than simple text—both in how its content is made, and how the document structure is made from it.

While much of our narrative is human-written, many R Markdown documents will likely wish to reference the code and analysis being used. For this reason, Chapter 4 demonstrates the many ways that code can help generate parts of the text, such as combining words into a list (Section 4.11) or writing a bibliography (Section 4.5). This conversion is handled by knitr as we convert from .Rmd to .md.

Our Markdown text can also provide structure to the document. While we do not have enough space here to review the Markdown syntax,3 one particularly relevant concept is section headers, which are denoted by one or more hashes (#) corresponding to different levels, e.g.,

```
# First-level header
## Second-level header
### Third-level header
```

These headers give structure to our entire document as rmarkdown converts the .md to our final output format. This structure is useful for referencing and formatting these sections by appending certain attributes to them. To create such references, Pandoc syntax allows us to provide a unique identifier by following the header notation with {#id}, or attach one or more classes to a section with {.class-name}, e.g.,

3 Instead, for a review of the Markdown syntax, please see https://bookdown.org/yihui/bookdown/markdown-syntax.html.

```
## Second-level header {#introduction .important .large}
```

We can then access this section with many of the tools that you will learn, e.g., by referencing it with its ID or class. As examples, Section 4.7 demonstrates how to use the section ID to make cross-references throughout your document, and Section 7.6 introduces the .tabset class to help reorganize subsections.

The final interesting type of content that we might find in the textual part of our R Markdown is raw content written specifically for our desired output format, e.g., raw LaTeX code for LaTeX output (Section 6.n), raw HTML code for HTML output, and so on (Section 9.5). Raw content may help you achieve things that cannot be done with plain Markdown, but please keep in mind that it is usually ignored when the output format is a different format, e.g., raw LaTeX commands in Markdown will be ignored when the output format is HTML.

### 2.2.3 Code chunks

Code chunks are the beating heart of our R Markdown. The code in these chunks is run by knitr, and its output is translated to Markdown to dynamically keep our reports in sync with our current scripts and data. Each code chunk consists of a language engine (Chapter 15), an optional label, chunk options (Chapter 11), and code.

To understand some of the modifications that we can make to code chunks, it is worth understanding the knitr process in slightly more detail. For each chunk, a knitr language engine gets three pieces of input: the knitting environment (knitr::knit_global()), the code input, and a list of chunk options. It returns the formatted representations of the code as well as its output. As a side effect, the knitting environment may also be modified, e.g., new variables may have been created in this environment via the source code in the code chunk. This process is illustrated in Figure 2.2.

We can modify this process by:

- changing our language engine;
- modifying chunk options, which can be global, local, or engine-specific;
- and by using hooks (Chapter 12 and Chapter 13) to further process these inputs and outputs.
