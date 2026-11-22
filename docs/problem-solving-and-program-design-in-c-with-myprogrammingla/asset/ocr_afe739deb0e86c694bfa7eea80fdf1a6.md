# TABLE 5.3 Compound Assignment Operators

| Statement with Simple Assignment Operator | Equivalent Statement with Compound Assignment Operator |
|---|---|
| `count_emp = count_emp + 1;` | `count_emp += 1;` |
| `time = time - 1;` | `time -= 1;` |
| `total_time = total_time + times;` | `total_time += time;` |
| `product = product * item;` | `product *= item;` |
| `n = n * (x + 1);` | `n *= x + 1;` |

as well as statements accumulating a sum or computing a product in a loop, such as
`total_pay = total_pay + pay;`
`product = product * item;`

C provides special assignment operators that enable a more concise notation for statements of this type. For the operations +, -, *, /, and %, C defines the compound `op=` assignment operators +=, -=, *=, /=, and %=. A statement of the form

```
variable op= expression;
```

is an alternative way of writing the statement

```
variable = variable op (expression) ;
```

Table 5.3 shows some examples using compound assignment operators. The last example demonstrates the relevance of the parentheses around `expression` in the definition of an assignment statement with a compound operator.

# EXERCISES FOR SECTION 5.3

# Self-Check

+   1. What output values are displayed by the following while loop for a data value of 5? Of 6? Of 7?

```
printf("Enter an integer> ");
scanf("%d", &x);
product = x;
count = 0;
```