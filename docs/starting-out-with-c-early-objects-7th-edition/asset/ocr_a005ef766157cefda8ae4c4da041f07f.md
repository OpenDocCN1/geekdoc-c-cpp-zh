Table 4-10 shows the precedence of C++'s logical operators, from highest to lowest.

# Table 4-10 Precedence of Logical Operators

| |
|---|
| ! |
| && |
| || |

The `!` operator has a higher precedence than many of the C++ operators. Therefore, to avoid an error, it is a good idea always to enclose its operand in parentheses, unless you intend to apply it to a variable or a simple expression with no operators.

For example, consider the following expressions:

```
(!a > 2)
!(a > 2)
```

The first expression applies the `!` operator to the expression `a > 2`. It is asking “Is it not greater than 2?” The second expression applies the `!` operator only to the variable `a`. It is asking “Is a not logical negation of greater than 2?” Suppose `x` is set to 5. Since 5 is nonzero, it would be considered true, so the `!` operator would reverse it to false, which is 0. The `!` operator would then determine if 0 is greater than 2. To avoid such an error, it is wise to always use parentheses.

The `&&` and `||` operators rank lower in precedence than relational operators, which means that relational operations are evaluated before their results are logically ANDed or ORed.

| a > b && c > y | Is the same as | (a > b) && (c > y) |
| a > b || c < y | Is the same as | (a > b) || (c < y) |

Thus you don't normally need parentheses when