```
| in xaringan hath
| been placed on a single long line
```

The output is:

> When dollars appear it's a sign
> that your code does not quite align
> Ensure that your math
> in xaringan hath
> been placed on a single long line

3This is a limerick written by Claus Ekstrøm_https://yihui.org/en/2018/06/xaringan-math-limerick/.

The lines can be hard-wrapped in the Markdown source. If the continuation line begins with a space, the previous line break and the leading spaces on this line will be ignored as usual. For example:

```
| Hiring Manager
| School of Ninja,
Hacker's University
| 404 Not Found Road,
Undefined 0x1234, NA
```

The output is:

Hiring Manager
School of Ninja, Hacker's University
404 Not Found Road, Undefined 0x1234, NA

You can see that the line break after “School of Ninja” was ignored.

# 5.3 Control the width of text output

Sometimes the text output printed from R code may be too wide. If the output document has