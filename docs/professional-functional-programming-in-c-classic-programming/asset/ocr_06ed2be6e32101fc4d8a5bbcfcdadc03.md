# # 11

# # Calling Yourself

# ## WHAT'S IN THIS CHAPTER?

+   - Recursion in C#
+   - Tail Recursion
+   - Accumulator Passing Style
+   - Continuation Passing Style
+   - Indirect Recursion

In functional programming languages, recursion is a tool with a lot of tradition. Many of the original functional languages didn't have any loop constructs, and recursion was used for all cases where looping is typically used in imperative languages. Even though some functional languages have extended syntax today that allows for imperative looping, recursion is, for many programmers, still the preferred approach.

# ## RECURSION IN C#

The use of recursive algorithms in C# is restricted because for recursive function implementations, support for tail call optimization is something you want to rely on (see more about this in the next section). It is nevertheless important to understand the ideas of recursion. Doing so makes it easier to understand the limits of what can be done functionally in C#. And the transfer of algorithms from functional languages requires a good understanding of recursion — the result can often be worthwhile even if slightly different approaches have to be used in C#.

The following implementation of a factorial function is a simple first example of recursion:

```
static int RecFact(int x) {
    if (x == 0) {
        return 1;
    }
    return x * RecFact(x - 1);
}
```