operations in an arithmetic statement are performed is called the hierarchy of operations. The hierarchy of commonly used operators is shown in Figure 2.3.

| Priority | Operators | Description |
| :--- | :--- | :--- |
| 1st | * / % | Multiplication, Division, Modular division |
| 2nd | + - | Addition, Subtraction |
| 3rd | = | Assignment |

# Figure 2.3

Now a few tips about usage of operators in general.

+   (a) Within parentheses the same hierarchy as mentioned in Figure 2.3 is operative. Also, if there are more than one set of parentheses, the operations within the innermost parentheses would be performed first, followed by the operations within the second innermost pair and so on.

+   (b) We must always remember to use pairs of parentheses. A careless imbalance of the right and left parentheses is a common error. Best way to avoid this error is to type ( ) and then type an expression inside it.

A few examples would clarify the issue further.

# Example 2.1: Determine the hierarchy of operations and evaluate the following expression, assuming that i is an integer variable:

```
i = 2 * 3 / 4 + 4 / 4 + 8 - 2 + 5 / 8
```

Stepwise evaluation of this expression is shown below:

```
i = 2 * 3 / 4 + 4 / 4 + 8 - 2 + 5 / 8
 i = 6 / 4 + 4 / 4 + 8 - 2 + 5 / 8      operation: *
 i = 1 + 4 / 4 + 8 - 2 + 5 / 8         operation: /
 i = 1 + 1 - 8 + 2 + 5 / 8             operation: /
 i = 1 + 1 - 8 + 2 + 0                 operation: /
 i = 2 - 8 + 2 + 0                     operation: +
 i = -10 + 2 + 0                       operation: +
 i = 8 + 0                             operation: -
 i = 8                                 operation: +
```