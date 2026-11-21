# Loops that use break and continue statements

In most cases, the statements within the loop are executed in the order that they're coded, and the loop ends when the Boolean expression for the loop evaluates to false. However, for some loops, you may need to use jump statements to control the order in which the statements are executed. Figure 5-8 presents two of those statements. You can use the break statement to jump out of a loop, and you can use the continue statement to jump to the start of a loop.

The first example in this figure shows how the break statement works. Here, a while loop calculates a future value as described in figure 5-6. If the future value becomes greater than 100,000, however, this loop assigns a string literal to the message variable, and it executes a break statement to end the loop.

The second example shows how to use the continue statement to jump to the beginning of a loop. When control is transferred to the beginning of the loop, the expressions that control the loop's operation are executed again. As a result, this will cause the counter variable to be incremented, and it will cause the Boolean expression to be evaluated again.