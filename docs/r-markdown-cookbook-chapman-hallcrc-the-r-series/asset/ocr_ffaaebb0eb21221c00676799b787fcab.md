```
# new x to the old hook
hook_old(x, options)
})
})
```

Here, NAME is the name of the hook, which can be one of the following values:

+   * source: processing the source code.
+   * output: processing text output.
+   * warning: processing warnings (usually from warning ()).
+   * message: processing messages (usually from message ()).
+   * error: processing error messages (usually from stop ()).
+   * plot: processing plot file paths.
+   * inline: processing output from inline R expressions.
+   * chunk: processing output from the whole chunk.
+   * document: processing the whole document.

The meaning of the argument x in the hook functions is explained in the above list. For the options argument of a hook, it denotes the chunk options (as a list) for the current code chunk. For example, if you set foo = TRUE on a chunk, you can obtain its value via options$foo in the hook. The options argument is not available to the inline and document hooks.

Output hooks give you the ultimate control over every single piece of your chunk and document output. Compared with chunk options, which often have predefined purposes, output hooks can be much more powerful since they are user-defined functions, and you can do anything you want in functions.

# 12.1 Redact source code

Sometimes we may not want to fully display our source code in the report. For example, you may have a password in a certain line of code. We mentioned in Section 11.7 that you can use the chunk option echo to select which expressions in the R code to display (e.g., show the second expression via echo = 2). In this section, we provide a more flexible method that