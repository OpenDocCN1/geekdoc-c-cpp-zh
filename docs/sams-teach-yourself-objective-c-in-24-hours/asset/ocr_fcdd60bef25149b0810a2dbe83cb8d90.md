![](bbox=[0.046, 0.103, 0.856, 0.483])

FIGURE 20.2 Set breakpoints and run.

# TIP

> Instead of using a `typedef`, you can use an inline function pointer to achieve the same result. This means a bit less typing (some people would say it is less clear for that reason).

# Considering Callback Routines

Callback routines are part of C and many other languages. In C, they are implemented with basic constructs of the language that may be put together in a way that people are unfamiliar with, but there really is nothing new there.

The most important point to remember is that with both the inline function pointer and the `typedef` declaration, the name of the function is a dummy. You replace it in your use with a function that you declare.