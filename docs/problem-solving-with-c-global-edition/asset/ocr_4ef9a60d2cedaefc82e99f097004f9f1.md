# DISPLAY 3.14 A break Statement in a Loop (part 2 of 2)

# Sample Dialogue

```
Enter 10 negative numbers:
-1 -2 3 -4 -5 -6 -7 -8 -9 -10
ERROR: positive number or zero was entered as the
4th number! Input ends with the 4th number.
4th number was not added in.
-6 is the sum of the first 3 numbers.
```

# The break Statement

The break statement can be used to exit a loop statement. When the break statement is executed, the loop statement ends immediately and execution continues with the statement following the loop statement. The break statement may be used in any form of loop—in a while loop, in a do-while loop, or in a for loop. This is the same break statement that we have already used in switch statements.

# PITFALL The break Statement in Nested Loops

A break statement ends only the innermost loop that contains it. If you have a loop within a loop and a break statement in the inner loop, then the break statement will end only the inner loop.

# SELF-TEST EXERCISES

33. What is the output of the following (when embedded in a complete program)?

```
int n = 5;
while (--n > 0)
{
    if (n == 2)
        break;
    cout << n << " ";
}
cout << "End of Loop.";
```