+   - size: ('normalsi ze'; character) Font size of the chunk output from .Rnw documents. See this page^2 for possible sizes.

+   - background: ('#F7F7F7'; character) Background color of the chunk output of. Rnw documents.

+   - indent: (character) A string to be added to each line of the chunk output. Typically it consists of white spaces. This option is assumed to be readily, and knitr sets its value while parsing the document. For example, for the chunk below, Indent is a character string of two spaces:

```
```
::: {r}
rnorm(10)
:::
```
```

# ## A.1.4 Cache

+   - cache: (FALSE; logical) Whether to cache a code chunk. When evaluating code chunks for the second time, the cached chunks are skipped (unless they have been modified), but the objects created in these chunks are loaded from previously saved databases (.rdb and .rdx files), and these files are saved when a chunk is evaluated for the first time, or when cached files are not found (e.g., you may have removed them by hand). Note that the filename consists of the chunk label with an MD5 digest of the R code and chunk options of the code chunk, which means any changes in the chunk will produce a different MD5 digest, and hence invalidate the cache. See more information on this page.^3

2https://www.overleaf.com/learn/latex/Font_sizes,_families_and_styles

+   - cache.path: ('cache/'; character) A prefix to be used to generate the paths of cache files. For R Markdown, the default value is based on the input file-name, e.g., the cache paths for the chunk with the label FOO in the file INPUT.Rmd Will be of the form INPUT_cache/FOO/*.*.

+   - cache.vars: (NULL; character) A vector of variable names to be saved in the cache database. By default, all variables created in the current chunks are identified and saved, but you may want to manually specify the variables to be saved, because the automatic detection of variables may not be robust, or you may want to save only a subset of variables.

+   - cache.globals: (NULL; character) A vector of the names of variables that are not created from the current chunk. This option is mainly for autodep = TRUE to work more