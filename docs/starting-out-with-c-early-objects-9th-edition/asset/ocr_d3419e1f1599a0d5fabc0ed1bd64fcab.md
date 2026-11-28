Thus you don't normally need parentheses when mixing relational operators with && and ||. However it is a good idea to use them anyway to make your intent clearer for someone reading the program.

Parentheses are even more strongly recommended anytime && and || operators are both used in the same expression. This is because && has a higher precedence than ||. Without parentheses to indicate which you want done first, && will always be done before ||, which might not be what you intended. Assume recentGrad, employed, and goodCredit are three Boolean variables. Then the expression

```
recentGrad || employed && goodCredit
```

is the same as

```
recentGrad || (employed && goodCredit)
```

and not the same as

```
(recentGrad || employed)&& goodCredit
```

# Checking Numeric Ranges with Logical Operators

Logical operators are effective for determining if a number is in or out of a range. To check if a number is inside a numeric range, it's best to use the && operator. For example, the following if statement checks the value in x to determine if it is in the range of 20 through 40.

```
if ((x >= 20) && (x <= 40))
    cout << x << " is in the acceptable range.\n";
```

The expression in the if statement will be true only when x is both greater than or equal to 20 AND less than or equal to 40. The value of x must be within the range of 20 through 40 for this expression to be true.

To check if a number is outside a range, it is best to use the || operator. The following statement determines if the value of x is outside the range of 20 to 40:

```
if ((x < 20) || (x > 40))
    cout << x << " is outside the acceptable range.\n";
```

It's important not to get the logic of these logical operators confused. For example, the following if statement would never test true:

```
if ((x < 20) && (x > 40))
    cout << x << " is outside the acceptable range.\n";
```

Obviously, x can never be both less than 20 and greater than 40 at the same time.

> NOTE: C++ does not allow you to check numeric ranges with expressions such as 5 < x < 20. Instead you must use a logical operator to connect two relational expressions, as previously discussed.