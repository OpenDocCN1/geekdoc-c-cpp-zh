# Q18. How can method parameters be passed by reference?

Method parameters in C# are passed by value unless explicitly specified otherwise. This means that a copy of the parameter is passed into the method. Depending on whether the parameter is value-typed or reference-typed, the resulting behavior is different because of how value types and reference types are represented in memory.

| PassByValue/Value |
|---|
| number | 1 |
| X | 1 |
| point | Y | 1 |

| PassReferenceByValue |
|---|
| list | |
| str | |

| caller |
|---|
| number | 1 |
| X | 1 |
| point | Y | 1 |

| caller |
|---|
| list | |
| str | |

value modified in function

Figure 1: Passing value and reference types by value