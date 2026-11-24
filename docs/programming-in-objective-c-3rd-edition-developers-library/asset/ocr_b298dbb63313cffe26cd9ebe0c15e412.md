programming language. These operators are used to test specific conditions. The answer to the test is yes (or “true”) if the condition is satisfied and no (or “false”) if the condition is not satisfied.

Table 5.1 lists all the relational operators available in Objective-C.

# Table 5.1 Relational Operators

| Operator | Meaning | Example |
| :--- | :--- | :--- |
| == | Equal to | count == 10 |
| != | Not equal to | flag != DONE |
| < | Less than | a < b |
| <= | Less than or equal to | low <= high |
| > | Greater than | points > POINT_MAX |
| >= | Greater than or equal to | j >= 0 |

The relational operators have lower precedence than all arithmetic operators. This means, for example, that an expression such as

```
a < b + c
```

is evaluated as

```
a < (b + c)
```

This is as you would expect. It would be true if the value of a were less than the value of b + c, and false otherwise.

Pay particular attention to the “is equal to” operator (==) and do not confuse its use with the assignment operator (=). The expression

```
a == 2
```

tests whether the value of a is equal to 2, whereas the expression

```
a = 2
```

assigns the number 2 to the variable a.

The choice of which relational operator to use depends on the particular test being made and, in some instances, on your particular preferences. For example, the relational expression

```
n <= 200
```

can be equivalently expressed as

```
n < 201
```

Returning to the previous example, the program statement that forms the body of the for loop—triangularNumber += n,—is repetitively executed as long as the result of the