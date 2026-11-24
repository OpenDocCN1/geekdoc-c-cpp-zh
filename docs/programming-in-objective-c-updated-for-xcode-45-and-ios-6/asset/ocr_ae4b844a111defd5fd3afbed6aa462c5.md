```
int a = 25, b = 5, c = 10, d = 7;

NSLog (@"a % b = %i", a % b);
NSLog (@"a % c = %i", a % c);
NSLog (@"a % d = %i", a % d);
NSLog (@"a / d * d + a % d = %i", a / d * d + a % d);

[pool drain];
return 0;
}
```

# Program 4.4 Output

```
a = b = 0
a & c = 5
a & d = 4
a / d * d + a % d = 25
```

Note the statement inside main that defines and initializes the variables a, b, c, and d in a single statement.

As you know, NSLog uses the character that immediately follows the percent sign to determine how to print its next argument. However, if it is another percent sign that follows, the NSLog routine takes this as an indication that you really intend to display a percent sign and inserts one at the appropriate place in the program's output.

You are correct if you concluded that the function of the modulus operator % is to give the remainder of the first value divided by the second value. In the first example, the remainder, after 25 is divided by 5, is displayed as 0. If you divide 25 by 10, you get a remainder of 5, as verified by the second line of output. Dividing 25 by 7 gives you a remainder of 4, as shown in the third output line.

Let's now turn our attention to the last arithmetic expression evaluated in the last statement. You will recall that any operations between two integer values in Objective-C are performed with integer arithmetic. Therefore, any remainder resulting from the division of two integer values is simply discarded. Dividing 25 by 7, as indicated by the expression a / d, gives an intermediate result of 3. Multiplying this value by the value of d, which is 7, produces the intermediate result of 21. Finally, adding the remainder of dividing a by d, as indicated by the expression a % d, leads to the final result of 25. It is no coincidence that this value is the same as the value of the variable a. In general, this expression will always equal the value of a, assuming, of course, that a and b are both integer values:

```
a / b * b + a % b
```

In fact, the modulus operator % is defined to work only with integer values.

As far as precedence is concerned, the modulus operator has equal precedence to the multiplication and division operators. This implies, of course, that an expression such as

```
table + value % TABLE_SIZE
```

will be evaluated as

```
table + (value % TABLE_SIZE)
```