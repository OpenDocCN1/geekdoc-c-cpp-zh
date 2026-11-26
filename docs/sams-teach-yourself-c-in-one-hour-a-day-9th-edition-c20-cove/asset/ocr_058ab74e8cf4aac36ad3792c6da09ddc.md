```
560
25
Do you wish to correct the numbers? (y/n): y
Enter two integers:
56
25
Do you wish to correct the numbers? (y/n): n
56 x 25 = 1400
56 + 25 = 81
Press x to exit or any other key to recalculate
r
Enter two integers:
95
-1
Do you wish to correct the numbers? (y/n): n
95 x -1 = -95
95 + -1 = 94
Press x to exit or any other key to recalculate
x
Goodbye!
```

# Analysis

The for loop in Line 5 is different from the one in Listing 6.11 in that this is an infinite for loop that contains no condition expression that is evaluated on every iteration of the loop. In other words, without the execution of a break statement, this loop (and hence this application) never exits. Note the output, which is different from the other output you have seen so far in that it allows the user to make a correction to the input before the program proceeds to calculate the sum and multiplication. This logic is implemented using a continue, given the evaluation of a certain condition in Lines 16 and 17. When the user presses character y when asked whether he wants to correct the numbers, the condition in Line 16 evaluates to true, hence executing the following continue. When continue is encountered, execution jumps to the top of the loop, and the program asks the user again whether he wants to enter two integers. Similarly, at the end of the loop, when the user is asked whether he wants to exit, his input is checked against 'x' in Line 26, and if the user has pressed x, the following break is executed, ending the infinite loop.

> **Note**
> Listing 6.13 uses an empty `for(;;)` statement to create an infinite loop.
> You can replace that with `while(true)` or `do...while(true);` to generate the same output using a different loop type.