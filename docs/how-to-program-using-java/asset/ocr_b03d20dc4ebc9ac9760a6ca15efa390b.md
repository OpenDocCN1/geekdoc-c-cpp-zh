```
public int aNumber = 11;
public double aDouble;
aDouble = double (aNumber);
```

# ## 7. Assignments

Variables are assigned values in assignment statements:

```
aNumber = 10;
aString = "hello";
aDouble = 3.1415;
```

The right-hand side can be an expression.

```
aNumber = 10 + 2;
aString = "hello " + "world";
aDouble = 1.5 * 3.2;
```

Identifiers can appear on both sides of the assignment operator.

```
aNumber = anotherNumber + 10;
aNumber = aNumber + 1;
```

Various shorthand forms for common operations exist.

```
aNumber ++; // aNumber is incremented
aNumber --; // aNumber is decremented
aNumber += 3; // 3 is added to aNumber
aNumber -= 4; // 4 is subtracted from aNumber
aNumber /= 2; // aNumber is divided by 2
aNumber *= 4; // aNumber is multiplied by 4
```

# ## 8. Operators

There are four basic arithmetic operators. In order of precedence they are:

+   * / Division
+   * * Multiplication
+   * + Addition (of numbers) or concatenation (of strings)
+   * - Subtraction

These work as expected for numeric data.

```
aNumber = 2 + 2; // assigns 4
aDouble = 1.5 + 3.7; // assigns 5.2
```

The addition operator concatenates two strings.

```
aString = "Elvis " + "the Duck"; // assigns "Elvis the Duck" (without the quotes)
```

Operators are applied in order of precedence. The order is as in the table above.

```
aNumber = 10 + 6 / 2; // aNumber is assigned 13
aNumber = 10 / 2 + 3; // aNumber is assigned 8
aNumber = 10 + 3 * 2; // aNumber is assigned 16
```

The order can be affected by adding brackets.

```
aNumber = (10 + 6) / 2; // aNumber is assigned 8
```