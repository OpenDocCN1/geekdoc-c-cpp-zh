computes values that contribute to the final result. For example, suppose you are asked to average the temperatures. Then the loop should compute the sum, not the average. After the loop has completed, you are ready to compute the average: divide the sum by the number of inputs.

# Here is our complete loop:

```
Read first value; store as highest value.
highest month = 1
For current month from 2 to 12
  Read next value.
  If value is higher than the highest value
    Set highest value to that value.
    Set highest month to current month.
```

# Step 6 Trace the loop with typical examples.

Hand trace your loop code, as described in Section 4.2. Choose example values that are not too complex--executing the loop 3-5 times is enough to check for the most common errors. Pay special attention when entering the loop for the first and last time.

Sometimes, you want to make a slight modification to make hand tracing feasible. For example, when hand-tracing the investment doubling problem, use an interest rate of 20 percent rather than 5 percent. When hand-tracing the temperature loop, use 4 data values, not 12.

Let's say the data are 22.6 36.6 44.5 24.2. Here is the trace:

| current month | current value | highest month | highest value |
| :--- | :--- | :--- | :--- |
| / | / | / | 22.6 |
| 2 | 36.6 | 2 | 36.6 |
| 3 | 44.5 | 3 | 44.5 |
| 4 | 24.2 | | |

The trace demonstrates that highest month and highest value are properly set.

# Step 7 Implement the loop in Python.

Here's the loop for our python. Exercise P4.4 asks you to complete the program.

```
highestValue = int(input("Enter a value: "))
highestMonth = 1
for currentMonth in range(2, 13) :
  nextValue = int(input("Enter a value: "))
  if nextValue > highestValue :
    highestValue = nextValue
    highestMonth = currentMonth
print(highestMonth)
```

# 4.7 Nested Loops

In Section 3.3, you saw how to nest two if statements. Similarly, complex iterations sometimes require a nested loop: a loop inside another loop statement. When processing tables, nested loops occur naturally. An outer loop iterates over all rows of the table. An inner loop deals with the columns in the current row.