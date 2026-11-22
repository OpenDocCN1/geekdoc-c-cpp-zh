generates the prompting message for entering the tank's initial supply. Next, the starting supply entered by the program operator is scanned into variable start_supply and the main function calls monitor_gas.

In monitor_gas, the initialization expression of the for statement copies the starting supply into current, the loop control variable, giving current the value 8500.5. When the loop repetition condition

```
current > min_supply
```

is first tested, it evaluates to true, causing the loop body (the compound statement in braces) to execute. The current supply is displayed followed by a prompting message. A value is obtained for gallons removed (5859.0), the value is converted to barrels, and this amount is displayed. When execution of the loop body is complete, the update expression of the for statement

```
current -= remov_brls
```

is executed, subtracting from the current supply the amount removed. The loop repetition condition is retested with the new value of current (8361.00). Since 8361.00 > 8000.0 is true, the loop body once again displays the current supply and processes a delivery of 7568.4 gallons, or 180.20 barrels. The value of current is then updated to 8180.80 barrels, which is still not below the minimum, so the loop body executes a third time, processing removal of 200.00 barrels. This time execution of the for statement update expression brings the value of current to 7980.80. The loop repetition condition is tested again: Since 7980.8 > 8000.0 is false, loop exit occurs, and the statements following the closing brace of the loop body are executed.

Just as in the counting loop shown in Fig. 5.5, there are three critical steps in Fig. 5.9 that involve the loop control variable current.

+   current is initialized to the starting supply in the for statement initialization expression.

+   current is tested before each execution of the loop body.

+   current is updated (by subtraction of the amount removed) during each iteration.

Remember that steps similar to these appear virtually every loop you write. The C for statement heading provides you with a designated place for each of the three steps.

# Program Style Performing Loop Processing in a Function Subprogram

In Fig. 5.9, function monitor_gas contains a for loop that performs the major program task—monitoring gasoline deliveries. The function result is the final value of the loop control variable, current. This program structure is fairly common and quite effective. Placing all loop processing in a function subprogram simplifies the main function.