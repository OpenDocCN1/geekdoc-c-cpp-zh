# Mixing Text with Calculations

Although it is useful to intersperse text cells among input and output cells, sometimes it can be useful to work with text directly by incorporating it into commands. For example, when creating a program that alters the value of a variable, it may be useful to output statements that reference what the current value of the variable is at different points in the calculation. In order to accomplish this task, a basic understanding of strings is required.

Blocks of text used in calculations are called strings, which is a useful term to differentiate between text cells and text-related calculations. Mathematica has a variety of ways to manipulate strings as needed. Strings are denoted by placing their content between sets of quotation marks. An input cell can have strings that act just like any other Mathematica expression, and it is common to see strings used as settings for things like function options.

Strings are used within input cells to delineate between textual elements and expressions that should be evaluated, like mathematical operations. Without quotation marks, Mathematica will treat the textual elements as symbols to be evaluated. The following example shows this behavior.

```
π squared is N[π^2]
```

31.0063 is squared

Mathematica treats the words "is" and "squared" as symbols with unknown values. Since π is a known symbol, Mathematica can compute with it, and so it computes the result of multiplying π by squared by is by N[π^2], which returns the result of 31.00627668 is squared.

One command that operates on strings is StringJoin, which takes multiple strings and joins them together to create a single string as output.

```
StringJoin["The first part ", "and the second part."]
```

The first part and the second part.

Mathematica can also take an expression and turn it into a string with the command ToString. This approach is useful when a variable holds a numeric or symbolic value but needs to be converted to a string for the purposes of creating a label. For example, ToString is used to create a string that holds the value of N[π^2].

```
ToString[N[π^2]]
```

9.8696