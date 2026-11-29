```
a = b;
{ c = d; }
e = f;
```

Ada supports the optional occurrence of a token between the end and ;, echoing the corresponding opening header. For instance, end if; terminating an if statement.

# Common Implementations

A compound statement could be translated into a sequence of machine code instructions making up a basic block, provided it contains no statements or operators that cause conditional execution to occur. For instance, an if statement, or the logical-AND operator.

# Coding Guidelines

The issues of mixing declarations and statements, and whether to locate declarations at the start of a block or near the point of first use are discussed elsewhere.

Many of the visual layout schemes for source code can be differentiated by where they place opening brace, relative to other tokens. A more realistic analysis, compared to the glowing claims of readability made by the proponents authors of these schemes, is given elsewhere. Some layout schemes locate the open brace after non-white-space characters (e.g., if (x < y) {), rather than on a line by itself (and possibly other white-space characters). There are several reasons for believing that the former usage results in a larger number of mistakes being made than the latter. These include: (1) the { token not being visible during visual scan of the left edge of the visible source, and (2) non-white-space characters appearing along the visual line connecting the opening and closing brace characters (which require cognitive effort to search and are a possible cause of interference).

Given the lack of experimental measurements of reading performance for different layout schemes, there is no empirical evidence to support any guideline recommendation relating to the visual layout of blocks.

# Usage

Usage information on the number of declarations occurring in nested blocks is given elsewhere (see Figure 408.1).

# Semantics

# 1730 A compound statement is a block.

# Commentary

This defines the term compound statement.

![](bbox=[0.25, 0.65, 0.75, 0.85])

Figure 1729.1: Number of compound-statements containing the given number of physical lines (including the opening and closing braces and any nested compound-statements, but excluding the lines between the braces denoting the start/end of the function definition). Fitting a power law using MLE gives an exponent of -1.33 and x_min = 3. Based on the translated form of this book's benchmark programs.