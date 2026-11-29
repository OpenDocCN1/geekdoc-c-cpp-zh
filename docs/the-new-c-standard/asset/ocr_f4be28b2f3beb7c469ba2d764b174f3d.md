![](bbox=[0.26, 0.05, 0.73, 0.22])

Figure 944.1: A simplified form of the kind of tree structure that is likely to be built by a translator for the expression a[i]=x*=y+z).

# Example

```
1  *p++;        /* Equivalent to *(p++); */
2
3  (char)1++++*p;  /* Operators applied using an inside out order. */
4
5  /*MC->*pq++->m; / * The token -> is not usually thought of as a unary operator. */
6
7  a = b = c;        /* Equivalent to a = (b = c); */
8  x + y + Z;        /* Equivalent to (x + y) + Z ; */
```

944 Except as specified later (for the function-call , &&, ||, ?: , and comma operators), the order of evaluation of subexpressions and the order in which side effects take place are both unspecified.

# Commentary

The exceptional cases are all operators that involve a sequence point during their evaluation.

This specification, from the legislative point of view, renders all expressions containing more than one operand as containing unspecified behavior. However, the definition of strictly conforming specifies that the output must not be dependent on any unspecified behavior. In the vast majority of cases all orders of evaluation of an expression deliver the same result.

# Other Languages

Most languages do not define an order of evaluation for expressions. Snobol 4 defines a left-to-right order of evaluation for expressions. The Ada Standard specifies “... in some order that is not defined”, with the intent[629] that there is some order and that this excludes parallel evaluation. Java specifies a left-to-right evaluation order. The left operand of a binary operator is fully evaluated before the right operand is evaluated.

# Common Implementations

Many implementations build an expression tree while performing syntax analysis. At some point this expression tree is walked (often in preorder, sometimes in post-order) to generate a lower-level representation (sometimes a high-level machine code form, or even machine code for the executing host). An optimizer will invariably reorganize this tree (if not at the C level, then potentially though code motion of the intermediate or machine code form).

Even the case where a translator performs no optimizations and the expression tree has a one-to-one mapping from the source, it is not possible to reliably predict the order of evaluation. (There is more than one way to walk an expression tree matching higher-level constructs and map them to machine code.) As a general rule, increasing the number of optimizations performed increases the unpredictability of the order of expression evaluation.