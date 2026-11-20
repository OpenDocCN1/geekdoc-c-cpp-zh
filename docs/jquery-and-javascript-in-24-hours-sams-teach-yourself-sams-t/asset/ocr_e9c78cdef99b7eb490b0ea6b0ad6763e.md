Here's the program's output:
15 30 45 60 75 90 105 120 135 150 165 180 195
210 225 240 255 270 285

The Fifteen project uses a while loop to iterate through a counter variable, like the preceding two projects of the hour. The while statement in line 8 causes the loop to keep going until 20 multiples of 15 have been displayed.

The counter variable is incremented in line 10.

An if statement in line 11 tests whether the counter variable is not evenly divisible by 15. If this condition is true, the continue statement in line 12 is executed, and the rest of the loop is skipped. Execution of the program resumes with line 8.

If the counter variable is evenly divisible by 15, continue is ignored and lines 13-14 of the loop are executed. The value of counter is displayed and the multiples variable is incremented.

As loops demonstrate, C++ often offers several different ways to accomplish the same task. As long as the program that you write does what’s needed, you can choose the technique that you prefer.

# do-while Loops

The while loop tests a conditional expression before executing the statements in the loop. If the condition is never true, the statements never execute.

A loop can test the condition at the end of the loop with the do-while statement.

Consider the following loop:

```
int x = 60;
do
{
    std::cout << x << "\n";
    x++;
} while (x < 50);
```

This loop’s conditional only is true when x < 50. Because x begins with an initial value of 60, this condition is never met.

In spite of this, the body of the loop executes once and the x value of 60 is displayed. This occurs because the do-while loop does not consider the condition for the first time until after the loop’s statements are executed.

A do-while loop always executes the body at least once.

The Badger program in Listing 6.4 uses one of these loops to display a word a user-selected number of times.