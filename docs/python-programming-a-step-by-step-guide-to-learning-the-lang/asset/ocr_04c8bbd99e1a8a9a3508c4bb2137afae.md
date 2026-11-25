# Code 3.5 Illustration of and, or and not assignment operator

```
# and operator
if (x > 0) and (x < 10):
    print('x is a positive single-digit number.")
# or operator
if (x < 0) or (x > 10):
    print("x is a negative number or a number greater than 10.")
# not operator
if not (x === y):
    print("x is not equal to y.")
```

The and operator returns True if both the expressions on either side of it are True, and False otherwise.

The or operator returns True if either of the expressions on either side of it are True, and False otherwise.

The not operator negates the boolean value of the expression that follows it. So, if the expression is True, not will make it False, and if the expression is False, not operator will make it True.

Lets understand with an example that shows the results of different logical operations using the and, or, and not operators in Python in the table.

# Table 3.4: logical operators

| Expression | Result |
| :--- | :--- |
| True and True | True |
| True and False | False |
| False and False | False |
| True or True | True |
| True or False | True |
| False or False | False |
| not True | False |
| not False | True |

You can also combine multiple logical operations in an expression, for example: We have two variables x and y as shown in table number.