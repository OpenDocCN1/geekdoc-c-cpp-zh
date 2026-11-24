```
else
    NSLog(@"%Unknown operator.*");
    NSLog(@"%%.2f", [deskCalc accumulator]);
    [deskCalc clear];
    [pool drain];
    return 0;
}
```

# Program 6.8A Output

```
Type in your expression.
123.5 + 59.3
182.80
```

# Program 6.8A Output (Rerun)

```
Type in your expression.
198.7 / 0
Division by zero.
198.7
```

# Program 6.8A Output (Rerun)

```
Type in your expression.
125 / 28
Unknown operator.
125
```

When the operator that is typed in is the slash, for division, another test is made to determine whether value2 is 0. If it is, an appropriate message is displayed at the terminal; otherwise, the division operation is carried out and the results are displayed. Pay careful attention to the nesting of the if statements and the associated else clauses in this case.

The else clause at the end of the program catches any fall-throughs. Therefore, any value of operator that does not match any of the four characters tested causes this else clause to be executed, resulting in the display of “Unknown operator.” at the terminal.

A better way to handle the division-by-zero problem is to perform the test inside the method that handles division. You can modify your divide: method as shown here:

```
- (void) divide: (double) value
{
    if (value == 0.0)
        accumulator /= value;
    else
    {
        NSLog(@"Division by zero.*");
        accumulator = NAN;
    }
}
```