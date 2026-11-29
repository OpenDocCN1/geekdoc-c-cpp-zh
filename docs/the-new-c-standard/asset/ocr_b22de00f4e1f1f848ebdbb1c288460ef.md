![](bbox=[0.2, 0.05, 0.8, 0.25])

Figure 1774.1: Number of possible loop control variables appearing in `expression-2` (square-box) after filtering against the objects appearing in `expression-3` (cross) and after filtering against the objects appearing in `clause-1` (bullet). Based on the visible form of the `.c` files.

**Cg 1774.1** A loop control variable shall not be modified during the execution of the body of a `for` statement.

Some coding guideline documents recommend that loop control variables not have floating-point type. It might be thought that such a recommendation only makes sense in languages where the loop termination condition involves an equality test (in C this case is covered by the guideline recommendation dealing with the type of the operands of the quality operators). However, the controlling expression in a C `for` statement can contain relational operators, which can also have a dependence on the accuracy of floating-point operations. For instance, it is likely that the author of the following fragment expects the loop to iterate 10 times. However, it is possible that 10 increments of `i` result in it having the value 9.9999, and loop termination not occurring until after the eleventh iteration.

```
i
for (float i=0.0; i < 10.0; i++)
```

A possible developer response to a guideline recommendation that loop control variables not have floating point type is to use a `while` statement (which are not covered by the algorithm for deducing loop control variables). Some of the issues associated with the finite accuracy of operations on floating-point values can be addressed with guideline recommendations. However, the difficulty of creating wording for a recommendation dealing with the use of floating-point values to control the number of loop iterations is such that none is attempted here.

Table 1774.1: Occurrence of sequences of components omitted from a `for` statement header (as a percentage of all `for` statements). Based on the visible form of the `.c` files.

| Components Omitted | % |
| :--- | :--- |
| `clause-1` | 3.8 |
| `clause-1 expr-2` | 0.1 |
| `clause-1 expr-2 expr-3` | 2.5 |
| `clause-1 expr-3` | 0.1 |
| `expr-1 expr-3` | 0.8 |
| `expr-2` | 0.8 |
| `expr-2 expr-3` | 0.2 |
| `expr-3` | 1.6 |