rendering: vignette ('knit_print', package = 'knitr').

+   • split: (FALSE; logical) Whether to split the output into separate files and include them in LaTeX by `\input{}` or HTML by `<iframe> </i frame>`. This option only works for .Rnw, .Rtex, and .Rhtml documents.

# ## A.1.3 Code decoration

+   • tidy: (FALSE) Whether to reformat the R code. Other possible values are as follows:
+     – TRUE (equivalent to tidy =’formatR’): Call the function formatR::tidy_source() to reformat the code.
+     – ’styler’: Use styler::style_text() to reformat the code.
+     – A custom function of the form function (code, ...) {} to return the reformatted code.
+     – If reformatting fails, the original R code will not be changed (with a warning).

+   • tidy.opts: (NULL; list) A list of options to be passed to the function determined by the tidy option, e.g., tidy. opts = list (blank = FALSE, wi dth. cutoff = 60) for tidy =’formatR’ to remove blank lines and try to cut the code lines at 60 characters.

+   • prompt: (FALSE; logical) Whether to add the prompt characters in the R code. See prompt and continue on the help page ?base::options. Note that adding prompts can make it difficult for readers to copy R code from the output, so prompt = FALSE may be abetter choice. This option may not work well when the chunk option engine is not R(#1274¹).

+   • comment: (’##’; character) The prefix to be added before each line of the text output. By default, the text output is commented out by ##, so if readers want to copy and run the source code from the output document, they can select and copy everything from the chunk, since the text output is masked in comments (and will be ignored when running the copied text). Set comment = ” remove the default ##.

¹https://github.com/yihui/knitr/issues/1274

+   • highlight: (TRUE; logical) Whether to syntax highlight the source code.

+   • class. source: (NULL; character) Class names for source code blocks in the output document. Similar to the class.* options for output such as class. output.

+   • attr. source: (NULL; character) Attributes for source code blocks. Similar to the attr.* options for output such as attr.output.