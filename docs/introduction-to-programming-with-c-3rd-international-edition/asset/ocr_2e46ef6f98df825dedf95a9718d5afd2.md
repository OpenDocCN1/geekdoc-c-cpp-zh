```
x = 3; y = 3;
switch (x + 3)
{
case 6: y = 1;
default: y += 1;
}
```

# 3.34 What is x after the following if-else statement is executed? Use a switch statement to rewrite it and draw the flowchart for the new switch statement.

```
int x = 1, a = 3;
if (a == 1)
    x += 5;
else if (a == 2)
    x += 10;
else if (a == 3)
    x += 16;
else if (a == 4)
    x += 34;
```

# 3.14 Conditional Expressions

A conditional expression evaluates an expression based on a condition.

You might want to assign a variable a value that is restricted by certain conditions. For example, the following statement assigns 1 to y if x is greater than 0, and -1 to y if x is less than or equal to 0.

![](bbox=[0.755, 0.47, 0.885, 0.515])

```
if (x > 0)
    y = 1;
else
    y = -1;
```

Alternatively, as in the next example, you can use a conditional expression to achieve the same result:

```
y = x > 0 ? 1 : -1;
```

Conditional expressions have a completely different structure and do not include an explicit if. The syntax is shown here:

```
boolean-expression ? expression1 : expression2;
```

The result of this conditional expression is expression1 if boolean-expression is true; otherwise, the result is expression2.

Suppose you want to assign the larger number between variable num1 and num2 to max. You can simply write a statement using the conditional expression:

```
max = num1 > num2 ? num1 : num2;
```

As another example, the following statement displays the message “num is even” if num is even, and otherwise displays “num is odd.”

```
cout << (num % 2 == 0 ? "num is even" : "num is odd") << endl;
```