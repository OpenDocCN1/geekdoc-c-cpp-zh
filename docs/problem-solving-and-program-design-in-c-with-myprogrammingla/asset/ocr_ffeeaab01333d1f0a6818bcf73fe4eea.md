FIGURE 4.2
Range of True Values for
min < x < max
short-circuit evaluation
stopping evaluation of a logical expression as soon as its value can be determined

![](bbox=[0.45, 0.1, 0.7, 0.18])

technique of stopping evaluation of a logical expression as soon as its value can be determined is called **short-circuit evaluation**.

We can use short-circuit evaluation to prevent potential run-time errors. The condition

```
(num % div == 0)
```

tests whether div is a divisor of num. For example, if num is 6 and div is 2, the remainder is 0 so the condition is true. If num is 6 and div is 4, the remainder is 2 so the condition is false.

What if div is 0? In this case, the remainder calculation would cause a division by zero run-time error. However, we can prevent this error by using the revised condition

```
(div != 0 && (num % div == 0))
```

The remainder would not be calculated when div is 0 because div != 0 is false.

# Writing English Conditions in C

To solve programming problems, you must convert conditions expressed in English to C. Many algorithm steps require testing to see if a variable's value is within a specified range of values. For example, if min represents the lower bound of a range of values and max represents the upper bound (min is less than max), the expression

```
min <= x && x <= max
```

tests whether x lies within the range min through max, inclusive. In Fig. 4.2 this range is shaded. The expression is 1 (true) if x lies within this range and 0 (false) if x is outside the range.

# EXAMPLE 4.3

Table 4.7 shows some English conditions and the corresponding C expressions. Each expression is evaluated assuming x is 3.0, y is 4.0, and z is 2.0.

# TABLE 4.7 English Conditions as C Expressions

| English Condition | Logical Expression | Evaluation |
|---|---|---|
| x and y are greater than z | x > z && y > z | 1 && 1 is 1 (true) |
| x is equal to 1.0 or 3.0 | x == 1.0 || x == 3.0 | 0 || 1 is 1 (true) |
| x is in the range z to y, inclusive | z <= x && x <= y | 1 && 1 is 1 (true) |
| x is outside the range z to y | !(z <= x && x <= y) z > x || x > y | !(1 && 1) is 0 (false) 0 || 0 is 0 (false) |