# 5.5 Conditional Loops

In many programming situations, you will not be able to determine the exact number of loop repetitions before the loop execution begins. When we multiplied a list of numbers in Example 5.2, the number of repetitions depended on the data entered. Although we did not know in advance how many times the loop would execute, we were still able to write a condition to control the loop. Here is another case of this type of response. You want to continue prompting the user for a data value as long as the response is unreasonable.

+   Print an initial prompting message.
+   Get the number of observed values.
+   while the number of values is negative
+   Print a warning and another prompting message.
+   Get the number of observed values.

Like the counting loops we considered earlier, such a conditional loop typically has three parts that control repetition: initialization, testing a loop repetition condition, and an update. Let's analyze the algorithm for ensuring valid input. Clearly, the loop repetition condition is

number of values < 0

Because it makes no sense to test this condition unless number of values has a meaning, getting this value must be the initialization step. The update action—the statement that, if left out, would cause the loop to repeat infinitely—remains to be identified. Getting a new number of observed values within the loop body is just such a step. Since we have found these three essential loop parts, we can write this validating input loop in C by using a while statement:

```
printf("Enter number of observed values > ");
scanf("%d", &num_obs); /* initialization */
while (num_obs < 0)
{
    printf("Negative number invalid; try again > ");
    scanf("%d", &num_obs); /* update */
}
```

At first, it may seem odd that the initialization and update steps are identical. In fact, this is very often the case for loops performing input operations in situations where the number of input values is not known in advance.

EXAMPLE 5.5 The program in Fig. 5.9 is designed to assist in monitoring the gasoline supply in a storage tank at the Super Oil Company refinery. The program is to alert the supervisor when the supply of gasoline in the tank falls below 10% of the tank's 80,000-barrel storage capacity. Although the supervisor always deals with the contents of the tank in terms of a number of barrels, the pump that is used to fill tanker trucks gives its measurements in gallons. The barrel used in the petroleum industry equals 42 U.S. gallons.