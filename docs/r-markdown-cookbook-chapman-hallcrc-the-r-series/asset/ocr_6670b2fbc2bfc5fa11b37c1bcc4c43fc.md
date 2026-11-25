![](bbox=[0.056, 0.046, 0.936, 0.363])

FIGURE 2.1: A diagram illustrating how an R Markdown document is converted to the final output document.

The .Rmd document is the original format ofthe document. It contains a combination ofYAML (metadata), text (narratives), and code chunks.

First, the knit() function in knitr (Xie, zozod) is used to execute all code embedded within the .Rmd file, and prepare the code output to be displayed within the output document. All these results are converted into the correct markup language to be contained within the temporary .md file.

Then the .md file is processed by Pandoc, a multipurpose tool designed to convert files from one markup language to another. It takes any parameters specified within the YAML frontmatter of the document (e.g., title file, author, and date) to convert the document to the output format specified in the output parameter (such as html_document for HTML output).

If the output format is PDF, there is an additional layer of processing, as Pandoc will convert the intermediate .md file into an intermediate .tex file. This file is then processed by LaTeX to form the final PDF document. As we mentioned in Section 1.2, the rmarkdown package calls the latexmk() function in the tinytex package (Xie, zooe), which in turn calls LaTeX to compile .tex to .pdf.

In short, rmarkdown :: render() = kni tr::knit() +Pandoc (+ LaTeX for PDF output only).

Robin Linacre has written a nice summary of the relationship between R Markdown, knitr, and Pandoc at https://stackoverflow.com/q/ 40563479/559676, which contains more