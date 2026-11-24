Of course, we have to be careful about data types when we compare things. The safest approach is to always compare ints with ints, floats with floats, chars with chars, and so on. If you mix data types in a comparison, implicit type coercion takes place, just as it does in arithmetic expressions. If an int value and a float value are compared, the computer temporarily coerces the int value to its float equivalent before making the comparison. As with arithmetic expressions, it’s wise to use explicit type casting to make your intentions known.

```
someFloat >= float(someInt)
```

If you compare a bool value with a numeric value (probably by mistake), the value false is temporarily coerced to the number 0, and true is coerced to 1. Therefore, if boolVar is a bool variable, the expression

```
boolVar < 5
```

yields true because 0 and 1 are both less than 5.

Until you learn more about the char type in Chapter 10, be careful to compare char values only with other char values. For example, the comparisons

```
'0' < '9'
```

```
and
```

```
0 < 9
```

are appropriate, but

```
'0' < 9
```

generates an implicit type coercion and a result that probably isn’t what you expect.

We can use relational operators not only to compare variables or constants, but also to compare the values of arithmetic expressions. In the following table, we compare the results of adding 3 to x and multiplying y by 10 for different values of x and y.

| Value of x | Value of y | Expression | Result |
| :--- | :--- | :--- | :--- |
| 12 | 2 | x + 3 <= y * 10 | true |
| 20 | 2 | x + 3 <= y * 10 | false |
| 7 | 1 | x + 3 != y * 10 | false |
| 17 | 2 | x + 3 == y * 10 | true |
| 100 | 5 | x + 3 > y * 10 | true |

Caution: It’s easy to confuse the assignment operator (=) and the == relational operator. These two operators can have very different effects in a program. Some people pronounce the relational operator as “equals-equals” to remind themselves of the difference.

The following program shows the output from comparing five sets of integer values.