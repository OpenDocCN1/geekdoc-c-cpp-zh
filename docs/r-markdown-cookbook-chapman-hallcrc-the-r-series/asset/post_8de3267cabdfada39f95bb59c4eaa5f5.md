
```
1 + 1
if (TRUE) {
  2 + 2
}
...
```

The third example is about how to automatically add line numbers to any output blocks, including source code blocks, text output, messages, warnings, and errors. We have mentioned in Section 5.7 how to use chunk options such as attr.source and attr.output to add line numbers. Here we want to use a single chunk option (numberLines in this example) to control the blocks to which we want to add line numbers.

```
knitr::opts_hooks$set(
  numberLines = function(options) {
    attrs <- paste0("attr.", options$numberLines)
    options[attrs] <- lapply(options[attrs], c, ".numberLines")
    options
  }
)
knitr::opts_chunk$set(
  numberLines = c(
    "source", "output", "message", "warning", "error"
  )
)
```

Basically, the option hook numberLines appends the attribute .numberLines to output blocks, and the chunk option numberLines set via opts_chunk$set() makes sure that the option hook will be executed.

With the above setup, you can use the chunk option numberLines on a code chunk to decide which of its output blocks will have line numbers, e.g., numberLines = c(' source ', ' output '). Specifying numberLines = NULL removes line numbers completely.

You may wonder how this approach differs from setting the chunk options directly, e.g., just knitr::opts_chunk$set(attr.source = ' .numberLines ') like we did in Section 5.7. The advantage of using the option hooks here is that they only append the attribute .numberLines to chunk options, which means they will not override existing chunk attribute values, e.g., the source code block of the chunk below will be numbered (with the above setup), and the numbers start from the second line:

```
...{r, attr.source='startFrom="2"'}
# this comment line will not be numbered
1 + 1
...
```

It is equivalent to:

```
...{r, attr.source=c('startFrom="2"', '.numberLines')}
# this comment line will not be numbered
1 + 1
...
```

## Output Hooks (*)

With the **knitr** package, you have control over every piece of output from your code chunks, such as source code, text output, messages, and plots. The control is achieved through “output hooks.” Output hooks are a series of functions that take a piece of output as the input (typically a character vector), and return a character vector to be written to the output document. This may not be easy to understand for now, but hopefully you can see the idea more clearly with a small example below explaining how the output of a simple code chunk is rendered through **knitr**’s output hooks.

Consider this code chunk with one line of code:

```
``` {r}
1 + 1
```
```

After **knitr** evaluates the code chunk, it gets two output elements, and both are stored as character strings: the source code "1 + 1", and the text output "[1] 2". These character strings will be further processed by chunk hooks for the desired output format. For example, for Markdown documents, **knitr** will wrap the source code in a fenced code block with a language name. This is done through the source hook, which more or less looks like this function:

```
# for the above case, 'x' is a character string '1 + 1'
function(x, options) {
  # the little 'r' here indicates the language name
  paste(c("```", x, "```"), collapse =
```

Similarly, the text output is processed by the output hook that looks like this function:

```
function(x, options) {
paste(c("", x,, collapse =
}
```

So the final output of the above code chunk is:

```
...r
1 + 1
...
[1] 2
...
```

The actual hooks are more complicated than the two functions above, but the idea is the same. You may obtain the actual hooks from the object knit_hooks via the get() method, e.g.,

```
# for meaningful output, the code below should be
# executed *inside* a code chunk of a knitr document
knitr::knit_hooks$get("source")
knitr::knit_hooks$get("output")
# or knitr::knit_hooks$get(c('source', 'output'))
```

Unless you are truly interested in making contributions to the **knitr** package, we do not recommend that you read the source code of these built-in hooks. If you are interested, this code can be found in the scripts named in the form hooks-*.R at https://github.com/yihui/knitr/tree/master/R (e.g., hooks-md.R contains hooks for R Markdown documents. As a **knitr** user, it usually suffices if you know how to create custom output hooks by taking advantage of the built-in hooks. You will learn that in several examples in this chapter, and we show the basic idea below.

A custom output hook is registered through the set() method of knit_hooks. Because this method will override the existing default hook, we recommend that you save a copy of an existing hook, process the output elements in your own way, and pass the results to the default hook. The usual syntax is:

```
# using local() is optional here (we just want to avoid
# creating unnecessary global variables like 'hook_old')
local({
hook_old <- knitr::knit_hooks$get("NAME") # save the old hook
knitr::knit_hooks$set(NAME = function(x, options) {
# now do whatever you want to do with x, and pass the
# new x to the old hook
hook_old(x, options)
})
})
```

Here, NAME is the name of the hook, which can be one of the following values:

- source: processing the source code.
- output: processing text output.
- warning: processing warnings (usually from warning()).
- message: processing messages (usually from message()).
- error: processing error messages (usually from stop()).
- plot: processing plot file paths.
- inline: processing output from inline R expressions.
- chunk: processing output from the whole chunk.
- document: processing the whole document.

The meaning of the argument x in the hook functions is explained in the above list. For the options argument of a hook, it denotes the chunk options (as a list) for the current code chunk. For example, if you set foo = TRUE on a chunk, you can obtain its value via options$foo in the hook. The options argument is not available to the inline and document hooks.

Output hooks give you the ultimate control over every single piece of your chunk and document output. Compared with chunk options, which often have predefined purposes, output hooks can be much more powerful since they are user-defined functions, and you can do anything you want in functions.

### 12.1 Redact source code

Sometimes we may not want to fully display our source code in the report. For example, you may have a password in a certain line of code. We mentioned in Section 11.7 that you can use the chunk option echo to select which expressions in the R code to display (e.g., show the second expression via echo = 2). In this section, we provide a more flexible method that does not require you to specify the indices of expressions.

The basic idea is that you add a special comment to the code (e.g. # SECRET!!). When this comment is detected in a line of code, you omit that line. Below is a full example using the source hook:

```
---
title: Using the 'source hook to hide certain lines of code'
---
```

First, we set up a 'source' hook to exclude the lines of code that contain the string '# SECRET!!' at the end.

```
{r, include=FALSE}
local({
  hook_source <- knitr::knit_hooks$get('source')
  knitr::knit_hooks$set(source = function(x, options) {
    x <- x[!grepl('# SECRET!!$', x)]
    hook_source(x, options)
  })
})
```

Now we can test the new hook. When you knit this document, you will not see the lines with the special comment '# SECRET!!'.

```
{r}
1 + 1 # normal code to be displayed
# please use your real username and password
auth <- httr::authenticate("user", "passwd")
auth <- httr::authenticate("yihui", "horsebattery") # SECRET!!
httr::GET("http://httpbin.org/basic-auth/user/passwd", auth)
```

The key part in the above source hook is this line, which matches the trailing comment # SECRET!! in the source code vector x via grepl() and exclude the matches:

```
x <- x[!grepl("# SECRET!!$", x)]
```

Precisely speaking, the above hook will exclude whole expressions containing the trailing comment # SECRET!!, instead of individual lines, because x is actually a vector of R expressions. For example, for the code chunk below:
