```
.attr('width', function(d) {return d * 672; })
.attr('height', '10px')
.attr('y', function(d, i) {return i * 16; })
.attr('fill', options.color);
...
```

# 15.6 Write the chunk content to a file via the cat engine

Sometimes it could be useful to write the content of a code chunk to an external file, and use this file later in other code chunks. Of course, you may do this via the R functions like writeLines(), but the problem is that when the content is relatively long, or contains special characters, the character string that you would pass to writeLines() may look awkward. Below is an example of writing a long character string to a file my-file.txt:

```
writeLines("This is a long character string.
It has multiple lines. Remember to escape double quotes \"\", but 'single
quotes' are OK.
I hope you not to lose your sanity when thinking about how many
backslashes you need, e.g., is it
'\\t' or '\\\\t' or '\\\\\\\\t'?",
con = "my-file.txt")
```

This problem has been greatly alleviated since R 4.0.0, because R started to support raw strings in r"( )" (see the help page ?quotes), and you do not need to remember all the rules about special characters. Even with raw strings, it can still be a little distracting for readers to see a long string written to a file explicitly in a code chunk.

The cat engine in knitr has provided a way for you to present text content in a code chunk and/or write it to an external file, without thinking about all the rules about R's character strings (e.g., you need double backslashes when you need a literal backslash).

To write the chunk content to a file, specify the file path in the chunk option engine.opts, e.g. engine.opts = list(file = 'path/to/file'). Under the hood, the list of values specified in engine.opts will be passed to the function base::cat(), and file is one of the arguments of base::cat(). Next we will present three examples to illustrate the use of the cat engine.

# 15.6.1 Write to a CSS file

As shown in Section 7.3, you can embed a css code chunk in an Rmd document to style elements with CSS. An alternative way is to provide a custom CSS file to Pandoc via the css