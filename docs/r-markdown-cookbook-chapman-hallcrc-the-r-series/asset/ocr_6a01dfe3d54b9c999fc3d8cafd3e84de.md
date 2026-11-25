+   • out.format: (NULL; character) Possible values are latex, sweave, html, markdown, and jekyll. It will be automatically determined based on the input file, and this option will affect the set of hooks to be set (see ?knitr:: render_latex for example). Note this option has to be set before knitr:: knit()a runs (it will not work if you set it inside the document).

+   • progress: (TRUE; logical) Whether to display a progress bar when running knitr::knit().

+   • root. dir: (NULL; character) The root directory when evaluating code chunks. If NULL, the directory of the input document will be used.

+   • self.contained: (TRUE; logical) Whether the output document should be self-contained (TeX styles to be written in the .tex document, and CSS styles to be written in the .html document). This option only applies to .Rnw and .Rhtml documents.

+   • unnamed. chunk. label: (unnamed-chunk; character) The label prefix for unnamed chunks.

+   • upload. fun: (identity; function) A function that takes a file path, processes the file, and returns a character string when the output format is HTML or Markdown. Typically, it is a function to upload an image and return the link to the image, e.g., knitr::opts_knit$set (upload. fun = knitr:: imgur_upload) can upload a file to http://imgur.com (see ?knitr::imgur_uploac).

+   • verbose: (FALSE; logical) Whether to show verbose information (e.g., R code in each chunk and message logs), or only show chunk labels and options.