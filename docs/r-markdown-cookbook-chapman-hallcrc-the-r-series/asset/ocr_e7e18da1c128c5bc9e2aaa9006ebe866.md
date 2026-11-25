does not require you to specify the indices of expressions.

The basic idea is that you add a special comment to the code (e.g. # SECRET!!). When this comment is detected in a line of code, you omit that line. Below is a full example using the source hook:

```
---
--- title: Using the 'source hook to hide certain lines of code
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

The key part in the above source hook is this line, which matches the trailing comment # SECRET!! in the source code vector x via grepl () and exclude the matches:

```
x <- x[!grepl("# SECRET!!$", x)]
```

Precisely speaking, the above hook will exclude whole expressions containing the trailing comment # SECRET!!, instead of individual lines, because x is actually a vector of R expressions. For example, for the code chunk below: