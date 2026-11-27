require three operands. C++ only has one ternary operator, which will be discussed in Chapter 4.

Arithmetic operators occur frequently in programming. Table 2-9 shows the common arithmetic operators in C++. All are binary operators.

# Table 2-9 Fundamental Arithmetic Operators

| Operator | Meaning | Example |
|---|---|---|
| + | Addition | total = score + bonus |
| - | Subtraction | result = total - tax |
| * | Multiplication | tax = cost * rate |
| / | Division | average = original / 3 |
| % | Modulus | remainder = value % 3 |

Here is an example of how each of these operators works.

The addition operator returns the sum of its two operands.

```
total = 4 + 8; // total is assigned the value 12
```

The subtraction operator returns the value of its right operand subtracted from its left operand.

```
countdown = 8 - 2; // countdown is assigned the value 6
```

The multiplication operator returns the product of its two operands.

```
points = 3 * 7; // points is assigned the value 21
```

The division operator works differently depending on whether its operands are integer or floating-point numbers. When both numbers are integers, this division operator performs integer division, which means that the result is always an integer. If there is any remainder, it is discarded.