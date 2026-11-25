This structure has important implications as we attempt to apply some of the formatting and styling options that are described in this text. For example, we will see this nested structure when we learn about how Pandoc represents our document as an abstract syntax tree (Section 4.20), or when we use CSS selectors (Section 7.1, among others) to style our HTML output.

Formatting and styling can be applied to either containers of similar types (e.g., all code blocks), or all containers that exist inside of another container (e.g., everything under “Section Y”). Additionally, as explained in Section z.z.z, we can apply the same classes to certain sections to designate them as being similar, and in this case, the common class names denote the common properties or intent of these sections.

As you read through this cookbook, it may be useful to quiz yourself and think about what sort of container the specific “recipe” is acting upon.

# 2.3 What can we change to change the results?

Let’s summarize what we have seen so far and preview what is to come.

Rendering R Markdown documents with rmarkdown consists of converting . Rmd to . md with knitr, and then . md to our desired output with Pandoc (typically).

The . Rmd-to-. md step handles the execution and “translation” of all code within our report, so most changes to content involve editing the . Rmd with code for knitr to translate. Tools that we have control over these steps include knitr chunk options and hooks.

Our . md is a plain text file with no formatting. This is where Pandoc comes in to convert to the final output format such as HTML, PDF, or Word. Along the way, we add structure and style. A wide range of tools to help us in this process include style sheets (CSS), raw LaTeX or HTML code, Pandoc templates, and Lua filters. By understanding the nested structure of an R Markdown document, and by thoughtfully using identifiers and classes, we can apply some of these tools selectively to targeted parts of our output.

Finally, our YAML metadata may help us toggle any of these oftentimes steps. Changing parameters can change how our code runs, changing metadata alters the text content, and changing output options provides the render() function with a different set of instructions.

Of course, these are all rough heuristics and should not be taken as absolute facts. Ultimately, there is not a completely clear division of labor. Throughout this book, you will see that there are often multiple valid paths to achieving many of the outcomes described in this book, and these may enter different stages of the pipeline. For example, for the simple task of inserting in image in your document, you may either use the R code knitr: : i nctude_graphi cs