output. If FALSE, all warnings will be printed in the console instead of the output document. It can also take numeric values as indices to select a subset of warnings to include in the output. Note that these values reference the indices of the warnings themselves (e.g., 3 means “the third warning thrown from this chunk”) and not the indices of which expressions are allowed to emit warnings.

+   - error: (TRUE; logical) Whether to preserve errors (from stop ()). By default, the code evaluation will not stop even in case of errors! If we want to stop on errors, we need to set this option to FALSE. Note that R Markdown has changed this default value to FALSE. When the chunk option include = FALSE, knitr will stop on error, because it is easy to overlook potential errors in this case.

+   - message: (TRUE; logical) Whether to preserve messages emitted by message () (similar to the option warning).

+   - include: (TRUE; logical) Whether to include the chunk output in the output document. If FALSE, nothing will be written into the output document, but the code is still evaluated and plot files are generated if there are any plots in the chunk, so you can manually insert figures later.

+   - strip.white: (TRUE; logical) Whether to remove blank lines in the beginning or end of a source code block in the output.

+   - class, output: (NULL; character) A vector of class names to be added to the text output blocks. This option only works for HTML output formats in R Markdown. For example, with class. output = c (‘foo’, ‘bar’), the text output will be placed in <pre class=“foo bar”> </pre>.

+   - class, message/class.warning/class. error: (NULL; character) Similar to class. output, but applied to messages, warnings, and errors in R Mark-down output. Please see Section A.1.3 for class, source, which applies similarly to source code blocks.

+   - attr. output/attr.message/attr.warning/attr. error: (NULL; character) Similar to the class.* options above, but for specifying arbitrary fenced code block attributes for Pandoc; class. * is a special application of attr.*, e.g., class. source = ‘numberlines’ is equivalent to attr.source = ‘numberlines’, but attr.source can take arbitrary attribute values, e.g., attr.source = c(‘.numberlines’,‘startFrom=“11”’).

+   - render: (knitr:: knit_print; function (x, options, ...)) A function to print the visible values in a chunk. The value passed to the first argument of this function (i.e., x) is the value evaluated from each expression in the chunk. The list of current chunk options is passed to the argument options. This function is expected to return a character string. For more information, check out the package vignette about custom chunk