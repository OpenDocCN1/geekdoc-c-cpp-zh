The logical operators have left-to-right associativity. In the following expression, a < b is evaluated before y == z.

```
a < b || y == z
```

In the following expression, y == z is evaluated first, however, because the && operator has higher precedence than ||.

```
a < b || y == z && m > j
```

The expression is equivalent to

```
(a < b) || ((y == z) && (m > j))
```

# 9 Checking Numeric Ranges with Logical Operators

CONCEPT: Logical operators are effective for determining whether a number is in or out of a range.

When determining whether a number is inside a numeric range, it's best to use the && operator. For example, the following if statement checks the value in x to determine whether it is in the range of 20 through 40:

```
if (x >= 20 && x <= 40)
    cout << x << " is in the acceptable range.\n";
```

The expression in the if statement will be true only when x is both greater than or equal to 20 AND less than or equal to 40. x must be within the range of 20 through 40 for this expression to be true.

When determining whether a number is outside a range, the || operator is best to use. The following statement determines whether x is outside the range of 20 to 40:

```
if (x < 20 || x > 40)
    cout << x << " is outside the acceptable range.\n";
```

It's important not to get the logic of these logical operators confused. For example, the following if statement would never test true:

```
if (x < 20 && x > 40)
    cout << x << " is outside the acceptable range.\n";
```

Obviously, x cannot be less than 20 and at the same time greater than 40.

> NOTE: C++ does not allow you to check numeric ranges with expressions such as 5 < x < 20. Instead, you must use a logical operator to connect two relational expressions, as previously discussed.

# Checkpoint

18 The following truth table shows various combinations of the values true and false connected by a logical operator. Complete the table by indicating if the result of such a combination is TRUE or FALSE.