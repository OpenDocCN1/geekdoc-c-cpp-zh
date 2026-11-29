19.635

where 2.5 is the result of the first line of input and 19.635 is the result of the second.

The calculator consists of four main parts: a parser, an input function, a symbol table, and a driver. Actually, it is a miniature compiler in which the parser does the syntactic analysis, the input function handles input and lexical analysis, the symbol table holds permanent information, and the driver handles initialization, output, and errors. We could add many features to this calculator to make it more useful, but the code is long enough as it is, and most features would just add code without providing additional insight into the use of C++.

# 10.2.1 The Parser

Here is a grammar for the language accepted by the calculator:

```
program:
end // end is end-of-input

expr_list end

expr_list:

expression print
// print is newline or semicolon

expression print expr_list

ptg10564057

expression:

expression + term

expression - term
```